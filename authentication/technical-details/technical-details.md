---
title: Technical Details (v1)
layout: home
permalink: /auth/technical-details
parent: API Authentication
nav_order: 6
---

> **Legacy (v1 keys only).** This page applies only to existing v1 signing keys, which can no longer be created
> and stop working at their sunset date. New integrations use a v2 secret key with
> `Authorization: Bearer rlm_sk_…`. See [Moving from v1 keys](/auth/migrate-from-v1).

## Technical Details

- **Curve**: `secp256k1` (same as Bitcoin)
- **Hash Algorithm**: `SHA-256`
- **Key Format**: `DER → Base64 (storage) → DER Buffer (crypto operations)`
- **Signature Format**: Base64-encoded **ECDSA** signature in **DER** format
- **Timestamp Tolerance**: `300 seconds (5 minutes)`
- **Authorization Prefix**: `Signature` (case-insensitive)
