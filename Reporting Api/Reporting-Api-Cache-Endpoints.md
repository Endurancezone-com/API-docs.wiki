# Cache End Points

Some data in the API is held briefly (up to 30 minutes) so repeat requests are fast. These endpoints let you clear your partner's cached data. They are for housekeeping, for example in testing, when you want to be sure you are seeing the latest data. For background on what is cached and why, read [Cache Management](Reporting-Api-Cache-Management).

All three are `DELETE` calls and need a Bearer token.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `DELETE` | `/api/cache/clear` | Clear your partner's cached users, logins, activities and impressions |
| `DELETE` | `/api/cache/clear/{cacheType}` | Clear one type of cache for your partner |
| `DELETE` | `/api/cache/clear-all` | Does not clear anything; explains system-wide clearing |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). Clearing only ever affects **your own partner's** cached data.

## Parameters

For `/api/cache/clear/{cacheType}`, `{cacheType}` is one of (not case-sensitive):

| Value | Clears |
|---|---|
| `users` | Cached user data |
| `logins` | Cached login data |
| `activities` | Cached activity data |
| `impressions` | The impressions cache timestamp |
| `orgunits` | Nothing: org unit entries expire on their own after 30 minutes |
| `all` | Same as `/api/cache/clear` |

## Examples

**Clear everything for your partner**

```text
curl -X DELETE "https://reporting.api.myezrewards.com/api/cache/clear" \
  -H "Authorization: Bearer <token>"
```

```json
{ "message": "Cache cleared for partner 123", "clearedAt": "2026-11-20T09:00:00Z" }
```

**Clear one type**

```text
curl -X DELETE "https://reporting.api.myezrewards.com/api/cache/clear/impressions" \
  -H "Authorization: Bearer <token>"
```

```json
{ "message": "Cache cleared for impressions", "clearedKeys": ["impressions_partner_123", "impressions_partner_123_timestamp"], "clearedAt": "2026-11-20T09:00:00Z" }
```

**System-wide clear (information only)**

```text
curl -X DELETE "https://reporting.api.myezrewards.com/api/cache/clear-all" \
  -H "Authorization: Bearer <token>"
```

```json
{ "message": "To clear all cache, restart the application or wait for cache expiration", "note": "Individual partner caches can be cleared using /clear endpoint" }
```

## Errors

| Status | When | Body |
|---|---|---|
| `400` | `{cacheType}` is not one of the values above | `{"message":"Invalid cache type. Valid types: users, logins, activities, impressions, orgunits, all"}` |
| `401` | Missing, invalid or expired token | |

## Notes and gotchas

- These calls clear only specific named entries. Several lists are cached under other names (for example brands, categories, countries and single-user lookups), so a clear call does not guarantee fresh data everywhere. When in doubt, wait for the 30 minutes to pass.
- Tracking activities, logins and `UsersElastic` are read live, and the user list is read live, so there is usually nothing to clear for them.
- `clearedKeys` lists the names the API tried to clear, even if nothing was stored under them.
- `/api/cache/clear-all` is the same for everyone and does not change anything.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Cache Management](Reporting-Api-Cache-Management)
