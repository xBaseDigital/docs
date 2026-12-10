---
title: Get Customer Beneficiaries
layout: endpoint
try_it: getCustomerBeneficiaries
permalink: /banking/endpoints/beneficiary/get-customer-beneficiaries
parent: Beneficiary
nav_order: 2
---

## Get Customer Beneficiaries

{: .endpoint-desc }
This endpoint lists the beneficiaries on **all** of the authenticated customer's accounts in one call, newest first. Each beneficiary's `accountId` tells you which account it belongs to. To list the beneficiaries of one account only, with paging and an `assetType` filter, use [Get Beneficiary List](/banking/endpoints/beneficiary/get-beneficiary-list).

It replaces the `beneficiaries` array of the deprecated [Get Accounts List](/banking/endpoints/accounts/get-accounts-list).

### Request

```
Method: GET
URL: {{baseUrl}}/v1/customers/beneficiaries
Authentication: Requires authentication. API keys need the BANKING_READ scope.
```

There are no path or query parameters, and the response isn't paged.

Allowed roles: `CUSTOMER`, `ACCOUNT_ADMIN`, `ACCOUNT_VIEWER`.

### Response

```
Status Code: 200 OK
Content-Type: application/json
```

### Response Body

**Response Description:** On a successful request, the server responds with a status code of 200 and a JSON object containing the following structure.

```json
{
    "success": true,
    "data": [
        {
            "id": "39aa9cab-c45a-41f6-92d8-5aff67916fcf",
            "accountId": "08e9a0c4-322c-4dbc-bbf0-6d065079581b",
            "firstName": null,
            "lastName": null,
            "companyName": "Acme Corp",
            "displayName": "Acme Corp",
            "reference": "Invoice 123",
            "type": "BUSINESS",
            "status": "ACTIVE",
            "assetType": "FIAT",
            "transactionType": "LOCAL",
            "currencyCode": "GBP",
            "countryCode": "GB",
            "bankCountryCode": "GB",
            "iban": null,
            "bicSwiftCode": null,
            "correspondentBic": null,
            "bankingId": "040004",
            "bankingIdType": "SORT_CODE",
            "sortCode": "040004",
            "accountNumber": "12345678",
            "routingNumber": null,
            "cryptoWalletAddress": null,
            "memo": null,
            "networkId": null,
            "networkName": null,
            "email": "payments@acme.example.com",
            "metadata": null,
            "address": {
                "id": "f00e6da2-1d30-40ea-9593-7ecd3f9bb10e",
                "line1": "1 Example Street",
                "line2": "London",
                "line3": null,
                "line4": null,
                "countyState": null,
                "postCode": "EC1A 1BB",
                "country": "GB"
            },
            "createdAt": "2026-11-02T09:14:05.112Z",
            "updatedAt": "2026-11-02T09:15:40.871Z"
        },
        {
            "id": "3e40596b-60fd-48e0-bc81-6485bf9f007a",
            "accountId": "9ffa201c-6733-4837-b728-b0ec2bc419bd",
            "firstName": "Jane",
            "lastName": "Smith",
            "companyName": null,
            "displayName": "Jane Smith",
            "reference": "Crypto transfer",
            "type": "INDIVIDUAL",
            "status": "PENDING",
            "assetType": "CRYPTO",
            "transactionType": "LOCAL",
            "currencyCode": "USDT",
            "countryCode": null,
            "bankCountryCode": null,
            "iban": null,
            "bicSwiftCode": null,
            "correspondentBic": null,
            "bankingId": null,
            "bankingIdType": null,
            "accountNumber": null,
            "routingNumber": null,
            "cryptoWalletAddress": "0xdf5274da75a9d55e886baa68091a3ae74a78fc48",
            "memo": null,
            "networkId": "6a48b281-c3c4-4a78-aa1f-f153d6b5ae71",
            "networkName": "Ethereum Sepolia (Sandbox)",
            "email": null,
            "metadata": null,
            "address": null,
            "createdAt": "2026-10-21T12:02:44.530Z",
            "updatedAt": "2026-10-21T12:02:44.530Z"
        }
    ]
}
```

### Response Fields

- `id`: The beneficiary ID. Use it as `beneficiaryId` when creating a payout.
- `accountId`: The account the beneficiary belongs to. Payouts to this beneficiary are made from this account.
- `firstName`, `lastName`: Set for individuals. `companyName`: set for businesses and charities.
- `displayName`: The name to show in your UI.
- `reference`: The reference saved with the beneficiary.
- `type`: `INDIVIDUAL`, `BUSINESS` or `CHARITY`. Relm's internal beneficiaries are never returned.
- `status`: `PENDING` (not yet confirmed) or `ACTIVE` (ready for payouts).
- `assetType`: `FIAT` or `CRYPTO`.
- `transactionType`: `LOCAL` or `INTERNATIONAL`.
- `currencyCode`, `countryCode`, `bankCountryCode`: The payout currency and the beneficiary's and bank's countries.
- `iban`, `bicSwiftCode`, `correspondentBic`, `accountNumber`, `routingNumber`: Bank details for fiat beneficiaries.
- `bankingId`, `bankingIdType`: The local routing code and its type. The code is also returned under its own name, which is present only for the matching type: `sortCode`, `routingTransitNumber`, `transitNumber`, `bankStateBranch` or `ifsc`.
- `cryptoWalletAddress`, `memo`, `networkId`, `networkName`: Wallet details for crypto beneficiaries.
- `email`: The beneficiary's email address, if saved.
- `metadata`: Extra details, or `null`.
- `address`: The beneficiary's address, or `null`.
- `createdAt`, `updatedAt`: Timestamps for the beneficiary.

Unlike [Get Beneficiary List](/banking/endpoints/beneficiary/get-beneficiary-list), the network is returned as `networkId` and `networkName` only; there is no `network` object.

### Possible values

{% include enums/beneficiary-values.md %}
