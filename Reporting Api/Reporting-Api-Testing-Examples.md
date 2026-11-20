# API Testing Examples

## 📚 Documentation Navigation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[← API Documentation](Reporting-Api-Documentation-And-Testing-Tools)** - Testing tools and Swagger
- **[← Field Query Guide](Reporting-Api-Field-Query-Guide)** - Detailed field queries

---

## Prerequisites
- API running locally or deployed
- Valid API Key from `reward_partner` table
- Valid JWT Bearer token

**Where do these come from?** Exchange your API key for a token by calling `GET /api/authentication/getauthtoken` with the `apikey` header (see [Authentication](Reporting-Api-Authentication)). Tokens last 24 hours, so if you start getting `401` errors tomorrow, get a new one. Throughout this page, `your-api-key-here` and `your-jwt-token-here` are placeholders: replace them with your own values and never commit real keys to source control.

**What every response looks like.** Collections come back as JSON with a `value` array holding the records. If you ask for a count, you also get `@odata.count`. If there are more records than fit in one page, you get `@odata.nextLink` (see "Looping Through Pages" below).

## Using PowerShell

PowerShell is the easiest way to try the API on Windows. `Invoke-RestMethod` parses the JSON for you, so you can work with `$result.value` directly. In query strings, the backtick before `$` (as in `` `$filter ``) stops PowerShell treating `$filter` as a variable.

### Basic GET Request
Fetches the list of partners you can see. Expect a JSON object with a `value` array (the first page of records), plus `@odata.context`. A `401` here means a missing or expired token.

```powershell
$headers = @{
    "apikey" = "your-api-key-here"
    "Authorization" = "Bearer your-jwt-token-here"
}

Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners" -Headers $headers -Method Get
```

### Get Partners with Filtering
Uses `$filter` to return only the partner with `Id` 123. Expect a `value` array with zero or one item. An empty array means nothing matched (it is not an error).

```powershell
$headers = @{
    "apikey" = "your-api-key-here"
    "Authorization" = "Bearer your-jwt-token-here"
}

$uri = "https://reporting.api.myezrewards.com/odata/Partners?`$filter=Id eq 123"
Invoke-RestMethod -Uri $uri -Headers $headers -Method Get
```

### Get Tracking Activities with Date Filter
Returns activity events from the last 7 days, newest first, up to 100 rows. The date is formatted as ISO 8601 (UTC) because OData needs that format. Tracking activities are high-volume, which accepts only a limited `$filter` (date range, `UserId`, `RewardId` and `Type`), so keep filters to those fields (see the [Field Query Guide](Reporting-Api-Field-Query-Guide)).

```powershell
$headers = @{
    "apikey" = "your-api-key-here"
    "Authorization" = "Bearer your-jwt-token-here"
}

$date = (Get-Date).AddDays(-7).ToString("yyyy-MM-ddTHH:mm:ssZ")
$uri = "https://reporting.api.myezrewards.com/odata/TrackingActivities?`$filter=CreatedAt gt $date&`$orderby=CreatedAt desc&`$top=100"
Invoke-RestMethod -Uri $uri -Headers $headers -Method Get
```

## Using curl (Windows)

curl is handy for quick checks and for scripts. The `^` at the end of each line is the Windows `cmd` line-continuation character (use `\` on Linux/macOS). `-k` skips certificate validation: fine for a local dev server, but drop it when calling the production API. Add `-i` to see the HTTP status code and headers.

### Get All Partners
The simplest call: list partners. Expect the JSON `value` array.

```bash
curl -X GET "https://reporting.api.myezrewards.com/odata/Partners" ^
  -H "apikey: your-api-key-here" ^
  -H "Authorization: Bearer your-jwt-token-here" ^
  -k
```

### Get Partners with Select
`$select` returns only the columns you name, which keeps responses small and fast. Expect each record to contain just `Id` and `Name`. If you run this in PowerShell or bash instead of `cmd`, put the URL in single quotes so `$select` is not treated as a variable.

```bash
curl -X GET "https://reporting.api.myezrewards.com/odata/Partners?$select=Id,Name" ^
  -H "apikey: your-api-key-here" ^
  -H "Authorization: Bearer your-jwt-token-here" ^
  -k
```

### Get Rewards with Pagination
Asks for the first 20 rewards ordered by `Id`. `$skip=0` means start at the beginning; use `$skip=20` for the next page. If more rows exist, the response also includes `@odata.nextLink`.

```bash
curl -X GET "https://reporting.api.myezrewards.com/odata/Rewards?$top=20&$skip=0&$orderby=Id" ^
  -H "apikey: your-api-key-here" ^
  -H "Authorization: Bearer your-jwt-token-here" ^
  -k
```

### Get Count of Tracking Activities
Returns only the number of matching records, with no rows. `$count=true` asks for the total and `$top=0` suppresses the rows. Expect `@odata.count` and an empty `value` array. The `/$count` URL form is **not supported**, so always use this `$count=true&$top=0` pattern.

```bash
curl -X GET "https://reporting.api.myezrewards.com/odata/TrackingActivities?$count=true&$top=0" ^
  -H "apikey: your-api-key-here" ^
  -H "Authorization: Bearer your-jwt-token-here" ^
  -k
```

## Using Postman

Postman is a desktop app for saving and re-running requests. Setting up an environment once means you only change the token in one place when it expires. See [Documentation and Testing Tools](Reporting-Api-Documentation-And-Testing-Tools) for when to choose Postman over Swagger.

### Setup Environment Variables
Create a Postman environment with:
- `baseUrl`: `https://reporting.api.myezrewards.com`
- `apiKey`: `your-api-key-here`
- `bearerToken`: `your-jwt-token-here`

### Request Configuration

**Headers:**
```
apikey: {{apiKey}}
Authorization: Bearer {{bearerToken}}
```

### Example Requests

#### 1. Get All Partners
Lists partners (first page).
```
GET {{baseUrl}}/odata/Partners
```

#### 2. Get Partner by ID
The number in brackets is the key. Expect a single object (not a `value` array), or a not-found response if it does not exist or is not yours.
```
GET {{baseUrl}}/odata/Partners(123)
```

#### 3. Filter Partners by Name
`contains` does a text search. Expect only partners whose name includes `fitness`.
```
GET {{baseUrl}}/odata/Partners?$filter=contains(Name,'fitness')
```

#### 4. Get Rewards with Specific Fields
Trims each reward down to four fields.
```
GET {{baseUrl}}/odata/Rewards?$select=Id,Title,DiscountString,IsActive
```

#### 5. Get Tracking Activities for User
Everything one member has done, newest first. An empty `value` means that member has no activity.
```
GET {{baseUrl}}/odata/TrackingActivities?$filter=UserId eq 456&$orderby=CreatedAt desc
```

#### 6. Get Impressions with Reward and User Details
`$expand` pulls related records inline, so each impression includes its `Reward` and `User` objects. The first 50 are returned.
```
GET {{baseUrl}}/odata/TrackingImpressions?$expand=Reward,User&$top=50
```

#### 7. Complex Query - Active Rewards by Country
Combines `$filter`, `$orderby` and `$select`: active rewards for country 1, sorted by title, with just three fields.
```
GET {{baseUrl}}/odata/Rewards?$filter=IsActive eq true and CountryId eq 1&$orderby=Title&$select=Id,Title,DiscountString
```

## Using C# HttpClient

Use this when you want to call the API from your own .NET application. Check the status code before parsing, and reuse a single `HttpClient` instance rather than creating one per request.

```csharp
using System.Net.Http.Headers;
using System.Text.Json;

var client = new HttpClient();
client.BaseAddress = new Uri("https://reporting.api.myezrewards.com");
client.DefaultRequestHeaders.Add("apikey", "your-api-key-here");
client.DefaultRequestHeaders.Authorization = 
    new AuthenticationHeaderValue("Bearer", "your-jwt-token-here");

// Get partners
var response = await client.GetAsync("/odata/Partners?$top=10");
var json = await response.Content.ReadAsStringAsync();
var result = JsonSerializer.Deserialize<dynamic>(json);

Console.WriteLine(json);
```

## Common Query Patterns

These are building blocks you can mix and match. Each shows only the path and query string; add your base URL and headers.

### 1. Pagination
`$top` is the page size and `$skip` is how many rows to jump over. The maximum `$top` is 1000 (the `UsersElastic` endpoint differs).
```
/odata/Partners?$top=20&$skip=40
```
Gets items 41-60

### 2. Search by Text (contains)
```
/odata/Partners?$filter=contains(Name,'fitness')
```

### 3. Date Range Filter
Always use ISO 8601 dates in UTC (ending in `Z`).
```
/odata/TrackingLogins?$filter=LoginTime ge 2024-01-01T00:00:00Z and LoginTime le 2024-01-31T23:59:59Z
```

### 4. Multiple Filters with AND
```
/odata/TrackingActivities?$filter=Type eq 'click' and UserId eq 456
```

### 5. Multiple Filters with OR
```
/odata/TrackingActivities?$filter=Type eq 'click' or Type eq 'view'
```

### 6. Sorting Multiple Fields
```
/odata/Rewards?$orderby=CountryId asc,Title asc
```

### 7. Get Count with Filter
Count only the matching rows without downloading them.
```
/odata/TrackingActivities?$filter=Type eq 'click'&$count=true&$top=0
```

### 8. Select with Expand
```
/odata/TrackingImpressions?$select=Id,CreatedAt&$expand=Reward($select=Id,Title)
```

## Testing Scenarios

Each scenario answers a real reporting question. `{{yesterday}}` is a Postman variable: replace it with an ISO date such as `2024-05-01T00:00:00Z`.

### Scenario 1: Daily Activity Report
Get all tracking activities for the last 24 hours:
```
GET /odata/TrackingActivities?$filter=CreatedAt ge {{yesterday}}&$orderby=CreatedAt desc
```

### Scenario 2: Reward Performance
Get all impressions for a specific reward with counts:
```
GET /odata/TrackingImpressions?$filter=RewardId eq 123&$count=true
```

### Scenario 3: User Activity History
Get all activities for a specific user:
```
GET /odata/TrackingActivities?$filter=UserId eq 456&$orderby=CreatedAt desc&$top=100
```

### Scenario 4: Active Rewards by Country
Get all active rewards for a specific country:
```
GET /odata/Rewards?$filter=IsActive eq true and CountryId eq 1&$select=Id,Title,DiscountString
```

### Scenario 5: Login Analytics
Get login count by date range:
```
GET /odata/TrackingLogins?$filter=LoginTime ge 2024-01-01T00:00:00Z and LoginTime le 2024-01-31T23:59:59Z&$count=true&$top=0
```

## Response Format

Understanding the response shape saves a lot of debugging.

- `@odata.context`: the type of data returned. You can ignore it.
- `@odata.count`: total number of matching records. Only present if you asked for `$count=true`.
- `value`: the array of records for this page. Your data lives here.
- `@odata.nextLink`: only present when there are more pages. If it is missing, you have reached the end.

### Successful Response

Example for `GET /odata/Partners?$count=true`, with every field of the record:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners",
  "@odata.count": 1,
  "value": [
    {
      "Id": 123,
      "Name": "Example Partner",
      "Description": "(c) Example Partner",
      "LogoUrl": "https://example.com/logo.png",
      "WebsiteUrl": "https://example-partner.com",
      "IsActive": true,
      "CreatedAt": null,
      "UpdatedAt": null,
      "CategoryId": null
    }
  ]
}
```

Partners is one of the endpoints that use the standard OData format (capitalised property names and an `@odata.context` line). Most list endpoints return lower camel case names (`id`, `firstName`) and no `@odata.context`; see each endpoint page for its complete example.

### Error Response
Errors come back as JSON with an `error` object containing `code` and `message`. A malformed OData query (for example a bad `$filter`, `$top` above 1000, or an unknown field in `$select`) returns HTTP `400` in this shape, with `message` describing the problem.

```json
{
  "error": {
    "code": "BadRequest",
    "message": "Could not find a property named 'Nmae' on type '...' for $select."
  }
}
```

A `401` means your token or API key was missing, wrong or expired. See [Authentication](Reporting-Api-Authentication).

## Looping Through Pages

If you do not specify `$top`, most endpoints default to 1000 rows (1000 is also the maximum; `UsersElastic` differs), so a large dataset arrives in several pages. When more records exist, the response includes an `@odata.nextLink` URL. **Keep following that link until it is no longer present.**

The steps:

1. Make your first request (with `$top` and, ideally, `$orderby`).
2. Read the `value` array and store the rows.
3. If the response has `@odata.nextLink`, request exactly that URL, with the same headers.
4. Repeat until a response arrives without `@odata.nextLink`.

**PowerShell:**
```powershell
$headers = @{
    "Authorization" = "Bearer your-jwt-token-here"
}

$uri = "https://reporting.api.myezrewards.com/odata/Rewards?`$top=200&`$orderby=Id"
$all = @()

while ($uri) {
    $page = Invoke-RestMethod -Uri $uri -Headers $headers -Method Get
    $all += $page.value
    $uri = $page.'@odata.nextLink'   # empty when there are no more pages
}

Write-Host "Fetched $($all.Count) rows"
```

Good to know:

- **Use the link as given.** The `nextLink` already contains the right `$skip`/`$top` (or `searchAfter`) plus your `$filter`, `$orderby` and `$select`, so do not rebuild it yourself.
- **Send your headers again.** The link is just a URL; it does not carry your token.
- **Deep paging on high-volume endpoints.** For `TrackingActivities`, `TrackingLogins` and `UsersElastic`, very deep pages switch from `$skip` to a `searchAfter` value in the `nextLink`. Following the link is safer than adding to `$skip` yourself.
- **Be kind to the API.** Add a short delay between pages when pulling a very large dataset.
- **Only need a sample?** Use a small `$top` and simply do not follow the link.

## Performance Testing

This fires 100 requests, 10 at a time, to see how the API behaves under light load. Only run it against an environment you own, and keep the numbers small. `ForEach-Object -Parallel` needs PowerShell 7 or later.

### Load Test with PowerShell
```powershell
$headers = @{
    "apikey" = "your-api-key-here"
    "Authorization" = "Bearer your-jwt-token-here"
}

1..100 | ForEach-Object -Parallel {
    Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners?`$top=10" -Headers $using:headers
} -ThrottleLimit 10
```

## Troubleshooting

Start with this table, then see the detailed notes below it.

| Symptom | Likely cause | What to do |
|---|---|---|
| `401 Unauthorized` on every call | Missing, malformed or expired Bearer token (they last 24 hours) | Get a fresh token from `/api/authentication/getauthtoken` and send it as `Authorization: Bearer <token>`. |
| `401` when getting a token | API key missing or wrong | Send the key in the `apikey` header and check for stray spaces. |
| `400 Bad Request` with a JSON `error` | Invalid OData syntax, unknown field name, or an unsupported `$filter` on an high-volume endpoint | Read `error.message`; check spelling and the [Field Query Guide](Reporting-Api-Field-Query-Guide). |
| Error on `/odata/Entity/$count` | The `/$count` path form is not supported | Use `?$count=true&$top=0`. |
| Only some of my data came back | Results are paged | Follow `@odata.nextLink` until it is absent. |
| `$top` above 1000 rejected | 1000 is the maximum page size | Use 1000 or less and page through. |
| Data looks slightly old | Some endpoints are cached for 30 minutes | Check the `cachedAt` field, or clear the cache ([Cache Management](Reporting-Api-Cache-Management)). |
| Empty `value` array | Filter matched nothing, or dates are in the wrong format | Loosen the filter; use ISO 8601 dates ending in `Z`. |
| PowerShell shows an empty variable in the URL | `$filter` was interpreted as a variable | Escape with a backtick (`` `$filter ``) or use single quotes. |
| Certificate error with curl | Local development certificate | Use `-k` locally only. |
| `500 Internal Server Error` | Server-side problem | Retry once; if it persists, contact support with the time and URL called. |

### Detailed notes

### 401 Unauthorized
- Check your API key is valid for this environment
- Verify Bearer token is properly formatted
- Ensure both headers are present

### 400 Bad Request
- Check OData query syntax
- Verify field names match entity properties
- Check date format (ISO 8601)

### 500 Internal Server Error
- Retry after a short wait
- If it persists, contact EZ Loyalty support with the time of the request and the URL

## Additional Resources

- OData Query Options: https://www.odata.org/getting-started/basic-tutorial/#queryData
- OData Filter Operations: https://www.odata.org/getting-started/basic-tutorial/#filter
- Swagger UI: https://reporting.api.myezrewards.com/swagger 

---

## 📚 Related Documentation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[← API Documentation](Reporting-Api-Documentation-And-Testing-Tools)** - Testing tools
- **[← Field Query Guide](Reporting-Api-Field-Query-Guide)** - Detailed field-level queries
