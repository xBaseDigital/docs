---
title: API Authentication
layout: home
permalink: /auth
parent: Get Started
nav_order: 1
---

# API Authentication

Every call to the Relm API carries one header:

```
Authorization: Bearer <token>
```

Nothing is signed, nothing is exchanged for a JWT and nothing is refreshed. Which token you send depends on
what you are building.

## Pick the right key

| You are building | Your server holds | The browser holds | Read |
|---|---|---|---|
| A server integration (banking, payroll, POS, invoices…) | A **secret key** `rlm_sk_…` | Nothing | [Getting started](/auth/getting-started) |
| Embedded payroll (Payroll widget) | A secret key | A **payroll session token** `rlm_ps_…` (15 minutes) | [Payroll widget](/payroll/widget) |

You create and manage keys in the Relm portal: **Settings → API Key Management**. See
[Create an API key](/auth/create-api-key). New to Relm? [Create an account](/auth/sign-up) first.

## Four rules that always hold

1. **Secret keys never reach a browser.** Relm refuses a secret key on any request that carries an `Origin`
   header, which every browser sends. A secret key in a JavaScript bundle or a config file served to the page
   stops working on its first call.
2. **Payroll session tokens are safe in a page.** They can only do what your server fixed in advance, only
   from the websites you listed, and only for a short time.
3. **Only the bearer header.** `Authorization: Bearer <token>` on every request.
4. **A key acts as a person.** A secret key acts as the user who created it, inside that user's business, limited
   by the key's [scopes](/auth/scopes). If that user is deactivated, the key stops working. When someone leaves,
   another admin [rolls the key](/auth/managing-keys#roll-a-key) to take it over.

## Live and test keys

Tokens contain `_live_` in production (`rlm_sk_live_…`) and `_test_` in sandbox (`rlm_sk_test_…`). Create
separate keys for each [environment](/auth/getting-started#environments).

## Coming from v1 signed keys?

v1 keys signed each request with an ECDSA private key (`Authorization: Signature keyId:sig:ts`). You can no
longer create v1 keys, and existing ones keep working only until their sunset date. See
[Moving from v1 keys](/auth/migrate-from-v1).

## Need help?

Email [support@relm.co](mailto:support@relm.co).
