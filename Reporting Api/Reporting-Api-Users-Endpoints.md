# Users End Points

A **user** is a member of your loyalty programme. This endpoint returns your members with their status, key dates (joined, renewed, cancelled, renewal due), country and member level. Use it to keep your own records in sync, to build member lists, or as the base for churn analysis.

Every field can be used in `$filter` and `$orderby`, with the full OData language. For a bulk export of members who have logged in, see [Users Elastic](Reporting-Api-UsersElastic-Endpoints). For ready-made totals see [User Analytics](Reporting-Api-User-Analytics-Endpoints).

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/odata/Users` | A page of your members |
| `GET` | `/odata/Users({id})` | One member by id, including their org units |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). You only ever see **your own partner's members**. Asking for another partner's member id returns `404`.

## Query options

| Option | Supported | Notes |
|---|---|---|
| `$filter` | Yes | Any field below, with all standard operators and functions (`contains`, `startswith`, `endswith`, `tolower`, dates, `and`/`or`/`not`) |
| `$orderby` | Yes | Any field, several allowed. Default is by `id`. |
| `$top` | Yes | Default 1000, maximum 1000 (more returns `400`) |
| `$skip` | Yes | Standard offset paging |
| `$select` | Yes | Returns only the properties you list, camelCase names |
| `$expand` | `AccountsUsersOrgUnits` | Adds each member's org units (an empty list if they have none) |
| `$count=true` | Yes | Adds `@odata.count` of all matching members |

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | number | Member id |
| `email` | text | Email address |
| `firstName`, `lastName` | text | Name |
| `isActive` | true/false | Whether the member is active |
| `status` | text | Account status, for example `active` |
| `memberLevel` | text | Tier or level |
| `countryName` | text | Country |
| `dateJoined` | date-time | When they joined |
| `dateRenewed` | date-time | When they last renewed |
| `renewalDate` | date-time | When they are next due to renew |
| `dateCancelled` | date-time | When they cancelled, if they did |
| `cancelMethod` | text | How they cancelled |
| `createdAt`, `updatedAt` | date-time | Record timestamps |
| `partnerId` | number | Your partner id |
| `accountsUsersOrgUnits` | list | Org units (only with `$expand`, or on the by-id call) |
| `cachedAt` | date-time | Only set on the by-id call: when the record was cached |

Dates that do not apply (for example `dateCancelled` for an active member) are `null`.

## Examples

**The first 2 members**

```text
curl "https://reporting.api.myezrewards.com/odata/Users?$top=2&$select=id,email,status" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "value": [
    { "id": 501, "email": "alex@example.com", "status": "active" },
    { "id": 502, "email": "sam@example.com", "status": "cancelled" }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=2&$top=2&$select=id,email,status"
}
```

**Active Gold members who joined this year**

```text
GET /odata/Users?$filter=IsActive eq true and MemberLevel eq 'Gold' and DateJoined ge 2026-01-01T00:00:00Z
```

**Find a member by email**

```text
GET /odata/Users?$filter=tolower(Email) eq 'alex@example.com'
```

**Members due to renew in the next 30 days**

```text
GET /odata/Users?$filter=RenewalDate ge 2026-11-20T00:00:00Z and RenewalDate le 2026-12-20T00:00:00Z&$orderby=RenewalDate asc
```

**With org units**

```text
GET /odata/Users?$expand=AccountsUsersOrgUnits&$top=10
```

**How many cancelled members?**

```text
GET /odata/Users?$filter=DateCancelled ne null&$count=true&$top=0
```

**One member**

```text
GET /odata/Users(501)
```

The by-id response is the member object directly (no `value` wrapper) and always includes `accountsUsersOrgUnits`. Because this route uses the standard OData formatter, property names may appear with capital first letters and the response may include `@odata.context`. Match property names without regard to capitalisation.

## Paging

Follow `@odata.nextLink` until it is no longer returned, or use `$skip` and `$top` yourself. See [OData Examples](Reporting-Api-OData-Examples#reading-paging-responses).

## Errors

| Status | When | Body |
|---|---|---|
| `400` | Invalid `$filter`, `$orderby` or `$select` (for example a field that does not exist); `$top` above 1000 | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `404` | By-id: no such member for your partner | Empty |

## Notes and gotchas

- The list is read live. Only the by-id call caches (the member and their org units for 30 minutes), which is why `cachedAt` is only set there.
- `contains()` is case-sensitive; wrap the field in `tolower()` to ignore case.
- To export a large number of members, page with `$top=1000`, or use [Users Elastic](Reporting-Api-UsersElastic-Endpoints).

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Field Query Guide](Reporting-Api-Field-Query-Guide)
- [User Analytics](Reporting-Api-User-Analytics-Endpoints) | [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide)
- [Partner Filtering](Reporting-Api-Partner-Filtering)
