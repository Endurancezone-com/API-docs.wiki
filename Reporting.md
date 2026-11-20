# Reporting

## What this does / when to use it

Per-user login and reward activity for your users within a date range. Use it when you need to know **which member** logged in and which rewards they clicked, for example to feed your own CRM or to find your most engaged members. For summarised statistics on logins, reward activity and impressions see [Analytics](Analytics).

> This is the simple report in the Admin API. For flexible filtering, sorting and large exports, see the separate EZ Loyalty Reporting API (linked from the [home page](Home)).

All calls need a Bearer token (see [Authorization](Authorisation-v2)) and only return your own members.

## HTTP Response Values

````text
    200 - Successful call of the api
    400 - Invalid query string parameters
    401 - Missing, invalid or expired Bearer token
````

`[GET] /v2/reports/users/activity?fromDate=2020-01-01&toDate=2020-01-31&page=0&size=10000`

## Query string parameters

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| fromDate | date-time | Yes | The start date of the report | ISO 8601, for example `2026-01-01` or `2026-01-01T00:00:00Z`. Missing or unreadable returns `400`. |
| toDate | date-time | Yes | The end date of the report | ISO 8601. A date with no time means midnight at the start of the day, so `toDate=2026-01-31` leaves out 31 January. Use `2026-01-31T23:59:59Z` to include the whole day. Missing or unreadable returns `400`. |
| page | integer | No | Zero based page number. Defaults to ```0``` | Must not be negative. |
| size | integer | No | Page size. Defaults to ```10000``` | There is no maximum. Must be greater than 0 (a value of `0` returns no data). |

The report only looks at records whose time falls between `fromDate` and `toDate` (both ends included). There is no check that `fromDate` is before `toDate`.

## What is returned

Only users with at least one login in the date range (on the page requested) are returned. Each user lists their logins and their reward activity within the date range. Each list is newest first.

Reward activity is listed for the user only when it belongs to a reward. The activity `Type` is shown as `Clicked Reward Tile` (the member clicked a reward tile) or `Navigated To Brand Site` (the member went on to the brand's site); any other recorded type is shown as it is stored.

## Response fields

Field names are exactly as shown (capitalised).

| Field | Type | Nullable | Description | Allowed values |
|---|---|---|---|---|
| Data | array of user objects | Yes | One entry per user. `null` when there is nothing on this page. | See below |
| Data[].UserId | integer | No | The member's `Identifier` (as in [Lookup user](Lookup-User)). | Whole number |
| Data[].Email | string | Yes | The member's email address. | Free text |
| Data[].Logins | array of login/activity records | Yes | The member's logins on this page. | See below |
| Data[].Activity | array of login/activity records | No (may be empty `[]`) | The member's reward activity on this page. | See below |
| RecordCount | integer | No | Currently always `0`. Do not rely on it. | `0` |
| PageTotal | integer | No | Currently always `0`. Do not rely on it. | `0` |
| CurrentPage | integer | No | The `page` you asked for. | Whole number, 0 or more |

Each entry in `Logins` and `Activity` (both lists use the same record shape, with exactly these six properties):

| Field | Type | Nullable | Description | Allowed values |
|---|---|---|---|---|
| Id | integer | No | Identifier of this login or activity record. | Whole number |
| CreatedAt | string (date-time) | No | When it happened (ISO 8601). | Date-time |
| Type | string | No | `Login` for logins; for activity see "What is returned". | `Login`, `Clicked Reward Tile`, `Navigated To Brand Site`, others possible |
| UserId | integer | Yes | The member's `Identifier`. | Whole number |
| BrandName | string | Yes | The reward's brand. `null` for logins. | Free text |
| RewardTitle | string | Yes | The reward's title. `null` for logins. | Free text |

A successful response looks like:

`HTTP/1.1 200 Ok`

```json
{
  "Data": [
    {
      "Activity": [
        {
          "Id": 5001,
          "CreatedAt": "2020-01-01T10:15:00Z",
          "Type": "Clicked Reward Tile",
          "UserId": 1000001,
          "BrandName": "Example Brand",
          "RewardTitle": "Coffee Voucher"
        }
      ],
      "Email": "jane.member@example.com",
      "Logins": [
        {
          "Id": 9001,
          "CreatedAt": "2020-01-01T10:00:00Z",
          "Type": "Login",
          "UserId": 1000001,
          "BrandName": null,
          "RewardTitle": null
        }
      ],
      "UserId": 1000001
    }
  ],
  "RecordCount": 0,
  "PageTotal": 0,
  "CurrentPage": 0
}
```

## Paging

`page` is a true page number: page `0` is the first `size` records, page `1` the next `size`, and so on. The login list and the activity list are each paged by the same `page` and `size`, and users are built from the logins on the page. Therefore:

* A page holds up to `size` login events and up to `size` activity events, not `size` users.
* A user with many logins can appear on more than one page. Combine entries with the same `UserId` yourself.
* Activity is only shown for users who have a login on the same page.
* Because `RecordCount` and `PageTotal` are not filled in, you find the end by asking for pages until `Data` comes back `null` (or empty).

To avoid gaps, ask for short date ranges (for example one day or one week at a time) with a `size` big enough that one page holds everything for that range. If a range returns exactly `size` logins, ask for the next page as well.

```text
page = 0
repeat:
    call GET /v2/reports/users/activity?fromDate=...&toDate=...&page={page}&size=10000
    if Data is null or empty: stop
    merge Data into your results by UserId
    page = page + 1
```

## Example 1: one day of activity

```text
GET /v2/reports/users/activity?fromDate=2026-03-01T00:00:00Z&toDate=2026-03-01T23:59:59Z HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer <token>
```

The response is as in the example above.

## Example 2: nothing in the range

```text
GET /v2/reports/users/activity?fromDate=2026-03-01&toDate=2026-03-02&page=0&size=100 HTTP/1.1
Authorization: Bearer <token>
```

`HTTP/1.1 200 Ok`

```json
{
  "Data": null,
  "RecordCount": 0,
  "PageTotal": 0,
  "CurrentPage": 0
}
```

## Example 3: missing date

```text
GET /v2/reports/users/activity?fromDate=2026-03-01 HTTP/1.1
```

`HTTP/1.1 400 Bad Request` (no body)

## Validation rules and errors

| Situation | Status | Body |
|---|---|---|
| `fromDate` or `toDate` missing | 400 | None |
| A date, `page` or `size` that is not valid | 400 | None |
| Missing, invalid or expired Bearer token (they last 5 minutes) | 401 | None. Request a new token and retry. |
| No logins in the range / page | 200 | `Data` is `null` |

## Common mistakes and tips

* **Do not stop after one page** if you used a small `size`. Keep going until `Data` is `null`.
* **A date-only `toDate` excludes that day.** Use a time of `23:59:59Z`, or the next day's date.
* **Send `Z` on date-times** so the time zone is clear. Times in the response are ISO 8601 too.
* **Merge by `UserId`** when a user appears on more than one page.
* **Do not use `RecordCount` or `PageTotal`**: they are currently `0`.
* Want totals instead of detail? Use [Analytics](Analytics).

## Related pages

[Version 2 endpoints](Version-2) | [Lookup User](Lookup-User) | [Org units](Org-Units) | [Analytics](Analytics) | [Country List](Country-List) | [Authorization](Authorisation-v2)
