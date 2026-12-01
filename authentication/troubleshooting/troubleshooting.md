---
title: Troubleshooting
layout: home
permalink: /auth/troubleshooting
parent: API Authentication
nav_order: 5
---

# Troubleshooting

## Authentication errors

| HTTP | Message | What it means |
|---|---|---|
| 401 | `Invalid or expired token/apiKey` / `Invalid API credential` | The key is unknown, malformed, expired or revoked, or its creator was deactivated or moved to another business. |
| 401 | `Invalid or expired payroll session` | The payroll session expired, was revoked or is unknown, or its key no longer works. Create a new session. |
| 403 | `This API credential does not have the required scope` | The key is missing the scope for this route. See [Scopes](/auth/scopes). |
| 403 | `This route is not available to API keys` | No key can call this route (key management, login, MFA…). See [Scopes](/auth/scopes#routes-no-key-can-call). |
| 403 | `Secret keys cannot be used from a browser…` | A secret key was sent on a request with an `Origin` header. Call from your server, or use a payroll session for the widget. |
| 403 | `Requests from this IP/origin are not allowed for this API credential` | The request's IP is not in the key's allowed IPs, or its origin is not in its allowed websites. |
| 403 | `This payroll session cannot be used from this origin` | The payroll widget is on a page that is not one of the key's allowed websites. |
| 403 | `This payroll session does not allow this action` | The action isn't one of the session's `features`. |
| 403 | `STEP_UP_REQUIRED` | A payroll action that moves money was sent without `stepUpCode`. |
| 403 | `This payroll session cannot pay from this account` / `…exceeds the amount allowed…` | The session's pinned account or `maxRequestAmount` was not respected. |
| 400 | `invalid-code` | The approval code is wrong, expired or used up. For an authenticator-app approver, any code other than the current one in the app. |
| 400 | Validation messages | e.g. `allowedOrigin must be one of the allowed origins of the API key`. |
| 410 | `API key v1 issuance is disabled…` / `The signature helper has been removed…` | v1 key creation and the signature helper are gone. See [Moving from v1 keys](/auth/migrate-from-v1). |
| 429 | Rate limited | Too many requests. Key traffic counts against the global per-IP limit. |

## Common issues

### My key works with curl but fails from my web app

Browsers send an `Origin` header, and Relm refuses secret keys on any request that has one. Move the call to
your server. If the page needs to open payroll, use a [payroll session](/payroll/sessions).

### `403` IP not allowed

Your server's outgoing IP isn't in the key's **Allowed server IPs**. Check the IP your provider uses for
outgoing traffic (it is often different from the inbound one), then [edit the key](/auth/managing-keys#edit-a-key).

### The key stopped working overnight

Check the key's status in the portal. It may have expired, been revoked or rolled with a short grace period,
or its creator may have been deactivated. Roll it from an active user to restore it.

### The payroll widget says the session can't be used from this origin

Add the exact origin of the embedding page (scheme, host and port, e.g. `https://hr.example.com`) to the
secret key's **Allowed websites**. Origins must match exactly.

## v1 signed requests

These apply only to existing v1 keys (`Authorization: Signature …`).

- **Invalid signature**: check the [canonical string](/auth/signing-process), that the private key is read
  correctly from DER, and that the timestamp is current.
- **Timestamp outside tolerance**: the timestamp must be within 5 minutes of server time. Sync your clock.
- **Authentication failed**: check the `keyId` and that the v1 key isn't revoked. The header format is
  `Authorization: Signature keyId:base64_signature:timestamp`.

Better still, [move to a v2 key](/auth/migrate-from-v1).
