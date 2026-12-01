---
title: Scopes
layout: home
permalink: /auth/scopes
parent: API Authentication
nav_order: 2
---

# Scopes

A secret key can only call the routes its scopes cover. In the portal these are the **Permissions** on the key
(None / Read / Read & write per area). Give each key only what its integration needs.

## Rules

- `GET` and `HEAD` need the area's `_READ` scope. `POST`, `PUT`, `PATCH` and `DELETE` need `_WRITE`.
- `_WRITE` includes `_READ`.
- `GET /v1/currencies` and `GET /v1/config/…` can be read with any secret key.
- A missing scope answers `403 This API credential does not have the required scope`.

## Scope reference

| Scope | Portal area | Covers (all under `/v1`) |
|---|---|---|
| `PAYROLL_SESSIONS_WRITE` | Payroll widget sessions | `POST` and `GET /payroll/sessions`, and revoking a session |
| `BANKING_READ` / `_WRITE` | Banking | `/accounts/**`: balances, beneficiaries, payouts, transfers, FX, bulk payouts, transactions |
| `PAYROLL_READ` / `_WRITE` | Payroll | `/customers/payroll/**` |
| `POS_READ` / `_WRITE` | Point of sale | `/pos/**` |
| `INVOICES_READ` / `_WRITE` | Invoices | `/invoice/**` |
| `OTC_READ` / `_WRITE` | OTC trading | `/otc/**` |
| `CUSTOMERS_READ` / `_WRITE` | Customers | `/customers/**` (except payroll), `/companies/**`, `/verification/**`, and read-only `/users/**` |
| `PARTNERS_READ` / `_WRITE` | Partners | `/partners/**`, `/client/**` |
| `WEBHOOKS_READ` / `_WRITE` | Webhooks | `/webhooks/**`, `/webhook/endpoints/**`, `/partner/webhook/endpoints/**`, `GET /api-keys/webhook/public-key` |
| `FILES_READ` / `_WRITE` | Files | `/storage/**` |
| `FULL_ACCESS` | Full access | Everything above, and any route not listed. Avoid unless you really need it. |

## Routes no key can call

Whatever its scopes, a key gets `403 This route is not available to API keys` on:

- Key management: `/api-keys`, `/api-credentials`. A key can never create or change keys; do that in the portal.
- Login and impersonation: `/auth`, `/admin/auth`.
- MFA, passcode and Sumsub token routes under `/customers`.
- Any change under `/users`.
- Internal and staff routes: `/internal`, `/admin/**`, `/ledger/**`.

## Common setups

| Integration | Scopes |
|---|---|
| Banking and payouts from your server | `BANKING_READ`, `BANKING_WRITE` (+ `WEBHOOKS_READ`, `WEBHOOKS_WRITE` to manage webhook endpoints) |
| Embedded payroll widget | `PAYROLL_SESSIONS_WRITE` (+ `PAYROLL_READ` to track requests from your server) |
| Payroll from your server | `PAYROLL_READ`, `PAYROLL_WRITE` |
| POS orders | `POS_READ`, `POS_WRITE` |
| Partner managing its clients | `PARTNERS_READ`, `PARTNERS_WRITE` |
