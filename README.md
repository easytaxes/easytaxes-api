# EasyTaxes API

> **Closed beta.** EasyTaxes staff open access for each account separately.

[EasyTaxes](https://easytaxes.am/en/) is an online accounting service in Armenia. The API gives your program the invoices and tax reports of the companies that trust you, and lets it create, sign and remove their invoices on the Armenian tax portal.

## Contents

- [Getting access](#getting-access)
- [Companies](#companies)
- [Sending requests](#sending-requests)
- [Limits](#limits)
- [Errors](#errors)
- [Methods](#methods)
- [Operations](#operations)
- [Support](#support)

## Getting access

The API is prepaid. You need neither an accounting subscription nor a company of your own: requests come with the API package. The Basic and Premium plans include requests too, see [Requests a month](#requests-a-month).

1. Sign in to EasyTaxes and open **Settings → API tokens**.
2. Request access on that page. Our staff open it.
3. Top up the API balance. The page makes an invoice with the bank details. Give the payment purpose exactly as in the invoice: it holds the code of your account. The money appears when the bank transfer reaches us, not at once.
4. Create a token. It is shown once, so save it. We store only its hash.
5. Buy the API package and turn on the companies you need. Your own companies are turned on for free.

A token has a name, an access level (`read` or `read_write`), an optional expiry date and an optional list of allowed IP addresses or ranges. An account may have up to 10 working tokens. Extra tokens are free, and any of them can be revoked at any time.

### Prices

Prices are in Armenian drams, VAT included.

| What | Price |
| --- | --- |
| API package: 1,000 requests a month, reading is always included | 5,000 AMD |
| Writing in the package: 500 more write requests a month | 3,000 AMD |
| MCP in the package, soon | 3,000 AMD |
| A client's company a month, under a Corporate agreement | 10,000 AMD |
| Company search, 1,000 companies found | 5,000 AMD |

There is one package for an account, not for a company. A package is bought for a calendar month, Yerevan time. Bought mid-month, it costs in proportion to the days left. With 7 days or less left, the invoice includes the next month too.

The package is renewed from the balance on the 1st. The balance first covers the debts of your companies and the Corporate agreement, then the API. While the month of the agreement is not paid (until the 3rd), last month's package keeps working. We send a letter with an invoice for the next month 7 days before that. You can turn the renewal off: what is paid works until the end of the month, and money is not returned. The balance never goes below zero and does not expire.

MCP cannot be bought separately yet. The Basic plan does not include it; Premium includes it, and it is turned on for an account on request.

### Requests a month

Requests are counted for the account: all tokens together, all companies together. Every request is a read. A request that writes (access `read_write`) also counts as a write.

| Source | Reads | Writes |
| --- | --- | --- |
| Basic plan | 20 | 0 |
| Premium plan | 1,000 | 500 |
| Corporate plan | by agreement | by agreement |
| API package | 1,000 | 0 |
| Writing in the package | 0 | 500 |

Plans do not add up: three companies on Basic give 20 requests, not 60. The best running plan of your companies counts. The package is added to it. The plan of a suspended or archived company gives nothing.

The counter starts again on the 1st. When the requests are used up, the API answers `429` with the code `quota_exceeded` and a `Retry-After` header: the seconds until the new month, which can be up to 31 days. Do not sleep for that long and do not retry in a loop: stop the calls until the 1st or buy the package, it works at once. If you have no package, the error has a `url`, the page of plans and packages in the language of the account: https://easytaxes.am/en/plans for English, https://easytaxes.am/hy/plans for Armenian, otherwise https://easytaxes.am/plans.

If neither the plan nor the package gives writes (Basic gives only reads), a write request gets `403` with the code `write_not_included` and the `url` of the plans page. Waiting for the 1st does not help: writes come with writing in the API package or with the Premium plan.

`GET /me` and the company search do not use the month's requests. Requests of a token in trial mode are not counted.

A request we refuse because of your mistake (`4xx`: an error in the request, no such company, no permission of the owner) uses a request of the month, as a successful one does. These do not: `429` refusals, our own `5xx` errors, and refusals before the request itself, which are `not_paid`, `quota_exceeded`, `write_not_included`, and `access_level_required` for a read-only token.

## Companies

**Your own companies** are turned on for free. A company works if its plan has the API, or the account has the API package, or there is a Corporate agreement. The plan of one company does not give the API to another.

**Your clients' companies** work only under a Corporate agreement with EasyTaxes. By default one such company costs 10,000 AMD a month; the exact price is in the agreement. Without an agreement a client's company does not work: the answer is `agreement_required`. The client's plan does not pay for you.

A client's company is connected only with the permission of its owner:

1. Your program has an integration in EasyTaxes and a link of its own. Ask us for it.
2. The owner opens the link, signs up if needed and connects the tax portal. An accounting plan is not needed.
3. On the **Integrations** page of the company the owner turns your integration on and chooses what you may do: see invoices and reports and, separately, issue and sign invoices.

The owner can take back any permission at any time, and this works from the next request. The owner sees what was created, signed and removed through the API, and can stop a removal until it starts.

A connected company waits until you turn it on. Turned on mid-month, it costs in proportion to the days left. On the 1st the companies that are on are paid from the balance for the whole month, in the order they were turned on. If there is not enough money, a company waits for payment. After a top-up it is paid by itself. Changing the access level costs nothing. A company turned off and on again in the same month is not paid for twice.

**A client's company you manage** is paid only from your balance: on the 1st, one charge at the price of the agreement, with no movement of the company's money. You also pay for the employees of such a company, at the price per employee in the agreement: on the 1st, a separate charge for the employees of the previous month, before the monthly fee. The client pays for the month of the handover, you pay for the month of the return. If a returned company still owes for employees, the amount is charged at your next top-up. For a company you only have API access to, you do not pay for employees. The company's balance stays the client's money: you do not top it up or pay from it, and its debts and overpayments are not yours. If your balance is not enough, the company waits for payment and is paid by itself after a top-up. A company with a debt cannot be handed over. A payment for such a company by its TIN is not credited automatically: EasyTaxes staff sort it out with the client.

Writing needs all three: a `read_write` token, the company turned on as `read_write` and, for a client's company, the owner's permission. It needs write requests as well.

## Sending requests

Base address:

```
https://open-api.easytaxes.am/v1
```

Send the token with every request:

```bash
curl https://open-api.easytaxes.am/v1/me \
  -H "Authorization: Bearer $ET_API_TOKEN"
```

- Every answer has the form `{"data": ...}`. A list also has `nextCursor`: send it as `cursor` with the same other parameters to get the next page. `null` means this is the last one.
- Money is a whole number of hundredths of the currency: `150000` is 1,500.00. Fields ending in `Amd` are always in drams.
- A day is written as `YYYY-MM-DD` in Yerevan time, a moment as ISO 8601 in UTC.
- A value we do not have is `null`.
- A request body is JSON of up to 1 MB with the header `Content-Type: application/json`.
- An unknown query parameter or body field is refused, so a typo does not go unnoticed.
- Fields are only added, never renamed or removed. New error codes and values may appear.

## Limits

Every token has limits:

| Limit | Requests |
| --- | --- |
| At once (burst) | 10 |
| A minute | 60 |
| An hour | 1,000 |
| A day | 10,000 |

`GET /me` shows the limits of your token. Some actions have limits of their own:

- Refresh from the tax portal: 2 times in 10 minutes for one company.
- Signing: 100 accepted requests a day for an account.
- Cancelling issued invoices: 100 accepted requests a day for an account.
- Company searches that found nothing: 200 a day for an account.

Answers have the headers `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` (in seconds). A refusal because of too frequent requests is `429` with the headers `Retry-After` and `X-RateLimit-Retry`, in seconds.

How many requests of each token are already counted in the hour and in the day is shown in EasyTaxes on the tokens page, in the "Requests" section. It also says when the counter starts again. Requests refused by a limit (`429`) and requests we answered with a server error (`5xx`) are not counted: you got no work done. The rest are counted, also a request with your own mistake (`4xx`): it loads the system as much as a successful one.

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

`message` is a text in English for the developer. Tell errors apart by `code`. `retryAfter` (seconds) is there when it makes sense to repeat later, `fields` with `validation_failed`, `operationState` with `operation_not_undoable`, and `url`, the page of plans and packages, with `write_not_included` and with `quota_exceeded` when there is no package. The page is in the language of the account that owns the token (`/en/plans`, `/hy/plans`), by default with no language: https://easytaxes.am/plans. The same link ends the `message`.

| Code | HTTP | Meaning |
| --- | --- | --- |
| `unauthorized` | 401 | The token is missing, unknown, expired or revoked |
| `ip_not_allowed` | 403 | The token does not allow this IP address |
| `rate_limited` | 429 | A limit is reached |
| `api_not_enabled` | 403 | API access is not open for the account |
| `token_suspended` | 403 | The token is suspended by EasyTaxes support, the other tokens of the account are not affected. Write to support to resume it |
| `not_paid` | 403 | The account has no requests this month: neither a package nor a plan with the API. Or no searches are left |
| `quota_exceeded` | 429 | The requests of this month are used up. New ones come on the 1st, `Retry-After` is the seconds until then, up to 31 days: do not wait that long inside one request |
| `write_not_included` | 403 | Writing is not in your plan: it comes with writing in the API package or with the Premium plan. The link to the plans is in `url` |
| `seat_required` | 403 | The company does not work now: it is not turned on, its plan has no API, or the month of a client's company is not paid |
| `agreement_required` | 403 | A client's company works only under a Corporate agreement, and there is none |
| `access_level_required` | 403 | The token or the company is turned on for reading only |
| `consent_required` | 403 | The owner of the company allowed only reading, or has just changed the permission |
| `company_restricted` | 403 | EasyTaxes does not work with this company now |
| `not_found` | 404 | There is no such thing, or it is not available to you |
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

## Methods

Company methods answer `not_found` for any company that is not in your list, whether it exists or not.

| Method and path | What it does | Access |
| --- | --- | --- |
| `GET /me` | Your token and its limits | read |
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

### Your token

`GET /me` works also with no requests left this month and does not use them.

```json example:me
{
  "data": {
    "name": "Production",
    "accessLevel": "read_write",
    "expiresAt": null,
    "limits": {"burst": 10, "perMinute": 60, "perHour": 1000, "perDay": 10000}
  }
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

`GET /company/{tin}`

```json example:company
{
  "data": {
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
    "isClosed": false,
    "isTaxPortalConnected": true,
    "invoicesUpdatedAt": "2026-03-05T06:40:12.000Z"
  }
}
```

`taxMode`: `general` (VAT), `turnover` (turnover tax) or `micro` (microbusiness). With `isTaxPortalConnected: false` the list of invoices is incomplete until the owner gives a working sign-in to the tax portal.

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

`status`:

- `not_issued`: exists only in EasyTaxes or is an unsigned draft on the portal.
- `issued`: signed by the seller.
- `approved`: signed by the buyer too.
- `cancellation_pending`: the cancellation waits for the other side.
- `cancelled`: cancelled.

`GET /company/{tin}/invoice/{id}` gives the full record.

```json example:invoice
{
  "data": {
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
  }
}
```

`areItemsReady: false` means the items have not been read from the portal yet: `items` is `null`, ask later.

### Creating an invoice

`POST /company/{tin}/invoice` creates an outgoing invoice and answers `201` with it. Its status is `not_issued`: nothing is signed or sent anywhere until you ask to sign it. The seller is always the company in the path.

Send the `Idempotency-Key` header: 1 to 100 visible ASCII characters, new for each invoice. If no answer came, repeat the same request with the same key: there will be no second invoice.

Services:

```json example:create-services
{
  "kind": "services",
  "date": "2026-03-04",
  "buyer": {"type": "company", "country": "AM", "tin": "07654321", "name": "Sample IE"},
  "items": [{"name": "Consulting", "unit": "hour", "quantity": 10, "unitPrice": 1500000}],
  "note": "March"
}
```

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

- Only an outgoing invoice created in EasyTaxes, through the API or in the app, can be signed. In a client's company, except those created by another partner.
- Only an invoice dated today, Yerevan time, can be signed. Send it early: a signature waits for its turn.
- A repeated request while the operation is not finished answers with the same operation.

```json example:operation-sign
{
  "data": {
    "id": "7c2a9a10-52d4-4f0b-9c57-0f3b7a6f8e21",
    "kind": "sign",
    "state": "queued",
    "tin": "01234567",
    "invoiceId": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
    "error": null,
    "createdAt": "2026-03-04T08:15:00.000Z",
    "finishedAt": null
  }
}
```

Ask `GET /operation/{id}` about once a minute until a final state, then read the invoice to get its `serialNumber`.

### Removing

`POST /company/{tin}/invoice/{id}/remove`. The body is optional:

| Field | Value |
| --- | --- |
| `urgent` | `true`: the cancellation does not wait 24 hours |
| `reasonCode` | The reason for cancelling an issued invoice, a code of the tax portal: `1` wrong buyer or no supply took place (default); `2` issued against the restrictions of Article 67 of the Tax Code; `4` errors with a legal or financial risk; `5` wrong amounts, prices or VAT; `6` the price or terms were changed by contract or law |

- In your own company any outgoing invoice can be removed. In a client's company, only one created through your account. An invoice marked as paid in EasyTaxes cannot be removed until the mark is taken off.
- An invoice that is not issued is removed at once.
- An issued invoice is cancelled on the portal after 24 hours (`waiting`). Until the operation is `done` the invoice is in force, and `POST /operation/{id}/undo` stops the cancellation until it starts.
- An invoice of an earlier quarter is not cancelled by itself, because reports were filed with it: the operation gets the state `needs_staff`.

```json example:operation-remove
{
  "data": {
    "id": "3d8f1b44-0a97-4c2e-8f55-6b1f2c9d4e70",
    "kind": "remove",
    "state": "waiting",
    "tin": "01234567",
    "invoiceId": "0b6f0e52-6a44-4a3e-9a2b-3f5c1f0d2a11",
    "waitsUntil": "2026-03-05T08:15:00.000Z",
    "error": null,
    "createdAt": "2026-03-04T08:15:00.000Z",
    "finishedAt": null
  }
}
```

### Rejecting an incoming invoice

Not available yet. `POST /company/{tin}/invoice/{id}/reject` answers `409` `reject_not_available` and does nothing. Reject the invoice on the tax portal.

### Refreshing from the tax portal

Invoices are read from the portal on our schedule. `POST /company/{tin}/refresh`, with no body, reads new and changed ones right now. Answers `202` with an operation; ask `GET /operation/{id}` every few seconds until it ends.

```json example:operation-refresh
{
  "data": {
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
  }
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

`isCurrent: false` means the report was replaced by a later correction. `GET /company/{tin}/tax-report/{id}/file` gives the PDF itself. `not_ready` means we are still getting or checking the file.

### Company search

`GET /company-search?tin=01234567` finds any company in the state registry, also one that is not in your list. We enable the search on request, and it needs a search package, not the API package. Only a found company is paid for.

```json example:found-company
{
  "data": {
    "tin": "01234567",
    "name": "«Օրինակ» ՍՊԸ",
    "type": "LLC",
    "registrationNumber": "278.1234567",
    "address": "Երևան, Կենտրոն, Աբովյան 1",
    "taxMode": "turnover",
    "activityCode": "56.10",
    "registeredOn": "2024-03-11",
    "status": "active"
  }
}
```

`not_found` with `retryAfter` means we are still looking: ask later. Without `retryAfter` the registry has no such TIN.

## Operations

Signing, removing and refreshing take time, so they answer with an operation.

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

`error.isTemporary: true` means the same request may succeed later. `isDraftLeftInPortal: true` on a removal means an unsigned draft is left on the portal: it has no effect on taxes, and the company can delete it there itself.

## Support

Questions and requests: https://easytaxes.am/en/contact
