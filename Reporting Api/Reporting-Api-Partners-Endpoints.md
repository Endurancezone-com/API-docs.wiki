# Partners End Points

The **partner** is your organisation as set up in EZ Loyalty: its name, logo, website and whether it is active. This endpoint returns **your own partner record only**; it is not a list of other organisations. Use it to confirm which partner your token belongs to, or to show your organisation's details alongside other data.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/Partners` | Your partner record (a list containing one item) |
| `GET` | `/odata/Partners({id})` | Your partner record by id. Any other id returns `404`. |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). Your partner is taken from your token, and you can never read another partner's record. See [Partner Filtering](Reporting-Api-Partner-Filtering).

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter`, `$orderby` | Yes | Standard OData, though with one record there is little to filter |
| `$select` | Yes | Return only the fields you list |
| `$top`, `$skip` | Yes | Lists are limited to 100 items on this endpoint |
| `$count=true` | Yes | Adds `@odata.count` |
| `$expand` | `RewardRewards` | Your rewards, nested inside the partner. Intended for the by-id call. |

This endpoint uses the standard OData response format, so the response may include `@odata.context` and property names may begin with a capital letter. Match property names without regard to capitalisation.

## Fields

| Field | Type | Description | Notes |
|---|---|---|---|
| `Id` | number | Partner id | |
| `Name` | text | Organisation name | |
| `Description` | text | Short description (the footer copyright text) | |
| `LogoUrl` | text | Logo address | |
| `WebsiteUrl` | text | Your rewards website address | |
| `IsActive` | true/false | True when the partner status is `Active` | |
| `CategoryId` | number | | Always `null` |
| `CreatedAt`, `UpdatedAt` | date-time | | Always `null` |
| `RewardRewards` | list of rewards | Your rewards | Only present with `$expand=RewardRewards` |

## Examples

**Get your partner**

```text
curl "https://reporting.api.myezrewards.com/odata/Partners" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners",
  "value": [
    { "Id": 123, "Name": "Your Organisation", "Description": "(c) Your Organisation", "LogoUrl": "https://example.com/logo.png", "WebsiteUrl": "https://rewards.example.com", "IsActive": true, "CreatedAt": null, "UpdatedAt": null, "CategoryId": null }
  ]
}
```

**By id (complete, no `$select`)**

```text
GET /odata/Partners(123)
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners/$entity",
  "Id": 123,
  "Name": "Your Organisation",
  "Description": "(c) Your Organisation",
  "LogoUrl": "https://example.com/logo.png",
  "WebsiteUrl": "https://rewards.example.com",
  "IsActive": true,
  "CreatedAt": null,
  "UpdatedAt": null,
  "CategoryId": null
}
```

`RewardRewards` is only included when you ask for it with `$expand=RewardRewards` (see below).

**Only the name and website** (with `$select=Name,WebsiteUrl`, so only those two fields come back)

```text
GET /odata/Partners?$select=Name,WebsiteUrl
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners(Name,WebsiteUrl)",
  "value": [
    { "Name": "Your Organisation", "WebsiteUrl": "https://rewards.example.com" }
  ]
}
```

**By id, with your rewards** (complete: every field of the partner and of each reward)

```text
GET /odata/Partners(123)?$expand=RewardRewards
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners(RewardRewards())/$entity",
  "Id": 123,
  "Name": "Your Organisation",
  "Description": "(c) Your Organisation",
  "LogoUrl": "https://example.com/logo.png",
  "WebsiteUrl": "https://rewards.example.com",
  "IsActive": true,
  "CreatedAt": null,
  "UpdatedAt": null,
  "CategoryId": null,
  "RewardRewards": [
    {
      "Id": 1001,
      "Name": "Free Coffee",
      "Description": "Show your card for a free coffee.",
      "PointsCost": null,
      "IsActive": true,
      "CreatedAt": "2026-01-10T09:00:00Z",
      "UpdatedAt": null,
      "PartnerId": 123,
      "BrandId": 301,
      "CountryId": null,
      "Status": "Active",
      "BrandName": "Alpha Brand",
      "SubTitleText": "Any size",
      "DiscountAmt": 0,
      "DiscountCode": "COFFEE",
      "DiscountString": "Free",
      "HowToClaim": "Show your membership card at the till.",
      "IsFeatured": true,
      "IsHotOffer": false,
      "BrowseUrl": "https://rewards.example.com/coffee",
      "LocationAll": true,
      "LocationsList": null,
      "MemberLevelList": "Gold,Silver",
      "OfferDescription": "Show your card for a free coffee.",
      "PartnerHighlighted": false,
      "DateAdded": "2026-01-10T09:00:00Z",
      "RewardTerms": "One per member per day.",
      "RewardUrl": "https://rewards.example.com/coffee/claim",
      "RewardUrlInstruction": "Open the link and show the code.",
      "SortOrder": 1,
      "Title": "Free Coffee",
      "UseOneTimeRewardCodes": false,
      "UseOneTimeQrRewardCodes": false,
      "ViewCount": 250,
      "MinAvailLevel": "Silver",
      "MoreInfoUrl": "https://rewards.example.com/coffee/info",
      "ValidFrom": "2026-01-10T00:00:00Z",
      "ValidUntil": null
    }
  ]
}
```

Each item in `RewardRewards` has every field of a reward (see the [Rewards](Reporting-Api-Rewards-Endpoints) field table), but not that reward's own linked lists, brand or partner.

## Paging

There is only ever one record, so you will not need to page.

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid query option | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: the id is not your partner's | Empty |

## Notes and gotchas

- You get one record only. To see rewards use [Rewards](Reporting-Api-Rewards-Endpoints).
- `CategoryId`, `CreatedAt` and `UpdatedAt` are present for compatibility but are not filled in.
- Partner data is read live; it is not held in the 30-minute cache.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Partner Filtering](Reporting-Api-Partner-Filtering) | [Rewards](Reporting-Api-Rewards-Endpoints) | [Partner Categories](Reporting-Api-PartnerCategories-Endpoints)
