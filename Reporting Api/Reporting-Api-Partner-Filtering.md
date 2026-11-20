# Partner-Based Data Filtering

## What this is / when to use it

The Reporting API is shared by many partners, but you only ever see your own data. This page explains how that works, which endpoints are affected, and what to expect when a query returns less (or nothing) than you thought. Read it if you are wondering "why can't I see X?" or "can other partners see my data?".

In short: you never pass a partner ID in your requests. The API takes it from your token, and adds it to every query for you.

All OData endpoints now automatically filter data based on the authenticated partner's ID from the JWT token.

## How It Works

(For readers who are not familiar with tokens: a **JWT** or **Bearer token** is the temporary pass you get by exchanging your API key. See [Authentication](Reporting-Api-Authentication).)

In plain English:

- When you swap your API key for a token, the API writes your partner ID inside the token and signs it, so it cannot be changed without the API noticing.
- On each request the API reads the partner ID from your token and restricts the query to that partner before running it.
- You cannot ask for another partner's data by changing a filter or an ID, because the partner restriction is applied first and your own `$filter` only narrows within it.

The technical steps:

1. **JWT Token Contains PartnerId** - Generated from API key authentication
2. **Controllers Extract PartnerId** - Using `User.GetPartnerId()` extension method
3. **Queries Filter by Partner** - All data is scoped to the authenticated partner

## Filtered Endpoints

### Direct Partner Filtering
These entities have a `PartnerId` field and are filtered directly:

- **Users** (`/odata/Users`) - Only users belonging to the partner
- **Rewards** (`/odata/Rewards`) - Only rewards created by the partner  
- **Partners** (`/odata/Partners`) - Only the authenticated partner's own data
- **RewardBrands** (`/odata/RewardBrands`) - Only brands created by the partner
- **PartnerCategories** (`/odata/PartnerCategories`) - Only categories created by the partner

### Indirect Partner Filtering (via User Relationship)
These entities are filtered through user relationships:

- **TrackingActivities** (`/odata/TrackingActivities`) - Activities of partner's users
- **TrackingImpressions** (`/odata/TrackingImpressions`) - Impressions of partner's users
- **TrackingLogins** (`/odata/TrackingLogins`) - Logins of partner's users

### Reference Data (No Filtering)
This is shared reference data available to all partners:

- **RewardCountries** (`/odata/RewardCountries`)

## What the results look like

The restriction is invisible: you get the same JSON shape as any other request (`value` array, optional `@odata.count` and `@odata.nextLink`), just containing your own records. Counts from `$count=true` also reflect only your data.

Examples of what to expect:

- `/odata/Partners` returns only your own partner record.
- `/odata/Partners({id})` with an ID other than your own returns `404 Not Found`, as if it did not exist.
- `/odata/Users(<id of another partner's user>)` returns `404 Not Found`.
- A list that comes back empty with `200 OK` means the query is valid but nothing of yours matches.

## Example Queries

All queries automatically filter by your partner ID:

```powershell
$headers = @{ "Authorization" = "Bearer $token" }

# Get YOUR users only
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users" -Headers $headers

# Get YOUR rewards only
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Rewards" -Headers $headers

# Get YOUR partner data only
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners" -Headers $headers

# Get activities for YOUR users only
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/TrackingActivities" -Headers $headers
```

## Security

- **No Cross-Partner Access** - Partners cannot see other partners' data
- **Automatic Filtering** - No way to bypass partner filtering
- **Single Item Queries** - Even specific ID queries are filtered by partner
- **404 for Unauthorized** - Attempting to access another partner's data returns 404

## Implementation Details

### Extension Method
```csharp
public static long GetPartnerId(this ClaimsPrincipal user)
{
    if (user.Claims.Any(x => x.Type == "PartnerId"))
        return long.Parse(user.Claims.First(x => x.Type == "PartnerId").Value);
    
    throw new InvalidOperationException("PartnerId claim not found");
}
```

### Example Controller Pattern
```csharp
[EnableQuery(PageSize = 100, MaxExpansionDepth = 3)]
[HttpGet]
public IActionResult Get()
{
    var partnerId = User.GetPartnerId();
    var users = _context.AccountsUsers
        .Where(u => u.PartnerId == partnerId)
        .ProjectTo<AccountsUserDto>(_mapper.ConfigurationProvider);
    return Ok(users);
}
```

### Join Pattern for Indirect Filtering
```csharp
var partnerId = User.GetPartnerId();
var activities = _context.TrackingActivities
    .Join(_context.AccountsUsers, a => a.UserId, u => u.Id, (a, u) => new { activity = a, user = u })
    .Where(x => x.user.PartnerId == partnerId)
    .Select(x => x.activity)
    .ProjectTo<TrackingActivityDto>(_mapper.ConfigurationProvider);
```

## Common questions and troubleshooting

**I get `404` for an ID I know exists.** It most likely belongs to a different partner. A `404` is returned instead of "forbidden" so that other partners' IDs are not revealed.

**My list is empty.** Check your `$filter` is not too narrow (for example a date range with no records), and remember the data is cached for up to 30 minutes (see [Cache Management](Reporting-Api-Cache-Management)).

**I get `401`.** That is a credentials problem, not a filtering one. See [Authentication](Reporting-Api-Authentication).

**I get `400`.** The query is invalid. Read the `message` in the response body. See the [Field Query Guide](Reporting-Api-Field-Query-Guide) for which fields and filters each endpoint accepts.

**RewardCountries shows the same data for everyone.** This is by design: it is shared reference data (see above).

## Testing

To test partner filtering:

1. Generate tokens for different partners
2. Query the same endpoint with different tokens
3. Verify each partner only sees their own data

```powershell
# Partner 1
$apiKey1 = "PARTNER_1_API_KEY"
$auth1 = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers @{ "apikey" = $apiKey1 }
$users1 = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users" -Headers @{ "Authorization" = "Bearer $($auth1.token)" }

# Partner 2
$apiKey2 = "PARTNER_2_API_KEY"
$auth2 = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers @{ "apikey" = $apiKey2 }
$users2 = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users" -Headers @{ "Authorization" = "Bearer $($auth2.token)" }

# Results should be different - each partner sees only their users
```
