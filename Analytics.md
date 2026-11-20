# Analytics `/v2/meta/` Endpoint Documentation

## Overview
The Meta API endpoint provides access to analytical data about rewards usage for a partner within a specified date range. This endpoint requires authentication and returns structured metadata and analytics specific to the authenticated partner's rewards program usage, including login counts, reward activities, and impression data.

## What this does / when to use it

Call this endpoint when you want a **summary** for a period: how many times your members logged in, which rewards they interacted with, and how often rewards were shown. It returns totals, not individual members, so the response stays small. If you need to know *which member* did something, use [Reporting](Reporting) (per-user activity) instead.

Typical uses: a monthly engagement dashboard, or checking that a campaign increased logins.

## Endpoint Details

**URL**: `/v2/meta/`  
**Method**: GET  
**Authentication**: Required (Bearer token, see [Authorization](Authorisation-v2))  

## Request Parameters

Both parameters go in the query string.

| Name | Type | Required | Description | Rules |
|-----------|----------|----------|---------------------------------------------------|-------|
| fromDate  | DateTime | Yes      | The start date of the range to retrieve metadata  | ISO 8601, for example `2026-01-01` or `2026-01-01T00:00:00Z`. Included in the range. |
| toDate    | DateTime | Yes      | The end date of the range to retrieve metadata    | ISO 8601. Included in the range, **up to that exact moment**. A date with no time means midnight at the start of the day, so `toDate=2026-01-31` leaves out everything that happened on 31 January. Use `2026-01-31T23:59:59Z` (or the next day's date) to include the whole day. |

There is no limit on the length of the range and no paging.

## Data Collected

The endpoint aggregates the following data points:

1. **Logins**: Number of user logins (total and unique users) within the specified date range for the partner
2. **Reward Activities**: Tracked user interactions with rewards, grouped by reward title and type
3. **Impressions**: Data on how many times rewards have been displayed

## Responses

### Success Response

**Code**: 200 OK  
**Content Type**: application/json  
**Response Body**: an object with the fields below. Field names are exactly as shown (capitalised).

```json
{
  "TotalLogins": 1234,
  "UniqueLogins": 480,
  "Activities": [
    {
      "Title": "Reward Title",
      "Total": 85,
      "Type": "Click",
      "UniqueUsers": 42,
      "Brand": "BrandName"
    }
  ],
  "Impressions": [
    {
      "Title": "Reward Title",
      "Total": 2500,
      "Type": "RewardType",
      "Brand": "BrandName"
    }
  ]
}
```

#### Field Definitions

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| TotalLogins | integer | No | The total number of user logins (every login counts) in the date range for the partner |
| UniqueLogins | integer | No | The number of distinct users who logged in during the date range |
| Activities | array | No (may be empty) | Reward activities in the date range, grouped by reward title and activity type |
| Activities[].Title | string | Yes | The title of the reward associated with the activity |
| Activities[].Total | integer | No | The total count of this activity type for the reward |
| Activities[].Type | string | Yes | The type of activity, as recorded, for example `Click` (a click on a reward tile) or `RewardURL` (a visit to the brand's site). Other values can occur. This summary shows the raw value; the [per-user report](Reporting) shows the friendlier names `Clicked Reward Tile` and `Navigated To Brand Site` for those two. |
| Activities[].UniqueUsers | integer | No | Number of distinct users who performed this activity |
| Activities[].Brand | string | Yes | The brand name associated with the reward |
| Impressions | array | No (may be empty) | Impressions (views) of rewards, grouped by reward |
| Impressions[].Title | string | Yes | The title of the reward |
| Impressions[].Total | integer | No | The total number of impressions for this reward |
| Impressions[].Type | string | Yes | The type of the reward |
| Impressions[].Brand | string | Yes | The brand name associated with the reward |

### Error Responses

**Code**: 400 Bad Request  
**Conditions**: When `fromDate` or `toDate` is missing or is not a valid date. No body is returned.

**Code**: 404 Not Found  
**Conditions**: When either `fromDate` or `toDate` is supplied as the minimum date (`0001-01-01`)  
**Content Type**: application/json  
**Response Body**: `Result` / `ResultDetails` (note the status code is `404` even though `Result` says `400`)

Example:
```json
{
  "ResultDetails": "No From Date Supplied",
  "Result": "400- NOT OK"
}
```

OR

```json
{
  "ResultDetails": "No To Date Supplied",
  "Result": "400- NOT OK"
}
```

**Code**: 401 Unauthorized  
**Conditions**: The Bearer token is missing, invalid or expired (tokens last 5 minutes)

## Validation rules and errors

| Situation | Status | Body |
|---|---|---|
| `fromDate` or `toDate` not supplied | 400 | None |
| `fromDate` or `toDate` cannot be read as a date | 400 | None |
| `fromDate` is `0001-01-01` | 404 | `{"ResultDetails": "No From Date Supplied", "Result": "400- NOT OK"}` |
| `toDate` is `0001-01-01` | 404 | `{"ResultDetails": "No To Date Supplied", "Result": "400- NOT OK"}` |
| Missing, invalid or expired Bearer token | 401 | None |

There is no check that `fromDate` is before `toDate`. If it is not, nothing matches and you get zero totals and empty lists with a `200`.

## Examples

### Example 1: summary for January

```text
GET /v2/meta/?fromDate=2026-01-01T00:00:00Z&toDate=2026-01-31T23:59:59Z HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer <token>
```

`HTTP/1.1 200 OK`

```json
{
  "TotalLogins": 1234,
  "UniqueLogins": 480,
  "Activities": [
    { "Title": "Coffee Voucher", "Total": 85, "Type": "Click", "UniqueUsers": 42, "Brand": "Example Brand" },
    { "Title": "Coffee Voucher", "Total": 20, "Type": "RewardURL", "UniqueUsers": 18, "Brand": "Example Brand" }
  ],
  "Impressions": [
    { "Title": "Coffee Voucher", "Total": 2500, "Type": "RewardType", "Brand": "Example Brand" }
  ]
}
```

### Example 2: missing end date

```text
GET /v2/meta/?fromDate=2026-01-01 HTTP/1.1
```

`HTTP/1.1 400 Bad Request` (no body)

### Example 3: a quiet period

```text
GET /v2/meta/?fromDate=2026-02-01&toDate=2026-02-02 HTTP/1.1
```

```json
{ "TotalLogins": 0, "UniqueLogins": 0, "Activities": [], "Impressions": [] }
```

## Common mistakes and tips

* **`toDate` is a moment, not a whole day.** A date-only `toDate` stops at midnight at the start of that day.
* **Send the time zone.** Add `Z` to date-times (`2026-01-31T23:59:59Z`) so the range does not depend on how the date is interpreted.
* **Both dates are required.** Leaving one out is a `400`.
* **`TotalLogins` counts every login**, `UniqueLogins` counts people. Do not add them together.
* **Do not hard-code the list of `Type` values.** Treat `Type` as free text.
* Need per-member detail? Use [Reporting](Reporting).
* Tokens last 5 minutes. On a `401`, request a new token and retry once.

## Security

- This endpoint requires a valid Bearer token for authentication
- The user's partner ID is extracted from the token and used to scope the data

## Related Endpoints

See [Org units](Org-Units):

- `/v2/meta/OrgUnitLevels` (GET) - Retrieves organization unit levels for the authenticated partner
- `/v2/meta/OrgUnitLevels` (POST) - Saves organization unit levels for the authenticated partner
- `/v2/meta/OrgUnitLevels` (PATCH) - Updates organization unit levels for the authenticated partner

Related pages: [Version 2 endpoints](Version-2) | [Lookup User](Lookup-User) | [Reporting](Reporting) | [Country List](Country-List) | [Authorization](Authorisation-v2)
