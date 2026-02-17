# Explanation

## What was the bug?

The `Client.request()` method in `http_client.py` did not handle the case where `oauth2_token` is a plain dictionary. When a dict token was present, the client skipped the token refresh entirely and sent the API request **without** an `Authorization` header.

## Why did it happen?

The original refresh condition was:

```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
```

This logic has a gap: a non-empty dictionary like `{"access_token": "stale", "expires_at": 0}` is **truthy** in Python, so `not self.oauth2_token` evaluates to `False`. The second check, `isinstance(self.oauth2_token, OAuth2Token)`, also returns `False` because the token is a dict, not an `OAuth2Token`. As a result, the entire condition evaluates to `False`, and the refresh is never triggered.

## Why does your fix solve it?

The fix replaces the condition with:

```python
if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:
```

This directly checks whether the token is a proper `OAuth2Token` instance. If it's anything else — `None`, a dict, or any other type — the refresh is triggered. If it **is** a valid `OAuth2Token`, it only refreshes when the token is expired. This covers all cases cleanly.

## One edge case tests still don't cover

The tests don't cover a scenario where `oauth2_token` is set to an unexpected non-dict, non-`None` type (e.g., a raw string like `"some-token"` or an integer). The fix handles this correctly since `isinstance` would return `False` for any non-`OAuth2Token` type, but there is no explicit test verifying this behavior.