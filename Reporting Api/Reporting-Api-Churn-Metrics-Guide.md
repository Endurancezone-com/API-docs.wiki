# Using the Reporting API to Understand Member Churn

## What is Churn — and Why Does it Matter?

Member churn is the rate at which people stop engaging with a rewards programme. A member who has not logged in for 90 days, never clicked on a reward, or gradually reduced their activity is a churn risk. Identifying those members early gives a partner the chance to act — a targeted offer, a re-engagement email, or a change in the reward catalogue — before that member is lost entirely.

The Reporting API provides the raw behavioural signals needed to build those churn calculations.

### The key terms in plain English

If you are new to churn analysis, these are the words you will see in the API responses and in this guide.

| Term | Plain-English meaning | In this API |
|---|---|---|
| **Churn** | A member who has left, or effectively left, the programme. | Counted as "not active": status is not `active`, or the member has cancelled, or their membership has lapsed without renewal. |
| **Churn rate** | The share of a group that has churned. | `churned / total`, returned as a decimal (`0.18` means 18%). |
| **Retention** | The opposite of churn: the share who are still here. | `remaining / initial`. Retention rate plus churn rate always equals 1 (100%). |
| **Cohort** | A group of members who joined in the same period. | Members grouped by the calendar month of `DateJoined`, labelled like `2025-03`. |
| **Segment** | A slice of your members that share a characteristic, so you can compare slices. | Members grouped by country or by member level. |
| **At risk** | Members who have not churned yet but look likely to. | In `/api/users/segments`, active members whose renewal is due within 30 days. See "How Each Number Is Calculated" below. |
| **Renewed / cancelled / expired** | Three different ways a membership can continue or end. | Based on the `DateRenewed`, `DateCancelled` and `RenewalDate` fields on the member record. |

> **Tip:** the built-in numbers are calculated from member record fields (`Status`, `DateJoined`, `DateCancelled`, `DateRenewed`, `RenewalDate`, `CountryName`, `MemberLevel`), not from login behaviour. They describe the membership lifecycle. The login and activity data described below describe engagement. The two views complement each other.

---

## What the API Tracks

The API exposes three behavioural data sets, all scoped automatically to the authenticated partner's own membership base.

### Login History (`/odata/TrackingLogins`)

Every time a member signs in, a login event is recorded with the member's ID and the exact timestamp. By querying this endpoint you can answer questions such as:

- When did this member last log in?
- How many members have not logged in within the last 60 days?
- Is there a group of members whose login frequency is declining month over month?

A member who has stopped logging in entirely is the clearest possible churn signal.

### Reward Activity (`/odata/TrackingActivities`)

Each time a member interacts with a reward — viewing the detail, claiming it, or redeeming it — an activity event is recorded. The activity record links the member to the specific reward and carries a type field that describes the nature of the interaction.

This data allows you to identify:

- Members who log in but never engage with any rewards (passive users at risk of disengagement).
- Which reward categories drive the most sustained engagement.
- Whether a member's activity level has dropped off after an initially active period.

### Reward Impressions (`/odata/TrackingImpressions`)

An impression is recorded each time a reward is displayed to a member. Comparing impressions against activities reveals whether members are seeing rewards but choosing not to engage with them — a subtle but important early-warning sign that the offer catalogue may not be resonating.

---

## How These Signals Combine into a Churn Picture

Used together, the three data sets paint a picture of member health:

| Signal | What it tells you |
|---|---|
| No logins in the last N days | Member is completely disengaged |
| Logins present but no reward activities | Member is visiting but not finding value |
| Falling activity count over time | Member engagement is declining |
| High impressions, zero activities | Rewards are visible but not compelling |

A partner's analytics team can pull from all three endpoints, join the records on the `UserId` field, and compute engagement scores, recency/frequency/monetary (RFM) style profiles, or simple last-active dates — all the building blocks of a churn model.

The API supports flexible filtering and date-range queries (via OData `$filter`) so it is straightforward to extract cohort-level data, for example all members whose last login was before a given date, without downloading the entire history.

---

## A Critical Requirement: Enhanced Member Data

> **The quality of any churn analysis depends directly on the quality of the member data the partner supplies.**

The API can only surface what is already stored against each member record. The `User` object returned across the tracking endpoints contains the following fields:

- `Email`
- `FirstName` / `LastName`
- `IsActive` flag
- `DateJoined` (when the member joined)
- `Status`, `MemberLevel`, `CountryName`
- `DateCancelled`, `DateRenewed`, `RenewalDate`
- `AccountsUsersOrgUnits` (the organisational segments the member belongs to)

If a partner provides only the minimum information needed to create an account — an email address and a name — the churn analysis will be limited to broad patterns across the whole membership base.

**To make churn analysis genuinely actionable, partners should supply richer member attributes at the point of registration and keep them updated.** Specifically:

- **Organisational unit / segment membership** — Grouping members by department, region, tier, or any other meaningful segment means churn can be spotted and addressed at the group level, not just individually. This is supplied through the `AccountsUsersOrgUnits` relationship and is already supported in the API.
- **Member tenure or join date** — Helps distinguish newly onboarded members (who are naturally less active) from long-standing members who are disengaging.
- **Member tier or loyalty level** — If the programme has tiering, knowing a member's level allows churn rates to be tracked separately by tier, which typically have very different engagement profiles.
- **Any other demographic or behavioural attributes** held by the partner — The more context that is attached to a member record, the more precisely a churn risk can be characterised and the more targeted the response can be.

Without this enhanced data, the API will still record every login, activity, and impression accurately — but the partner will only be able to answer "who is churning?" rather than "which segment is churning and why?"

---

## Built-in Churn Analytics Endpoints

The API also provides pre-computed churn metrics so partners do not need to build their own aggregation pipelines:

| Endpoint | Description |
|---|---|
| `GET /api/users/counts` | Total, active, churned, renewed, cancelled, and expired counts. Supports `joinedBefore` and `joinedAfter` date filters. |
| `GET /api/users/cohorts` | Cohort retention table by join month, showing how many members from each cohort are still active (last 24 months). |
| `GET /api/users/segments` | Churn rates broken down by country and member level (top 5 of each), including a count of high-risk users (renewal expiring within 30 days). |
| `GET /api/users/elastic` | Bulk export of users with login data. Useful for feeding external BI tools or churn models. |
| `GET /odata/UsersElastic` | OData-paged version of the above, suitable for large-scale extraction with `$filter` support on `DateJoined`. |

---

## How Each Number Is Calculated

All three built-in endpoints are scoped to the authenticated partner automatically. You never pass a partner ID. They are not held in the 30-minute cache, so the figures reflect your data at the moment of the request.

### The building-block definitions

"Now" means the current UTC time when the request is made. "Expiry date" means `RenewalDate` plus one year.

- **Active member**: `Status` is `active` (case-insensitive), **and** the member has no `DateCancelled` or it is in the future, **and** the member has no `RenewalDate` or its expiry date is still in the future.
- **Churned member** (in `/api/users/counts` and `/api/users/cohorts`): anyone who is not an active member. So `ChurnedUsers = TotalUsers - ActiveUsers`.
- **Expired member**: has a `RenewalDate` whose expiry date has passed **and** has no `DateRenewed`.

### `GET /api/users/counts`

| Field | How it is calculated |
|---|---|
| `TotalUsers` | Number of members for your partner (after the optional date filters). |
| `ActiveUsers` | Members meeting the "active member" definition. |
| `ChurnedUsers` | `TotalUsers - ActiveUsers`. |
| `RenewedUsers` | Members who have a `DateRenewed` value at all. |
| `CancelledUsers` | Members who have a `DateCancelled` value at all (even a future date). |
| `ExpiredUsers` | Members meeting the "expired member" definition. |
| `AtRiskUsers` | **Always `0`.** The code sets it to a fixed zero (a code comment says it is "calculated separately based on login activity", but no such calculation happens in this endpoint). Do not read `0` as "nobody is at risk". |

Two things to remember:

- `RenewedUsers`, `CancelledUsers` and `ExpiredUsers` overlap with each other and with `ChurnedUsers`, so **do not add them together**.
- For an at-risk figure, use `HighRiskCount` from `/api/users/segments` (below), or build your own rule from login data.

**Optional filters** (query string, ISO dates):

- `joinedBefore=2025-01-01` keeps members whose `DateJoined` is **on or before** that date.
- `joinedAfter=2024-01-01` keeps members whose `DateJoined` is **on or after** that date.
- Use both to look at one join window. Every count, including `TotalUsers`, is calculated on the filtered group.

```
GET /api/users/counts?joinedAfter=2024-01-01&joinedBefore=2024-12-31
```

### `GET /api/users/cohorts`

No parameters. It groups members by the year and month of `DateJoined` and returns one row per cohort:

| Field | Meaning |
|---|---|
| `CohortMonth` | Join month in `yyyy-MM` format, for example `2025-03`. |
| `InitialUsers` | How many members joined that month. |
| `RemainingUsers` | Members from that cohort who are active **today** (same "active member" definition). |
| `ChurnedUsers` | `InitialUsers - RemainingUsers`. |
| `RetentionRate` | `RemainingUsers / InitialUsers` (decimal; `0` if the cohort is empty). |
| `ChurnRate` | `ChurnedUsers / InitialUsers`. |

How to read it:

- It returns the **most recent 24 join months that contain at least one member**, newest first. A month with no sign-ups is absent rather than shown as zero.
- Members with no valid join date are left out.
- Retention is a **snapshot of today's status**, not "how many were still here after 3 months". Older cohorts naturally show lower retention because they have had longer to lapse.

### `GET /api/users/segments`

No parameters. It builds two lists: **by country** (`Category` = `Country`) and **by member level** (`Category` = `MemberLevel`). Members are placed using `CountryName` or `MemberLevel`; blank values go under `Unknown`.

| Field | Meaning |
|---|---|
| `Segment` | The country name or member level. |
| `Category` | `Country` or `MemberLevel`. |
| `TotalUsers` | Members in the segment. |
| `ChurnRate` | Churned members divided by `TotalUsers`. Here a member counts as churned if `Status` is not `active`, **or** `DateCancelled` is now or in the past, **or** their expiry date has passed with no `DateRenewed`. |
| `HighRiskCount` | The "at risk" number: members with status `active`, not cancelled, **with a `RenewalDate` whose expiry date falls before 30 days from now, and no `DateRenewed`**. |

How the list is cut down and sorted:

1. Each category is sorted by `ChurnRate`, highest first, and cut to the **top 5**.
2. The two lists are combined (up to 10 rows) and sorted again by `ChurnRate`, highest first.

Because of the top-5 cut you see only the worst-performing countries and levels, not all of them.

> **Heads-up on `HighRiskCount`:** the rule only has an upper limit ("before 30 days from now"). A member whose expiry date has already passed, but whose `Status` is still `active` and who never renewed, is also counted. Read it as "expiring soon, or overdue but still flagged active".

> **Why numbers can differ between endpoints:** `/api/users/segments` treats a member with a `DateRenewed` as not expired. `/api/users/counts` and `/api/users/cohorts` decide the active/churned split from `RenewalDate` alone. If your system sets `DateRenewed` but does not move `RenewalDate` forward, the overall churn rate from `counts` can be higher than the segment churn rates. Keep `RenewalDate` up to date when members renew.

---

## Worked Example

The JSON property names in the responses start with a lower-case letter (`totalUsers`, `cohortMonth`, `segment`); the tables above write them with a capital for readability.

Imagine a partner whose members who joined in 2024 are queried with `joinedAfter=2024-01-01&joinedBefore=2024-12-31`. `GET /api/users/counts` returns (sample numbers):

```json
{
  "totalUsers": 1000,
  "activeUsers": 820,
  "churnedUsers": 180,
  "renewedUsers": 410,
  "cancelledUsers": 95,
  "expiredUsers": 70,
  "atRiskUsers": 0
}
```

**Calculate the churn rate yourself:**

```
churn rate     = ChurnedUsers / TotalUsers = 180 / 1000 = 0.18  -> 18%
retention rate = ActiveUsers  / TotalUsers = 820 / 1000 = 0.82  -> 82%
check          = 18% + 82% = 100%
```

Other ratios you can derive:

```
cancellation rate = CancelledUsers / TotalUsers = 95 / 1000  = 9.5%
renewal share     = RenewedUsers   / TotalUsers = 410 / 1000 = 41%
```

Treat the renewal share as a rough indicator only: it divides by everybody, including members who are not yet due to renew.

**A cohort row** from `/api/users/cohorts`:

```json
{
  "cohortMonth": "2024-03",
  "initialUsers": 120,
  "remainingUsers": 90,
  "churnedUsers": 30,
  "retentionRate": 0.75,
  "churnRate": 0.25
}
```

Read it as: "Of the 120 people who joined in March 2024, 90 are still active today, so 75% are retained."

**A segment row** from `/api/users/segments`:

```json
{
  "segment": "Ireland",
  "category": "Country",
  "totalUsers": 200,
  "highRiskCount": 14,
  "churnRate": 0.22
}
```

Read it as: "22% of the 200 members in this country have churned, and 14 active members are due to expire within 30 days (or are overdue), so they are the people to contact now."

For a whole-base figure, call `/api/users/counts` with no filters. To compare periods, call it once per period with `joinedAfter` and `joinedBefore` and compare the results.

---

## Interpreting Results and Common Pitfalls

- **Do not read `AtRiskUsers: 0` as good news.** It is always zero in `/api/users/counts`. Use `HighRiskCount` from `/api/users/segments`, or your own login-based rule.
- **`joinedBefore` and `joinedAfter` filter on join date, not churn date.** A 2022 group will usually look worse than a 2025 group simply because it has had longer to churn.
- **The filters apply to `/api/users/counts` only.** `/api/users/cohorts` and `/api/users/segments` always cover your whole membership (cohorts are limited to the latest 24 join months).
- **Both date filters are inclusive.** A member who joined exactly on the boundary date is included.
- **Small segments can look dramatic.** A country with 2 members and 1 churned has a 50% churn rate and can top the list. Always read `TotalUsers` alongside `ChurnRate`.
- **Data quality drives accuracy.** If `Status`, `RenewalDate` or `DateCancelled` are not kept current, results will be off. This is the enhanced member data point made earlier.
- **Caching.** The three summary endpoints query live data on each call. The OData `Users` list and single-user lookups are cached for 30 minutes (check the `cachedAt` field), so figures you compute yourself from `/odata/Users` can lag the summary endpoints by up to 30 minutes. To force a fresh view, see [Cache Management](Reporting-Api-Cache-Management).
- **Time is UTC.** "Now" is the server's UTC time, so a membership expiring late in the day in your timezone may flip state a few hours earlier or later than you expect.

---

## Summary

The Reporting API provides a solid, real-time foundation for churn analysis: it tracks when members log in, what rewards they engage with, and what they are shown. Pre-built analytics endpoints (`/api/users/counts`, `/api/users/cohorts`, `/api/users/segments`) deliver ready-to-use churn metrics without custom aggregation. For deeper analysis, the raw OData endpoints let partners slice login, activity, and impression data by date range, member, reward, or organisational unit.

However, the API is only as powerful as the data behind it. **Partners who invest in supplying rich, accurate member profile data will be able to build far more precise churn models and take more targeted retention action as a result.**
