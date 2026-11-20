# Reward Brands End Points

A **reward brand** is a company that supplies rewards, such as a retailer or restaurant chain. Each brand has a name, a logo, contact details and a status. Use this endpoint to show brand names and logos next to rewards, or to check which brands you work with.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/RewardBrands` | A page of your brands |
| `GET` | `/odata/RewardBrands({id})` | One brand by id |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see **your own partner's** brands. Another partner's brand id returns `404`.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes | Any field below, with the usual operators and functions |
| `$orderby` | Yes | Any field. Default is by `id`. |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`) |
| `$skip` | Yes | Standard offset paging |
| `$select` | Yes | Return only the fields you list, camelCase names |
| `$count=true` | Yes | Adds `@odata.count` |
| `$expand` | No | There is nothing to expand |

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | number | Brand id |
| `name` | text | Brand name |
| `contactName` | text | Contact person at the brand |
| `contactEmail` | text | Contact email address |
| `logoUrl` | text | Logo address |
| `status` | text | Brand status, for example `Active` |

## Examples

**All active brands, A to Z**

```text
curl "https://reporting.api.myezrewards.com/odata/RewardBrands?$filter=Status eq 'Active'&$orderby=Name" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 301, "name": "Alpha Brand", "contactName": "Pat Jones", "logoUrl": "https://example.com/alpha.png", "contactEmail": "pat@example.com", "status": "Active" }
  ]
}
```

**Search by name**

```text
GET /odata/RewardBrands?$filter=contains(Name,'Nike')
```

**Just names and logos**

```text
GET /odata/RewardBrands?$select=id,name,logoUrl
```

With `$select=id,name,logoUrl` only those three fields come back:

```json
{
  "value": [
    { "id": 301, "name": "Alpha Brand", "logoUrl": "https://example.com/alpha.png" }
  ]
}
```

**One brand**

```text
GET /odata/RewardBrands(301)
```

The by-id call uses the standard OData response format, so it includes `@odata.context` and property names begin with a capital letter. Every field is returned:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#RewardBrands/$entity",
  "Id": 301,
  "Name": "Alpha Brand",
  "ContactName": "Pat Jones",
  "LogoUrl": "https://example.com/alpha.png",
  "ContactEmail": "pat@example.com",
  "Status": "Active"
}
```

## Paging

If there are more than `$top` results, the response includes `@odata.nextLink`. Follow it until it is no longer returned. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses).

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found or not yours | Empty |

## Notes and gotchas

- Lists are held for up to 30 minutes per distinct query, so changes can take up to 30 minutes to appear.
- Rewards carry their own `brandId` and `brandName`; use this endpoint when you need the logo and contact details too.
- `contains()` is case-sensitive; use `tolower()` to ignore case.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Rewards](Reporting-Api-Rewards-Endpoints) | [Cache Management](Reporting-Api-Cache-Management)
