# BankAccount

| Method | Path | Operation | Summary |
| --- | --- | --- | --- |
| GET | `/public-api/v1/bank-accounts` | `listBankAccounts` | List bank accounts |
| GET | `/public-api/v1/bank-accounts/{id}` | `getBankAccount` | Get bank account details |

## GET /public-api/v1/bank-accounts

**List bank accounts** — `listBankAccounts`

Returns the property, owner and renewal-fund bank accounts linked to at least one
property the calling token can reach, rent and condo in one list. `properties`
names the ledger account per linked property and whether the bank account is that
property's default. Filter with `filter[propertyId]`; search across label, IBAN,
QR-IBAN and account holder with `q`.

Suppliers' accounts, private accounts of tenants and owners, and deposit accounts
are not served.

| Parameter | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `limit` | query | integer |  | Maximum number of items to return. limit=0 is accepted and silently treated as 1. Values above the maximum are capped to it. Default `30`. Maximum `100`. |
| `offset` | query | integer |  | Number of items to skip. Use with limit for pagination. Default `0`. |
| `q` | query | string |  | Free-text search across: label, iban, qrIban, accountHolderName. Case-insensitive partial match; every word must match one of these fields (so "Peter Berger" matches first and last name in separate fields). Combine with filter[...] keys to narrow further. |
| `filter[propertyId]` | query | integer |  | Restricts results to records belonging to the given property id. |
| `sort` | query | string: `id` \| `-id` \| `label` \| `-label` |  | Sort field. Prefix with `-` for descending order (e.g. `-id`). Allowed: id, label. |

**List capabilities**

- **Searchable (`q`):** label, iban, qrIban, accountHolderName
- **Filterable:** `filter[propertyId]`
- **Sortable:** `id`, `label` (prefix `-` for descending)
- **Page size:** default `30`, maximum `100`

**Response** — `200` returns a list envelope around [BankAccountApiResponse](#bankaccountapiresponse).

| Status | Description |
| --- | --- |
| `200` | OK |
| `400` | Invalid query parameters |
| `401` | Missing or invalid token |
| `403` | Token cannot access this resource |
| `429` | Rate limit exceeded |

**Example response**

```json
{
  "data": [
    {
      "id": 1,
      "type": "property",
      "label": "Liegenschaftskonto Rosenberg",
      "iban": "CH9300762011623852957",
      "qrIban": "CH4431999123000889012",
      "accountHolderName": "Muster Immobilien AG",
      "accountHolderAddress": "string",
      "properties": [
        {
          "propertyId": 7,
          "accountId": 412,
          "accountNumber": 1020,
          "isDefault": true
        }
      ]
    }
  ],
  "meta": {
    "pagination": {
      "limit": 30,
      "offset": 0,
      "total": 1,
      "hasMore": false
    }
  }
}
```

## GET /public-api/v1/bank-accounts/{id}

**Get bank account details** — `getBankAccount`

Returns a single bank account by id, in the same shape as a `listBankAccounts` row.
Returns 404 when the account does not exist, is not linked to a property within the
token's scope, or is a supplier's, private or deposit account.

| Parameter | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | integer | yes |  |

**Response** — `200` returns [BankAccountApiResponse](#bankaccountapiresponse).

| Status | Description |
| --- | --- |
| `200` | OK |
| `401` | Missing or invalid token |
| `403` | Token cannot access this resource |
| `404` | Bank account not found |
| `429` | Rate limit exceeded |

**Example response**

```json
{
  "id": 1,
  "type": "property",
  "label": "Liegenschaftskonto Rosenberg",
  "iban": "CH9300762011623852957",
  "qrIban": "CH4431999123000889012",
  "accountHolderName": "Muster Immobilien AG",
  "accountHolderAddress": "string",
  "properties": [
    {
      "propertyId": 7,
      "accountId": 412,
      "accountNumber": 1020,
      "isDefault": true
    }
  ]
}
```

## Schemas

### BankAccountApiResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes |  |
| `type` | [BankAccountType](#bankaccounttype) | yes |  |
| `label` | string | yes |  |
| `iban` | string · nullable |  | IBAN without spaces. Null when none is recorded. |
| `qrIban` | string · nullable |  | QR-IBAN without spaces, used on QR bills. Null when none is recorded. |
| `accountHolderName` | string · nullable |  | Name of the account holder. Null when none is recorded. |
| `accountHolderAddress` | object |  | Address of the account holder. Null when none is recorded. |
| `properties` | [BankAccountPropertyResponse](#bankaccountpropertyresponse)[] | yes | Properties the account is linked to, limited to those the token can reach, ordered by `propertyId`. |

### BankAccountType

String enum, 3 values.

`property`, `owner`, `renewal_fund`

### BankAccountPropertyResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | integer | yes | FK to the linked property. Resolve via `getProperty`. |
| `accountId` | integer | yes | FK to the ledger account the bank account is booked on in this property's books. Resolve via `getAccount`. |
| `accountNumber` | integer | yes | Number of that ledger account. |
| `isDefault` | boolean | yes | Whether this is the property's default account, the one its invoices are addressed to unless an object has its own. |

### PaginationMeta

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | yes |  |
| `offset` | integer | yes |  |
| `total` | integer | yes |  |
| `hasMore` | boolean | yes |  |
