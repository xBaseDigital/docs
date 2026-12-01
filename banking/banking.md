---
title: Banking API
layout: home
permalink: /banking
parent: Get Started
nav_order: 3
---

# Banking API Documentation

This guide provides comprehensive details for integrating with the **Relm Banking API**. It covers endpoints for managing customer details, currencies, accounts, transactions, and beneficiaries, including endpoint descriptions, request formats, and response structures.

## Authentication

Call the Banking API from your server with a v2 **secret key**:

```
Authorization: Bearer rlm_sk_live_...
```

- The key needs `BANKING_READ` for `GET` calls and `BANKING_WRITE` for the others (`BANKING_WRITE` includes read).
  The **Banking** preset in the portal sets both. See [Scopes](/auth/scopes).
- Create the key as a user with the **Customer** or **Account admin** role: payouts need it, because the key acts
  as its creator.
- Set **Allowed server IPs** on the key.
- Always send an `idempotencyKey` when creating a payout, so a retried request can't pay twice.

```bash
curl "https://sandbox.api.relm.co/v1/accounts" -H "Authorization: Bearer rlm_sk_test_..."
```

See [Getting started](/auth/getting-started) for creating the key.

- **Contact Support**: Reach out to [support@relm.co](mailto:support@relm.co) for assistance.
