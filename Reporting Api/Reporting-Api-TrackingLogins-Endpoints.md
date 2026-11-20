# Tracking Logins End Points

A **tracking login** is one time a member logged in. Each login is one record with the time (`loginTime`) and the member (`userId`). Use this endpoint to measure how active your members are, to find who has not logged in recently, or to export login history for reporting.

Like activities, logins are built for speed with very large volumes, so the filters it accepts are limited (see [Query options](#query-options)).

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/TrackingLogins` | A page of logins, newest first by default |
| `GET` | `/odata/TrackingLogins({id})` | One login by id (with the member's details when available) |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only see logins by **your partner's members**; the partner comes from your token. Logins are matched to your partner through the member who logged in.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes, limited | Predicates joined with `and`: `LoginTime` with `gt`, `ge`, `lt`, `le`; `UserId eq <number>`. Nothing else (no `or`, no `contains`). |
| `$orderby` | Yes, one property | `LoginTime` (default, descending) or `UserId`, with `asc` or `desc`. |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`). |
| `$skip` | Yes | Any value works, but large values are slow. Following the `searchAfter` token in `@odata.nextLink` is much faster. |
| `$select` | Yes | Returns only the properties you list, camelCase names. |
| `$expand` | `User` | Adds the member's basic details to each login. |
| `$count=true` | Yes | Adds `@odata.count` (not on pages reached through `searchAfter`). |

- `gt` behaves like `ge` and `lt` like `le`: both ends of a date range are **inclusive**.
- Write dates in ISO 8601, for example `2024-01-01T00:00:00Z`.

## Fields

| Field | Type | Description | Notes |
|---|---|---|---|
| `id` | number | Login id | |
| `loginTime` | date-time | When the member logged in | |
| `userId` | number | The member | |
| `user` | object | The member. `null` unless you use `$expand=User` (always filled on the by-id call when available) | A full member object, but only `id`, `email`, `firstName`, `lastName`, `isActive` are filled in; its other fields are `null` |
| `cachedAt` | date-time | Time of your request | Not a cache time; the data is read live |

## Examples

**The 3 most recent logins** (complete, no `$select`)

```text
curl "https://reporting.api.myezrewards.com/odata/TrackingLogins?$top=3" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 5003, "userId": 501, "loginTime": "2026-11-19T08:30:00Z", "user": null, "cachedAt": "2026-11-20T09:00:00Z" },
    { "id": 5002, "userId": 502, "loginTime": "2026-11-19T08:10:00Z", "user": null, "cachedAt": "2026-11-20T09:00:00Z" },
    { "id": 5001, "userId": 501, "loginTime": "2026-11-18T19:45:00Z", "user": null, "cachedAt": "2026-11-20T09:00:00Z" }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingLogins?$top=3&searchAfter=..."
}
```

**All logins in October**

```text
GET /odata/TrackingLogins?$filter=LoginTime ge 2026-10-01T00:00:00Z and LoginTime le 2026-10-31T23:59:59Z
```

**A member's latest login**

```text
GET /odata/TrackingLogins?$filter=UserId eq 501&$orderby=LoginTime desc&$top=1
```

**Logins with member details (complete, `$expand=User`, no `$select`)**

```text
GET /odata/TrackingLogins?$expand=User&$top=1
```

```json
{
  "value": [
    {
      "id": 5003,
      "userId": 501,
      "loginTime": "2026-11-19T08:30:00Z",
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
      "cachedAt": "2026-11-20T09:00:00Z"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingLogins?$top=1&$expand=User&searchAfter=..."
}
```

The expanded `user` object carries every field of a member, but only `id`, `email`, `firstName`, `lastName` and `isActive` are filled in; its other fields are `null`. If the member is not available, `user` is `null`.


**How many logins in a month (count only)**

```text
GET /odata/TrackingLogins?$filter=LoginTime ge 2026-10-01T00:00:00Z and LoginTime le 2026-10-31T23:59:59Z&$count=true&$top=0
```

Response: `{ "@odata.count": 842, "value": [] }`

**One login by id (complete)**

```text
GET /odata/TrackingLogins(5003)
```

```json
{
  "id": 5003,
  "userId": 501,
  "loginTime": "2026-11-19T08:30:00Z",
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
  "cachedAt": "2026-11-20T09:00:00Z"
}
```

The by-id response is the record directly (no `value` wrapper), with `user` filled in when available (otherwise `null`). Property names are lower camel case, as on the list.

## Paging

If there are more results, the response includes `@odata.nextLink`. **Follow it exactly as given** until it disappears. The link carries a `searchAfter` token marking where the last page ended; do not edit or build it yourself. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses) for a worked loop.

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Unsupported or invalid `$filter`, `$orderby` or `$select`; `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` listing what is supported |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: not found or not yours | Empty |
| `500` | Server problem | `{"error":"Failed to fetch tracking logins","message":"..."}` |

## Notes and gotchas

- Logins are read live, not cached for 30 minutes.
- To find members who have **not** logged in recently, use [Users Elastic](Reporting-Api-UsersElastic-Endpoints) or compare this list with your member list.
- The by-id form always includes the member's details when available.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints) | [Users](Reporting-Api-Users-Endpoints)
- [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide)
