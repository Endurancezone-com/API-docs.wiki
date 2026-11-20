# Rewards End Points

A **reward** is an offer your members can claim: a discount, a freebie or a special deal. Each reward has a title, description, discount details, validity dates, terms, links and the brand that supplies it. Use this endpoint to show your reward catalogue in your own app or site, or to label reward ids in reports from [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints) and [Tracking Impressions](Reporting-Api-TrackingImpressions-Endpoints).

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/Rewards` | A page of your rewards |
| `GET` | `/odata/Rewards({id})` | One reward by id |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see **your own partner's** rewards. Another partner's reward id returns `404`.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes | Any field below, with all standard operators and functions (`contains`, `startswith`, `tolower`, dates, `and`/`or`/`not`) |
| `$orderby` | Yes | Any field, several allowed. Default is by `id`. |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`) |
| `$skip` | Yes | Standard offset paging |
| `$select` | Yes | Return only the fields you list, camelCase names |
| `$count=true` | Yes | Adds `@odata.count` of all matching rewards |
| `$expand` | See below | Adds linked information nested inside each reward |

### `$expand` names

Without `$expand`, a list response shows the linked lists as `[]` and `rewardBrand` / `rewardPartner` as `null` (a by-id response leaves them out). Add the ones you need, separated by commas:

| Name | Adds |
|---|---|
| `RewardBrand` | The brand (name, logo, contact, status) |
| `RewardPartner` | Your partner record |
| `RewardLocations` | Locations where the reward is available |
| `RewardMemberlevels` | Member levels that can claim it |
| `RewardRewardOrgUnit` | Org units it is limited to |
| `RewardRewardDiscountCountrys` | Countries where the discount applies (with names and codes) |

## Fields

| Field | Type | Description | Notes |
|---|---|---|---|
| `id` | number | Reward id | |
| `title` | text | Reward title | Same as `name` |
| `name` | text | Reward title | |
| `offerDescription` | text | Description of the offer | Same as `description` |
| `description` | text | Description | |
| `subTitleText` | text | Sub-heading | |
| `status` | text | Reward status, for example `Active` | |
| `isActive` | true/false | True when `status` is `Active` | |
| `isFeatured` | true/false | Featured reward | |
| `isHotOffer` | true/false | Hot offer | |
| `partnerHighlighted` | true/false | Highlighted by the partner | |
| `discountAmt` | number | Discount amount | |
| `discountCode` | text | Discount code | |
| `discountString` | text | Discount shown to members, for example "20% off" | |
| `howToClaim` | text | Claim instructions | |
| `rewardTerms` | text | Terms and conditions | |
| `rewardUrl`, `rewardUrlInstruction` | text | Claim link and its instruction | |
| `browseUrl`, `moreInfoUrl` | text | Other links | |
| `locationAll` | true/false | Available everywhere | |
| `locationsList`, `memberLevelList` | text | Comma-separated lists. Use the expands for proper lists. | |
| `minAvailLevel` | text | Lowest member level that can claim | |
| `sortOrder` | number | Display order | |
| `viewCount` | number | Times viewed | |
| `useOneTimeRewardCodes`, `useOneTimeQrRewardCodes` | true/false | Whether one-time codes are used | |
| `validFrom`, `validUntil` | date-time | Validity window | |
| `dateAdded`, `createdAt` | date-time | When the reward was added | Same value |
| `brandId`, `brandName` | number, text | The supplying brand | |
| `partnerId` | number | Your partner id | |
| `pointsCost`, `countryId`, `updatedAt` | | | Always `null` |

## Examples

**Active rewards, newest first** (with `$select=id,title,discountString,validUntil`, so only those four fields come back)

```text
curl "https://reporting.api.myezrewards.com/odata/Rewards?$filter=IsActive eq true&$orderby=DateAdded desc&$top=2&$select=id,title,discountString,validUntil" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 1002, "title": "Half Price Cinema", "discountString": "50% off", "validUntil": "2027-03-31T00:00:00Z" },
    { "id": 1001, "title": "Free Coffee", "discountString": "Free", "validUntil": null }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Rewards?$skip=2&$top=2&$select=id,title,discountString,validUntil&$filter=IsActive%20eq%20true&$orderby=DateAdded%20desc"
}
```

**One page of rewards (complete, no `$select`, no `$expand`)**

```text
GET /odata/Rewards?$top=1
```

```json
{
  "value": [
    {
      "id": 1001,
      "name": "Free Coffee",
      "description": "Show your card for a free coffee.",
      "pointsCost": null,
      "isActive": true,
      "createdAt": "2026-01-10T09:00:00Z",
      "updatedAt": null,
      "partnerId": 123,
      "brandId": 301,
      "countryId": null,
      "status": "Active",
      "brandName": "Alpha Brand",
      "subTitleText": "Any size",
      "discountAmt": 0,
      "discountCode": "COFFEE",
      "discountString": "Free",
      "howToClaim": "Show your membership card at the till.",
      "isFeatured": true,
      "isHotOffer": false,
      "browseUrl": "https://rewards.example.com/coffee",
      "locationAll": true,
      "locationsList": null,
      "memberLevelList": "Gold,Silver",
      "offerDescription": "Show your card for a free coffee.",
      "partnerHighlighted": false,
      "dateAdded": "2026-01-10T09:00:00Z",
      "rewardTerms": "One per member per day.",
      "rewardUrl": "https://rewards.example.com/coffee/claim",
      "rewardUrlInstruction": "Open the link and show the code.",
      "sortOrder": 1,
      "title": "Free Coffee",
      "useOneTimeRewardCodes": false,
      "useOneTimeQrRewardCodes": false,
      "viewCount": 250,
      "minAvailLevel": "Silver",
      "moreInfoUrl": "https://rewards.example.com/coffee/info",
      "validFrom": "2026-01-10T00:00:00Z",
      "validUntil": null,
      "rewardRewardOrgUnit": [],
      "rewardMemberlevels": [],
      "rewardLocations": [],
      "rewardRewardDiscountCountrys": [],
      "rewardBrand": null,
      "rewardPartner": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Rewards?$skip=1&$top=1"
}
```

**Rewards with every linked item (complete, `$expand` of all six names)**

```text
GET /odata/Rewards?$top=1&$expand=RewardBrand,RewardPartner,RewardLocations,RewardMemberlevels,RewardRewardOrgUnit,RewardRewardDiscountCountrys
```

```json
{
  "value": [
    {
      "id": 1001,
      "name": "Free Coffee",
      "description": "Show your card for a free coffee.",
      "pointsCost": null,
      "isActive": true,
      "createdAt": "2026-01-10T09:00:00Z",
      "updatedAt": null,
      "partnerId": 123,
      "brandId": 301,
      "countryId": null,
      "status": "Active",
      "brandName": "Alpha Brand",
      "subTitleText": "Any size",
      "discountAmt": 0,
      "discountCode": "COFFEE",
      "discountString": "Free",
      "howToClaim": "Show your membership card at the till.",
      "isFeatured": true,
      "isHotOffer": false,
      "browseUrl": "https://rewards.example.com/coffee",
      "locationAll": false,
      "locationsList": "Main Street Cafe",
      "memberLevelList": "Gold,Silver",
      "offerDescription": "Show your card for a free coffee.",
      "partnerHighlighted": false,
      "dateAdded": "2026-01-10T09:00:00Z",
      "rewardTerms": "One per member per day.",
      "rewardUrl": "https://rewards.example.com/coffee/claim",
      "rewardUrlInstruction": "Open the link and show the code.",
      "sortOrder": 1,
      "title": "Free Coffee",
      "useOneTimeRewardCodes": false,
      "useOneTimeQrRewardCodes": false,
      "viewCount": 250,
      "minAvailLevel": "Silver",
      "moreInfoUrl": "https://rewards.example.com/coffee/info",
      "validFrom": "2026-01-10T00:00:00Z",
      "validUntil": null,
      "rewardRewardOrgUnit": [
        { "id": 11, "userId": null, "orgUnitId": 5, "createdAt": null, "name": "North Region" }
      ],
      "rewardMemberlevels": [
        { "id": 21, "level": "Gold", "rewardId": 1001, "status": "Active" }
      ],
      "rewardLocations": [
        { "id": 31, "location": "Main Street Cafe", "status": "Active" }
      ],
      "rewardRewardDiscountCountrys": [
        { "id": 41, "rewardId": 1001, "countryId": 826, "countryName": "United Kingdom", "countryCode": "GB", "createdAt": null }
      ],
      "rewardBrand": {
        "id": 301,
        "name": "Alpha Brand",
        "contactName": "Pat Jones",
        "logoUrl": "https://example.com/alpha.png",
        "contactEmail": "pat@example.com",
        "status": "Active"
      },
      "rewardPartner": {
        "id": 123,
        "name": "Your Organisation",
        "description": "(c) Your Organisation",
        "logoUrl": "https://example.com/logo.png",
        "websiteUrl": "https://rewards.example.com",
        "isActive": true,
        "createdAt": null,
        "updatedAt": null,
        "categoryId": null,
        "rewardRewards": []
      }
    }
  ]
}
```

Each linked list is `[]` when the reward has none of that kind, and `rewardBrand` / `rewardPartner` are `null` when there is none.

**Search by title (ignoring case)**

```text
GET /odata/Rewards?$filter=contains(tolower(Title),'discount')
```

**Featured rewards valid on a date**

```text
GET /odata/Rewards?$filter=IsFeatured eq true and ValidFrom le 2026-11-20T00:00:00Z and ValidUntil ge 2026-11-20T00:00:00Z
```

**Rewards with brand and locations**

```text
GET /odata/Rewards?$expand=RewardBrand,RewardLocations&$top=10
```

**One reward by id (complete, no `$expand`)**

```text
GET /odata/Rewards(1001)
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Rewards/$entity",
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
  "LocationAll": false,
  "LocationsList": "Main Street Cafe",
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
```

The linked lists, `RewardBrand` and `RewardPartner` are only included on a by-id call when you ask for them with `$expand`.

**One reward by id with everything (complete, all six `$expand` names)**

```text
GET /odata/Rewards(1001)?$expand=RewardBrand,RewardPartner,RewardLocations,RewardMemberlevels,RewardRewardOrgUnit,RewardRewardDiscountCountrys
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Rewards(RewardBrand(),RewardPartner(),RewardLocations(),RewardMemberlevels(),RewardRewardOrgUnit(),RewardRewardDiscountCountrys())/$entity",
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
  "LocationAll": false,
  "LocationsList": "Main Street Cafe",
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
  "ValidUntil": null,
  "RewardRewardOrgUnit": [
    { "Id": 11, "UserId": null, "OrgUnitId": 5, "CreatedAt": null, "Name": "North Region" }
  ],
  "RewardMemberlevels": [
    { "Id": 21, "Level": "Gold", "RewardId": 1001, "Status": "Active" }
  ],
  "RewardLocations": [
    { "Id": 31, "Location": "Main Street Cafe", "Status": "Active" }
  ],
  "RewardRewardDiscountCountrys": [
    { "Id": 41, "RewardId": 1001, "CountryId": 826, "CountryName": "United Kingdom", "CountryCode": "GB", "CreatedAt": null }
  ],
  "RewardBrand": {
    "Id": 301,
    "Name": "Alpha Brand",
    "ContactName": "Pat Jones",
    "LogoUrl": "https://example.com/alpha.png",
    "ContactEmail": "pat@example.com",
    "Status": "Active"
  },
  "RewardPartner": {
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
}
```

The by-id call uses the standard OData response format, so the response includes `@odata.context` and property names begin with a capital letter (as in the two by-id examples above). The list call uses lower-case first letters.

## Paging

If there are more than `$top` results, the response includes `@odata.nextLink` (it keeps your filter, sort, select and expand). Follow it until it is no longer returned. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses).

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found or not yours | Empty |

## Notes and gotchas

- Rewards are read live. Linked data fetched with `$expand` is held for up to 30 minutes, so a brand or location change can take that long to appear.
- `contains()` is case-sensitive; use `tolower()` to ignore case.
- Write dates in full ISO 8601 form, for example `2026-11-20T00:00:00Z`.
- `title`/`name`, `offerDescription`/`description` and `dateAdded`/`createdAt` are duplicates; use whichever you prefer.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Reward Brands](Reporting-Api-RewardBrands-Endpoints) | [Reward Countries](Reporting-Api-RewardCountries-Endpoints) | [Partner Categories](Reporting-Api-PartnerCategories-Endpoints)
