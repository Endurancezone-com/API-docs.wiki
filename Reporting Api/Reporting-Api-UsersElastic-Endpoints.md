# Users Elastic End Points

This endpoint returns your members who have **logged in at least once**, read live. It is built for large exports: the default page is 10,000 members and it pages reliably through very big lists. Use it when you want a full member extract for analysis. For everyday member lookups and flexible filtering, use [Users](Reporting-Api-Users-Endpoints) instead.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/UsersElastic` | A page of members who have logged in, ordered by id |

There is no by-id route.

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see **your own partner's members**.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | One filter only | `DateJoined le <date>`, for example `DateJoined le 2024-01-01T00:00:00Z`. Anything else returns `400`. |
| `$orderby` | `Id` ascending only | Results are always ordered by id; any other order returns `400`. |
| `$top` | Yes | Default **10,000**. The 1000 limit on other endpoints does not apply here. |
| `$skip` | Yes | Up to 9,999 on its own. From 10,000 you **must** also send `searchAfter`. |
| `searchAfter` | Yes | A number: the id of the last member on the previous page. Normally you just follow `@odata.nextLink`, which includes it. |
| `$select` | Yes | Returns only the properties you list. An unknown name returns `400`. |
| `$expand` | No | There is nothing to expand. |
| `$count=true` | Yes | Adds `@odata.count`, but it may be `0` or unreliable on pages that use `searchAfter`. |

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | number | Member id |
| `email`, `firstName`, `lastName` | text | Member details |
| `isActive` | true/false | Whether the member is active |
| `status` | text | Account status |
| `memberLevel` | text | Level or tier |
| `accountType` | text | Account type |
| `countryName` | text | Country |
| `dateJoined` | date-time | When they joined |
| `renewalDate` | date-time | Next renewal due |
| `dateRenewed`, `dateCancelled`, `cancelMethod` | date-time, date-time, text | Always `null` on this endpoint. Use [Users](Reporting-Api-Users-Endpoints) for these. |

## Examples

**The first 5,000 members who have logged in** (complete, no `$select`)

```text
curl "https://reporting.api.myezrewards.com/odata/UsersElastic?$top=5000" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    {
      "id": 501,
      "email": "alex@example.com",
      "firstName": "Alex",
      "lastName": "Smith",
      "isActive": true,
      "status": "active",
      "memberLevel": "Gold",
      "accountType": "individual",
      "countryName": "United Kingdom",
      "dateJoined": "2025-02-01T00:00:00Z",
      "renewalDate": "2026-02-01T00:00:00Z",
      "dateRenewed": null,
      "dateCancelled": null,
      "cancelMethod": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/UsersElastic?$skip=5000&$top=5000&searchAfter=5420"
}
```

**Members who joined on or before a date**

```text
GET /odata/UsersElastic?$filter=DateJoined le 2024-01-01T00:00:00Z&$top=10000
```

**Only some columns**

```text
GET /odata/UsersElastic?$select=id,email,dateJoined&$top=10000
```

With `$select=id,email,dateJoined` only those three fields come back:

```json
{
  "value": [
    { "id": 501, "email": "alex@example.com", "dateJoined": "2025-02-01T00:00:00Z" }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/UsersElastic?$skip=10000&$top=10000&$select=id,email,dateJoined&searchAfter=10420"
}
```

## Paging

Always follow `@odata.nextLink` until it is no longer returned. It carries both `$skip` and the `searchAfter` id. If you build requests yourself, send `searchAfter` whenever `$skip` is 10,000 or more.

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Unsupported `$filter` or `$orderby`; non-numeric `searchAfter`; `$skip` of 10,000+ without `searchAfter`; unknown `$select` name | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `500` | Server problem | |

## Notes and gotchas

- Data is read live, not cached.
- Each member appears once, however many times they have logged in.
- Only members who have logged in at least once appear, so the total can be lower than [Users](Reporting-Api-Users-Endpoints).
- Dates that are always `null` here (`dateRenewed`, `dateCancelled`) are not available from this source.
- For a one-call bulk list without OData paging, there is also [`GET /api/users/elastic`](Reporting-Api-User-Analytics-Endpoints).

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Users](Reporting-Api-Users-Endpoints) | [User Analytics](Reporting-Api-User-Analytics-Endpoints)
