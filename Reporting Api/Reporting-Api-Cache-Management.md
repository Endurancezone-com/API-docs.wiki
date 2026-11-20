# Cache Management Guide

## What this is / when to use it

To keep responses fast, the API remembers (caches) the results of some queries for 30 minutes. That means a record changed a minute ago may not show up in the API straight away. This page explains what is cached, how to check how old your data is, and how to force a refresh. Most integrations never need to clear the cache: waiting up to 30 minutes is normal.

**Caching** means keeping a ready-made copy of an answer so the next identical request does not have to be worked out again. The trade-off is that the copy can be slightly out of date.

## Overview
The Reporting API keeps some answers for 30 minutes. This improves performance but means data can be up to 30 minutes old.

## How it works

1. Your first request for, say, users reads from the source and stores the result in the cache against your partner.
2. For the next 30 minutes, requests are answered from that stored copy.
3. After 30 minutes the copy expires and the next request refreshes it.
4. If you call a clear endpoint, your partner's copy is removed straight away and the next request refreshes it.

Caches are kept per partner, so clearing yours does not affect anyone else and no one else can clear yours.

## Cache Invalidation Endpoints

These endpoints use the same Bearer token as the data endpoints (see [Authentication](Reporting-Api-Authentication)). They use the `DELETE` HTTP method, not `GET`.

### Clear All Cache for Your Partner
Clears everything cached for the authenticated partner (users, org units, impressions timestamp, rewards lookups, categories, brands and countries). The next request reads fresh data. Logins and activities are always read live, so there is nothing to clear for them.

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

If you use an invalid cache type, the API returns `400 Bad Request` with a message listing the valid types: `users, logins, activities, impressions, orgunits, rewards, categories, brands, countries, all`. Matching is not case sensitive.

### Clear-All Endpoint

```http
DELETE https://reporting.api.myezrewards.com/api/cache/clear-all
Authorization: Bearer {your-jwt-token}
```

**Note:** This endpoint does not currently clear any cache entries. It returns a message pointing you to the `/clear` endpoint instead, which does clear your partner's cached data. Use `/clear` (or `/clear/{cacheType}`) rather than `/clear-all`.

## Troubleshooting

- **`401 Unauthorized`**: missing, wrong or expired Bearer token. These endpoints need a token, not the API key.
- **`400 Bad Request`**: the `{cacheType}` is not one of the valid types above.
- **Nothing happens or an error about the method**: these endpoints must be called with `DELETE`. A plain browser address-bar request is a `GET` and will not clear anything.
- **Cleared the cache but data still looks old**: the cache only holds what the API read from its source. If the change is not in the source data yet, clearing will not make it appear.
- **You get a success message for `orgunits`**: this is expected, but nothing is actually removed on demand. Those entries expire naturally within 30 minutes.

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

Look at the `CachedAt` value on a record to see when the data was put into the cache. If it is close to 30 minutes old, a refresh is about to happen anyway. If you need newer data than that, clear the relevant cache type and call again; the new `CachedAt` should be recent.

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
