# User Analytics End Points

These four endpoints return ready-made summaries about your members instead of lists of records. Use them to feed dashboards and to track churn (members leaving) and retention (members staying) without downloading every member. For how to interpret the numbers, read the [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide).

All four are plain `GET` endpoints that return JSON directly (not wrapped in `value`), with camelCase property names. They are **not cached**: each call reads the latest data.

## Endpoints

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/api/users/counts` | Totals of active, churned, renewed, cancelled and expired members |
| `GET` | `/api/users/cohorts` | Retention for each month members joined, last 24 months |
| `GET` | `/api/users/segments` | Churn rates by country and by member level |
| `GET` | `/api/users/elastic` | A bulk list of members who have logged in |

## Authentication

Send `Authorization: Bearer <token>` (see [Authentication](Reporting-Api-Authentication)). Results only cover **your partner's members**.

---

## Counts: `GET /api/users/counts`

A quick headline view of your membership.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `joinedAfter` | date, optional | Only count members who joined on or after this date |
| `joinedBefore` | date, optional | Only count members who joined on or before this date |

An unreadable date returns `400`.

### Response fields

| Field | Meaning |
|---|---|
| `totalUsers` | All members matching the dates |
| `activeUsers` | Status is `active`, not cancelled, and not past their renewal year |
| `churnedUsers` | `totalUsers` minus `activeUsers` |
| `renewedUsers` | Members with a renewed date |
| `cancelledUsers` | Members with a cancelled date (even if it is in the future) |
| `expiredUsers` | Members whose renewal year has passed and who have not renewed |
| `atRiskUsers` | **Always `0`** |

### Example

```text
curl "https://reporting.api.myezrewards.com/api/users/counts?joinedAfter=2026-01-01&joinedBefore=2026-12-31" \
  -H "Authorization: Bearer <token>"
```

```json
{ "totalUsers": 1000, "activeUsers": 820, "churnedUsers": 180, "renewedUsers": 410, "cancelledUsers": 95, "expiredUsers": 60, "atRiskUsers": 0 }
```

Churn rate = `churnedUsers / totalUsers` (180 / 1000 = 18%).

---

## Cohorts: `GET /api/users/cohorts`

Groups members by the month they joined and shows how many are still active, so you can see whether newer members stay as long as older ones. No parameters.

### Response (a list, newest month first, at most 24 months)

| Field | Meaning |
|---|---|
| `cohortMonth` | The join month, `YYYY-MM` |
| `initialUsers` | Members who joined that month |
| `remainingUsers` | How many of them are still active |
| `churnedUsers` | `initialUsers` minus `remainingUsers` |
| `retentionRate` | `remainingUsers / initialUsers`, a fraction from 0 to 1 |
| `churnRate` | `churnedUsers / initialUsers`, a fraction from 0 to 1 |

```json
[
  { "cohortMonth": "2026-10", "initialUsers": 120, "remainingUsers": 114, "churnedUsers": 6, "retentionRate": 0.95, "churnRate": 0.05 },
  { "cohortMonth": "2026-09", "initialUsers": 150, "remainingUsers": 132, "churnedUsers": 18, "retentionRate": 0.88, "churnRate": 0.12 }
]
```

Rates are fractions, not percentages: `0.95` means 95%.

---

## Segments: `GET /api/users/segments`

Shows where churn is highest, by country and by member level. No parameters.

### Response (a list of up to 10 items)

The five countries and five member levels with the highest churn rate, sorted from worst to best.

| Field | Meaning |
|---|---|
| `segment` | The country or level name (`Unknown` if blank) |
| `category` | `Country` or `MemberLevel` |
| `totalUsers` | Members in this segment |
| `highRiskCount` | Active members whose renewal is due or overdue within the next 30 days |
| `churnRate` | Fraction of the segment that has churned, 0 to 1 |

```json
[
  { "segment": "Gold", "category": "MemberLevel", "totalUsers": 300, "highRiskCount": 22, "churnRate": 0.21 },
  { "segment": "United Kingdom", "category": "Country", "totalUsers": 600, "highRiskCount": 31, "churnRate": 0.18 }
]
```

Because segments are ranked by rate, a very small segment can appear at the top. The churn definition here also takes renewals into account, so it can differ slightly from `counts`.

---

## Bulk users: `GET /api/users/elastic`

A single call that returns members who have logged in, as a plain JSON array. It does not page. For very large exports prefer [Users Elastic](Reporting-Api-UsersElastic-Endpoints), which pages reliably.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `maxUsers` | number, default 50,000 | The most members to return. `0` or less returns an empty list. |
| `joinedBefore` | date, optional | Only members who joined on or before this date |

Invalid values return `400`.

```text
GET /api/users/elastic?maxUsers=1000&joinedBefore=2025-12-31
```


```json
[
  {
    "id": 501,
    "email": "alex@example.com",
    "firstName": "Alex",
    "lastName": "Smith",
    "isActive": true,
    "status": "active",
    "memberLevel": "Gold",
    "accountType": "individual",
    "countryName": "United Kingdom",
    "dateJoined": "2025-02-01T00:00:00Z",
    "renewalDate": "2026-02-01T00:00:00Z",
    "dateRenewed": null,
    "dateCancelled": null,
    "cancelMethod": null
  }
]
```

Each item has these fourteen fields. `dateRenewed`, `dateCancelled` and `cancelMethod` are always `null` here (see [Users Elastic](Reporting-Api-UsersElastic-Endpoints)).

---

## Errors

| Status | When | Body |
|---|---|---|
| `400` | A date or number parameter cannot be read | `{"error":{"code":"BadRequest","message":"..."}}` |
| `401` | Missing, invalid or expired token | |
| `500` | Server problem (bulk users only) | |

## Notes and gotchas

- `atRiskUsers` is a placeholder and is always `0`. Use `highRiskCount` from segments instead.
- The three summaries use slightly different definitions of "churned" because they answer different questions; the [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide) explains each.
- Dates are treated as UTC.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Churn Metrics Guide](Reporting-Api-Churn-Metrics-Guide)
- [Users](Reporting-Api-Users-Endpoints) | [Field Query Guide](Reporting-Api-Field-Query-Guide)
