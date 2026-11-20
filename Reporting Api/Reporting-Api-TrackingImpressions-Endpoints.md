# Tracking Impressions End Points

An **impression** is one time a reward was shown to a member. Each impression is one record with the reward (`rewardId`), the member (`userId`) and the time (`createdAt`). Use it to see how often each reward is being displayed, so you can compare views with clicks from [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints).

Unlike activities and logins, every field can be used in `$filter` and `$orderby`, with the full OData language.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/TrackingImpressions` | A page of impressions, oldest id first by default |
| `GET` | `/odata/TrackingImpressions({id})` | One impression by id |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see impressions made by **your partner's members**; the partner is worked out from the member, using your token.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes | Any of `id`, `userId`, `rewardId`, `createdAt` with the usual operators (`eq`, `ne`, `gt`, `ge`, `lt`, `le`, `and`, `or`, `not`) |
| `$orderby` | Yes | Any field, several allowed, for example `CreatedAt desc` |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`) |
| `$skip` | Yes | Standard offset paging |
| `$select` | Yes | Returns only the properties you list, camelCase names |
| `$expand` | `User` | Adds the member. `User($expand=AccountsUsersOrgUnits)` also adds their org units. `Reward` is accepted but is **not filled in** (it stays `null`). |
| `$count=true` | Yes | Adds `@odata.count` of all matching impressions |

Do not filter or sort on `cachedAt`; it is not stored data.

## Fields

| Field | Type | Description | Notes |
|---|---|---|---|
| `id` | number | Impression id | |
| `userId` | text | The member's id | **A string**, not a number: write `UserId eq '501'` |
| `rewardId` | number | The reward that was shown | |
| `createdAt` | date-time | When it was shown | |
| `user` | object | The member. `null` unless you use `$expand=User` | A complete member object (see [Users](Reporting-Api-Users-Endpoints)) |
| `reward` | object | Always `null` | Look the reward up with [Rewards](Reporting-Api-Rewards-Endpoints) using `rewardId` |
| `cachedAt` | date-time | Timestamp of the current 30-minute window | `null` on the by-id call |

## Examples

**First 2 impressions** (complete, no `$select`)

```text
curl "https://reporting.api.myezrewards.com/odata/TrackingImpressions?$top=2" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 1, "userId": "501", "rewardId": 77, "createdAt": "2026-11-10T09:00:00Z", "user": null, "reward": null, "cachedAt": "2026-11-20T09:00:00Z" },
    { "id": 2, "userId": "502", "rewardId": 78, "createdAt": "2026-11-10T09:01:00Z", "user": null, "reward": null, "cachedAt": "2026-11-20T09:00:00Z" }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingImpressions?$skip=2&$top=2"
}
```

**How many times was reward 77 shown?**

```text
GET /odata/TrackingImpressions?$filter=RewardId eq 77&$count=true&$top=0
```

Response: `{ "@odata.count": 310, "value": [] }`

**Impressions in a date range**

```text
GET /odata/TrackingImpressions?$filter=CreatedAt ge 2026-11-01T00:00:00Z and CreatedAt lt 2026-12-01T00:00:00Z&$orderby=CreatedAt desc
```

**With the member (complete, `$expand=User`, no `$select`)**

```text
GET /odata/TrackingImpressions?$expand=User&$top=1
```

```json
{
  "value": [
    {
      "id": 1,
      "userId": "501",
      "rewardId": 77,
      "createdAt": "2026-11-10T09:00:00Z",
      "user": {
        "id": 501,
        "email": "alex@example.com",
        "firstName": "Alex",
        "lastName": "Example",
        "isActive": true,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": 123,
        "dateJoined": "2025-03-14T10:00:00Z",
        "dateRenewed": "2026-03-14T10:00:00Z",
        "countryName": "United Kingdom",
        "renewalDate": "2027-03-14T10:00:00Z",
        "dateCancelled": null,
        "status": "active",
        "memberLevel": "Gold",
        "cancelMethod": null,
        "accountsUsersOrgUnits": [
          { "id": 71, "userId": 501, "orgUnitId": 5, "createdAt": null, "name": "North Region" }
        ],
        "cachedAt": null
      },
      "reward": null,
      "cachedAt": "2026-11-20T09:00:00Z"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingImpressions?$skip=1&$top=1&$expand=User"
}
```

The member object is complete. A member with no org units has `"accountsUsersOrgUnits": []`. `reward` is always `null`.

**Include the member's org units**

```text
GET /odata/TrackingImpressions?$expand=User($expand=AccountsUsersOrgUnits)&$top=5
```

**One impression (complete)**

```text
GET /odata/TrackingImpressions(1)
```

The by-id call uses the standard OData response format, so it includes `@odata.context` and property names begin with a capital letter. `cachedAt` is `null` here, and `User` and `Reward` are only included if you ask for them with `$expand`.

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#TrackingImpressions/$entity",
  "Id": 1,
  "UserId": "501",
  "RewardId": 77,
  "CreatedAt": "2026-11-10T09:00:00Z",
  "CachedAt": null
}
```

## Paging

Add `$skip` and `$top` yourself, or follow `@odata.nextLink` until it is no longer returned. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses).

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found or not yours | Empty |

## Notes and gotchas

- `userId` is text on this endpoint but a number on activities and logins.
- Only the 30-minute `cachedAt` timestamp is cached; the data itself is read live each time.
- Impressions without a member are never returned.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints) | [Rewards](Reporting-Api-Rewards-Endpoints)
