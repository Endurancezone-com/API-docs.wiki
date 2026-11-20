# Cache Management Guide

## Overview
The Reporting API uses LazyCache with a 30-minute expiration for all database queries. This improves performance but means data can be up to 30 minutes old.

## Cache Invalidation Endpoints

### Clear All Cache for Your Partner
Clears cached data (users, logins, activities) for the authenticated partner. Organization unit entries always expire naturally and are not cleared by this endpoint; tracking impressions are not cached (only a timestamp is stored) so there's nothing to clear for them.

```http
DELETE https://reporting.api.myezrewards.com/api/cache/clear
Authorization: Bearer {your-jwt-token}
```

**Response:**
```json
{
  "message": "Cache cleared for partner 9740111",
  "clearedAt": "2025-11-13T10:48:00Z"
}
```

### Clear Specific Cache Type
Clear only a specific type of cached data.

```http
DELETE https://reporting.api.myezrewards.com/api/cache/clear/{cacheType}
Authorization: Bearer {your-jwt-token}
```

**Valid Cache Types:**
- `users` - Clear user data cache
- `logins` - Clear tracking logins cache
- `activities` - Clear tracking activities cache
- `impressions` - Clear tracking impressions cache
- `orgunits` - Included for completeness only; organization unit cache entries are keyed by user ID and always expire naturally after 30 minutes rather than being cleared on demand
- `all` - Clear all cache types (except `orgunits`, per above)

**Example:**
```http
DELETE https://reporting.api.myezrewards.com/api/cache/clear/users
```

**Response:**
```json
{
  "message": "Cache cleared for users",
  "clearedKeys": ["users_partner_9740111"],
  "clearedAt": "2025-11-13T10:48:00Z"
}
```

### Clear-All Endpoint

```http
DELETE https://reporting.api.myezrewards.com/api/cache/clear-all
Authorization: Bearer {your-jwt-token}
```

**Note:** This endpoint does not currently clear any cache entries. It returns a message pointing you to the `/clear` endpoint instead, which does clear your partner's cached data. Use `/clear` (or `/clear/{cacheType}`) rather than `/clear-all`.

## PowerShell Examples

```powershell
$headers = @{ "Authorization" = "Bearer $token" }

# Clear all cache
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/cache/clear" -Method Delete -Headers $headers

# Clear only users cache
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/cache/clear/users" -Method Delete -Headers $headers

# Clear only logins cache
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/cache/clear/logins" -Method Delete -Headers $headers
```

## When to Clear Cache

### Recommended Scenarios:
1. **After bulk data imports** - Clear cache to ensure new data appears immediately
2. **After data corrections** - Clear cache to show updated data
3. **Testing/Development** - Clear cache to see fresh data
4. **User reports stale data** - Clear cache to force refresh

### Not Needed:
- Normal operations - cache expires automatically after 30 minutes
- Read-only queries - cache improves performance

## Cache Behavior

### What Gets Cached:
- ✅ User data (filtered by partner)
- ✅ Tracking logins (filtered by partner)
- ✅ Tracking activities (filtered by partner)
- ✅ Organization units (per user) — always expires naturally; cannot be cleared on demand

Note: Tracking impressions are queried fresh on every request — only a cache timestamp is stored for them, not the underlying data.

### Cache Duration:
- **30 minutes** for all cache entries
- Automatically expires and refreshes on next request

### Cache Metadata:
Cached endpoints (Users, TrackingActivities, TrackingLogins, TrackingImpressions) include a `CachedAt` field showing when data entered the cache:
```json
{
  "Id": 123,
  "Email": "user@example.com",
  "CachedAt": "2025-11-13T10:15:00Z"  // Shows cache age
}
```

## Security

- ✅ All cache endpoints require authentication
- ✅ Partners can only clear their own cache
- ✅ Cache keys are partner-specific
- ✅ No cross-partner cache pollution

## Technical Details

### Cache Keys Used:
- `users_partner_{partnerId}`
- `logins_partner_{partnerId}`
- `activities_partner_{partnerId}`
- `impressions_partner_{partnerId}`
- `orgunits_users_{userIds}`
- `orgunits_logins_{userIds}`
- `orgunits_activities_{userIds}`
- `orgunits_impressions_{userIds}`

### Timestamp Keys:
Each cache entry has a corresponding timestamp key:
- `{cacheKey}_timestamp` - Stores when cache was created

## Monitoring Cache Age

Check the `CachedAt` field in any response to see how old the cached data is:

```powershell
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users" -Headers $headers
$cacheAge = (Get-Date) - [DateTime]$response.value[0].CachedAt
Write-Host "Cache age: $($cacheAge.TotalMinutes) minutes"
```

## Best Practices

1. **Don't over-clear** - Cache improves performance, only clear when necessary
2. **Clear specific types** - Use `/clear/{cacheType}` instead of `/clear` when possible
3. **Monitor cache age** - Use the `CachedAt` field to decide if clearing is needed
4. **Automate if needed** - Call cache clear endpoints after data import jobs
5. **Document for users** - Let API consumers know about the 30-minute cache window
