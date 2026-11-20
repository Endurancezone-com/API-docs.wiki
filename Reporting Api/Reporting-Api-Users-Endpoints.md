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
| `createdAt`, `updatedAt` | date-time | Always `null` |
| `partnerId` | number | Your partner id |
| `accountsUsersOrgUnits` | list | Org units. `[]` unless you use `$expand=AccountsUsersOrgUnits`, which fills it in. Each item has `id`, `userId`, `orgUnitId`, `createdAt` (always `null`) and `name` |
| `cachedAt` | date-time | Only set on the by-id call (when the record was cached); `null` on lists |

Dates that do not apply (for example `dateCancelled` for an active member) are `null`.

## Examples

**The first 2 members** (with `$select=id,email,status`, so only those three fields come back)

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

**A page of members (complete, no `$select`)**

```text
GET /odata/Users?$top=2
```

```json
{
  "value": [
    {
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
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    },
    {
      "id": 502,
      "email": "sam@example.com",
      "firstName": "Sam",
      "lastName": "Sample",
      "isActive": false,
      "createdAt": null,
      "updatedAt": null,
      "partnerId": 123,
      "dateJoined": "2024-06-01T08:30:00Z",
      "dateRenewed": null,
      "countryName": "Brazil",
      "renewalDate": "2025-06-01T08:30:00Z",
      "dateCancelled": "2025-07-15T12:00:00Z",
      "status": "cancelled",
      "memberLevel": "Silver",
      "cancelMethod": "member",
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=2&$top=2"
}
```

`accountsUsersOrgUnits` is an empty list (`[]`) unless you add `$expand=AccountsUsersOrgUnits`, and `cachedAt` is `null` on list calls.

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

**With org units (complete, `$expand=AccountsUsersOrgUnits`)**

```text
GET /odata/Users?$expand=AccountsUsersOrgUnits&$top=1
```

```json
{
  "value": [
    {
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
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=1&$top=1&$expand=AccountsUsersOrgUnits"
}
```

A member with no org units gets `"accountsUsersOrgUnits": []`.


**How many cancelled members?**

```text
GET /odata/Users?$filter=DateCancelled ne null&$count=true&$top=0
```

**One member (complete, no `$expand`)**

```text
GET /odata/Users(501)
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Users/$entity",
  "Id": 501,
  "Email": "alex@example.com",
  "FirstName": "Alex",
  "LastName": "Example",
  "IsActive": true,
  "CreatedAt": null,
  "UpdatedAt": null,
  "PartnerId": 123,
  "DateJoined": "2025-03-14T10:00:00Z",
  "DateRenewed": "2026-03-14T10:00:00Z",
  "CountryName": "United Kingdom",
  "RenewalDate": "2027-03-14T10:00:00Z",
  "DateCancelled": null,
  "Status": "active",
  "MemberLevel": "Gold",
  "CancelMethod": null,
  "CachedAt": "2026-11-20T09:15:00Z"
}
```

**One member with org units (complete)**

```text
GET /odata/Users(501)?$expand=AccountsUsersOrgUnits
```

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Users(AccountsUsersOrgUnits())/$entity",
  "Id": 501,
  "Email": "alex@example.com",
  "FirstName": "Alex",
  "LastName": "Example",
  "IsActive": true,
  "CreatedAt": null,
  "UpdatedAt": null,
  "PartnerId": 123,
  "DateJoined": "2025-03-14T10:00:00Z",
  "DateRenewed": "2026-03-14T10:00:00Z",
  "CountryName": "United Kingdom",
  "RenewalDate": "2027-03-14T10:00:00Z",
  "DateCancelled": null,
  "Status": "active",
  "MemberLevel": "Gold",
  "CancelMethod": null,
  "CachedAt": "2026-11-20T09:15:00Z",
  "AccountsUsersOrgUnits": [
    { "Id": 71, "UserId": 501, "OrgUnitId": 5, "CreatedAt": null, "Name": "North Region" }
  ]
}
```

The by-id response is the member object directly (no `value` wrapper). Because this route uses the standard OData format, it includes `@odata.context` and property names begin with a capital letter. `AccountsUsersOrgUnits` is only included when you ask for it with `$expand`, and `CachedAt` is set on this call.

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
