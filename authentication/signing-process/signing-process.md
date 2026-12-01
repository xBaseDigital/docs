---
title: Signing Process (v1)
layout: home
permalink: /auth/signing-process
parent: API Authentication
nav_order: 2
---

> **Legacy (v1 keys only).** This page applies only to existing v1 signing keys, which can no longer be created
> and stop working at their sunset date. New integrations use a v2 secret key with
> `Authorization: Bearer rlm_sk_…`. See [Moving from v1 keys](/auth/migrate-from-v1).

## Canonical String

This guide explains how to construct a canonical string for authenticating API requests to the **RELM Banking API**. The canonical string is a critical component used in ECDSA signature generation for secure API authentication.

### Step 1 -- Build the Canonical String

The canonical string is formed by combining specific request components in a standardized format. This string is then signed using your private key (e.g., `apiSecret` from the API key pair) to authenticate requests.

### Format

The canonical string format depends on the HTTP method:

**For GET requests**

```
METHOD\nPATH\nTIMESTAMP
```

**For POST, PUT, or PATCH requests with a body**

```
METHOD\nPATH\nTIMESTAMP\nBODY_HASH\nCONTENT_TYPE
```

### Step 2 -- Sign the Canonical String

To authenticate your API requests, follow these steps to sign the canonical string:

1. **Hash the canonical string** using **SHA-256**.
2. **Sign the hash** using your **private key** (secp256k1 ECDSA).
3. **Encode the resulting signature** using **Base64**.

This signature is then used in the `Authorization` header:

### Step 3 -- Build Authorization Header

```
Authorization: Signature keyId:base64_signature:timestamp
```
