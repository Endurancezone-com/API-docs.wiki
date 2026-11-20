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

Without `$expand`, the linked lists are empty and `rewardBrand` / `rewardPartner` are `null`. Add the ones you need, separated by commas:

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

**Active rewards, newest first**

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

**One reward with everything**

```text
GET /odata/Rewards(1001)?$expand=RewardBrand,RewardPartner,RewardLocations,RewardMemberlevels,RewardRewardOrgUnit,RewardRewardDiscountCountrys
```

The by-id call uses the standard OData response format, so the response may include `@odata.context` and property names may begin with a capital letter. Match property names without regard to capitalisation.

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
