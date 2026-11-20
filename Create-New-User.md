# Create new user

## What this does / when to use it

Use this endpoint to register a brand new member (user) on your EZ Loyalty programme, for example when someone joins your gym or buys a membership. It fails with `409` if the member already exists, so use it when you know the user is new. If you are not sure whether the user already exists, use [Upsert User](Upsert-(Create-or-Update)-User) instead.

The member is created as `Active` with a renewal date one year ahead. The response contains the member's `Identifier` (keep this - it is used by [Manage User](Manage-User), [Cancel User](Cancel-User), [Extend User](Extend-User) and [Lookup User](Lookup-User)) and a `LoginUrl` you can send the member to.

You must first obtain a Bearer token - see [Authorization](Authorisation-v2).

A new user is created by POSTing the following JSON body to the endpoint:

## HTTP Response Values

````text
    200 - Successful creation of a new user
    400 - The payload sent is not correct or valid (missing required field, invalid Level or Country)
    401 - Missing, invalid or expired Bearer token
    409 - A user already exists with that email address or PartnerMemberId
````

`[POST] /v2/users/`

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

````json
{
    "EmailAddress": "email@ez-loyalty.com",
    "PartnerMemberId" : "your-identifier",
    "FirstName" : "FirstName",
    "LastName" : "LastName",
    "Country" :"UK",
    "Level" :"Basic",
    "OrgUnitLevels" : [
       "London Gymn",
       "Bristol Gymn"
    ]
}
````

## Request fields

Field names are not case sensitive (`emailAddress` and `EmailAddress` both work). Responses always use the casing shown below.

| Field | Type | Required | Description | Rules / Allowed values |
| ----- | ---- | -------- | ----------- | ---------------------- |
| FirstName | string | Yes (see anonymous note) | User first name | Must not be empty |
| LastName | string | Yes (see anonymous note) | User last name | Must not be empty |
| EmailAddress | string | Yes (see anonymous note) | User's email address | Must not be empty. Stored in lower case with surrounding spaces removed. Must be unique within your account. The API does not check the format of the address |
| PartnerMemberId | string | No (Yes for anonymous accounts) | Your unique identifier for this user | Free text, not case sensitive when matched. Must be unique within your account (unless your account is configured to check email only) |
| Country | string | Yes | The user's country | See [Country List](Country-List). Matched (not case sensitive) against the country name or code; `US` is treated as `USA`. Unknown values return 400 `Invalid Country` |
| Level | string | Yes | Membership level | Exactly one of `Basic`, `Basic Plus`, `Premium`, `Premium Plus` (case sensitive, with the space) |
| OrgUnitLevels | array of strings | No | Sub groups of your company the user belongs to | Each item is an org unit name (not case sensitive) or numeric org unit id, see [Org units](Org-Units). Items that do not match one of your org units are silently ignored (no error) |

If your account is set up to allow anonymous users, ```PartnerMemberId``` is required instead of ```FirstName```, ```LastName``` and ```EmailAddress``` (these then become optional). ```Country``` and ```Level``` are always required.

## Examples

### Minimal request

````json
{
    "EmailAddress": "jane@example.com",
    "FirstName": "Jane",
    "LastName": "Doe",
    "Country": "UK",
    "Level": "Basic"
}
````

Response (`200 OK`):

````json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=<member-key>",
    "Level": "Basic",
    "LastName": "Doe",
    "Status": "Active",
    "FirstName": "Jane",
    "EmailAddress": "jane@example.com",
    "Identifier": 15140131,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
````

### Full request

````bash
curl --location 'https://api.test.myezrewards.com/v2/users/' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "EmailAddress": "john@example.com",
    "PartnerMemberId": "your-identifier",
    "FirstName": "John",
    "LastName": "Smith",
    "Country": "UK",
    "Level": "Premium Plus",
    "OrgUnitLevels": ["London Gymn", "Bristol Gymn"]
}'
````

Response (`200 OK`):

```json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=<member-key>",
    "Level": "PremiumPlus",
    "LastName": "Smith",
    "Status": "Active",
    "FirstName": "John",
    "EmailAddress": "john@example.com",
    "Identifier": 15140131,
    "ExternalMemberId": "your-identifier",
    "OrgUnits": [
        { "Children": null, "Id": 101, "Name": "London Gymn" },
        { "Children": null, "Id": 102, "Name": "Bristol Gymn" }
    ],
    "Action": null
}
```

## Response fields

The `200` body is a single object with these properties (all are always present; a value that does not apply is `null`):

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| RenewalDate | string (date, `yyyy-MM-dd`) | Yes | The date the membership renews. One year from the join date, less one day | Date |
| API | string | No | Always `Members` | `Members` |
| JoinDate | string (date, `yyyy-MM-dd`) | No | The date the user joined (today, UTC) | Date |
| LoginUrl | string | Yes | Personal link for the member to access the rewards site. It contains a member specific key - treat it like a password and only send it to that member | URL |
| HubLoginUrl | string | Yes | Personal link for the member to access the hub. Same care as `LoginUrl` | URL |
| Level | string | Yes | The level without spaces | `Basic`, `BasicPlus`, `Premium`, `PremiumPlus` |
| LastName | string | Yes | The user's last name | Free text |
| Status | string | Yes | `Active` for a newly created user | `Active` |
| FirstName | string | Yes | The user's first name | Free text |
| EmailAddress | string | Yes | The user's email address, stored in lower case | Free text |
| Identifier | integer | No | The user's identifier. Use it in the route of the other user endpoints | Whole number |
| ExternalMemberId | string | Yes | The `PartnerMemberId` you supplied (null if none) | Free text |
| OrgUnits | array of org unit objects | Yes | Top level org units the user belongs to, with child units nested under `Children` | See below |
| Action | string | Yes | Always null for this endpoint (only used by [Upsert User](Upsert-(Create-or-Update)-User)) | `null` |

Each org unit object (in `OrgUnits` and, nested, in `Children`):

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| Id | integer | Yes | The org unit id | Whole number |
| Name | string | No | The org unit name | Free text |
| Children | array of org unit objects | Yes | Child org units of this unit, using this same shape (up to three levels below the top level unit). `null` or an empty list when the unit has no children | See above |

No other properties are returned (the optional `Parent` property used when [setting up org units](Org-Units) is never present in a user response).

An org unit with children looks like this (the same shape is used on every endpoint that returns `OrgUnits`):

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

- `Level` is returned without spaces (e.g. `BasicPlus`).
- `EmailAddress` is stored in lower case.
- `RenewalDate` is set to one year from the join date (less one day).
- `OrgUnits` only contains the top level org units, with their children nested under `Children`.
- The user record is created asynchronously: the `Identifier` is returned immediately, but a [Lookup User](Lookup-User) made in the first moments afterwards may not find the user yet. If you need to look the user up straight away, retry after a short delay.

## Validation rules and errors

Error bodies have this shape (the HTTP status code carries the meaning; `Result` is always the text `400- NOT OK`, even on a 409):

````json
{
    "ResultDetails": "FirstName is required",
    "Result": "400- NOT OK"
}
````

The error body has exactly these two properties, both strings, never null. Example `409 Conflict` response:

````json
{
    "ResultDetails": "A User already exists with that email address",
    "Result": "400- NOT OK"
}
````

| Status | ResultDetails | Cause |
| ------ | ------------- | ----- |
| 400 | `FirstName is required` | FirstName empty or missing (non anonymous accounts) |
| 400 | `LastName is required` | LastName empty or missing (non anonymous accounts) |
| 400 | `EmailAddress is required` | EmailAddress empty or missing (non anonymous accounts) |
| 400 | `PartnerMemberId is required` | PartnerMemberId empty or missing (anonymous accounts) |
| 400 | `Country is required` | Country empty or missing |
| 400 | `MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus` | Level empty, or not exactly one of the allowed values (it is case sensitive and `BasicPlus` without the space is rejected) |
| 400 | `Invalid Country` | Country is not one enabled for your account, see [Country List](Country-List) |
| 409 | `A User already exists with that email address` | Another user in your account has the same email address |
| 409 | `A User already exists with that PartnerMemberId` | Another user in your account has the same PartnerMemberId (not checked if your account is configured to check email only) |
| 401 | (no body) | Missing, invalid or expired Bearer token - see [Authorization](Authorisation-v2) |

Checks run in the order above; only the first failure is reported. A malformed JSON body is rejected with `400` by the platform before these checks run.

## Common mistakes and tips

- A cancelled user keeps a record with `_cancelled` added to the email address (see [Cancel User](Cancel-User)), so the original email address can be used to create a new user. To bring a cancelled user back instead, use [Renew User](Renew-User).
- Sending `BasicPlus` or `premium` as the level: use the exact values with the space and capitalisation (`Basic Plus`).
- Treating `409` as a failure when the user already exists is often fine - use [Upsert User](Upsert-(Create-or-Update)-User) if you want create-or-update behaviour.
- If an org unit name is misspelt it is silently dropped. Check the `OrgUnits` in the response, and see [Org units](Org-Units) for the available names and ids.
- Store the returned `Identifier` against your own record; it is the simplest key for later calls.
- Related: [Lookup User](Lookup-User), [Manage User](Manage-User), [Extend User](Extend-User), [Authorization](Authorisation-v2).
