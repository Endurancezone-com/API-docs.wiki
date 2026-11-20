# Tracking Activities End Points

A **tracking activity** is one thing a member did, for example clicking a reward tile. Each action is one record with the time it happened, the member (`userId`), the reward (`rewardId`) and the kind of action (`type`). Use this endpoint to see what members are engaging with, to count clicks per reward, or to export activity into your own reports.

This data is built for very large volumes. The trade-off is that the filters it accepts are limited (see [Query options](#query-options)). Anything outside the supported filters returns a clear `400` message rather than being silently ignored.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/TrackingActivities` | A page of activities, newest first by default |
| `GET` | `/odata/TrackingActivities({id})` | One activity by its id (with its user and reward details filled in) |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see activities that belong to **your partner**; the partner comes from your token, never from the request.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes, limited | Predicates joined with `and`: `CreatedAt` with `gt`, `ge`, `lt`, `le`; `UserId eq <number>`; `RewardId eq <number>`; `Type eq 'text'`. `or` is allowed **only** between `Type eq` predicates, and `Type in ('a','b')` also works. |
| `$orderby` | Yes, one property | `CreatedAt` (default, descending), `UserId`, `RewardId` or `Type`. Add `asc` or `desc`. |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`). |
| `$skip` | Yes | Any value works, but large values are slow because the API has to walk forward to that position. Following `@odata.nextLink` (a `searchAfter` token) is much faster (see [Paging](#paging)). |
| `$select` | Yes | Returns only the properties you list, with camelCase names. |
| `$expand` | `User`, `Reward` | Adds the linked user and/or reward, nested inside each record. |
| `$count=true` | Yes | Adds `@odata.count`. Only returned on requests that do not use `searchAfter`, so on your first page but not on pages reached through `@odata.nextLink`. |

Things to know about the filters:

- `gt` behaves like `ge`, and `lt` like `le`. Both ends of a date range are **inclusive**.
- `Type` matches the exact text, including capital letters.
- Write dates in ISO 8601, for example `2024-01-01T00:00:00Z`.
- Put the property on the left: `CreatedAt gt 2024-01-01T00:00:00Z`, not the other way round.

## Fields

| Field | Type | Description | Notes |
|---|---|---|---|
| `id` | number | Activity id | |
| `createdAt` | date-time | When the action happened | |
| `type` | text | Kind of action, for example `click` | Empty text if missing |
| `userId` | number | The member | `0` if missing |
| `rewardId` | number | The reward involved | `0` if missing |
| `user` | object | The member. `null` unless you use `$expand=User` (always filled on the by-id call) | A full member object, but only `id`, `email`, `firstName`, `lastName`, `isActive` are filled in; its other fields are `null` |
| `reward` | object | The reward. `null` unless you use `$expand=Reward` (always filled on the by-id call) | A full reward object, but only `id`, `title`, `brandName`, `brandId` are filled in; its other fields are `null` |
| `cachedAt` | date-time | Time of your request | It is not a cache time; this data is read live |

## Examples

**The latest 2 activities** (complete, no `$select`)

```text
curl "https://reporting.api.myezrewards.com/odata/TrackingActivities?$top=2" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 9002, "createdAt": "2026-11-18T10:15:00Z", "type": "click", "userId": 501, "rewardId": 77, "user": null, "reward": null, "cachedAt": "2026-11-20T09:00:00Z" },
    { "id": 9001, "createdAt": "2026-11-18T10:14:00Z", "type": "view", "userId": 502, "rewardId": 78, "user": null, "reward": null, "cachedAt": "2026-11-20T09:00:00Z" }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingActivities?$top=2&searchAfter=..."
}
```

**With the member and reward (complete, `$expand=User,Reward`, no `$select`)**

```text
GET /odata/TrackingActivities?$expand=User,Reward&$top=1
```

```json
{
  "value": [
    {
      "id": 9002,
      "userId": 501,
      "rewardId": 77,
      "createdAt": "2026-11-18T10:15:00Z",
      "user": {
        "id": 501,
        "email": "alex@example.com",
        "firstName": "Alex",
        "lastName": "Example",
        "isActive": true,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": null,
        "dateJoined": null,
        "dateRenewed": null,
        "countryName": null,
        "renewalDate": null,
        "dateCancelled": null,
        "status": null,
        "memberLevel": null,
        "cancelMethod": null,
        "accountsUsersOrgUnits": null,
        "cachedAt": null
      },
      "reward": {
        "id": 77,
        "name": null,
        "description": null,
        "pointsCost": null,
        "isActive": null,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": null,
        "brandId": 301,
        "countryId": null,
        "status": null,
        "brandName": "Alpha Brand",
        "subTitleText": null,
        "discountAmt": null,
        "discountCode": null,
        "discountString": null,
        "howToClaim": null,
        "isFeatured": null,
        "isHotOffer": null,
        "browseUrl": null,
        "locationAll": null,
        "locationsList": null,
        "memberLevelList": null,
        "offerDescription": null,
        "partnerHighlighted": null,
        "dateAdded": null,
        "rewardTerms": null,
        "rewardUrl": null,
        "rewardUrlInstruction": null,
        "sortOrder": null,
        "title": "Free Coffee",
        "useOneTimeRewardCodes": null,
        "useOneTimeQrRewardCodes": null,
        "viewCount": null,
        "minAvailLevel": null,
        "moreInfoUrl": null,
        "validFrom": null,
        "validUntil": null,
        "rewardRewardOrgUnit": null,
        "rewardMemberlevels": null,
        "rewardLocations": null,
        "rewardRewardDiscountCountrys": null,
        "rewardBrand": null,
        "rewardPartner": null
      },
      "type": "click",
      "cachedAt": "2026-11-20T09:00:00Z"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingActivities?$top=1&$expand=User,Reward&searchAfter=..."
}
```

The expanded `user` and `reward` objects carry every field of a member and of a reward, but only a few are filled in: `user` has `id`, `email`, `firstName`, `lastName` and `isActive`; `reward` has `id`, `title`, `brandName` and `brandId`. The rest are `null`. If the member or reward is not available, `user` or `reward` is `null`.

**Clicks and views since the start of November**

```text
GET /odata/TrackingActivities?$filter=CreatedAt ge 2026-11-01T00:00:00Z and (Type eq 'click' or Type eq 'view')
```

**One member's activity for one reward, oldest first**

```text
GET /odata/TrackingActivities?$filter=UserId eq 501 and RewardId eq 77&$orderby=CreatedAt asc
```

**Include the member and reward names** (with `$select=id,type,createdAt`, so the record has only those fields plus the expanded objects)

```text
GET /odata/TrackingActivities?$expand=User,Reward&$select=id,type,createdAt&$top=10
```


With `$expand=User,Reward&$select=id,type,createdAt`, the response has only the selected fields plus the expanded objects (each expanded object is complete, as shown above):

```json
{
  "value": [
    {
      "id": 9002,
      "type": "click",
      "createdAt": "2026-11-18T10:15:00Z",
      "user": { "id": 501, "email": "alex@example.com", "firstName": "Alex", "lastName": "Example", "isActive": true, "createdAt": null, "updatedAt": null, "partnerId": null, "dateJoined": null, "dateRenewed": null, "countryName": null, "renewalDate": null, "dateCancelled": null, "status": null, "memberLevel": null, "cancelMethod": null, "accountsUsersOrgUnits": null, "cachedAt": null },
      "reward": { "id": 77, "name": null, "description": null, "pointsCost": null, "isActive": null, "createdAt": null, "updatedAt": null, "partnerId": null, "brandId": 301, "countryId": null, "status": null, "brandName": "Alpha Brand", "subTitleText": null, "discountAmt": null, "discountCode": null, "discountString": null, "howToClaim": null, "isFeatured": null, "isHotOffer": null, "browseUrl": null, "locationAll": null, "locationsList": null, "memberLevelList": null, "offerDescription": null, "partnerHighlighted": null, "dateAdded": null, "rewardTerms": null, "rewardUrl": null, "rewardUrlInstruction": null, "sortOrder": null, "title": "Free Coffee", "useOneTimeRewardCodes": null, "useOneTimeQrRewardCodes": null, "viewCount": null, "minAvailLevel": null, "moreInfoUrl": null, "validFrom": null, "validUntil": null, "rewardRewardOrgUnit": null, "rewardMemberlevels": null, "rewardLocations": null, "rewardRewardDiscountCountrys": null, "rewardBrand": null, "rewardPartner": null }
    }
  ]
}
```

**Count only**

```text
GET /odata/TrackingActivities?$filter=Type eq 'click'&$count=true&$top=0
```

Response: `{ "@odata.count": 1234, "value": [] }`

**One activity by id (complete)**

```text
GET /odata/TrackingActivities(9002)
```

```json
{
  "id": 9002,
  "userId": 501,
  "rewardId": 77,
  "createdAt": "2026-11-18T10:15:00Z",
  "user": {
    "id": 501,
    "email": "alex@example.com",
    "firstName": "Alex",
    "lastName": "Example",
    "isActive": true,
    "createdAt": null,
    "updatedAt": null,
    "partnerId": null,
    "dateJoined": null,
    "dateRenewed": null,
    "countryName": null,
    "renewalDate": null,
    "dateCancelled": null,
    "status": null,
    "memberLevel": null,
    "cancelMethod": null,
    "accountsUsersOrgUnits": null,
    "cachedAt": null
  },
  "reward": {
    "id": 77,
    "name": null,
    "description": null,
    "pointsCost": null,
    "isActive": null,
    "createdAt": null,
    "updatedAt": null,
    "partnerId": null,
    "brandId": 301,
    "countryId": null,
    "status": null,
    "brandName": "Alpha Brand",
    "subTitleText": null,
    "discountAmt": null,
    "discountCode": null,
    "discountString": null,
    "howToClaim": null,
    "isFeatured": null,
    "isHotOffer": null,
    "browseUrl": null,
    "locationAll": null,
    "locationsList": null,
    "memberLevelList": null,
    "offerDescription": null,
    "partnerHighlighted": null,
    "dateAdded": null,
    "rewardTerms": null,
    "rewardUrl": null,
    "rewardUrlInstruction": null,
    "sortOrder": null,
    "title": "Free Coffee",
    "useOneTimeRewardCodes": null,
    "useOneTimeQrRewardCodes": null,
    "viewCount": null,
    "minAvailLevel": null,
    "moreInfoUrl": null,
    "validFrom": null,
    "validUntil": null,
    "rewardRewardOrgUnit": null,
    "rewardMemberlevels": null,
    "rewardLocations": null,
    "rewardRewardDiscountCountrys": null,
    "rewardBrand": null,
    "rewardPartner": null
  },
  "type": "click",
  "cachedAt": "2026-11-20T09:00:00Z"
}
```

The by-id response is the record directly (no `value` wrapper), with `user` and `reward` filled in when available (otherwise `null`). Property names are lower camel case, as on the list.

## Paging

Each response holds up to `$top` records. If there are more, the response includes `@odata.nextLink`. **Follow that link exactly as given** until it no longer appears. The link carries a `searchAfter` token that marks where the previous page ended. Do not edit or build the token yourself. (You can still jump with `$skip` up to 10,000, but following the link is simpler and works for any depth.) You may also send the token in an `X-Search-After` header. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses) for a worked loop.

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Unsupported or invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` with the list of supported options |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found or not yours | Empty |
| `500` | Server problem | `{"error":"Failed to fetch tracking activities","message":"..."}` |

## Notes and gotchas

- The by-id form always includes the user and reward details; the list form only when you `$expand`.
- Data is read live, not cached for 30 minutes.
- `$select` names are not case-sensitive, but an unknown name returns `400`.
- To count activity per reward, filter by `RewardId` with `$count=true&$top=0`.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [OData Examples](Reporting-Api-OData-Examples)
- [Tracking Logins](Reporting-Api-TrackingLogins-Endpoints) | [Tracking Impressions](Reporting-Api-TrackingImpressions-Endpoints) | [Users](Reporting-Api-Users-Endpoints)
