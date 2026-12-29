# CreditorInvoice

| Method | Path | Operation | Summary |
| --- | --- | --- | --- |
| GET | `/public-api/v1/creditor-invoices` | `listCreditorInvoices` | List creditor invoices |
| GET | `/public-api/v1/creditor-invoices/{id}/files` | `listCreditorInvoiceFiles` | List files of a creditor invoice |
| GET | `/public-api/v1/creditor-invoices/{id}` | `getCreditorInvoice` | Get creditor invoice details |

## GET /public-api/v1/creditor-invoices

**List creditor invoices** — `listCreditorInvoices`

Returns the creditor invoices (bills the properties receive) the token may see, for
rent and condominium mandates in one list. An invoice can span several mandates: it is
returned only when the token reaches all of them. An invoice not assigned to a property
yet belongs to no mandate and is returned to every token of the account. Credit notes
are never returned. The inline `positions` are on the detail endpoint.

`filter[mandateId]`, `filter[propertyId]` and `filter[objectId]` match an invoice when
any of its positions matches; `filter[reference]` matches the whole number.

| Parameter | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `limit` | query | integer |  | Maximum number of items to return. limit=0 is accepted and silently treated as 1. Values above the maximum are capped to it. Default `30`. Maximum `100`. |
| `offset` | query | integer |  | Number of items to skip. Use with limit for pagination. Default `0`. |
| `q` | query | string |  | Free-text search across: reference, label, creditorName, bankAccountOwnerName. Case-insensitive partial match; every word must match one of these fields (so "Peter Berger" matches first and last name in separate fields). Combine with filter[...] keys to narrow further. |
| `filter[mandateId]` | query | integer |  | Restricts results to records belonging to the given mandate id. |
| `filter[propertyId]` | query | integer |  | Restricts results to records belonging to the given property id. |
| `filter[objectId]` | query | integer |  | Restricts results to records belonging to the given object id. |
| `filter[creditorBankAccountId]` | query | integer |  | Restricts results to records belonging to the given creditorBankAccount id. |
| `filter[reference]` | query | string |  | Restricts results to records matching the given reference. |
| `filter[status]` | query | string: `pending` \| `to_process` \| `ready_for_payment` \| `payment_order_created` \| `payment_mismatch` \| `paid` |  | Restricts results to records matching the given status. |
| `filter[invoiceDateFrom]` | query | string (date) |  | Lower (inclusive) bound: only records whose invoiceDate is on or after this value. |
| `filter[invoiceDateTo]` | query | string (date) |  | Upper (inclusive) bound: only records whose invoiceDate is on or before this value. |
| `filter[dueDateFrom]` | query | string (date) |  | Lower (inclusive) bound: only records whose dueDate is on or after this value. |
| `filter[dueDateTo]` | query | string (date) |  | Upper (inclusive) bound: only records whose dueDate is on or before this value. |
| `sort` | query | string: `id` \| `-id` \| `invoiceDate` \| `-invoiceDate` \| `dueDate` \| `-dueDate` |  | Sort field. Prefix with `-` for descending order (e.g. `-id`). Allowed: id, invoiceDate, dueDate. |

**List capabilities**

- **Searchable (`q`):** reference, label, creditorName, bankAccountOwnerName
- **Filterable:** `filter[mandateId]`, `filter[propertyId]`, `filter[objectId]`, `filter[creditorBankAccountId]`, `filter[reference]`, `filter[status]` (`pending`, `to_process`, `ready_for_payment`, `payment_order_created`, `payment_mismatch`, `paid`), `filter[invoiceDateFrom]`, `filter[invoiceDateTo]`, `filter[dueDateFrom]`, `filter[dueDateTo]`
- **Sortable:** `id`, `invoiceDate`, `dueDate` (prefix `-` for descending)
- **Page size:** default `30`, maximum `100`

**Response** — `200` returns a list envelope around [CreditorInvoiceApiResponse](#creditorinvoiceapiresponse).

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
      "creditorBankAccountId": 91,
      "mandateIds": [
        3
      ],
      "propertyIds": [
        7
      ],
      "objectIds": [
        789
      ],
      "reference": "K100234",
      "label": "Dachreparatur",
      "creditorName": "Dachdecker Huber AG",
      "status": "pending",
      "invoiceDate": "2026-05-20",
      "dueDate": "2026-06-19",
      "currency": "CHF",
      "amount": "1700.00"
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

## GET /public-api/v1/creditor-invoices/{id}/files

**List files of a creditor invoice** — `listCreditorInvoiceFiles`

Returns the uploaded receipt of a creditor invoice. Empty for an invoice Fairwalter created itself, such as a settlement or an administration fee. Visible exactly when the invoice is visible via `getCreditorInvoice`.

| Parameter | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `limit` | query | integer |  | Maximum number of items to return. limit=0 is accepted and silently treated as 1. Values above the maximum are capped to it. Default `30`. Maximum `100`. |
| `offset` | query | integer |  | Number of items to skip. Use with limit for pagination. Default `0`. |
| `q` | query | string |  | Free-text search across: name. Case-insensitive partial match; every word must match one of these fields (so "Peter Berger" matches first and last name in separate fields). Combine with filter[...] keys to narrow further. |
| `filter[category]` | query | string enum (19 values) |  | Restricts results to records matching the given category. One of: `finance`, `contracts`, `correspondence`, `protocol`, `personal_information`, `state_documents`, `repairs_and_damage`, `pictures`, `various`, `rules_and_regulations`, `locking_schedule`, `plan`, `service_contracts`, `insurance`, `offer`, `condominium_protocol`, `condominium_meeting`, `profile_image`, `receipt`. |
| `sort` | query | string: `id` \| `-id` \| `name` \| `-name` \| `uploadedAt` \| `-uploadedAt` \| `fileSize` \| `-fileSize` |  | Sort field. Prefix with `-` for descending order (e.g. `-id`). Allowed: id, name, uploadedAt, fileSize. |
| `id` | path | integer | yes |  |

**List capabilities**

- **Searchable (`q`):** name
- **Filterable:** `filter[category]` (`finance`, `contracts`, `correspondence`, `protocol`, `personal_information`, `state_documents`, `repairs_and_damage`, `pictures`, `various`, `rules_and_regulations`, `locking_schedule`, `plan`, `service_contracts`, `insurance`, `offer`, `condominium_protocol`, `condominium_meeting`, `profile_image`, `receipt`)
- **Sortable:** `id`, `name`, `uploadedAt`, `fileSize` (prefix `-` for descending)
- **Page size:** default `30`, maximum `100`

**Response** — `200` returns a list envelope around [FileApiResponse](#fileapiresponse).

| Status | Description |
| --- | --- |
| `200` | OK |
| `400` | Invalid query parameters |
| `401` | Missing or invalid token |
| `403` | Token cannot access this resource |
| `404` | Parent resource not found |
| `429` | Rate limit exceeded |

**Example response**

```json
{
  "data": [
    {
      "id": 4711,
      "name": "Hausordnung.pdf",
      "category": "finance",
      "mimeType": "application/pdf",
      "fileSize": 184320,
      "uploadedAt": "2026-03-14T09:12:00+01:00"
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

## GET /public-api/v1/creditor-invoices/{id}

**Get creditor invoice details** — `getCreditorInvoice`

Returns a single creditor invoice by id, including its inline `positions` with their
assignment and, once the invoice is approved, the account each one is booked on.
Returns 404 when the invoice does not exist, is a credit note, or has a position in a
mandate outside the token's scope.

| Parameter | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | integer | yes |  |

**Response** — `200` returns [CreditorInvoiceDetailApiResponse](#creditorinvoicedetailapiresponse).

| Status | Description |
| --- | --- |
| `200` | OK |
| `401` | Missing or invalid token |
| `403` | Token cannot access this resource |
| `404` | Creditor invoice not found |
| `429` | Rate limit exceeded |

**Example response**

```json
{
  "id": 1,
  "creditorBankAccountId": 91,
  "mandateIds": [
    3
  ],
  "propertyIds": [
    7
  ],
  "objectIds": [
    789
  ],
  "reference": "K100234",
  "label": "Dachreparatur",
  "creditorName": "Dachdecker Huber AG",
  "status": "pending",
  "invoiceDate": "2026-05-20",
  "dueDate": "2026-06-19",
  "currency": "CHF",
  "amount": "1700.00",
  "positions": [
    {
      "id": 1,
      "mandateId": 3,
      "propertyId": 7,
      "objectId": 789,
      "accountId": 412,
      "accountNumber": 4020,
      "label": "Reparatur Dachfenster",
      "amount": "1500.00"
    }
  ]
}
```

## Schemas

### CreditorInvoiceApiResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes |  |
| `creditorBankAccountId` | integer · nullable |  | Id of the bank account the invoice is paid to: the stable key of a creditor. Null while the creditor is not recorded. |
| `mandateIds` | integer[] | yes | Mandates the positions belong to, ascending. Empty while the invoice is not assigned to a property. Resolve via `getMandate`. |
| `propertyIds` | integer[] | yes | Properties the positions are assigned to, ascending. Empty while the invoice is not assigned. Resolve via `getProperty`. |
| `objectIds` | integer[] | yes | Objects the positions are assigned to, ascending. Empty when no position names an object. Resolve via `getObject`. |
| `reference` | string | yes | Fairwalter's number of the invoice, the same as `reference` on its bookings. |
| `label` | string | yes | Human-readable invoice label. |
| `creditorName` | string · nullable |  | Owner of the creditor's bank account, or the name read from the invoice when the account has none. Null when neither is known. |
| `status` | [CreditorInvoiceStatus](#creditorinvoicestatus) | yes |  |
| `invoiceDate` | string (date) · nullable |  | Null until recorded. |
| `dueDate` | string (date) · nullable |  | Null until recorded. |
| `currency` | string | yes |  |
| `amount` | string | yes | Invoice total including VAT as a fixed two-decimal string. Sent as a string — never a float — to preserve precision. |

### CreditorInvoiceStatus

String enum, 6 values.

`pending`, `to_process`, `ready_for_payment`, `payment_order_created`, `payment_mismatch`, `paid`

### PaginationMeta

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | yes |  |
| `offset` | integer | yes |  |
| `total` | integer | yes |  |
| `hasMore` | boolean | yes |  |

### FileApiResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes | Resolve metadata via `getFile` and the binary via `downloadFile`. |
| `name` | string | yes | File name as uploaded. |
| `category` | [FileCategory](#filecategory) | yes |  |
| `mimeType` | string | yes | Stored content type. |
| `fileSize` | integer | yes | Size in bytes. |
| `uploadedAt` | string (date-time) | yes | When the file was uploaded, ISO 8601. |

### FileCategory

String enum, 19 values.

`finance`, `contracts`, `correspondence`, `protocol`, `personal_information`, `state_documents`, `repairs_and_damage`, `pictures`, `various`, `rules_and_regulations`, `locking_schedule`, `plan`, `service_contracts`, `insurance`, `offer`, `condominium_protocol`, `condominium_meeting`, `profile_image`, `receipt`

### CreditorInvoiceDetailApiResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes |  |
| `creditorBankAccountId` | integer · nullable |  | Id of the bank account the invoice is paid to: the stable key of a creditor. Null while the creditor is not recorded. |
| `mandateIds` | integer[] | yes | Mandates the positions belong to, ascending. Empty while the invoice is not assigned to a property. Resolve via `getMandate`. |
| `propertyIds` | integer[] | yes | Properties the positions are assigned to, ascending. Empty while the invoice is not assigned. Resolve via `getProperty`. |
| `objectIds` | integer[] | yes | Objects the positions are assigned to, ascending. Empty when no position names an object. Resolve via `getObject`. |
| `reference` | string | yes | Fairwalter's number of the invoice, the same as `reference` on its bookings. |
| `label` | string | yes | Human-readable invoice label. |
| `creditorName` | string · nullable |  | Owner of the creditor's bank account, or the name read from the invoice when the account has none. Null when neither is known. |
| `status` | [CreditorInvoiceStatus](#creditorinvoicestatus) | yes |  |
| `invoiceDate` | string (date) · nullable |  | Null until recorded. |
| `dueDate` | string (date) · nullable |  | Null until recorded. |
| `currency` | string | yes |  |
| `amount` | string | yes | Invoice total including VAT as a fixed two-decimal string. Sent as a string — never a float — to preserve precision. |
| `positions` | [CreditorInvoicePositionResponse](#creditorinvoicepositionresponse)[] | yes | Invoice line items. A VAT position of zero is left out. |

### CreditorInvoicePositionResponse

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes |  |
| `mandateId` | integer · nullable |  | Mandate of the property. Null while the position is not assigned. |
| `propertyId` | integer · nullable |  | Null while the position is not assigned. Resolve via `getProperty`. |
| `objectId` | integer · nullable |  | Null when the position names no object. Resolve via `getObject`. |
| `accountId` | integer · nullable |  | Account the position is booked on, never the creditors account it is booked against. Null until the invoice is approved. Resolve via `getAccount`. |
| `accountNumber` | integer · nullable |  | Number of that account. |
| `label` | string | yes | Line-item label. |
| `amount` | string | yes | Line-item amount as a fixed two-decimal string. Sent as a string — never a float — to preserve precision. |
