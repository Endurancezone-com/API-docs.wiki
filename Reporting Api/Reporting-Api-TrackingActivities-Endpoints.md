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
| `user` | object | The member (only with `$expand=User`) | Only `id`, `email`, `firstName`, `lastName`, `isActive` are filled in |
| `reward` | object | The reward (only with `$expand=Reward`) | Only `id`, `title`, `brandName`, `brandId` are filled in |
| `cachedAt` | date-time | Time of your request | It is not a cache time; this data is read live |

## Examples

**The latest 2 activities**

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

**Clicks and views since the start of November**

```text
GET /odata/TrackingActivities?$filter=CreatedAt ge 2026-11-01T00:00:00Z and (Type eq 'click' or Type eq 'view')
```

**One member's activity for one reward, oldest first**

```text
GET /odata/TrackingActivities?$filter=UserId eq 501 and RewardId eq 77&$orderby=CreatedAt asc
```

**Include the member and reward names**

```text
GET /odata/TrackingActivities?$expand=User,Reward&$select=id,type,createdAt&$top=10
```

**Count only**

```text
GET /odata/TrackingActivities?$filter=Type eq 'click'&$count=true&$top=0
```

Response: `{ "@odata.count": 1234, "value": [] }`

**One activity by id**

```text
GET /odata/TrackingActivities(9002)
```

Returns the record directly (no `value` wrapper), with `user` and `reward` filled in when available.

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
