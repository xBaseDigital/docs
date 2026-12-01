---
title: Getting Started
layout: home
permalink: /auth/getting-started
parent: API Authentication
nav_order: 1
---

# Getting Started with the Relm API

This page takes you from nothing to your first authenticated call from your server.

## Environments

| Environment | Base URL | Purpose |
|---|---|---|
| Sandbox | `https://sandbox.api.relm.co` | Development and testing. No real money moves. Keys look like `rlm_sk_test_…`. |
| Production | `https://api.relm.co` | Live transactions. Keys look like `rlm_sk_live_…`. |

- **Start in sandbox.** Switch to production once your integration is tested.
- **Separate keys.** A sandbox key does not work in production, and the reverse.
- **Every path is under `/v1`.** For example `https://sandbox.api.relm.co/v1/accounts`.
- **One response envelope.** Success is `{ "success": true, "data": … }`; errors are listed in
  [Troubleshooting](/auth/troubleshooting).

## Quick start (server integration)

1. **Have an approved Relm account.** If you don't have one yet, [sign up in the portal](/auth/sign-up) and
   finish onboarding.
2. **Create a secret key.** In the portal, go to **Settings → API Key Management → Create API key**, choose
   **Secret key**, give only the [permissions](/auth/scopes) you need and add your server IPs. See
   [Create an API key](/auth/create-api-key).
3. **Store the token in a secret manager.** It is shown once. Never put it in a web page, a mobile app or a
   repository.
4. **Call the API from your server** with the bearer header:

   ```bash
   curl "https://sandbox.api.relm.co/v1/accounts" \
     -H "Authorization: Bearer rlm_sk_test_..."
   ```

For each request Relm checks the key (active, not expired, allowed IP), then acts as the user who created it,
then checks that the key's scopes cover the route. If any check fails you get a `401` or `403`; see
[Troubleshooting](/auth/troubleshooting).

## Next steps

- [Authentication format](/auth/auth-format): the header and the token types.
- [Scopes](/auth/scopes): which permission covers which route.
- [Managing keys](/auth/managing-keys): edit, roll and revoke keys.
- [Security best practices](/auth/security-best-practices).
- Embedding payroll? See the [Payroll widget](/payroll/widget).
