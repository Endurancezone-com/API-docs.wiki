# OData Query Examples

This file contains common OData query examples that are referenced in the API documentation.

**New to OData?** OData is a standard way of asking a web API for data using options in the URL. Each option starts with a `$` and does one job: filter the rows, pick the columns, sort, page and so on. You combine them with `&`. Every request is made with your bearer token, and the API only ever returns your own partner's data.

A few ground rules that apply throughout this page:

- Option names (`$filter`, `$top`) are written exactly as shown, lowercase.
- Field names inside the options use PascalCase (`FirstName`). The JSON you get back uses camelCase (`firstName`). See the [Field Query Guide](Reporting-Api-Field-Query-Guide) for the full list of fields on each endpoint.
- In real requests, spaces and quotes must be URL-encoded. Most tools (curl with `--data-urlencode`, Postman, browsers, HTTP libraries) do this for you.
- Responses come back as `{ "value": [ ... ] }`, with optional `@odata.count` and `@odata.nextLink`.
- Write dates in ISO 8601 with a `Z`, for example `2024-01-01T00:00:00Z`. The shorter `2024-01-01` used in a few examples below is accepted on the high-volume endpoints (TrackingActivities, TrackingLogins, UsersElastic) as midnight UTC, but the full form is the safe choice everywhere.

## Common OData Parameters

### $filter
Filter results based on conditions:
```
$filter=IsActive eq true
$filter=Email eq 'user@example.com'
$filter=contains(Email, 'test')
$filter=CreatedAt gt 2024-01-01
```

**In words.** `$filter` keeps only the records that match a condition, like a `WHERE` clause. A condition is *field operator value*. The operators are `eq` (equals), `ne` (not equal), `gt` (greater than), `ge` (greater or equal), `lt` (less than) and `le` (less or equal). Text goes in single quotes, numbers, `true`/`false` and dates do not. Join conditions with `and` / `or`, and use `contains(Field,'text')`, `startswith` and `endswith` for partial text matches. `contains` is case-sensitive.

**Worked example.** Find the active member with a given email address:

```
GET /odata/Users?$filter=IsActive eq true and Email eq 'user@example.com'
```

What comes back is the matching records only:

```json
{
  "value": [
    {
      "id": 456,
      "email": "user@example.com",
      "firstName": "Alex",
      "lastName": "Smith",
      "isActive": true,
      "createdAt": null,
      "updatedAt": null,
      "partnerId": 123,
      "dateJoined": "2023-06-01T00:00:00Z",
      "dateRenewed": null,
      "countryName": "United Kingdom",
      "renewalDate": "2024-06-01T00:00:00Z",
      "dateCancelled": null,
      "status": "active",
      "memberLevel": "Gold",
      "cancelMethod": null,
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    }
  ]
}
```

Every response record includes all of the fields of that record type, with `null` for empty ones (and `[]` for an empty list). If nothing matches you get `{ "value": [] }`, not an error.

**Limits on high-volume endpoints.** TrackingActivities, TrackingLogins and UsersElastic accept only certain filters, joined with `and`. See the [Field Query Guide](Reporting-Api-Field-Query-Guide) for the exact list. Anything else returns a `400`.

### $select
Select specific properties:
```
$select=Id,Email,FirstName
```

**In words.** `$select` returns only the fields you list, like choosing columns. It makes responses smaller and faster. The keys in the JSON come back in camelCase.

**Worked example.**

```
GET /odata/Users?$select=Id,Email,FirstName&$top=2
```

```json
{
  "value": [
    { "id": 456, "email": "user@example.com", "firstName": "Alex" },
    { "id": 457, "email": "another@example.com", "firstName": "Sam" }
  ]
}
```

Only the three requested fields appear. A field name that does not exist (for example `$select=Nmae`) returns a `400` that names the field.

### $expand
Expand related entities:
```
$expand=User
$expand=User,Reward
$expand=User($expand=AccountsUsersOrgUnits)
```

**In words.** Some records link to others: a login belongs to a user, an activity points at a user and a reward. By default you only get the record itself (for example a `userId` number). `$expand` also pulls in the linked record, nested inside. Separate several links with commas. Brackets with another `$expand` inside go a level deeper (a user's organisation units).

**Worked example.**

```
GET /odata/TrackingLogins?$expand=User&$top=1
```

```json
{
  "value": [
    {
      "id": 5001,
      "userId": 456,
      "loginTime": "2024-01-15T08:05:00Z",
      "user": {
        "id": 456,
        "email": "user@example.com",
        "firstName": "Alex",
        "lastName": "Smith",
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
      "cachedAt": "2024-01-15T10:40:12Z"
    }
  ]
}
```

Without `$expand=User` the `user` key would be `null`. Which links exist depends on the endpoint, and some are only partly filled in (for example, the user inside a login only carries ID, email, first name, last name and active flag). Check the endpoint's section in the [Field Query Guide](Reporting-Api-Field-Query-Guide). Expanding makes requests slower, so only expand what you need.

### $orderby
Sort results:
```
$orderby=CreatedAt desc
$orderby=Email asc
$orderby=LastName,FirstName
```

**In words.** `$orderby` sets the order of the results. Add `asc` (default, smallest or A first) or `desc` (largest, newest or Z first). Several fields separated by commas break ties. Always sort when paging so pages do not overlap or skip records.

**Worked example.**

```
GET /odata/TrackingLogins?$orderby=LoginTime desc&$top=3
```

The three most recent logins, newest first. On the high-volume endpoints only a single field is allowed (activities: `CreatedAt`, `UserId`, `RewardId`, `Type`; logins: `LoginTime`, `UserId`; UsersElastic: `Id` ascending only). Two fields, or a field that is not on the list, return a `400`.

### $top and $skip
Pagination:
```
$top=50&$skip=0    // First page
$top=50&$skip=50   // Second page
```

**In words.** `$top` is the page size, the maximum number of records to return. `$skip` is how many records to jump over before starting. `$top=50&$skip=50` means "skip the first 50, give me the next 50". If you do not set `$top` you get up to 1000 records (UsersElastic defaults to 10000). Please do not rely on getting more than 1000 per page from the other endpoints.

**Worked example.**

```
GET /odata/Rewards?$orderby=Id&$top=2&$skip=2
```

Returns the third and fourth rewards. If more remain, the response ends with an `@odata.nextLink` pointing to the next page. See [Reading paging responses](#reading-paging-responses) below. In practice you rarely need to compute `$skip` yourself.

### $count
Include total count:
```
$count=true
```

**In words.** `$count=true` adds `@odata.count` to the response: the total number of records that match your filter, regardless of `$top`. Use `$top=0` as well if you only want the number.

**Worked example.**

```
GET /odata/Users?$filter=IsActive eq true&$count=true&$top=0
```

```json
{
  "@odata.count": 3900,
  "value": []
}
```

Only the `$count=true` form works. `/odata/Users/$count` is not supported. On TrackingActivities and TrackingLogins the count is only returned for the first 10,000 records (before `searchAfter` deep paging starts). The `@odata.nextLink` does not repeat `$count`, so add it again if you want it on later pages.

## Combined Examples

### Users
```
// Get active users with org units
/odata/Users?$filter=IsActive eq true&$expand=AccountsUsersOrgUnits

// Search by email
/odata/Users?$filter=contains(Email, 'test')&$select=Id,Email,FirstName

// Get users with their org units and a count
/odata/Users?$expand=AccountsUsersOrgUnits&$count=true
```

### Tracking Logins
```
// Get recent logins with user details
/odata/TrackingLogins?$orderby=LoginTime desc&$top=100&$expand=User

// Get logins with user org units
/odata/TrackingLogins?$expand=User($expand=AccountsUsersOrgUnits)

// Filter by date
/odata/TrackingLogins?$filter=LoginTime gt 2024-01-01&$count=true
```

### Tracking Activities
```
// Get activities with user and reward
/odata/TrackingActivities?$expand=User,Reward

// Get activities for specific reward
/odata/TrackingActivities?$filter=RewardId eq 123&$expand=User

// Get recent activities with full details
/odata/TrackingActivities?$orderby=CreatedAt desc&$top=50&$expand=User($expand=AccountsUsersOrgUnits)
```

### Tracking Impressions
```
// Get impressions with user and reward
/odata/TrackingImpressions?$expand=User,Reward

// Filter by date range
/odata/TrackingImpressions?$filter=CreatedAt gt 2024-01-01 and CreatedAt lt 2024-12-31

// Get impressions with full user details (including org units)
/odata/TrackingImpressions?$expand=User
```

## Reading paging responses

Big result sets are returned in pages. Here is how to read the signals and walk through them.

**Where the pages come from.** Each response holds at most `$top` records (1000 if you do not say). If there are more records than fit, the response includes `@odata.nextLink`, a complete URL for the next page. When the last page is reached, the `@odata.nextLink` key is simply absent.

```json
{
  "value": [ "...1000 records..." ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=1000&$top=1000&$orderby=Id"
}
```

**The simple, safe way to page.**

1. Make your first request with the filters you want.
2. Process `value`.
3. If the response has `@odata.nextLink`, request exactly that URL, with the same bearer token, and repeat from step 2.
4. Stop when there is no `@odata.nextLink`.

Treat the link as opaque. Do not rebuild it by hand, and do not stop just because a page has fewer records than you expected. Only a missing `@odata.nextLink` means you are done.

**What is carried into the next link.** The link repeats `$top`, `$filter`, `$orderby` and `$select`. Users, Rewards, TrackingActivities, TrackingLogins and TrackingImpressions also repeat `$expand`. No endpoint repeats `$count`, so add those options to your request again if you need them on later pages.

**`$skip` paging (standard endpoints).** Users, Rewards, TrackingImpressions, RewardCountries, RewardBrands and PartnerCategories page with `$skip` and `$top`. The next link just adds `$top` to your `$skip`.

**`searchAfter` paging (high-volume endpoints).** TrackingActivities, TrackingLogins and UsersElastic are built for high volume, which cannot jump straight to a deep position, so the link carries a `searchAfter` marker instead of a `$skip`:

```
https://reporting.api.myezrewards.com/odata/TrackingActivities?$top=1000&searchAfter=<token>&$filter=...
```

- Pass `searchAfter` back exactly as given. It is an opaque bookmark that says "carry on after this record". Do not edit it. URL-encode it if you copy it by hand.
- On TrackingActivities and TrackingLogins you can also send it in an `X-Search-After` request header. If you jump straight to a large `$skip` without a token, the API works out the bookmark for you (it walks forward to that position), but this is slow for very large values, so following `@odata.nextLink` is much cheaper.
- On UsersElastic, `searchAfter` is a plain number (the last user ID seen). If `$skip` is 10000 or more it is required, and a missing or non-numeric value returns a `400` with the standard JSON error. The next link there carries both `$skip` and `searchAfter`.
- `@odata.count` is left out once `searchAfter` is in use on activities and logins.

**Tips.** Always include an `$orderby` (or accept the default) so the order never changes between pages. If you only need a total, use `$count=true&$top=0` instead of paging through everything. Data is cached for 30 minutes, so records added in the last few minutes may not appear yet.

## Understanding 400 errors

A `400 Bad Request` means the API understood who you are but could not make sense of your query options. Your token is fine. The query needs changing. The body is JSON in this shape:

```json
{
  "error": {
    "code": "BadRequest",
    "message": "Filtering on 'Id' is not supported. Supported $filter predicates: CreatedAt (gt, ge, lt, le), UserId (eq), RewardId (eq), Type (eq, or combined with 'or')."
  }
}
```

Read the `message`. It is written to tell you what to change. Typical causes:

| What you did | Typical message | Fix |
|--------------|-----------------|-----|
| Used a field that does not exist in `$select` | `Could not find a property named 'Nmae' on type '...' for $select.` | Check the spelling and the PascalCase name in the [Field Query Guide](Reporting-Api-Field-Query-Guide). |
| Filtered a high-volume endpoint on an unsupported field or operator | `Filtering on 'X' is not supported. Supported $filter predicates: ...` | Use only the predicates listed in the message. |
| Used `or` on a high-volume endpoint between anything but `Type` | `'or' is only supported between Type eq predicates. ...` | Run two requests, or use `Type in ('click','view')` on activities. |
| Used `gt`/`lt`-style operators on `UserId`, `RewardId` or `Type` | `UserId supports the 'eq' operator only.` | Use `eq`. |
| Sorted a high-volume endpoint by several fields or an unlisted field | `$orderby supports a single property. Supported: ...` | Sort by one allowed field. |
| Sorted UsersElastic by anything but ascending `Id` | `UsersElastic only supports '$orderby=Id' (ascending).` | Use `$orderby=Id` or leave it out. |
| Filtered UsersElastic by anything but `DateJoined le` | `Only '$filter=DateJoined le <date>' is supported on UsersElastic.` | Use `DateJoined le 2024-01-01T00:00:00Z`, or filter after download. |
| Compared a date field with something that is not a date | `CreatedAt must be compared with a date, e.g. 2024-01-01T00:00:00Z.` | Use ISO 8601. |
| Put quotes around a number or left them off text | `UserId must be compared with a whole number.` / `Type must be compared with a string, e.g. 'click'.` | Numbers unquoted, text in single quotes. |
| Wrote a date comparison backwards (`2024-01-01 lt CreatedAt`) | `Write comparisons as '<property> <operator> <value>'. ...` | Put the field first: `CreatedAt gt 2024-01-01T00:00:00Z`. |
| Wrote a malformed `$filter`, such as a missing bracket | A message from the OData parser | Check brackets, quotes, and `and`/`or` spelling. |
| Used `$skip` of 10000 or more on UsersElastic without `searchAfter` | `When $skip is >= 10000, the searchAfter parameter is required. ...` | Follow `@odata.nextLink`.  |

**Other status codes you may see.**

- `401 Unauthorized`: missing, invalid or expired token. Get a new token.
- `403 Forbidden`: your token is valid but not allowed to do that.
- `404 Not Found`: a by-ID request (for example `/odata/Users(123)`) for a record that does not exist or is not yours.
- `500`: something failed on the server side, for example while retrieving the data. The body has `error` and `message`. Retry after a short wait, and contact support if it persists.

**Debugging tip.** If a query fails, strip it back to just the endpoint, then add one option at a time. The option you added last is the culprit.

## Cache Information

**What this means.** Several endpoints keep a copy of recent results for 30 minutes so repeated requests are fast. That means very new changes (a member who joined a minute ago) can take up to 30 minutes to appear. On the cached endpoints `CachedAt` shows when the copy was made, so you can tell how fresh it is. On TrackingActivities and TrackingLogins `CachedAt` is just the time of your request. The JSON keys on the list endpoints are camelCase (`cachedAt`), so the snippet below is a simplified illustration.

Cached endpoints (Users, TrackingActivities, TrackingLogins, TrackingImpressions) include a `CachedAt` field showing when the data was cached:
```json
{
  "Id": 123,
  "Email": "user@example.com",
  "CachedAt": "2025-11-13T10:00:00Z"
}
```

Data is cached for 30 minutes. Use `/api/cache/clear` endpoints to manually invalidate cache.
