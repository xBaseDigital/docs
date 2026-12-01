---
title: Authentication Format
layout: home
permalink: /auth/auth-format
parent: Getting Started
nav_order: 2
---

# Authentication Format

Every authenticated request sends the token in the `Authorization` header:

```
Authorization: Bearer <token>
```

```bash
curl "https://sandbox.api.relm.co/v1/accounts" \
  -H "Authorization: Bearer rlm_sk_test_..."
```

## Token types

| Prefix | What it is | Where it lives | What it can do |
|---|---|---|---|
| `rlm_sk_live_…` / `rlm_sk_test_…` | **Secret key** | Your server only | Any route its [scopes](/auth/scopes) cover, acting as the key's creator |
| `rlm_ps_live_…` / `rlm_ps_test_…` | **Payroll session token** | The page that embeds the Payroll widget | The payroll actions your server allowed when it created the session, for 15 minutes by default |

## How Relm checks a request

**Secret key**

1. The key exists, is active, has not expired or been revoked, and its creator is still active.
2. The request has **no** `Origin` header. Browsers always send one, so a secret key from a page is refused.
3. If the key has allowed IPs, the request comes from one of them.
4. Relm acts as the key's creator, inside that user's business.
5. The key's scopes cover the route and method (`GET`/`HEAD` need `_READ`, others need `_WRITE`).

**Payroll session token**: the session is active, its key still works, the request's `Origin` is allowed and the
action is one of the session's features. See [Payroll sessions](/payroll/sessions).

## What is not used any more

- No request signing, no timestamps, no canonical strings.
- No token exchange: you don't call `/v1/api-keys/tokens` to turn a key into a JWT, and there are no refresh
  tokens.

Existing v1 keys still use `Authorization: Signature keyId:signature:timestamp` until their sunset date. See
[Moving from v1 keys](/auth/migrate-from-v1).
