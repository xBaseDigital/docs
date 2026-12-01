---
title: Partner API
layout: home
permalink: /partner
parent: Get Started
nav_order: 6
has_children: true
---

# Partner API

APIs for partners to manage and onboard their own customers onto the Relm platform.

**Authentication:** call these APIs from your server with a v2 secret key created by your partner user, with the
**Partners** permission (`PARTNERS_READ`, `PARTNERS_WRITE`): `Authorization: Bearer rlm_sk_…`. See
[Authentication](/auth) and [Scopes](/auth/scopes).

- **[Onboard Customer](/partner/onboard-customer)** — create and link a new customer to your partner account, to be used before launching Onboarding SDK.
- **[Manage Client Banking](/partner/manage-client)** — manage accounts, currencies, beneficiaries, whitelisting, and payouts on behalf of a customer you own.
- **[Manage Client Payroll](/partner/manage-client-payroll)** — estimate fees, create and manage payroll requests, and track beneficiary transfers on behalf of a customer you own.
