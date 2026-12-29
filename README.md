# EasyTaxes API (ET API)

> **⚠️ Closed Beta**
>
> The API is currently operating in a closed beta and is available only to a limited number of participants. Public access is not yet available.
>
> To join the waiting list, please visit our contact page: [easytaxes.am/en/contact](https://easytaxes.am/en/contact)

[EasyTaxes](https://easytaxes.am/en/) is an online accounting service in Armenia. The API gives your program the invoices and tax reports of the companies that trust you, and lets it create, sign and remove their invoices on the Armenian tax portal.

## Contents

- [Getting access](#getting-access)
- [Companies](#companies)
- [Sending requests](#sending-requests)
- [Request limits](#request-limits)
- [Errors](#errors)
- [Methods](#methods)
- [Operations](#operations)
- [Support](#support)

## Getting access

EasyTaxes staff open the access. To join the waiting list, write to us: [easytaxes.am/en/contact](https://easytaxes.am/en/contact)

When your access is open:

1. Sign in to EasyTaxes and open **Settings → API tokens**.
2. Create a token. It is shown once, so save it. We store only its hash.
3. Turn on the companies you need on the same page.

A token has:

- **Name**
- **Access level**: `read` or `read_write`
- **Expiry date**, optional
- **Allowed IP addresses or ranges**, optional

You can have several tokens, and any of them can be revoked at any time.

## Companies

The API works only with the companies you turned on.

### Your clients' companies

A client's company is connected only with the permission of its owner:

1. Your program has an integration in EasyTaxes and a link of its own. Ask us for it.
2. The owner opens the link, signs up if needed and connects the tax portal.
3. On the **Integrations** page of the company the owner turns your integration on and chooses what you may do: see invoices and reports and, separately, issue and sign invoices.

A connected company waits until you turn it on.

The owner can take back any permission at any time, and this works from the next request. The owner sees what was created, signed and removed through the API, and can stop a removal until it starts.

### What writing needs

All of these together:

- a `read_write` token
- the company turned on as `read_write`
- for a client's company, the owner's permission

## Sending requests

Base address:

```text
https://open-api.easytaxes.am/v1
```

Send the token with every request:

```bash
curl https://open-api.easytaxes.am/v1/me \
  -H "Authorization: Bearer $ET_API_TOKEN"
```

- **Answer.** Every answer has the form `{"data": [...]}`: `data` is always an array. When one thing is asked for, it holds one item.
- **Nothing found.** When a read finds nothing, it is empty: `{"data": []}` with the status `200`.
- **Pages.** A list also has `nextCursor`: send it as `cursor` with the same other parameters to get the next page. `null` means this is the last one.
- **Money** is a whole number of hundredths of the currency: `150000` is 1,500.00. Fields ending in `Amd` are always in drams.
- **Dates.** A day is written as `YYYY-MM-DD` in Yerevan time, a moment as ISO 8601 in UTC.
- **No value.** A value we do not have is `null`.
- **Body.** A request body is JSON of up to 1 MB with the header `Content-Type: application/json`.
- **Unknown fields.** An unknown query parameter or body field is refused, so a typo does not go unnoticed.
- **Changes of the API.** Fields are only added, never renamed or removed. New error codes and values may appear.

## Request limits

The speed of requests is limited. The limits are the same for everyone. They are counted for each token separately, all methods together. The token bucket algorithm spreads the load evenly.

| Period | Limit | Interval | Burst |
| --- | --- | --- | --- |
| 1 minute | 60 requests | 1 second | 10 requests |
| 1 hour | 1,000 requests | — | — |
| 1 day | 10,000 requests | — | — |

- **Period** is the time in which you may send no more requests than the limit. An hour starts at minute 00, a day at midnight, Yerevan time.
- **Limit** is the most requests in a period. All three rows apply at once: at a steady 60 requests a minute the hour limit is used up in about 17 minutes.
- **Interval** is the pause between requests that keeps you within the minute limit: 60 seconds / 60 requests = 1 second.
- **Burst** is how many requests you may send at once, with no pauses. After that one request comes back every interval.

Every request counts as one, also a request with a `4xx` error. `GET /me` shows the limits of your token.

### Response headers

| Header | Value |
| --- | --- |
| `X-RateLimit-Limit` | The largest burst. When the hour or the day limit is used up, that limit |
| `X-RateLimit-Remaining` | How many requests you may send right now with no pause |
| `X-RateLimit-Reset` | Seconds until the full burst is available again |
| `X-RateLimit-Retry` | Only when a limit of the table above refused the request: seconds to wait before the next one |
| `Retry-After` | The same number, the standard HTTP header. Comes with every `429` |

If you send requests faster, the API answers `429` with the code `rate_limited`. Wait as many seconds as `Retry-After` says, it comes with every `429`: an earlier attempt gets `429` again.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1
X-RateLimit-Retry: 1
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 10
```

### Methods with limits of their own

These limits apply together with the general ones. A refusal is `429` with the code `rate_limited` and the header `Retry-After`.

| Method | Period | Limit | Counted for |
| --- | --- | --- | --- |
| Refresh from the portal, `POST /company/{tin}/refresh` | 10 minutes | 2 requests | company |
| Signing, `POST /company/{tin}/invoice/{id}/sign` | 1 day | 100 accepted requests | account |
| Cancelling an issued invoice, `POST /company/{tin}/invoice/{id}/remove` | 1 day | 100 accepted requests | account |
| A search that found nothing, `GET /company-search` | 1 day | 200 requests | account |

### What is not counted

- **Not counted.** Requests refused by a limit (`429`) and requests we answered with a server error (`5xx`) are not counted: you got no work done.
- **Counted.** The rest are counted, also a request with your own mistake (`4xx`): it loads the system as much as a successful one.

How many requests of each token are already counted in the hour and in the day is shown in EasyTaxes on the tokens page, in the "Requests" section. It also says when the counter starts again.

### Requests a month

Requests are also counted by month, for the account: all tokens together, all companies together. A request counts once: as a write if it writes (access `read_write`), otherwise as a read. Writes do not use up reads.

- **New month.** The counter starts again on the 1st, Yerevan time.
- **Requests are used up.** The API answers `429` with the code `quota_exceeded` and a `Retry-After` header: the seconds until the new month, which can be up to 31 days. Do not sleep for that long and do not retry in a loop.

| Request | Uses a request of the month |
| --- | --- |
| A successful one, also a read that found nothing | yes |
| Refused because of your mistake, `4xx`: an error in the request, no permission of the owner | yes |
| Refused with `429` or by our own error, `5xx` | no |
| The company search, `GET /me`, `GET /health` and `GET /info` | no |

### Limit for one IP address

Our network also limits the requests from one IP address, all tokens together: 20 a second, up to 100 at once. The limits of the tokens fit into it, unless many of them work from one server.

- The refusal is `429` with `Retry-After`, without the `X-RateLimit-*` headers.
- At a much higher speed the body of the `429` may be plain text, not JSON: check the HTTP status before you read the body.

## Errors

```json example:error
{
  "error": {
    "code": "validation_failed",
    "message": "items[0].unitPrice: must be more than 0",
    "fields": ["items[0].unitPrice"]
  }
}
```

Tell errors apart by `code`, not by the text.

| Field | When | Value |
| --- | --- | --- |
| `code` | always | A code from the table below |
| `message` | always | A text in English for the developer |
| `retryAfter` | it makes sense to repeat later | Seconds to wait |
| `fields` | `validation_failed` | The fields with an error |
| `operationState` | `operation_not_undoable` | The state of the operation |

### Error codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `unauthorized` | 401 | The token is missing, unknown, expired or revoked |
| `ip_not_allowed` | 403 | The token does not allow this IP address |
| `rate_limited` | 429 | A limit is reached |
| `api_not_enabled` | 403 | API access is not open for the account |
| `token_suspended` | 403 | The token is suspended by EasyTaxes support, the other tokens of the account are not affected. Write to support to resume it |
| `account_disabled` | 401 | The account of the token is disabled. Only in `refusal` of `GET /me`, the other methods answer `unauthorized` |
| `account_archived` | 401 | The account of the token is closed. Only in `refusal` of `GET /me`, the other methods answer `unauthorized` |
| `account_blocked` | 401 | The account of the token is blocked. Only in `refusal` of `GET /me`, the other methods answer `unauthorized` |
| `quota_exceeded` | 429 | The requests of this month are used up. New ones come on the 1st, `Retry-After` is the seconds until then, up to 31 days: do not wait that long inside one request |
| `write_not_included` | 403 | Writing is not open for the account |
| `seat_required` | 403 | The company is not turned on |
| `access_level_required` | 403 | The token or the company is turned on for reading only |
| `consent_required` | 403 | The owner of the company allowed only reading, or has just changed the permission |
| `company_restricted` | 403 | EasyTaxes does not work with this company now |
| `not_found` | 404 | There is nothing to change or no such file, or it is not available to you. Other reads answer an empty `data` instead |
| `validation_failed` | 400 | An error in the request. `413` and `415` have the same code |
| `not_ready` | 409 | Not ready yet, repeat after `retryAfter` |
| `file_unavailable` | 409 | The file cannot be given, repeating does not help |
| `search_not_enabled` | 403 | Company search is not enabled for the account |
| `registry_unavailable` | 503 | The company registry does not answer |
| `idempotency_key_used` | 409 | This `Idempotency-Key` has already created another invoice |
| `tax_mode_not_supported` | 409 | Invoices are created only for companies on turnover tax or microbusiness |
| `company_incomplete` | 409 | The company's profile in EasyTaxes lacks data for an invoice |
| `invoice_not_signable` | 409 | This invoice cannot be signed |
| `invoice_date_not_today` | 409 | Only an invoice dated today, Yerevan time, can be signed |
| `invoice_not_removable` | 409 | This invoice cannot be removed, the reason is in `message` |
| `operation_not_undoable` | 409 | The operation has already started or finished |
| `reject_not_available` | 409 | Rejecting through the API is not available yet |
| `internal_error` | 500 | An error on our side. `503` with this code: repeat a little later |

If you get a `403` with a code that is not here, write to us.

## Methods

A company that is not in your list is not found, whether it exists or not: reads answer an empty `data`, requests that change something and the file of a report answer `not_found`.

| Method and path | What it does | Access |
| --- | --- | --- |
| `GET /health` | Whether the API is up, no token needed | — |
| `GET /info` | The version of the API and who provides it, no token needed | — |
| `GET /me` | Your token, its limits and whether the API works for it now | read |
| `GET /company` | Your companies | read |
| `GET /company/{tin}` | One company | read |
| `GET /company/{tin}/invoice` | Invoices of a period | read |
| `GET /company/{tin}/invoice/{id}` | One invoice with its items | read |
| `POST /company/{tin}/invoice` | Create an invoice | read_write |
| `POST /company/{tin}/invoice/{id}/sign` | Sign and issue an invoice | read_write |
| `POST /company/{tin}/invoice/{id}/remove` | Remove or cancel an invoice | read_write |
| `POST /company/{tin}/invoice/{id}/reject` | Not available yet | read_write |
| `POST /company/{tin}/refresh` | Read new invoices from the portal | read |
| `GET /operation/{id}` | The state of a long action | read |
| `POST /operation/{id}/undo` | Stop a removal that has not started | read_write |
| `GET /company/{tin}/tax-report` | Filed tax reports | read |
| `GET /company/{tin}/tax-report/{id}/file` | A report as PDF | read |
| `GET /company-search` | Find any company by TIN | read |

### Is the API up

`GET /health` works without a token and does not use the month's requests or the limits of a token. It says only that the API answers, not that the tax portal is available.

Any other answer, or none, means that the API is not available now. Once a minute is enough for monitoring.

```json example:health
{"data": [{"status": "ok"}]}
```

### Version and provider

`GET /info` works without a token, as `GET /health` does, and uses nothing either. `version` is the version of the API: it grows when something in the API changes for you.

```json example:info
{
  "data": [{
    "name": "EasyTaxes API",
    "version": "1.2.0",
    "provider": {
      "name": "EasyTaxes LLC",
      "address": "6 Byron St, Yerevan 0001, Armenia",
      "website": "https://easytaxes.am",
      "email": "contact@easytaxes.am"
    },
    "docs": "https://easytaxes.am/doc/api",
    "health": "https://open-api.easytaxes.am/v1/health"
  }]
}
```

### Your token

`GET /me` does not use the month's requests and works also when the other methods refuse: with no requests left this month, with the API access not open, with the token suspended, with the account disabled, closed or blocked. A revoked or expired token gets `401` here too, and the speed limits apply.

- `isActive` says whether the API reads for this token now.
- `refusal` says why not: the `code` and the `message` of the error the other methods answer with, and `resumesAt`, the moment it ends by itself. `null` in `resumesAt` means that waiting does not help.
- `month` is the requests of the account this month. `null` in `limit` means no limit.

```json example:me
{
  "data": [{
    "name": "Production",
    "accessLevel": "read_write",
    "expiresAt": null,
    "limits": {"burst": 10, "perMinute": 60, "perHour": 1000, "perDay": 10000},
    "isActive": true,
    "refusal": null,
    "month": {
      "resetsAt": "2026-03-31T20:00:00.000Z",
      "read": {"used": 120, "limit": 3000},
      "write": {"used": 4, "limit": null}
    }
  }]
}
```

### Companies in your list

`GET /company?limit=50` lists your companies by TIN. `isServed: false` means the company does not work now.

```json example:company-list
{
  "data": [
    {"tin": "01234567", "name": "Example LLC", "isServed": true, "accessLevel": "read_write"},
    {"tin": "07654321", "name": "Sample IE", "isServed": false, "accessLevel": null}
  ],
  "nextCursor": null
}
```

One company: `GET /company/{tin}`

```json example:company
{
  "data": [{
    "tin": "01234567",
    "name": "Example LLC",
    "isServed": true,
    "accessLevel": "read_write",
    "type": "LLC",
    "registrationNumber": "278.1234567",
    "address": "Երևան, Կենտրոն, Աբովյան 1",
    "taxMode": "turnover",
    "activityCodes": ["56.10"],
    "registeredOn": "2024-03-11",
    "firstRegisteredOn": "2009-05-14",
    "isClosed": false,
    "isTaxPortalConnected": true,
    "invoicesUpdatedAt": "2026-03-05T06:40:12.000Z"
  }]
}
```

- `registeredOn` is the day of the registration in force.
- `firstRegisteredOn` is the day the company was registered for the first time: it is earlier if the company was closed and opened again, otherwise the two are the same.
- `null` means we do not know both days.
- `taxMode`: `general` (VAT), `turnover` (turnover tax) or `micro` (microbusiness).
- With `isTaxPortalConnected: false` the list of invoices is incomplete until the owner gives a working sign-in to the tax portal.

### Invoices

`GET /company/{tin}/invoice?dateFrom=2026-03-01&dateTo=2026-03-31`

| Parameter | Value |
| --- | --- |
| `dateFrom`, `dateTo` | Required, both inclusive, at most 366 days |
| `direction` | `outgoing` or `incoming`, all by default |
| `populate` | `true`: full records, at most 25 on a page |
| `limit` | from 1 to 100, 50 by default |
| `cursor` | `nextCursor` of the previous page |

Newest first. Transportation documents are not invoices and are not in the list.

```json example:invoice-list
{
  "data": [
    {
      "id": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
      "direction": "outgoing",
      "status": "issued",
      "kind": "services",
      "serialNumber": "B1331891720",
      "number": "17",
      "date": "2026-03-04",
      "seller": {"tin": "01234567", "name": "Example LLC"},
      "buyer": {"tin": "07654321", "name": "Sample IE"},
      "currency": "AMD",
      "total": 15000000,
      "totalAmd": 15000000
    }
  ],
  "nextCursor": null
}
```

Statuses of an invoice, `status`:

| Status | Meaning |
| --- | --- |
| `not_issued` | Exists only in EasyTaxes or is an unsigned draft on the portal |
| `issued` | Signed by the seller |
| `approved` | Signed by the buyer too |
| `cancellation_pending` | The cancellation waits for the other side |
| `cancelled` | Cancelled |

`GET /company/{tin}/invoice/{id}` gives the full record.

```json example:invoice
{
  "data": [{
    "id": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
    "direction": "outgoing",
    "status": "issued",
    "kind": "services",
    "serialNumber": "B1331891720",
    "number": "17",
    "date": "2026-03-04",
    "seller": {"tin": "01234567", "name": "Example LLC"},
    "buyer": {"tin": "07654321", "name": "Sample IE"},
    "currency": "AMD",
    "total": 15000000,
    "totalAmd": 15000000,
    "sellerAddress": "Երևան, Կենտրոն, Աբովյան 1",
    "buyerAddress": null,
    "vatAmd": 0,
    "contractNumber": null,
    "contractDate": null,
    "note": "March",
    "cancelledOn": null,
    "areItemsReady": true,
    "items": [
      {"name": "Consulting", "unit": "hour", "quantity": 10, "unitPrice": 1500000, "total": 15000000}
    ]
  }]
}
```

`areItemsReady: false` means the items have not been read from the portal yet: `items` is `null`, ask later.

### Creating an invoice

`POST /company/{tin}/invoice` creates an outgoing invoice and answers `201` with it. Its status is `not_issued`: nothing is signed or sent anywhere until you ask to sign it. The seller is always the company in the path.

Send the `Idempotency-Key` header: 1 to 100 visible ASCII characters, new for each invoice. If no answer came, repeat the same request with the same key: there will be no second invoice.

**Services**

```json example:create-services
{
  "kind": "services",
  "date": "2026-03-04",
  "buyer": {"type": "company", "country": "AM", "tin": "07654321", "name": "Sample IE"},
  "items": [{"name": "Consulting", "unit": "hour", "quantity": 10, "unitPrice": 1500000}],
  "note": "March"
}
```

**Goods**

Goods need a `goodsCode` (commodity nomenclature code) in every item and a delivery address in Armenia:

```json example:create-goods
{
  "kind": "goods",
  "date": "2026-03-04",
  "currency": "USD",
  "buyer": {"type": "individual", "country": "AM", "firstName": "Anna", "lastName": "Petrosyan", "passportNumber": "AB1234567"},
  "items": [{"name": "Wine", "quantity": 6, "unitPrice": 1200, "goodsCode": "2204"}],
  "deliveryAddress": {"city": "Kentron", "street": "Abovyan", "house": "1"}
}
```

| Field | Rule |
| --- | --- |
| `kind` | `goods` or `services`, only one of them in an invoice |
| `date` | The day of supply: today or later, at most a year ahead |
| `currency` | ISO 4217, `AMD` by default; a currency quoted by the Central Bank of Armenia |
| `buyer` | `company` (country, TIN, name) or `individual` (country, first and last name; a passport number for a buyer in Armenia) |
| `items` | 1 to 200 items. `quantity` has up to 3 decimals. `unitPrice` is the final price in hundredths; every item must be at least one dram |
| `deliveryAddress` | Only for goods, and required for them |
| `contractNumber`, `contractDate` | Either both or neither |
| `note` | Printed on the invoice, at most 180 characters |

### Signing

`POST /company/{tin}/invoice/{id}/sign`, with no body. Answers `202` with an operation.

- **What can be signed.** Only an outgoing invoice created in EasyTaxes, through the API or in the app, can be signed. In a client's company, except those created by another partner.
- **Date.** Only an invoice dated today, Yerevan time, can be signed. Send it early: a signature waits for its turn.
- **Repeated request.** A repeated request while the operation is not finished answers with the same operation.

```json example:operation-sign
{
  "data": [{
    "id": "7c2a9a10-52d4-4f0b-9c57-0f3b7a6f8e21",
    "kind": "sign",
    "state": "queued",
    "tin": "01234567",
    "invoiceId": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
    "error": null,
    "createdAt": "2026-03-04T08:15:00.000Z",
    "finishedAt": null
  }]
}
```

Ask `GET /operation/{id}` about once a minute until a final state, then read the invoice to get its `serialNumber`.

### Removing

`POST /company/{tin}/invoice/{id}/remove`. The body is optional:

| Field | Value |
| --- | --- |
| `urgent` | `true`: the cancellation does not wait 24 hours |
| `reasonCode` | The reason for cancelling an issued invoice, `1` by default |

Reasons, codes of the tax portal:

| `reasonCode` | Reason |
| --- | --- |
| `1` | Wrong buyer or no supply took place |
| `2` | Issued against the restrictions of Article 67 of the Tax Code |
| `4` | Errors with a legal or financial risk |
| `5` | Wrong amounts, prices or VAT |
| `6` | The price or terms were changed by contract or law |

- **What can be removed.** In your own company any outgoing invoice can be removed. In a client's company, only one created through your account. An invoice marked as paid in EasyTaxes cannot be removed until the mark is taken off.
- **Not issued.** An invoice that is not issued is removed at once.
- **Issued.** An issued invoice is cancelled on the portal after 24 hours (`waiting`). Until the operation is `done` the invoice is in force, and `POST /operation/{id}/undo` stops the cancellation until it starts.
- **An earlier quarter.** An invoice of an earlier quarter is not cancelled by itself, because reports were filed with it: the operation gets the state `needs_staff`.

```json example:operation-remove
{
  "data": [{
    "id": "3d8f1b44-0a97-4c2e-8f55-6b1f2c9d4e70",
    "kind": "remove",
    "state": "waiting",
    "tin": "01234567",
    "invoiceId": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
    "waitsUntil": "2026-03-05T08:15:00.000Z",
    "error": null,
    "createdAt": "2026-03-04T08:15:00.000Z",
    "finishedAt": null
  }]
}
```

### Rejecting an incoming invoice

Not available yet. `POST /company/{tin}/invoice/{id}/reject` answers `409` `reject_not_available` and does nothing. Reject the invoice on the tax portal.

### Refreshing from the tax portal

Invoices are read from the portal on our schedule. `POST /company/{tin}/refresh`, with no body, reads new and changed ones right now. Answers `202` with an operation; ask `GET /operation/{id}` every few seconds until it ends.

```json example:operation-refresh
{
  "data": [{
    "id": "a91c4d02-7b35-4f6a-b1e8-2c4d9f0a7b63",
    "kind": "refresh",
    "state": "failed",
    "tin": "01234567",
    "invoiceId": null,
    "error": {
      "code": "portal_unavailable",
      "message": "The tax portal is not available now, try again later",
      "isTemporary": true
    },
    "createdAt": "2026-03-04T08:15:00.000Z",
    "finishedAt": "2026-03-04T08:16:30.000Z"
  }]
}
```

### Tax reports

`GET /company/{tin}/tax-report` lists the reports filed with the tax authority, newest first. Optional: `dateFrom`, `dateTo` (the day of filing), `limit`, `cursor`.

```json example:tax-report-list
{
  "data": [
    {
      "id": "5e0d7c31-9b2a-4a18-8d4f-71c6b3a2f905",
      "code": "286",
      "name": "Շրջանառության հարկի հաշվարկ",
      "period": "2026-Q1",
      "filedOn": "2026-04-12",
      "isCurrent": true,
      "turnoverAmd": 1200000000,
      "taxAmd": 60000000
    }
  ],
  "nextCursor": null
}
```

- `isCurrent: false` means the report was replaced by a later correction.
- `GET /company/{tin}/tax-report/{id}/file` gives the PDF itself.
- `not_ready` means we are still getting or checking the file.

### Company search

`GET /company-search?tin=01234567` finds any company in the state registry, also one that is not in your list.

```json example:found-company
{
  "data": [{
    "tin": "01234567",
    "name": "«Օրինակ» ՍՊԸ",
    "type": "LLC",
    "registrationNumber": "278.1234567",
    "address": "Երևան, Կենտրոն, Աբովյան 1",
    "taxMode": "turnover",
    "activityCode": "56.10",
    "registeredOn": "2024-03-11",
    "firstRegisteredOn": "2009-05-14",
    "status": "active"
  }]
}
```

- **Dates of registration.** The register has one day, it is in `registeredOn`. When we know both days, `firstRegisteredOn` is filled in as well, otherwise it is `null`.
- **Still looking.** An empty `data` with the header `Retry-After` means we are still looking: ask again after that many seconds.
- **No such TIN.** Without the header the registry has no such TIN.

## Operations

Signing, removing and refreshing take time, so they answer with an operation.

### States

| State | Final | Meaning |
| --- | --- | --- |
| `waiting` | no | Starts at `waitsUntil`, can be undone |
| `queued` | no | Accepted, not started; a removal can be undone |
| `running` | no | In progress |
| `waiting_acceptance` | no | The portal waits for the buyer to confirm the cancellation |
| `needs_staff` | no | EasyTaxes staff will finish it, the reason is in `error` |
| `done` | yes | Done |
| `failed` | yes | Not done, the reason is in `error` |
| `refused` | yes | Access was taken back before it was done |
| `undone` | yes | Undone before it started |

### Errors of an operation

| `error.code` | Meaning |
| --- | --- |
| `portal_login_rejected` | The portal did not accept the company's sign-in. We do not try again for 6 hours or until the sign-in is changed |
| `portal_not_connected` | We have no working sign-in of the company to the tax portal |
| `portal_unavailable` | The tax portal does not answer |
| `interrupted` | It took too long, or our server restarted |
| `access_lost` | Access was taken back |
| `invoice_date_not_today` | The invoice did not get its turn on its day, or has another date |
| `invoice_not_signable` | The invoice has to be corrected first, or can no longer be signed |
| `not_signed` | The signature was refused or not received |
| `invoice_removed` | The invoice was removed before signing started |
| `invoice_not_removable` | The invoice has changed and can no longer be cancelled |
| `not_cancelled` | Staff decided so, the invoice stays in force |
| `earlier_quarter` | An invoice of an earlier quarter, staff decide |
| `result_unknown` | The portal gave no clear answer, staff are checking. Do not replace the document yet |
| `internal_error` | An error on our side |

- `error.isTemporary: true` means the same request may succeed later.
- `isDraftLeftInPortal: true` on a removal means an unsigned draft is left on the portal: it has no effect on taxes, and the company can delete it there itself.

## Support

Questions and requests: [easytaxes.am/en/contact](https://easytaxes.am/en/contact)
