# Cache End Points

Some data in the API is held briefly (up to 30 minutes) so repeat requests are fast. These endpoints let you clear your partner's cached data. They are for housekeeping, for example in testing, when you want to be sure you are seeing the latest data. For background on what is cached and why, read [Cache Management](Reporting-Api-Cache-Management).

All three are `DELETE` calls and need a Bearer token.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `DELETE` | `/api/cache/clear` | Clear everything cached for your partner, so the next request reads fresh data |
| `DELETE` | `/api/cache/clear/{cacheType}` | Clear one type of cache for your partner |
| `DELETE` | `/api/cache/clear-all` | Does not clear anything; explains system-wide clearing |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). Clearing only ever affects **your own partner's** cached data.

## Parameters

For `/api/cache/clear/{cacheType}`, `{cacheType}` is one of (not case-sensitive):

| Value | Clears |
|---|---|
| `users` | Single-member lookups (`/odata/Users({id})`) |
| `orgunits` | Member org units |
| `impressions` | The impressions cache timestamp |
| `rewards` | Reward lookups used by `$expand` (brand, partner, locations, member levels, org units, discount countries) |
| `categories` | Partner category lists |
| `brands` | Reward brand lists |
| `countries` | Reward country lists |
| `logins`, `activities` | Accepted, but nothing is cached for them: they are always read live |
| `all` | Everything above. Same as `/api/cache/clear` |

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
{ "message": "Cache cleared for impressions", "clearedKeys": ["impressions"], "clearedAt": "2026-11-20T09:00:00Z" }
```

**Clear a type that is always read live**

```text
curl -X DELETE "https://reporting.api.myezrewards.com/api/cache/clear/logins" \n  -H "Authorization: Bearer <token>"
```

```json
{ "message": "Cache cleared for logins", "clearedKeys": ["logins (always read live - nothing cached)"], "clearedAt": "2026-11-20T09:00:00Z" }
```

**Clear everything with the `all` type**

```text
curl -X DELETE "https://reporting.api.myezrewards.com/api/cache/clear/all" \n  -H "Authorization: Bearer <token>"
```

```json
{ "message": "Cache cleared for all", "clearedKeys": ["users", "orgunits", "impressions", "rewards", "categories", "brands", "countries"], "clearedAt": "2026-11-20T09:00:00Z" }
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
| `400` | `{cacheType}` is not one of the values above | `{"message":"Invalid cache type. Valid types: users, logins, activities, impressions, orgunits, rewards, categories, brands, countries, all"}` |
| `401` | Missing, invalid or expired token | |

## Notes and gotchas

- Clearing takes effect immediately: the very next request reads fresh data and caches it again for 30 minutes.
- Tracking activities, logins and `UsersElastic` are read live, and the user list is read live, so there is usually nothing to clear for them.
- `clearedKeys` lists the cache types that were cleared. Types that are always read live are listed with a note that nothing was cached.
- `/api/cache/clear-all` is the same for everyone and does not change anything.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Cache Management](Reporting-Api-Cache-Management)
