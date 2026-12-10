---
title: Get Accounts List (deprecated)
layout: endpoint
try_it: getAccountsList
permalink: /banking/endpoints/accounts/get-accounts-list
parent: Accounts
nav_order: 3
---

## Get List of Accounts

{: .deprecated }
> This endpoint is replaced by three customer-scoped endpoints and will be removed in a future release. It still works, but don't use it in new integrations. See [Migrating](#migrating) below.

{: .endpoint-desc }
This endpoint retrieves a list of accounts associated with the authenticated user. It returns each account with its customer, its currencies (balances plus bank or wallet details) and its beneficiaries in one large response.

### Migrating

Each part of this response now has its own, smaller endpoint. None of them takes a `customerId`: they use the customer the credentials belong to.

| You read | Call instead |
| :--- | :--- |
| `accountCurrencies[].balance`, `available`, `locked`, `currency`, `usageType` | [Get Balances](/banking/endpoints/accounts/get-balances) `GET /v1/customers/balances` |
| `accountCurrencies[].accountDetails`, `cryptoDetails`, `whitelistingEnabled` | [Get Deposit Details](/banking/endpoints/accounts/get-deposit-details) `GET /v1/customers/deposit-details` |
| `beneficiaries` | [Get Customer Beneficiaries](/banking/endpoints/beneficiary/get-customer-beneficiaries) `GET /v1/customers/beneficiaries` |
| `customer` | [Get Customer Details](/banking/endpoints/customer/get-customer-details) `GET /v1/customers/me` |

What changes in the new endpoints:

- **One item per account currency, not per account.** The account is nested as `account` (`id`, `type`, `status`, `accountProvider`, `whitelistingEnabled`, …). Group by `account.id` if you need the old account-first shape. The account currency's ID is still `id`. The account ID is now `account.id` (it was the top-level `id`, repeated as `accountCurrencies[].accountId`).
- **Only enabled currencies** are returned, so you no longer need to filter on `status`.
- **Amounts are rounded down** to 2 decimal places for fiat and 6 for crypto.
- **Networks are compact.** `network` has only `id`, `code` and `name`. Crypto deposit wallets are under `cryptoWallet` (was `cryptoDetails`).
- **Expired bank details are left out** of `accountDetails`.
- **Beneficiaries** have `networkId` and `networkName` instead of a `network` object, and never include Relm's internal beneficiaries.
- **API key scope.** The new endpoints need `BANKING_READ`. This endpoint is under the `CUSTOMERS` area, so keys with only Banking scopes can't call it.

### Request

```
Method: GET
URL: {{baseUrl}}/v1/customers/:customerId/accounts/
Authentication: Requires authentication.
```

Use the `id` from [Get Customer Details](/banking/endpoints/customer/get-customer-details) as `customerId`.

### Response

```
Status Code: 200 OK
Content-Type: application/json
```

### Response Body

**Response Description:** On a successful request, the server responds with a status code of 200 and a JSON object containing the following structure. The example is shortened to one account, and the `customer` object is shortened too.

```json
{
    "success": true,
    "data": [
        {
            "id": "08e9a0c4-322c-4dbc-bbf0-6d065079581b",
            "customerId": "c709ff4d-d384-4292-9f49-8a4c4f46712b",
            "customer": {
                "id": "c709ff4d-d384-4292-9f49-8a4c4f46712b",
                "customerType": "BUSINESS",
                "accountApplicationStatus": "APPROVED",
                "verificationResult": "APPROVED",
                "providerVerificationResult": "APPROVED",
                "bankingEnabledAt": "2026-02-12T10:44:55.774Z",
                "userId": "16194b64-2e44-4ecc-a1fd-09f2ed3a24ef",
                "createdAt": "2026-02-12T10:42:03.644Z",
                "updatedAt": "2026-04-20T10:45:58.120Z"
            },
            "accountProvider": "4",
            "onboardingMode": "AUTOMATED",
            "status": "ACTIVE",
            "type": "PERSONAL",
            "externalId": "019c5173-e492-7541-bb31-72e03da7a831",
            "correlationId": "019c5173-e492-7541-bb31-72e03da7a831",
            "currencyId": null,
            "accountCurrencies": [
                {
                    "id": "0c499a4e-bc37-438f-a064-99b388ea15d3",
                    "currencyId": "0ff5db18-ad57-4703-a031-08907aa814f1",
                    "accountId": "08e9a0c4-322c-4dbc-bbf0-6d065079581b",
                    "type": "FIAT",
                    "balance": "4910.46",
                    "available": "4673.46",
                    "locked": "0",
                    "accountDetailsId": "fbd3f06c-d0bc-4fc6-9300-ccf3d326e7a8",
                    "cryptoDetailsId": null,
                    "accountDetails": [
                        {
                            "id": "fbd3f06c-d0bc-4fc6-9300-ccf3d326e7a8",
                            "payment_types": ["uae_fts", "uae_ipp"],
                            "IBAN": "AE070331234567890123456",
                            "bic_swift_code": "SIMAEAAAXXX",
                            "correspondent_bic": null,
                            "sort_code": null,
                            "routing_number": null,
                            "account_number": null,
                            "account_name": "Acme Trading AED",
                            "addressId": null
                        }
                    ],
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
                    "status": "ENABLED",
                    "usageType": "STANDARD",
                    "hideOnUI": false,
                    "createdAt": "2026-02-12T10:44:41.106Z",
                    "updatedAt": "2026-04-20T18:02:09.689Z"
                }
            ],
            "metadata": null,
            "dueAmount": "0",
            "createdAt": "2026-02-12T10:44:27.729Z",
            "updatedAt": "2026-03-27T11:26:45.665Z",
            "beneficiaries": [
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
                    "iban": "GB29NWBK60161331926819",
                    "bicSwiftCode": "NWBKGB2L",
                    "currencyCode": "GBP",
                    "transactionType": "INTERNATIONAL",
                    "address": null,
                    "cryptoWalletAddress": null,
                    "networkId": null,
                    "network": null
                }
            ],
            "internalBeneficiaryId": null,
            "fxOfflineEnabled": false,
            "whitelistingEnabled": false
        }
    ]
}
```

Each object in the array represents an **account** and includes:

- `id`: The unique identifier for the account.
- `customerId`: The unique identifier for the customer.
- `customer`: An object containing detailed customer information:
  - `id`: The unique identifier for the customer.
  - `customerType`: The type of customer: `INDIVIDUAL`, `BUSINESS` or `MERCHANT`.
  - `customerAddress`: An object containing address details (`line1`, `postCode`, `country`, etc.).
  - `accountApplicationStatus`: The status of the customer’s account application: `PENDING`, `APPROVED` or `REJECTED`.
  - `verificationResult`: The result of the customer verification process: `PENDING`, `APPROVED`, `REJECTED` or `REQUIRE_RESUBMISSION`.
  - `providerVerificationResult`: The verification result from the provider.
  - `bankingEnabledAt`: Timestamp when banking was enabled.
  - `createdAt`, `updatedAt`: Timestamps for customer record.
  - `userId`: Associated user ID.
- `accountProvider`: A numeric code (as a string, for example `"6"`) identifying the provider that holds the account. Treat it as an opaque identifier.
- `onboardingMode`: The mode of onboarding.
- `status`: The current status of the account. See [possible values](#possible-values).
- `type`: The type of account: `PERSONAL`, `BUSINESS` or `SAVINGS`.
- `externalId`: An external reference ID for the account.
- `correlationId`: A correlation ID for tracking.
- `currencyId`: The ID of the base currency (can be `null`).
- `baseCurrency`: An object containing base currency details (can be `null` for crypto accounts).
- `accountCurrencies`: An array of objects, each representing a currency wallet associated with the account. Each item includes:
  - `id`: Unique identifier for the account currency.
  - `type`: The type of currency (`"FIAT"` or `"CRYPTO"`).
  - `balance`: Current balance.
  - `available`: Available balance.
  - `locked`: Locked balance.
  - `accountDetails`: (For **FIAT**) An array containing banking details:
    - `IBAN`, `bic_swift_code`, `routing_number`, `account_number`, `account_name`.
  - `cryptoDetails`: (For **CRYPTO**) An object containing wallet details:
    - `walletAddress`, `network` details, `label`.
  - `currency`: Detailed currency information (`currencyCode`, `currencySymbol`, `currencyType`, etc.).
- `metadata`: Additional metadata associated with the account.
- `dueAmount`: Any amount due on the account.
- `beneficiaries`: An array of beneficiaries associated with the account.
- `createdAt`: The timestamp when the account was created.
- `updatedAt`: The timestamp of the last update to the account.

### Possible values

{% include enums/account-values.md %}
