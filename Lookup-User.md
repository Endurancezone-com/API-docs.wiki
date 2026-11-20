# Lookup user

## What this does / when to use it

The lookup endpoints return the details of members that belong to your organisation (your "partner"). Use them to:

* check whether someone is already a member before you create them
* find a member's `Identifier`, status, level or renewal date
* get a member's personal login links (`LoginUrl` and `HubLoginUrl`)
* export members who joined since a given date

There are four ways to look members up. All of them return JSON, all require a Bearer token (see [Authorization](Authorisation-v2)), and you can only ever see your own members.

| I want to... | Endpoint |
|---|---|
| Find one member by email address or by my own member id | [`GET /v2/users`](#lookup-user-by-email-address-or-partnermemberid) |
| Find one member by their EZ Loyalty identifier | [`GET /v2/users/{identifier}`](#lookup-user-by-identifier) |
| List members at a level (Basic, Premium ...) | [`GET /v2/users/{level}/level`](Lookup-User-Levels) |
| List every member who joined on or after a date | [`GET /v2/users/all/{dateFrom}`](#lookup-users-who-joined-since-a-date) |

See also: [Version 2 endpoints](Version-2), [Org units](Org-Units), [Create New User](Create-New-User), [Country List](Country-List).

## Lookup user by email address or PartnerMemberId

Use the following endpoint to retrieve information related to a specific user. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the user that is being looked up.

```[GET] /v2/users?emailAddress={{emailAddress}}&memberId={{ID}}```

### Query string parameters

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| emailAddress | string | One of `emailAddress` / `memberId` | The member's email address. | Matched without regard to upper/lower case. Leading and trailing spaces are ignored when it is the only identifier supplied. URL-encode it (for example `+` as `%2B`). |
| memberId | string | One of `emailAddress` / `memberId` | Your unique identifier for this user (the `PartnerMemberId` you supplied when creating them). | Matched without regard to upper/lower case. See "How the member is found" below. |

If neither parameter is supplied the call returns `404` (not `400`).

### How the member is found

1. If `memberId` is supplied, the member whose `PartnerMemberId` equals it (not case sensitive) is returned.
2. If that finds nobody and `emailAddress` was also supplied, the email address is tried next. So `memberId` is checked first, and `emailAddress` is only a fallback.
3. If that finds nobody and **no** `emailAddress` was supplied, and `memberId` is a number, it is tried as the member's numeric `Identifier`.
4. If only `emailAddress` is supplied, the member with that email address is returned.

A member that has been cancelled has `_cancelled` added to the end of their stored email address (and it is removed again when they are renewed). To find a cancelled member, look them up by `memberId` or `Identifier`, not by their original email address.

### HTTP Response Values

````text
    200 - Successful lookup of members details
    401 - Missing, invalid or expired Bearer token
    404 - No matching user was found, or neither emailAddress nor memberId was supplied
````

### Response fields

The same member object is returned by every endpoint on this page, except where noted. Field names are exactly as shown (capitalised, as in the examples).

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


An org unit object has three properties: `Id` (integer, nullable), `Name` (string) and `Children` (array of org unit objects, or `null`/`[]` when none). No other properties are returned.

### Example 1: look up by email address

```text
GET /v2/users?emailAddress=jane.member@example.com HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer <token>
```

```json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.example.com/preload/example?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/example/default/?iframe=<member-key>",
    "Level": "Basic",
    "LastName": "Member",
    "Status": "Active",
    "FirstName": "Jane",
    "EmailAddress": "jane.member@example.com",
    "Identifier": 1000001,
    "ExternalMemberId": "your-identifier",
    "OrgUnits": null,
    "Action": null
}
```

### Example 1b: a member who belongs to org units

When the member belongs to org units, `OrgUnits` lists their top level units with children nested under `Children` (see the org unit object above). The leaf units at the deepest level have `"Children": null`; other units without children may show `[]` or `null`.

```json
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
    "ExternalMemberId": "your-identifier",
    "OrgUnits": [
        {
            "Children": [
                { "Children": [], "Id": 102, "Name": "Leamington" }
            ],
            "Id": 101,
            "Name": "Locations"
        }
    ],
    "Action": null
}
```


### Example 2: look up by your own member id (member not found)

```text
GET /v2/users?memberId=unknown-id-123 HTTP/1.1
Authorization: Bearer <token>
```

`HTTP/1.1 404 Not Found`

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "No matching AccountsUser found"
}
```

Note that the status code is `404` even though the `Result` text says `400`. Use the HTTP status code, not the `Result` text, in your code.

## Lookup user by identifier

Use the following endpoint to retrieve information related to a specific user. `identifier` must be specified to identify the user that is being looked up.

```[GET] /v2/users/{{identifier}}```

### Route parameters

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| identifier | integer (64 bit) | Yes | The member's `Identifier`, as returned when the member was created or by any other lookup. | Must be a whole number greater than zero. A value that is not a number is rejected with `400` and no body. |

### HTTP Response Values

````text
    200 - Successful lookup of members details
    400 - The identifier is not greater than zero (or is not a number)
    401 - Missing, invalid or expired Bearer token
    404 - The identifier for the user could not be found
````

Response fields are as in the table above, except that **this endpoint does not return `ExternalMemberId`** (it is always `null`). If you need your own member id, use the lookup by email address or `memberId` instead.

### Example 3: look up by identifier

```text
GET /v2/users/1000001 HTTP/1.1
Authorization: Bearer <token>
```

```json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.example.com/preload/example?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/example/default/?iframe=<member-key>",
    "Level": "Basic",
    "LastName": "Member",
    "Status": "Active",
    "FirstName": "Jane",
    "EmailAddress": "jane.member@example.com",
    "Identifier": 1000001,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
```

### Example 4: invalid identifier

```text
GET /v2/users/0 HTTP/1.1
```

`HTTP/1.1 400 Bad Request`

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "User identifier must be supplied and be non negative"
}
```

## Lookup users who joined since a date

Returns every member (of any status, including cancelled) whose join date is on or after the date you give. Use it to export or reconcile your newest members. There is no paging, so the whole list comes back in one response: use a recent date, and for a regular sync remember the time of your last successful run and ask only for members since then.

```[GET] /v2/users/all/{{dateFrom}}```

### Route parameters

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| dateFrom | date or date-time | Yes | Return members who joined on or after this moment. | ISO 8601, for example `2026-01-01` or `2026-01-01T00:00:00Z`. A value that cannot be read as a date is rejected with `400` and no body. A date with no time means midnight at the start of that day. Add a `Z` if you give a time, so there is no doubt about the time zone. |

### HTTP Response Values

````text
    200 - Success. The body is a list (an empty list `[]` if nobody joined on or after the date)
    400 - dateFrom is not a valid date
    401 - Missing, invalid or expired Bearer token
````

This endpoint does not return `404`: no matches is a `200` with an empty list. The list is not sorted and not paged.

### Response fields

A list of member objects. Each has the fields in the table above with these differences:

| Field | Difference |
|---|---|
| LoginUrl | Always `null` here. |
| HubLoginUrl | Always `null` here. |
| OrgUnits | Always `null` here. |
| ExternalMemberId | Returned (your `PartnerMemberId`). |
| CountryName | **Extra field.** The name of the member's country as stored by EZ Loyalty (string, nullable). See [Country List](Country-List). |

### Example 5: members who joined since 1 January 2026

```text
GET /v2/users/all/2026-01-01 HTTP/1.1
Authorization: Bearer <token>
```

```json
[
    {
        "CountryName": "UK",
        "RenewalDate": "2027-02-14",
        "API": "Members",
        "JoinDate": "2026-02-15",
        "LoginUrl": null,
        "HubLoginUrl": null,
        "Level": "Premium",
        "LastName": "Member",
        "Status": "Active",
        "FirstName": "Jane",
        "EmailAddress": "jane.member@example.com",
        "Identifier": 1000001,
        "ExternalMemberId": "your-identifier",
        "OrgUnits": null,
        "Action": null
    }
]
```

## Validation rules and errors

| Situation | Status | Body |
|---|---|---|
| No Bearer token, or the token has expired (they last 5 minutes) | 401 | None. Request a new token and retry. |
| `GET /v2/users` with no match, or with neither parameter | 404 | `{"Result": "400- NOT OK", "ResultDetails": "No matching AccountsUser found"}` |
| `GET /v2/users/{identifier}` where identifier is `0` or negative | 400 | `{"Result": "400- NOT OK", "ResultDetails": "User identifier must be supplied and be non negative"}` |
| `GET /v2/users/{identifier}` where identifier is not a number | 400 | None |
| `GET /v2/users/{identifier}` with an unknown identifier | 404 | `{"Result": "400- NOT OK", "ResultDetails": "No matching AccountsUser found"}` |
| `GET /v2/users/all/{dateFrom}` with an unreadable date | 400 | None |

## Common mistakes and tips

* **Trust the status code, not the `Result` text.** A not-found response is `404` but its `Result` text reads `400- NOT OK`.
* **Do not look a cancelled member up by their old email address.** Cancelling adds `_cancelled` to the stored email. Use `memberId` or the `Identifier`.
* **`memberId` is your id, not ours.** The EZ Loyalty id is `Identifier`. Passing a number as `memberId` will also work as an `Identifier` fallback, but only if no `emailAddress` was supplied and no member has that number as their `PartnerMemberId`.
* **Do not expect `ExternalMemberId` from `/v2/users/{identifier}`.** It is always `null` there.
* **Store the `Identifier`** when you create a member. It is the quickest and most reliable way to find them again.
* **Keep `LoginUrl` and `HubLoginUrl` private.** Each one signs the member in.
* **Do not cache a token for longer than 5 minutes.** On a `401`, request a new token and retry once.
* Dates are ISO 8601 (`yyyy-MM-dd`). Use `Z` on any date-time you send.

## Related pages

[Version 2 endpoints](Version-2) | [Lookup users by level](Lookup-User-Levels) | [Org units](Org-Units) | [Analytics](Analytics) | [Reporting](Reporting) | [Country List](Country-List) | [Authorization](Authorisation-v2)
