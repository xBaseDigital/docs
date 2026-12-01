---
title: Create API Key
layout: home
permalink: /auth/create-api-key
parent: Getting Started
nav_order: 1
---

# Create an API Key

## Prerequisites

- A Relm account with onboarding **approved** by Relm. See [Create a Relm account](/auth/sign-up).
- Keys you create act as **you**, so create them from the user the integration should act as. To send payouts,
  that user needs the **Customer** or **Account admin** role.

## Open API Key Management

1. Log in to the Relm portal (`https://portal.relm.co`, or `https://sandbox.portal.relm.co` for sandbox).
2. Click the profile icon, then **Settings**.
3. Click **API Key Management** and stay on the **API keys** tab. (The **Legacy signing keys** tab only lists
   v1 keys; new v1 keys can't be created.)
4. Click **Create API key** and choose **Secret key**.

## Fill in the key

Use a secret key for any server-to-server integration, and on the server side of the payroll widget.

| Field | What to enter |
|---|---|
| **Name** | Something you'll recognise later, e.g. `Shop backend (production)`. Up to 100 characters, unique among your active keys. |
| **Permissions** | Pick a preset, such as **Banking**, or **Custom** to set None / Read / Read & write per area. Give the key only what the integration needs. See [Scopes](/auth/scopes). Avoid **Full access**: a leaked key with it could move money. |
| **Allowed websites** | Only needed for the payroll widget: the pages that embed it. Bare `https://` origins, e.g. `https://hr.example.com`. Up to 20. |
| **Allowed server IPs** | Your servers' IPs or CIDR ranges, e.g. `203.0.113.10` or `198.51.100.0/24`. Optional but **strongly recommended**: requests from any other IP are refused. Up to 20. |
| **Expires** | Never, 30 days, 90 days, 1 year or a custom date. The key stops working after it. |

Click **Create key**. The token (`rlm_sk_live_…` or `rlm_sk_test_…`) is shown **once**. Copy it into your secret
manager before you close the dialog. If you lose it, [roll the key](/auth/managing-keys#roll-a-key) to get a new
token.

## Limits

- Up to 20 active keys per business.
- Up to 20 allowed websites and 20 IPs/CIDR ranges per key.
- Websites must be bare `https://` origins (scheme and host, optional port, no path). `http://localhost` is
  accepted in sandbox only.

## Next steps

- [Make your first call](/auth/getting-started#quick-start-server-integration).
- [Edit, roll or revoke a key](/auth/managing-keys).
