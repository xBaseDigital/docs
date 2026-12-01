---
title: Payroll API
layout: home
permalink: /payroll/api
parent: Payroll
nav_order: 1
has_children: true
---

# Payroll API Documentation

This guide provides comprehensive details for integrating with the **Relm Payroll API**. It covers endpoints for managing multi-currency payroll distributions, including fee estimation, request creation, quote acceptance, and transfer tracking.

- **Contact Support**: Reach out to [support@relm.co](mailto:support@relm.co) for assistance.

---

## Overview

The Payroll API enables businesses to distribute payments to multiple beneficiaries in different currencies efficiently. The system handles currency conversion, fee calculation, quote management, and individual beneficiary payout tracking.

### Key Features

- **Multi-Currency Support**: Pay beneficiaries in their local currency while deducting from a single source account
- **Transparent Fee Structure**: Detailed breakdown of spread fees, payment processor fees, and bank transfer fees
- **Quote-Based Workflow**: Request a quote, review it, and accept before execution
- **Beneficiary-Level Tracking**: Monitor individual payouts within a payroll batch
- **Immutable Audit Trail**: Beneficiary details snapshotted at request time for compliance

---

## Authentication

Call the Payroll API from your server with a **secret key** in the `Authorization` header:

```
Authorization: Bearer rlm_sk_live_...
```

The key needs `PAYROLL_READ` for `GET` calls and `PAYROLL_WRITE` for the others (`PAYROLL_WRITE` includes
read). See [Create an API key](/auth/create-api-key) and [Scopes](/auth/scopes).

To let your users run payroll inside your own web app, don't call these routes from the browser with your key.
Embed the [Payroll widget](/payroll/widget), which uses a short-lived [payroll session](/payroll/sessions).

---

## Base URLs by Environment

| Environment | Base URL                      |
| ----------- | ----------------------------- |
| Sandbox     | `https://sandbox.api.relm.co` |
| Production  | `https://api.relm.co`         |

---

## Payroll Workflow

The payroll process follows a structured workflow with clear status transitions:

```mermaid
graph TD
    A[Estimate Fees] --> B[Create Payroll Request]
    B --> C[PENDING Status]
    C --> D[Source Funds Debited]
    D --> E[Admin Provides Quote]
    E --> F[QUOTE_PROVIDED Status]
    F --> G{Customer Decision}
    G -->|Accept| H[QUOTE_ACCEPTED]
    G -->|Cancel| I[CANCELLED]
    H --> J[EXECUTING]
    J --> K[PAYOUT_INITIATED]
    K --> L{All Payouts}
    L -->|Success| M[COMPLETED]
    L -->|Partial| N[PARTIALLY_COMPLETED]
    L -->|Failed| O[FAILED]
```

### Status Definitions

| Status | Description |
|--------|-------------|
| **PENDING** | Initial state after request creation. Source funds have been debited and are held for the payroll. |
| **QUOTE_PROVIDED** | Admin has recorded the actual FX exchange rate and provided a quote to the customer. |
| **QUOTE_ACCEPTED** | Customer has accepted the quote and authorized execution. |
| **EXECUTING** | Payroll execution is in progress. |
| **PAYOUT_INITIATED** | Individual payouts to beneficiaries have been initiated. |
| **COMPLETED** | All beneficiaries have been successfully paid. |
| **PARTIALLY_COMPLETED** | Some beneficiaries were paid successfully, others failed. |
| **FAILED** | Payroll request failed completely. |
| **CANCELLED** | Request was cancelled by customer or admin. |

---

## Key Concepts

### Fee Hash

The fee hash is a time-limited token returned by the Estimate Fees endpoint. It represents a locked-in fee quote and must be included when creating a payroll request.

- **Validity**: Expires after a configured TTL (typically 10-15 minutes)
- **One-Time Use**: Consumed immediately upon request creation
- **Purpose**: Ensures fee consistency between estimate and execution

### Beneficiary Snapshots

When a payroll request is created, the system captures an immutable copy of each beneficiary's details (name, account info, etc.). This ensures:

- Historical accuracy for audit and compliance
- Independence from future beneficiary profile changes
- Clear record of who was paid and how

### Amount Currency Types

Payroll amounts can be specified in two ways:

- **SOURCE**: Amount denominated in the source account currency
- **PAYROLL**: Amount denominated in the beneficiary's payout currency

The system automatically calculates the complementary amount using the exchange rate with applied spread.

### Fee Breakdown

Payroll fees consist of three components:

1. **Spread Fee**: FX conversion markup applied to the exchange rate
2. **Fuse Fee**: Payment processor fee for source account debit
3. **MCB Fee**: Bank transfer fee per beneficiary (fixed amount in payroll currency)

All fees are transparently disclosed in the estimate and request responses.

---

## Endpoints

### Fee Estimation & Request Creation

- [**POST /v1/customers/payroll/estimate**](/payroll/endpoints/estimate-payroll-fee) — Estimate fees for a payroll distribution
- [**POST /v1/customers/payroll/requests**](/payroll/endpoints/create-payroll-request) — Create a new payroll request
- [**GET /v1/customers/payroll/requests/:requestId**](/payroll/endpoints/get-payroll-request) — Get detailed payroll request information

### Quote Management

- [**PATCH /v1/customers/payroll/requests/:requestId/accept**](/payroll/endpoints/accept-payroll-quote) — Accept the provided quote
- [**DELETE /v1/customers/payroll/requests/:requestId**](/payroll/endpoints/cancel-payroll-request) — Cancel a payroll request

### Listing & Tracking

- [**GET /v1/customers/payroll/requests**](/payroll/endpoints/list-payroll-requests) — List all payroll requests for the authenticated customer
- [**GET /v1/customers/payroll/transfers**](/payroll/endpoints/list-payroll-transfers) — List individual beneficiary payouts with status tracking

### Reference

- [**Enums & Types**](/payroll/endpoints/enums-and-types) — Status enums, transfer types, and MCB purpose codes

---

## Common Error Responses

The API returns standard HTTP status codes and JSON error responses:

### 400 Bad Request

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "amount",
        "message": "Amount must be greater than zero"
      }
    ]
  }
}
```

### 401 Unauthorized

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired token/apiKey"
  }
}
```

### 403 Forbidden

Returned when the key lacks the needed scope (`This API credential does not have the required scope`), the
request comes from a browser or an IP the key doesn't allow, or the route isn't open to API keys. See
[Troubleshooting](/auth/troubleshooting).

### 404 Not Found

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Payroll request not found or access denied"
  }
}
```

### 500 Internal Server Error

```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred. Please contact support."
  }
}
```

---

## Rate Limits

API rate limits apply per customer account:

- **Sandbox**: 100 requests per minute
- **Production**: 60 requests per minute

Exceeding rate limits returns a `429 Too Many Requests` response with a `Retry-After` header.

---

## Support & Resources

- **Developer Portal**: [https://docs.relm.co](https://docs.relm.co)
- **Support Email**: [support@relm.co](mailto:support@relm.co)

---

## Changelog

### 2026-12-01
- Authentication moved to v2 API keys: `Authorization: Bearer rlm_sk_…` with `PAYROLL_READ` / `PAYROLL_WRITE` scopes.
- Added [Payroll sessions](/payroll/sessions) for the embedded Payroll widget.

### 2026-06-05
- Initial Payroll API documentation published
