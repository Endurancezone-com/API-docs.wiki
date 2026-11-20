# Renew user

## What this does / when to use it

Use this endpoint when a member's subscription has been renewed (or when you want to reinstate a cancelled member) and you identify the user by email address or your own `PartnerMemberId`. If you have the user's EZ Loyalty identifier use [Extend User](Extend-User) instead. You need a Bearer token - see [Authorization](Authorisation-v2).

Renewing a subscription will set the renewal date to the supplied date (by default one year from the current date, less one day) and will set the user status to ‘Active’. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the user that should be renewed. If the user had been cancelled ([Cancel User](Cancel-User)), the ```_cancelled``` suffix is removed from their email address so they are fully reinstated. The user's level and other details are not changed (use [Manage User](Manage-User)).

## HTTP Response Values

````text
    HTTP - 200 - Successful renewal
    HTTP - 401 - Missing, invalid or expired Bearer token
    HTTP - 404 - Either the email address or the Partner User Id used could not be found, or neither was supplied (the response body text is ```400- NOT OK```)
    HTTP - 500 - Unexpected failure (problem document, detail starts "User subscription not renewed - ")
````

```[PATCH] /v2/users/renew```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

A renewal of a membership is created by PATCHing to the following JSON body to the endpoint:

````json

{
    "EmailAddress": "email@ez-loyalty.com",
    "PartnerMemberId" : "1234",
    "RenewDate" : "2027-05-26T00:00:00Z"
}
````

| Field        | Type | Required | Description               | Rules |
| ----------   | ---- | -------- | -------------             | ----- |
| EmailAddress      | string | One of EmailAddress / PartnerMemberId | User's email address            | Not case sensitive. Used when PartnerMemberId is not supplied or matches no user |
| PartnerMemberId   | string | One of EmailAddress / PartnerMemberId | Your unique identifier for this user (string) - takes precedence over EmailAddress if both are supplied | Not case sensitive |
| RenewDate         | date-time | No | The new renewal date, ```UTC Date Time``` (optional - defaults to a year from now, less one day) | ISO 8601, e.g. `2027-05-26T00:00:00Z`. The API does not check that it is in the future. The response `RenewalDate` shows only the date part |

Other user fields (names, country, level) can be present in the body but are ignored. The user is searched for within your account only.

## Examples

Minimal (by email, default one year):

````json
{ "EmailAddress": "jane@example.com" }
````

Full (by PartnerMemberId with a specific date):

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/renew' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{ "PartnerMemberId": "your-identifier", "RenewDate": "2027-05-26T00:00:00Z" }'
````

A successful response looks like:

```json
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
    "EmailAddress": "email@ez-loyalty.com",
    "Identifier": 15006401,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
```

`ExternalMemberId` and `OrgUnits` are not populated in renew responses (they are null even when the user has them).

## Errors

| Status | Body | Cause |
| ------ | ---- | ----- |
| 404 | `Result`: `400- NOT OK`, `ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id` | No user matches (or no EmailAddress/PartnerMemberId sent). Note that a cancelled user has `_cancelled` on the end of their email, so find them by PartnerMemberId, or use [Extend User](Extend-User) with the identifier |
| 400 | (platform error) | Body is not valid JSON, or `RenewDate` is not a valid date-time |
| 500 | Problem document, `User subscription not renewed - <reason>` | Unexpected failure |
| 401 | (no body) | Missing, invalid or expired Bearer token |

## Common mistakes and tips

- Sending neither `EmailAddress` nor `PartnerMemberId` returns `404`, not `400`.
- Looking up a cancelled user by their original email address will not find them; use `PartnerMemberId` or [Extend User](Extend-User).
- A `RenewDate` without a `Z`/offset is accepted but ambiguous - always send UTC.
- Renew does not change the level; to change level and renew, call [Manage User](Manage-User) as well.
- Related: [Extend User](Extend-User), [Cancel User](Cancel-User), [Lookup User](Lookup-User), [Create New user](Create-New-User).
