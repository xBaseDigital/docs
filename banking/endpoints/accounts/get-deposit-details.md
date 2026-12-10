---
title: Get Deposit Details
layout: endpoint
try_it: getDepositDetails
permalink: /banking/endpoints/accounts/get-deposit-details
parent: Accounts
nav_order: 2
---

## Get Deposit Details

{: .endpoint-desc }
This endpoint returns the details payers need to send funds to the authenticated customer: bank account details for fiat currencies and the deposit wallet for crypto currencies. It covers every enabled currency on the customer's accounts.

It replaces the `accountDetails` and `cryptoDetails` part of the deprecated [Get Accounts List](/banking/endpoints/accounts/get-accounts-list). Balances are in [Get Balances](/banking/endpoints/accounts/get-balances).

### Request

```
Method: GET
URL: {{baseUrl}}/v1/customers/deposit-details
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
                "enabled": true
            },
            "accountDetails": [
                {
                    "id": "fbd3f06c-d0bc-4fc6-9300-ccf3d326e7a8",
                    "account_name": "Acme Trading AED",
                    "beneficiary": null,
                    "IBAN": "AE070331234567890123456",
                    "bic_swift_code": "SIMAEAAAXXX",
                    "correspondent_bic": null,
                    "sort_code": null,
                    "routing_number": null,
                    "account_number": null,
                    "bank_name": null,
                    "reference": null,
                    "clabe": null,
                    "pix_key": null,
                    "transfer_key": null,
                    "payment_qr": null,
                    "payment_types": ["UAE Funds Transfer System", "UAE's Instant Payment Platform"],
                    "expires_at": null,
                    "address": {
                        "id": "64b0d56f-02c8-4eef-a161-21048a98ea04",
                        "line1": "Simulation Bank",
                        "line2": "Simulation Street",
                        "line3": null,
                        "line4": null,
                        "countyState": null,
                        "postCode": null,
                        "country": "United Arab Emirates"
                    }
                }
            ],
            "cryptoWallet": null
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
                "enabled": true
            },
            "accountDetails": [],
            "cryptoWallet": {
                "walletAddress": "0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063",
                "network": {
                    "id": "6a48b281-c3c4-4a78-aa1f-f153d6b5ae71",
                    "code": "ETH_TEST5",
                    "name": "Ethereum Sepolia (Sandbox)"
                },
                "metadata": null
            }
        }
    ]
}
```

Each item in `data` is an **account currency**. It has the same `id`, `account`, `network`, `type`, `usageType`, `status`, `hideOnUI`, `metadata`, `createdAt` and `updatedAt` fields as [Get Balances](/banking/endpoints/accounts/get-balances#response-body), but **no balances**, and adds:

- `currency`: The currency (`id`, `currencyCode`, `currencyName`, `currencySymbol`, `currencyFlag`, `currencyType`, `enabled`). There is no `supportedProducts` here.
- `accountDetails`: For **fiat** currencies, the bank details payers send funds to. Only details that haven't expired are returned, so this can be `[]`. Each item includes:
  - `account_name`, `beneficiary`, `bank_name`: Names to show to the payer.
  - `IBAN`, `bic_swift_code`, `correspondent_bic`, `sort_code`, `routing_number`, `account_number`: Bank identifiers. Only the ones that apply to the currency are set; the others are `null` or empty.
  - `clabe`, `pix_key`, `transfer_key`, `payment_qr`: Identifiers for local payment schemes, when available.
  - `reference`: A reference the payer must include, when one is required.
  - `payment_types`: The payment schemes these details accept, as display labels (for example `"SWIFT"`, `"FEDWIRE"`, `"SEPA"`, `"Faster Payments"`).
  - `expires_at`: When these details stop accepting payments, or `null` if they don't expire.
  - `address`: The bank's address, or `null`.
- `cryptoWallet`: For **crypto** currencies, the deposit wallet (`walletAddress`, `network`, `metadata`). `null` for fiat.

{: .note }
When `account.whitelistingEnabled` is `true`, payers must be whitelisted on the account before their deposits are accepted.

### Possible values

{% include enums/account-values.md %}
