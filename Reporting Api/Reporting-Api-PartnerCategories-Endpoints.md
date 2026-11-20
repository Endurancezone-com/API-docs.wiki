# Partner Categories End Points

**Partner categories** are the groups your rewards are organised into on your rewards site, for example "Food & Drink" or "Fitness". Each category has a name, a short alias, an image and a sort order. Use this endpoint to rebuild your category menu or to label rewards in reports.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/PartnerCategories` | A page of your categories |
| `GET` | `/odata/PartnerCategories({id})` | One category by id |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see **your own partner's** categories.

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
| `id` | number | Category id | |
| `name` | text | Category name | |
| `description` | text | Same as `name` | |
| `categoryAlias` | text | Short code or alias | |
| `categoryImageUrl` | text | Image address | |
| `showCategory` | true/false | Whether the category is visible | |
| `sortOrder` | number | Display order | |

## Examples

**All visible categories in display order**

```text
curl "https://reporting.api.myezrewards.com/odata/PartnerCategories?$filter=ShowCategory eq true&$orderby=SortOrder" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 1, "name": "Food & Drink", "description": "Food & Drink", "categoryAlias": "food", "categoryImageUrl": "https://example.com/food.png", "showCategory": true, "sortOrder": 1 }
  ]
}
```

**Search by name**

```text
GET /odata/PartnerCategories?$filter=contains(Name,'Fitness')
```

**Just names and aliases**

```text
GET /odata/PartnerCategories?$select=id,name,categoryAlias
```

With `$select=id,name,categoryAlias` only those three fields come back:

```json
{
  "value": [
    { "id": 1, "name": "Food & Drink", "categoryAlias": "food" }
  ]
}
```

**One category**

```text
GET /odata/PartnerCategories(1)
```

The by-id call uses the standard OData response format, so it includes `@odata.context` and property names begin with a capital letter. Every field is returned:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#PartnerCategories/$entity",
  "Id": 1,
  "Name": "Food & Drink",
  "Description": "Food & Drink",
  "CategoryAlias": "food",
  "CategoryImageUrl": "https://example.com/food.png",
  "ShowCategory": true,
  "SortOrder": 1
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

- Lists are held for up to 30 minutes per distinct query, so a change you make may take up to 30 minutes to appear in the list.
- `contains()` is case-sensitive; use `contains(tolower(Name),'fitness')` to ignore case.
- `description` is a copy of `name`.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Cache Management](Reporting-Api-Cache-Management) | [Rewards](Reporting-Api-Rewards-Endpoints) | [Partners](Reporting-Api-Partners-Endpoints)
