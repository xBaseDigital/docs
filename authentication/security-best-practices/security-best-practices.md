---
title: Security Best Practices
layout: home
permalink: /auth/security-best-practices
parent: API Authentication
nav_order: 4
---

# Security Best Practices

A secret key acts as the person who created it and, depending on its scopes, can move money. Treat it like a
password to your business account.

## Keep secret keys on your server

- Store secret keys in a secret manager (e.g. Google Secret Manager, AWS Secrets Manager, Azure Key Vault) or
  in server-side environment variables.
- Never put a secret key in a web page, a JavaScript bundle, a runtime config file served to the browser, a
  mobile app or a repository. Relm refuses secret keys from browsers anyway, so a key there both leaks and
  doesn't work.
- In a page, use only a short-lived [payroll session token](/payroll/sessions).

## Limit what each key can do

- **One key per integration**, so you can see and revoke each one separately.
- **Fewest scopes.** Pick only the [scopes](/auth/scopes) the integration uses. Avoid **Full access**.
- **Allowed server IPs.** Set them on every secret key. A leaked key is then useless from anywhere else.
- **Allowed websites.** List only the pages that embed the payroll widget.
- **Expiry.** Give keys an expiry date where you can, and rotate before it.
- **Create keys as the right person.** A key acts as its creator. Use a user whose role fits the integration.

## Watch and rotate

- Check **Last used** and the last IP in the portal. Investigate anything you don't recognise.
- **Rotate** regularly by [rolling](/auth/managing-keys#roll-a-key) with a grace period, then deploying the new
  token before the old one stops.
- **When someone leaves**, roll the keys they created so they act as an active user.

## If a key leaks

1. [Roll it](/auth/managing-keys#roll-a-key) with **Stop now** (if the integration must keep running), or
   [revoke it](/auth/managing-keys#revoke-a-key).
2. Deploy the new token.
3. Review recent activity on your accounts and contact [support@relm.co](mailto:support@relm.co).

## Payroll approvals

Payroll sessions require an approval code before money moves. Approvers should turn on an authenticator app in
Relm: codes then come from the app and are never emailed. See [Payroll sessions](/payroll/sessions#approval-before-money-moves).

## Requests and webhooks

- Call the API over HTTPS only (`https://api.relm.co`, `https://sandbox.api.relm.co`).
- Send an `idempotencyKey` with every payout, so a retried request can't pay twice.
- Fulfil orders from webhooks or a server-side status check, never from the browser redirect.
- Verify every webhook signature with the key from `GET /v1/api-keys/webhook/public-key`. See
  [Webhook authenticity](/pos/webhook/authenticity).
- Don't log full tokens. Log the key name or the masked token instead.
