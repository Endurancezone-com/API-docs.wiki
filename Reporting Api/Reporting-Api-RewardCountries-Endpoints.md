# Reward Countries End Points

**Reward countries** is the reference list of countries, each with a name and a country code. Use it to turn country codes into names, for example when a reward's discount applies to particular countries.

This is shared reference data. Unlike most other endpoints it is **not limited to your partner**: every partner sees the same list.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/RewardCountries` | A page of countries |
| `GET` | `/odata/RewardCountries({id})` | One country by id |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)).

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

| Field | Type | Description | Notes |
|---|---|---|---|
| `id` | number | Country id | |
| `name` | text | Country name | |
| `code` | text | Country code | |
| `createdAt`, `updatedAt` | date-time | | Always `null` |

## Examples

**Look up a country by code**

```text
curl "https://reporting.api.myezrewards.com/odata/RewardCountries?$filter=Code eq 'GB'" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 826, "name": "United Kingdom", "code": "GB", "createdAt": null, "updatedAt": null }
  ]
}
```

**All countries A to Z, names only**

```text
GET /odata/RewardCountries?$orderby=Name&$select=id,name,code
```

With `$select=id,name,code` only those three fields come back:

```json
{
  "value": [
    { "id": 76, "name": "Brazil", "code": "BR" },
    { "id": 826, "name": "United Kingdom", "code": "GB" }
  ]
}
```

**Search by name**

```text
GET /odata/RewardCountries?$filter=contains(Name,'United')
```

**One country**

```text
GET /odata/RewardCountries(826)
```

The by-id call uses the standard OData response format, so it includes `@odata.context` and property names begin with a capital letter. Every field is returned:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#RewardCountries/$entity",
  "Id": 826,
  "Name": "United Kingdom",
  "Code": "GB",
  "CreatedAt": null,
  "UpdatedAt": null
}
```

## Paging

If there are more than `$top` results, the response includes `@odata.nextLink`. Follow it until it is no longer returned. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses).

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found | Empty |

## Notes and gotchas

- Countries change rarely. Lists are held for up to 30 minutes per distinct query.
- `createdAt` and `updatedAt` are present for compatibility but are not filled in.
- `contains()` is case-sensitive; use `tolower()` to ignore case.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Rewards](Reporting-Api-Rewards-Endpoints)
