
# Manage user

## What this does / when to use it

Use this endpoint to edit an existing user's details - most commonly to upgrade or downgrade their level (e.g. Basic -> Premium) or to correct their name, country or org units. If you only want to change the level, see [Change level only](#change-level-only-patch-v2userslevel) at the bottom of this page. To create users see [Create New user](Create-New-User) or [Upsert User](Upsert-(Create-or-Update)-User). You need a Bearer token - see [Authorization](Authorisation-v2).

User details can be edited by submitting a request to the manage user endpoint including all required information. The user is identified by the ```identifier``` in the route.

When a user manage request is received, if a user exists with a matching identifier, that record will be updated to reflect the submitted information. The fields that are updated are:

- First Name
- Last Name
- Level
- Country (only if the submitted value is a recognised country, otherwise the existing country is kept)
- PartnerMemberId (cleared if omitted - always send it if the user has one)
- Org units (only when a non empty ```OrgUnitLevels``` list is supplied)

The email address of the user is not changed by this endpoint (to change a user's email address use [Change email address](#change-email-address-patch-v2usersemailaddress) below). The user's status and renewal date are not changed either (a cancelled user stays cancelled - see [Renew User](Renew-User)).

Managing members would typically be used to upgrade or downgrade a User level i.e. Basic -> Premium, Premium -> Premium Plus, Premium -> Basic etc…

If no user matches the identifier, the API then tries to find the user using the ```PartnerMemberId``` and, failing that, the ```EmailAddress``` in the body. Only if that also finds nothing is a 404 returned.

## HTTP Response Values

````text
    200 - Successfully updated the supplied user
    400 - The payload sent is not correct or valid (missing required field, invalid Level)
    401 - Missing, invalid or expired Bearer token
    404 - The identifier (and email/PartnerMemberId) could not be found (the response body text is ```400- NOT OK```)
    500 - The update failed unexpectedly (body is a problem document whose detail starts "User subscription not updated - ")
````

```[PATCH] /v2/users/{{identifier}}```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

| Route Parameter        | Description               |
| ----------        | -------------               |
| identifier      | User's identifier (the `Identifier` returned by the create/lookup APIs), a number - Required          |

Managing a membership by PATCHing the following JSON body to the endpoint:

````json
{
    "emailAddress": "test@ez-loyalty.com",
    "firstName" : "FirstName",
    "lastName" : "LastName",
    "country" :"UK",
    "level" :"Basic",
    "partnerMemberId" : "your-identifier",
    "OrgUnitLevels" : [
       "London Gymn",
       "Bristol Gymn"
    ]
}
````

| Field      | Type | Required | Description | Rules / Allowed values |
| ---------- | ---- | -------- | ----------- | ---------------------- |
| EmailAddress    | string | Yes (see anonymous note) | Must be present to pass validation. It is NOT written to the user by this endpoint; it is only used to find the user if the identifier does not match | Must not be empty |
| PartnerMemberId | string | No (Yes for anonymous accounts) | Your unique identifier for this user | Overwrites the stored value; an omitted value clears it |
| FirstName       | string | Yes (see anonymous note) | User first name | Must not be empty |
| LastName        | string | Yes (see anonymous note) | User last name | Must not be empty |
| Country         | string | Yes | User's country, see [Country List](Country-List) | Not case sensitive; `US` = `USA`. Use a country name or code from the [Country List](Country-List). Additional countries can be enabled as part of onboarding. An unrecognised country does not cause an error on this endpoint - the user's existing country is left unchanged |
| Level     | string | Yes | New membership level | Exactly one of ```Basic```, ```Basic Plus```, ```Premium```, ```Premium Plus``` (case sensitive). Stored without spaces |
| OrgUnitLevels | array of strings | No | Org unit names or ids, see [Org units](Org-Units) | Replaces the user's existing org units when the list contains at least one value that matches one of your org units. If empty or omitted the existing org units are left untouched. Org units the member received through a survey are never removed. Unmatched names are ignored |

If your account is set up to allow anonymous users, ```PartnerMemberId``` is required instead of ```FirstName```, ```LastName``` and ```EmailAddress```. ```Country``` and ```Level``` are always required.

## Examples

### Minimal request

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/15140131' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "EmailAddress": "jane@example.com",
    "FirstName": "Jane",
    "LastName": "Doe",
    "Country": "UK",
    "Level": "Premium"
}'
````

Response (`200 OK`) for the minimal request (no PartnerMemberId and no org units stored):

````json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=<member-key>",
    "Level": "Premium",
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

See the JSON body above. A successful response looks like:

````json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=<member-key>",
    "Level": "Basic",
    "LastName": "LastName",
    "Status": "Active",
    "FirstName": "FirstName",
    "EmailAddress": "test@ez-loyalty.com",
    "Identifier": 15140131,
    "ExternalMemberId": "your-identifier",
    "OrgUnits": [
        { "Children": null, "Id": 101, "Name": "London Gymn" },
        { "Children": null, "Id": 102, "Name": "Bristol Gymn" }
    ],
    "Action": null
}
````

### Response fields

The `200` body (for all three routes on this page) is a single object. All properties are always present; a value that does not apply is `null`. `Action` is always `null` here.

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| RenewalDate | string (date, `yyyy-MM-dd`) | Yes | The date the membership renews or expires | Date |
| API | string | No | Always `Members` | `Members` |
| JoinDate | string (date, `yyyy-MM-dd`) | No | The date the user joined | Date |
| LoginUrl | string | Yes | Personal link for the member to access the rewards site. It contains a member specific key - treat it like a password and only send it to that member | URL |
| HubLoginUrl | string | Yes | Personal link for the member to access the hub. Same care as `LoginUrl` | URL |
| Level | string | Yes | The level without spaces | `Basic`, `BasicPlus`, `Premium`, `PremiumPlus` |
| LastName | string | Yes | The user's last name | Free text |
| Status | string | Yes | The user's status | `Active`, `Cancelled` (other values such as `InActive` can occur for some integrations) |
| FirstName | string | Yes | The user's first name | Free text |
| EmailAddress | string | Yes | The user's email address as stored (lower case). Ends in `_cancelled` for a cancelled user | Free text |
| Identifier | integer | No | The user's identifier, used in the route of the other user endpoints | Whole number |
| ExternalMemberId | string | Yes | Your `PartnerMemberId` for the user | Free text |
| OrgUnits | array of org unit objects | Yes | Top level org units the user belongs to, with children nested under `Children` | See the org unit object below |
| Action | string | Yes | Which operation was carried out. Only set by [Upsert User](Upsert-(Create-or-Update)-User) | `New`, `Update`, or `null` |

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

`EmailAddress` in the response is the user's stored email address. `Action` is always null here.

## Validation rules and errors

Error bodies are `{ "ResultDetails": "<message>", "Result": "400- NOT OK" }`.

| Status | Message | Cause |
| ------ | ------- | ----- |
| 400 | `FirstName is required` / `LastName is required` / `EmailAddress is required` | Empty or missing (non anonymous accounts) |
| 400 | `PartnerMemberId is required` | Empty or missing (anonymous accounts) |
| 400 | `Country is required` | Country empty or missing |
| 400 | `MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus` | Level empty or not an allowed value |
| 404 | `No matching User found with provided email address/RewardPartner AccountsUser id` (in `ResultDetails`, with `Result` = `400- NOT OK`) | No user found for the identifier, PartnerMemberId or email |
| 500 | `User subscription not updated - <reason>` | Unexpected failure |
| 401 | (no body) | Missing, invalid or expired Bearer token |

### Error response examples

`400 Bad Request` (validation, two string properties, never null):

```json
{
    "ResultDetails": "MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus",
    "Result": "400- NOT OK"
}
```

`404 Not Found`:

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "No matching User found with provided email address/RewardPartner AccountsUser id"
}
```

`500 Internal Server Error` (standard problem document):

```json
{
    "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "detail": "User subscription not updated - <reason>"
}
```

The same three error bodies are returned by the two other routes on this page (change level, change email address).


## Common mistakes and tips

- Sending only the field you want to change. This is a full update: FirstName, LastName, EmailAddress, Country and Level are all mandatory, and PartnerMemberId is cleared if omitted. Look the user up first with [Lookup User](Lookup-User) and send back the unchanged values.
- Expecting the email address to change. It does not on this endpoint - use the change email route below.
- Expecting `OrgUnitLevels: []` to remove org units. It does not.
- Using a level such as `BasicPlus` (no space) - it is rejected.
- Trying to manage a cancelled user to bring them back: managing does not change status. Use [Renew User](Renew-User) or [Extend User](Extend-User).
- Related: [Create New user](Create-New-User), [Upsert User](Upsert-(Create-or-Update)-User), [Cancel User](Cancel-User), [Lookup User](Lookup-User), [Org units](Org-Units), [Country List](Country-List).

## Change level only: `[PATCH] /v2/users/level`

### What this does / when to use it

A shortcut for upgrading or downgrading a user when you do not want to resend their other details. The user's name, country, PartnerMemberId, status, renewal date and org units are left as they are; only the level changes. The user is found by email address.

```[PATCH] /v2/users/level?emailAddress={{emailAddress}}```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

| Query parameter | Type | Required | Description |
| --------------- | ---- | -------- | ----------- |
| emailAddress | string | Yes | Email address of the user to change (not case sensitive). It is also written back to the user, lower-cased |

Body:

````json
{
    "Level": "Premium"
}
````

| Field | Type | Required | Description | Rules / Allowed values |
| ----- | ---- | -------- | ----------- | ---------------------- |
| Level | string | Yes | New membership level | Use one of ```Basic```, ```Basic Plus```, ```Premium```, ```Premium Plus```. Spaces are removed when stored (so `Basic Plus` is returned as `BasicPlus`). This endpoint does not validate the value, so a wrong value is saved as sent - take care to use the exact values |

Example:

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/level?emailAddress=jane@example.com' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{ "Level": "Premium Plus" }'
````

Response (`200 OK`) - same shape as above, except `ExternalMemberId` is null:

````json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=<member-key>",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=<member-key>",
    "Level": "PremiumPlus",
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

| Status | Body | Cause |
| ------ | ---- | ----- |
| 200 | User as above | Level changed |
| 404 | `ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id`, `Result`: `400- NOT OK` | No user with that email address (cancelled users have `_cancelled` appended to their email so are not found by their original address) |
| 500 | Problem document, detail `User subscription not updated - <reason>` | Unexpected failure |
| 401 | (no body) | Missing, invalid or expired Bearer token |

Tips: this endpoint finds users by email address only, never by PartnerMemberId or identifier - use the main manage endpoint above if you do not have a reliable email address.

## Change email address: `[PATCH] /v2/users/?emailAddress={{newEmailAddress}}`

### What this does / when to use it

Use this when a member's email address has changed. Unlike the identifier route above, the user is found using the details in the **body** (PartnerMemberId first, then EmailAddress = the member's CURRENT address), and the `emailAddress` **query string** value is written to the user as the NEW email address. All other fields are updated exactly as in Manage user above (full update, same rules, same org unit behaviour; status and renewal date unchanged).

```[PATCH] /v2/users/?emailAddress={{newEmailAddress}}```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

| Query parameter | Type | Required | Description |
| --------------- | ---- | -------- | ----------- |
| emailAddress | string | Yes | The new email address (stored lower case, spaces trimmed). If sent empty the email is left unchanged |

Body: the same fields and rules as the table in Manage user above. `EmailAddress` in the body must be the member's current address (or send `PartnerMemberId`, which takes precedence when it matches a user).

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/?emailAddress=new.address@example.com' --header 'Authorization: Bearer {{token}}' --header 'Content-Type: application/json' --data-raw '{
    "EmailAddress": "old.address@example.com",
    "PartnerMemberId": "your-identifier",
    "FirstName": "Jane",
    "LastName": "Doe",
    "Country": "UK",
    "Level": "Basic"
}'
````

Response (`200 OK`) has the same shape as Manage user, with `EmailAddress` showing the new address, except `ExternalMemberId` is null:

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
    "EmailAddress": "new.address@example.com",
    "Identifier": 15140131,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
````

| Status | Cause |
| ------ | ----- |
| 400 | Same validation messages as Manage user above |
| 404 | No user matches the body PartnerMemberId / EmailAddress (`ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id`, `Result`: `400- NOT OK`). Unlike the identifier route there is no identifier fallback |
| 500 | `User subscription not updated - <reason>` |
| 401 | Missing, invalid or expired Bearer token |

Tips: this route does not check whether the new email address is already used by another user, so check with [Lookup User](Lookup-User) first to avoid two users sharing an address. Cancelled users have `_cancelled` on their email, so match them by PartnerMemberId.
