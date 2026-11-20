# EZ Loyalty Reporting API

An OData-enabled API for querying tracking, rewards, and partner data from EZ Loyalty. Logins and activities are built for high-volume querying.

## What this API is and who it is for

The Reporting API lets a partner read its own EZ Loyalty data: members (users), rewards, logins, activity and impressions. The data endpoints are read-only. The only thing you can change is your own cached copies (see [Cache Management](Reporting-Api-Cache-Management)).

It is aimed at a partner's developer or data analyst who wants to pull data into their own system, a spreadsheet or a BI tool such as Power BI. You do not need to know OData or JWTs to start. Short definitions are given below.

You only ever see data that belongs to your partner. See [Partner Filtering](Reporting-Api-Partner-Filtering).

## How the API fits together

Using the API always follows the same layers:

```
1. Authenticate          2. Query OData entity sets          3. (Optional) REST analytics
   API key -> token         /odata/Users, /odata/Rewards ...     /api/users/counts, /cohorts ...
```

1. **Authentication.** You send your partner API key once to get a short-lived token. Every other call uses that token. See [Authentication](Reporting-Api-Authentication).
2. **OData entity sets.** These are the `/odata/...` endpoints. Each one is a list of records of one kind (users, rewards, logins and so on). You shape what comes back by adding query options to the URL, for example "only these fields", "only records after this date" or "just the first 100".
3. **REST analytics endpoints.** These are the `/api/users/...` endpoints. They return ready-made summaries (churn counts, cohorts, segments) or a bulk export, so you do not have to calculate them from raw records.

There is also a small `/api/cache/...` family for clearing cached data, covered in [Cache Management](Reporting-Api-Cache-Management).

### What each endpoint family is for

| Family | Use it when you want to... |
|---|---|
| `/api/authentication/...` | Get a token from your API key, or check that your key works |
| `/odata/Partners`, `/odata/PartnerCategories` | Read your partner record and its categories |
| `/odata/Rewards`, `/odata/RewardBrands`, `/odata/RewardCountries` | Read the rewards catalogue, the brands behind it and the reward countries |
| `/odata/Users` | List your members, with filtering, sorting and paging |
| `/odata/TrackingLogins`, `/odata/TrackingActivities` | Read login events and member activity. These hold very large volumes of events, so they accept fewer filters than the other lists (see the table below) |
| `/odata/TrackingImpressions` | Read impressions |
| `/odata/UsersElastic` and `/api/users/elastic` | Read members together with their login data. Use the OData one for paged reads and the REST one for a bulk list |
| `/api/users/counts`, `/cohorts`, `/segments` | Get churn totals, retention by join month, and churn by country and member level. See the [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide) |
| `/api/cache/...` | Force fresh data instead of waiting for the 30-minute cache to expire |

### Plain-English glossary

- **API key**: a secret string issued to your partner by EZ Loyalty Operations. It identifies you and is sent in an `apikey` header, only to get a token. Treat it like a password.
- **JWT / Bearer token**: a signed, temporary pass (JWT stands for JSON Web Token) that you get in exchange for your API key. You send it as `Authorization: Bearer <token>` on every other request. It lasts 24 hours. "Bearer" just means "whoever holds this token is let in".
- **OData**: a standard way of asking a web API for data by adding options to the URL, such as `$filter`, `$select` and `$top`. Each option starts with a `$`.
- **Paging**: results come back in pages rather than all at once. When there is more data, the response includes an `@odata.nextLink` URL. Request that URL to get the next page, and repeat until a response has no `@odata.nextLink`.
- **Caching**: the API keeps a copy of some query results for 30 minutes so repeat requests are fast. Data can therefore be up to 30 minutes old.

### What a response looks like

List endpoints return a JSON object with a `value` array of records. `@odata.count` appears only if you asked for `$count=true`, and `@odata.nextLink` appears only when there are more pages.

```json
{
  "@odata.count": 2500,
  "value": [
    {
      "id": 456,
      "email": "member@example.com",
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
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=1000&$top=1000"
}
```

This is one member from `/odata/Users`, shown with all of its fields (the list holds one such object per member, up to `$top`). Each endpoint page lists the complete set of fields and a complete example for that endpoint.

Fetching a single record by ID (for example `/odata/Users(123)`) returns the record itself, with no `value` wrapper. On the by-id routes that use the standard OData format (Partners, Rewards, Users, Reward Brands, Reward Countries, Partner Categories and Tracking Impressions) the property names start with a capital letter and the record starts with an `@odata.context` line; the endpoint pages show each one. A record that does not exist, or that belongs to another partner, returns `404 Not Found`.

### Quick troubleshooting

| You see | Usually means |
|---|---|
| `401 Unauthorized` | Missing, wrong or expired token (or, on the token endpoint, a missing or wrong `apikey` header). See [Authentication](Reporting-Api-Authentication) |
| `400 Bad Request` with `{"error":{"code":"BadRequest","message":"..."}}` | The query itself is not valid, for example a typo in a field name or a `$filter` the endpoint does not support. The `message` explains what was rejected |
| `404 Not Found` | The URL is wrong, or the record does not exist for your partner |
| You only got the first page of data | You did not follow `@odata.nextLink` |

## Accessing the API

| Environment | URL |
|-------------|-----|
| Production  | https://reporting.api.myezrewards.com |

Interactive Swagger UI is available at `/swagger` and the full guides at `/docs` on the same host.

## End points

Every endpoint has its own page. Start with the **[Summary of End Points](Reporting-Api-Summary)** for the full list, or jump straight to one:

| Area | Pages |
|---|---|
| Sign in | [Authentication End Points](Reporting-Api-Authentication-Endpoints) |
| Partner and rewards data | [Partners](Reporting-Api-Partners-Endpoints), [Partner Categories](Reporting-Api-PartnerCategories-Endpoints), [Rewards](Reporting-Api-Rewards-Endpoints), [Reward Brands](Reporting-Api-RewardBrands-Endpoints), [Reward Countries](Reporting-Api-RewardCountries-Endpoints) |
| Member activity | [Tracking Activities](Reporting-Api-TrackingActivities-Endpoints), [Tracking Logins](Reporting-Api-TrackingLogins-Endpoints), [Tracking Impressions](Reporting-Api-TrackingImpressions-Endpoints) |
| Members | [Users](Reporting-Api-Users-Endpoints), [Users Elastic](Reporting-Api-UsersElastic-Endpoints), [User Analytics](Reporting-Api-User-Analytics-Endpoints) |
| Housekeeping | [Cache End Points](Reporting-Api-Cache-Endpoints) |

## 📚 Documentation

- **[Quick Start](Reporting-Api-Quick-Start)** - Get up and running quickly
- **[Authentication](Reporting-Api-Authentication)** - Exchange your API key for a Bearer token
- **[API Documentation & Testing Tools](Reporting-Api-Documentation-And-Testing-Tools)** - Swagger, `$metadata`, Postman and other tools
- **[Field Query Guide](Reporting-Api-Field-Query-Guide)** - Fields, filters and examples for every endpoint
- **[OData Examples](Reporting-Api-OData-Examples)** - Common OData query patterns
- **[Partner Filtering](Reporting-Api-Partner-Filtering)** - How data is scoped to your partner
- **[Testing Examples](Reporting-Api-Testing-Examples)** - curl, PowerShell and C# examples
- **[Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide)** - Member churn analysis
- **[Cache Management](Reporting-Api-Cache-Management)** - 30-minute cache and invalidation
- **[Power BI Integration](Reporting-Api-Power-BI-Integration)** - Connect Power BI to the API

> Looking for the Admin API v2 per-user login and reward activity report? See [Reporting](Reporting) under the EZ Loyalty Admin Api.

## Features

- **OData Support**: Full OData query capabilities including `$filter`, `$select`, `$expand`, `$orderby`, `$top`, `$skip`, and `$count`
- **Dual Authentication**: API Key + Bearer Token authentication
- **high-volume tracking**: TrackingLogins and TrackingActivities support deep pagination through a `searchAfter` token
- **Entity Categories**:
  - **Partners**: Partner data and partner categories
  - **Rewards**: Rewards, brands, and countries
  - **Tracking**: Activities, logins and impressions
  - **Users**: User accounts, churn metrics, cohort analysis, and segments

## Authentication

The API uses a two-step authentication process. In short: you swap your permanent API key for a temporary token, then send that token on every other request. The full walkthrough is in [Authentication](Reporting-Api-Authentication).

The two steps:

1. **Obtain a JWT token** by calling the authentication endpoint with your API key:
   ```
   GET /api/authentication/getauthtoken
   Headers:
     apikey: your-partner-api-key
   ```
   The token is valid for 24 hours.

2. **Use the JWT token** in the `Authorization` header for all other requests:
   ```
   Authorization: Bearer your-jwt-token-here
   ```

### Example Request Headers (after obtaining token):
```
Authorization: Bearer your-jwt-token-here
```

## Authentication Endpoints

- `GET /api/authentication/getauthtoken` - Exchange API key for JWT token
- `GET /api/authentication/partners` - Verify your API key; returns only your own partner record (testing only)

## OData Endpoints

All OData endpoints are prefixed with `/odata/`

### Partner Endpoints
- `GET /odata/Partners` - Get authenticated partner's information → [See available fields](Reporting-Api-Field-Query-Guide#partners-api---odatapartners)
- `GET /odata/Partners({id})` - Get partner by ID
- `GET /odata/PartnerCategories` - Get all partner categories → [See available fields](Reporting-Api-Field-Query-Guide#partner-categories-api---odatapartnercategories)
- `GET /odata/PartnerCategories({id})` - Get partner category by ID

### Reward Endpoints
- `GET /odata/Rewards` - Get all rewards → [See available fields](Reporting-Api-Field-Query-Guide#rewards-api---odatarewards)
- `GET /odata/Rewards({id})` - Get reward by ID
- `GET /odata/RewardCountries` - Get all reward countries → [See available fields](Reporting-Api-Field-Query-Guide#reward-countries-api---odatarewardcountries)
- `GET /odata/RewardCountries({id})` - Get reward country by ID
- `GET /odata/RewardBrands` - Get all reward brands → [See available fields](Reporting-Api-Field-Query-Guide#reward-brands-api---odatarewardbrands)
- `GET /odata/RewardBrands({id})` - Get reward brand by ID

### Tracking Endpoints (high-volume)
- `GET /odata/TrackingActivities` - Get tracking activities → [See available fields](Reporting-Api-Field-Query-Guide#tracking-activities-api---odatatrackingactivities)
- `GET /odata/TrackingActivities({id})` - Get tracking activity by ID
- `GET /odata/TrackingLogins` - Get tracking logins → [See available fields](Reporting-Api-Field-Query-Guide#tracking-logins-api---odatatrackinglogins)
- `GET /odata/TrackingLogins({id})` - Get tracking login by ID

### Tracking Endpoints (Standard)
- `GET /odata/TrackingImpressions` - Get all tracking impressions → [See available fields](Reporting-Api-Field-Query-Guide#tracking-impressions-api---odatatrackingimpressions)
- `GET /odata/TrackingImpressions({id})` - Get tracking impression by ID

### User Endpoints
- `GET /odata/Users` - Get all users → [See available fields](Reporting-Api-Field-Query-Guide#users-api---odatausers)
- `GET /odata/Users({id})` - Get user by ID
- `GET /odata/UsersElastic` - Get users with login data (OData, paged)

## REST Endpoints

### User Analytics
- `GET /api/users/counts` - Aggregated user counts for churn metrics (total, active, churned, renewed, cancelled, expired). Supports `joinedBefore` and `joinedAfter` query params.
- `GET /api/users/cohorts` - User cohort retention data grouped by join month (last 24 months)
- `GET /api/users/segments` - User churn rates segmented by country and member level (top 5 each)
- `GET /api/users/elastic` - Bulk user list with login data. Supports `maxUsers` (default 50000) and `joinedBefore` query params.

### Cache Management
- `DELETE /api/cache/clear` - Clear all cached data for the authenticated partner
- `DELETE /api/cache/clear/{cacheType}` - Clear a specific cache type (`users`, `logins`, `activities`, `impressions`, `orgunits`, `all`)
- `DELETE /api/cache/clear-all` - Returns information about system-wide cache clearing (restart required)

## Deep Pagination for Tracking Endpoints

TrackingLogins and TrackingActivities use a `searchAfter` token for pages beyond 10,000 records. The `@odata.nextLink` in the response automatically switches from `$skip` to a `searchAfter` token when needed. Follow the `@odata.nextLink` URL to retrieve subsequent pages without any manual handling.

For the `UsersElastic` endpoint, when `$skip >= 10000`, a `searchAfter` query parameter (a numeric user ID) is required. This value is included in the `@odata.nextLink` automatically.

## Supported Query Options

You tell the API what you want by adding options to the end of the URL, starting with `?` and joined with `&`. The most common are:

- `$filter` keeps only records that match a condition, e.g. `$filter=CreatedAt gt 2024-01-01T00:00:00Z`.
- `$select` returns only the fields you list, which makes responses smaller.
- `$orderby` sorts the results.
- `$top` is how many records you want per page and `$skip` is how many to jump over first. Together they page through results.
- `$count=true` adds the total number of matching records as `@odata.count`.
- `$expand` includes related records (for example the user on each activity).

| Option | Standard (Users, Rewards, RewardBrands, RewardCountries, PartnerCategories, TrackingImpressions) | high-volume (TrackingActivities, TrackingLogins) | UsersElastic |
|---|---|---|---|
| `$filter` | Any property of the entity, all standard operators and string/date functions | `and`-joined predicates only: date field (`gt`/`ge`/`lt`/`le`), `UserId eq`, plus `RewardId eq` and `Type eq` (activities). `or` only between `Type eq` predicates | `DateJoined le <date>` only |
| `$orderby` | Any property, multiple properties allowed | One property: activities `CreatedAt`/`UserId`/`RewardId`/`Type`, logins `LoginTime`/`UserId` | `Id` ascending only |
| `$top` / `$skip` | Yes (default page 1000) | Yes; `$skip` ≥ 10,000 switches to `searchAfter` | Yes; `$skip` ≥ 10,000 requires `searchAfter` |
| `$select` | Yes - only the listed properties are returned (camelCase JSON names) | Yes | Yes |
| `$expand` | Navigation properties listed per endpoint | `User`, `Reward` (activities), `User` (logins) | n/a |
| `$count=true` | Adds `@odata.count` | Adds `@odata.count` (not when deep-paging) | Adds `@odata.count` |

Notes:

- `/$count` path segments are not supported - use `$count=true` (with `$top=0` to return no records).
- Invalid or unsupported query options return `400 Bad Request` with `{"error":{"code":"BadRequest","message":"..."}}`.
- Date-time values must be ISO 8601, e.g. `2024-01-01T00:00:00Z`.
- Property names in `$filter`, `$orderby` and `$select` are the DTO names documented in the [Field Query Guide](Reporting-Api-Field-Query-Guide) (for example Rewards `Name` is the reward title and `IsActive` means `Status eq 'Active'`).
- Lists for RewardBrands, RewardCountries and PartnerCategories are cached for 30 minutes per distinct query string.

### In plain English

- The standard column is the most flexible: filter on almost any field and sort by several.
- The high-volume endpoints (TrackingActivities, TrackingLogins) are built for huge volumes, so they accept only a short list of filters, joined with `and`, and sort by one field. A filter outside that list is rejected with a `400` whose `message` says so. Filter by date range and user, then do any further slicing on your side.
- `UsersElastic` accepts only `DateJoined le <date>` as a filter and always sorts by `Id` ascending.
- You can only skip up to 10,000 records the normal way. Beyond that, the API puts a `searchAfter` marker in `@odata.nextLink` instead of a bigger `$skip`. You do not need to build it yourself: keep following `@odata.nextLink`.
- The page-size limit on the standard endpoints is 1000 records (`$top` max).
- To count records without downloading them, use `?$count=true&$top=0`. The `/$count` URL form is not supported.

## OData Query Examples

### Filtering

**Get tracking activities by type:**
```
GET /odata/TrackingActivities?$filter=Type eq 'click'
```

**Get activities created after a date:**
```
GET /odata/TrackingActivities?$filter=CreatedAt gt 2024-01-01T00:00:00Z
```

**Get active rewards:**
```
GET /odata/Rewards?$filter=IsActive eq true
```

### Selecting Specific Fields

**Get only user names and IDs:**
```
GET /odata/Users?$select=Id,Email,FirstName,LastName
```

### Ordering

**Get rewards ordered by title:**
```
GET /odata/Rewards?$orderby=Title asc
```

### Pagination

**Get first 100 users:**
```
GET /odata/Users?$top=100
```

**Skip first 100 and get next 100:**
```
GET /odata/Users?$top=100&$skip=100
```

### Expanding Related Entities

**Get tracking impressions with user details:**
```
GET /odata/TrackingImpressions?$expand=User
```

**Get users with org unit details:**
```
GET /odata/Users?$expand=AccountsUsersOrgUnits
```

**Get tracking activities with user and reward:**
```
GET /odata/TrackingActivities?$expand=User,Reward
```

### Complex Queries

**Get active rewards with filtering, ordering, and pagination:**
```
GET /odata/Rewards?$filter=IsActive eq true&$orderby=DateAdded desc&$top=50&$select=Id,Title,DiscountString
```

### User Analytics

**Get churn metrics:**
```
GET /api/users/counts
GET /api/users/counts?joinedAfter=2024-01-01&joinedBefore=2024-12-31
GET /api/users/cohorts
GET /api/users/segments
```

## Swagger Documentation

Swagger UI is available in all environments at:
```
https://reporting.api.myezrewards.com/swagger
```

This provides interactive API documentation and testing capabilities.

## Notes

- All endpoints require Bearer token authentication (obtain via `/api/authentication/getauthtoken`)
- Maximum `$top` value is 1000 items on the standard endpoints (UsersElastic defaults to 10000 and does not enforce the cap)
- TrackingLogins and TrackingActivities hold very large volumes; deep pagination uses `searchAfter` tokens automatically
- TrackingImpressions: check the `CachedAt` field on each record for cache age
- Cached data can be invalidated via `DELETE /api/cache/clear` (or `DELETE /api/cache/clear-all`)
- JSON responses use reference handling to prevent circular references
- CORS is enabled for all origins (configure as needed for production)

## Support

For issues or questions, contact the EZ Loyalty development team.
