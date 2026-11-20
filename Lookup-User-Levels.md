# Lookup users by level

## What this does / when to use it

Use this endpoint to list your members at a particular level (for example everyone on `Premium`), optionally narrowed to one status. It is meant for reports and reconciliation. To find one specific member, use [Lookup user](Lookup-User) instead. To list members by join date, see [Lookup users who joined since a date](Lookup-User#lookup-users-who-joined-since-a-date).

All calls need a Bearer token (see [Authorization](Authorisation-v2)) and only return your own members.

Use the following endpoint and query string parameters to fetch all users at the specified level.

`[GET] /v2/users/{{level}}/level`

## Parameters

### Route parameter

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| level | string | Yes | The level to list. | Acceptable values are: ```Basic```, ```BasicPlus```, ```Premium```, ```PremiumPlus``` (not case sensitive, **no spaces**). Any other value is not rejected, it simply matches nobody and returns `404`. |

### Query string parameters

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| page | integer | No | Defaults to `0`. | Currently applied as the **number of members to skip**, not a page number (see "Paging" below). Must not be negative. |
| pageSize | integer | No | How many members to return. Defaults to `100`. | Maximum `1000`. A larger value returns `400`. Must be greater than 0 (a value of `0` returns no members, so you get `404`). |
| status | string | No | Only return members with this status. Defaults to all statuses. | `Active` or `Cancelled`, not case sensitive. An unknown status matches nobody and returns `404`. |

## HTTP Response Values

````text
    200 - Successful lookup of members details (a list, 1 to pageSize members)
    400 - Page size too large (pageSize is more than 1000)
    401 - Missing, invalid or expired Bearer token
    404 - No users were found for the level/status/page specified
````

Note that `404` is also what you get when you ask for a page beyond the last one. It does not necessarily mean the level is wrong.

## Paging

Results are returned in batches of `pageSize`. In the current version of the API the `page` value is used as the **number of records to skip**. So with `pageSize=100`, the first batch is `page=0`, the second is `page=100`, the third is `page=200`, and so on. (`page=1` would skip just one member.) The list has no guaranteed sort order, so do not add or cancel members while you are paging, or the same member may appear twice or be missed.

A paging loop therefore looks like this:

```text
offset = 0
pageSize = 1000
repeat:
    call GET /v2/users/Premium/level?page={offset}&pageSize=1000
    if status is 404: stop (no more members)
    process the list
    if the list has fewer than pageSize members: stop
    offset = offset + pageSize
```

Because the meaning of `page` is likely to be tidied up in a later version, check this page again if your paging stops behaving as expected.

## Response fields

The response is a list of member objects. Field names are exactly as shown.

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| RenewalDate | string (date, `yyyy-MM-dd`) | Yes | The date the membership renews or expires | Date |
| API | string | No | Always `Members` | `Members` |
| JoinDate | string (date, `yyyy-MM-dd`) | No | The date the user joined | Date |
| LoginUrl | string | Yes | Personal link for the member to access the rewards site. It contains a member specific key - treat it like a password and only send it to that member | URL |
| HubLoginUrl | string | Yes | Personal link for the member to access the hub. Same care as `LoginUrl` | URL |
| Level | string | Yes | The level without spaces | `Basic`, `BasicPlus`, `Premium`, `PremiumPlus` |
| LastName | string | Yes | The user's last name | Free text |
| Status | string | Yes | The member's status | `Active`, `Cancelled` (other values such as `InActive` can occur for some integrations) |
| FirstName | string | Yes | The user's first name | Free text |
| EmailAddress | string | Yes | The user's email address as stored (lower case). Ends in `_cancelled` for a cancelled user | Free text |
| Identifier | integer | No | The user's identifier, used in the route of the other user endpoints | Whole number |
| ExternalMemberId | string | Yes | Your `PartnerMemberId` for the user | Free text |
| OrgUnits | array of org unit objects | Yes | Top level org units the user belongs to, with children nested under `Children` | See the org unit object below |
| Action | string | Yes | Not used by lookups. Always `null` | `null` |

Each org unit object (in `OrgUnits` and, nested, in `Children`):

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| Id | integer | Yes | The org unit id | Whole number |
| Name | string | No | The org unit name | Free text |
| Children | array of org unit objects | Yes | Child org units of this unit, using this same shape. `null` or an empty list when there are none | See above |

An org unit with nested children looks like this:

```json
{
    "Children": [
        {
            "Children": [
                { "Children": null, "Id": 103, "Name": "Room 1" }
            ],
            "Id": 102,
            "Name": "Bristol Gymn"
        }
    ],
    "Id": 101,
    "Name": "South West"
}
```

No other properties are returned.

## Example 1: first page of Active Premium members

```text
GET /v2/users/Premium/level?pageSize=2&status=Active HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer <token>
```

`HTTP/1.1 200 OK`

```json
[
    {
        "RenewalDate": "2027-05-26",
        "API": "Members",
        "JoinDate": "2026-05-27",
        "LoginUrl": "https://rewards.example.com/preload/example?iframe=<member-key>",
        "HubLoginUrl": "https://landing.myezrewards.com/example/default/?iframe=<member-key>",
        "Level": "Premium",
        "LastName": "Member",
        "Status": "Active",
        "FirstName": "Jane",
        "EmailAddress": "jane.member@example.com",
        "Identifier": 1000001,
        "ExternalMemberId": "your-identifier-1",
        "OrgUnits": null,
        "Action": null
    },
    {
        "RenewalDate": "2027-06-01",
        "API": "Members",
        "JoinDate": "2026-06-02",
        "LoginUrl": "https://rewards.example.com/preload/example?iframe=<member-key>",
        "HubLoginUrl": "https://landing.myezrewards.com/example/default/?iframe=<member-key>",
        "Level": "Premium",
        "LastName": "Example",
        "Status": "Active",
        "FirstName": "Sam",
        "EmailAddress": "sam.example@example.com",
        "Identifier": 1000002,
        "ExternalMemberId": "your-identifier-2",
        "OrgUnits": [
            {
                "Children": [],
                "Id": 101,
                "Name": "Locations"
            }
        ],
        "Action": null
    }
]
```

## Example 2: the second page (skip the first 2)

```text
GET /v2/users/Premium/level?page=2&pageSize=2&status=Active HTTP/1.1
Authorization: Bearer <token>
```

When there is nothing left to return:

`HTTP/1.1 404 Not Found`

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "No matching AccountsUser found"
}
```

The status code is `404` even though the `Result` text reads `400`.

## Example 3: page size too large

```text
GET /v2/users/Basic/level?pageSize=5000 HTTP/1.1
```

`HTTP/1.1 400 Bad Request`

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "Page Size cannot be bigger than 1000"
}
```

## Validation rules and errors

| Situation | Status | Body |
|---|---|---|
| Missing, invalid or expired Bearer token (tokens last 5 minutes) | 401 | None. Request a new token and retry. |
| `pageSize` greater than 1000 | 400 | `{"Result": "400- NOT OK", "ResultDetails": "Page Size cannot be bigger than 1000"}` |
| `page` or `pageSize` is not a whole number | 400 | None |
| No members match (unknown level, unknown status, empty level, or past the last page) | 404 | `{"Result": "400- NOT OK", "ResultDetails": "No matching AccountsUser found"}` |

## Common mistakes and tips

* **Write levels without spaces.** `BasicPlus`, not `Basic Plus`. (When you *create* a user the level is written with a space, `Basic Plus`, and is stored and returned as `BasicPlus`. See [Create New User](Create-New-User).)
* **Stop on `404`, but do not treat it as an error.** It is how this endpoint tells you the list has ended or is empty.
* **`page` is a record offset today**, so advance it by `pageSize` each time, not by 1.
* **Keep `pageSize` at 1000 or less.** Use the maximum to make fewer calls.
* **Do not change the member list while you page** (create, cancel, renew), or you may skip or repeat members.
* **Filter with `status=Active`** if you only need current members, as the default includes cancelled ones.

## Related pages

[Version 2 endpoints](Version-2) | [Lookup user](Lookup-User) | [Org units](Org-Units) | [Analytics](Analytics) | [Reporting](Reporting) | [Country List](Country-List) | [Authorization](Authorisation-v2)
