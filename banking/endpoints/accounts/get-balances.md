---
title: Get Balances
layout: endpoint
try_it: getBalances
permalink: /banking/endpoints/accounts/get-balances
parent: Accounts
nav_order: 1
---

## Get Balances

{: .endpoint-desc }
This endpoint lists the balance of every enabled currency on the authenticated customer's accounts. Each item is one **account currency**: a currency held on one account, with its balance, available and locked amounts. Use the item's `id` as the account-currency ID and `account.id` as the `accountId` in other Banking calls.

It replaces the balance part of the deprecated [Get Accounts List](/banking/endpoints/accounts/get-accounts-list). Bank details and wallet addresses for receiving funds are in [Get Deposit Details](/banking/endpoints/accounts/get-deposit-details), and beneficiaries are in [Get Customer Beneficiaries](/banking/endpoints/beneficiary/get-customer-beneficiaries).

### Request

```
Method: GET
URL: {{baseUrl}}/v1/customers/balances
Authentication: Requires authentication. API keys need the BANKING_READ scope.
```

There are no path or query parameters. The customer is the one the credentials belong to.

Allowed roles: `CUSTOMER`, `ACCOUNT_ADMIN`, `ACCOUNT_VIEWER`.

### Response

```
Status Code: 200 OK
Content-Type: application/json
```

### Response Body

**Response Description:** On a successful request, the server responds with a status code of 200 and a JSON object containing the following structure. Items are sorted by currency code, then by creation time.

```json
{
    "success": true,
    "data": [
        {
            "id": "0c499a4e-bc37-438f-a064-99b388ea15d3",
            "account": {
                "id": "08e9a0c4-322c-4dbc-bbf0-6d065079581b",
                "type": "PERSONAL",
                "status": "ACTIVE",
                "accountProvider": "4",
                "whitelistingEnabled": false,
                "fxOfflineEnabled": false,
                "dueAmount": "0",
                "baseCurrency": null,
                "metadata": null
            },
            "network": null,
            "type": "FIAT",
            "usageType": "STANDARD",
            "status": "ENABLED",
            "hideOnUI": false,
            "metadata": null,
            "createdAt": "2026-02-12T10:44:41.106Z",
            "updatedAt": "2026-04-20T18:02:09.689Z",
            "currency": {
                "id": "0ff5db18-ad57-4703-a031-08907aa814f1",
                "currencyCode": "AED",
                "currencyName": "UAE Dirham",
                "currencySymbol": "د.إ",
                "currencyFlag": "https://statics.xbd.money/images/flags/aed.png",
                "currencyType": "FIAT",
                "enabled": true,
                "supportedProducts": ["XBD_POS"]
            },
            "balance": "4910.46",
            "available": "4673.46",
            "locked": "0.00"
        },
        {
            "id": "e2149078-9be5-46f8-9ec1-4c742314a170",
            "account": {
                "id": "9ffa201c-6733-4837-b728-b0ec2bc419bd",
                "type": "PERSONAL",
                "status": "ACTIVE",
                "accountProvider": "6",
                "whitelistingEnabled": false,
                "fxOfflineEnabled": false,
                "dueAmount": "0",
                "baseCurrency": null,
                "metadata": null
            },
            "network": {
                "id": "6a48b281-c3c4-4a78-aa1f-f153d6b5ae71",
                "code": "ETH_TEST5",
                "name": "Ethereum Sepolia (Sandbox)"
            },
            "type": "CRYPTO",
            "usageType": "STANDARD",
            "status": "ENABLED",
            "hideOnUI": false,
            "metadata": null,
            "createdAt": "2026-02-12T10:46:18.553Z",
            "updatedAt": "2026-02-12T10:46:18.574Z",
            "currency": {
                "id": "cd6a2c1c-d62c-4ea5-983b-82fae5395b2d",
                "currencyCode": "USDT",
                "currencyName": "Tether",
                "currencySymbol": "₮",
                "currencyFlag": "https://statics.xbd.money/images/flags/crypto/usdt.svg",
                "currencyType": "CRYPTO",
                "enabled": true,
                "supportedProducts": []
            },
            "balance": "250.000000",
            "available": "250.000000",
            "locked": "0.000000"
        }
    ]
}
```

Each item in `data` is an **account currency** and includes:

- `id`: The account-currency ID. Use it wherever an endpoint asks for an account-currency ID (for example `sourceAccountCurrencyId` in Payroll).
- `account`: The account this currency belongs to:
  - `id`: The account ID. Use it as `accountId` in the Exchange, Payout, Transaction and Beneficiary endpoints.
  - `type`: The account type: `PERSONAL`, `BUSINESS` or `SAVINGS`.
  - `status`: The account status. See [possible values](#possible-values).
  - `accountProvider`: A numeric code (as a string, for example `"4"`) identifying the provider that holds the account. Treat it as an opaque identifier; it isn't a provider name.
  - `whitelistingEnabled`: `true` when payers must be whitelisted before they can send funds to this account.
  - `fxOfflineEnabled`: Whether offline FX is enabled on the account.
  - `dueAmount`: Any amount due on the account, as a decimal string (can be `null`).
  - `baseCurrency`: The account's base currency (`id`, `currencyCode`, `currencyName`, `currencySymbol`, `currencyFlag`, `currencyType`, `enabled`), or `null`.
  - `metadata`: Account-specific flags, or `null`. Keys vary per account.
- `network`: For crypto currencies, the blockchain network (`id`, `code`, `name`). `null` for fiat.
- `type`: `FIAT` or `CRYPTO`.
- `usageType`: `STANDARD`, or `DEBIT_ONLY` for a currency that can pay out but can't receive deposits.
- `status`: Always `ENABLED`. Only enabled currencies are returned.
- `hideOnUI`: `true` for currencies Relm doesn't show in its own portal. You can hide these in your UI too.
- `metadata`: Currency-specific flags, or `null`.
- `currency`: The currency (`id`, `currencyCode`, `currencyName`, `currencySymbol`, `currencyFlag`, `currencyType`, `enabled`) plus:
  - `supportedProducts`: `["XBD_POS"]` when the currency can be used to settle POS orders, otherwise `[]`.
- `balance`: The current balance, as a decimal string.
- `available`: The amount available to spend, as a decimal string.
- `locked`: The amount on hold, as a decimal string.
- `createdAt`, `updatedAt`: Timestamps for the account currency.

Amounts are **rounded down** to 2 decimal places for fiat and 6 for crypto, and always returned as strings. Parse them with a decimal library rather than as floating-point numbers.

### Possible values

{% include enums/account-values.md %}
