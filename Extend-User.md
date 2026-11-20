# Extend user

## What this does / when to use it

Use this endpoint to push out a member's renewal date, or reinstate a cancelled member, when you know the member's EZ Loyalty identifier. If you only have an email address or your own `PartnerMemberId` use [Renew User](Renew-User). You need a Bearer token - see [Authorization](Authorisation-v2).

Extend a membership will set the renewal date to the supplied date (by default one year from the current date, less one day) and will set the user status to ‘Active’. If the user had been cancelled ([Cancel User](Cancel-User)) the ```_cancelled``` suffix is removed from their email address. The level and other details are not changed.

## HTTP Response Values

````text
    HTTP - 200 - Successful renewal
    HTTP - 400 - The body is missing, is not valid JSON, does not contain the RenewDate property, or RenewDate is not a valid date-time
    HTTP - 401 - Missing, invalid or expired Bearer token
    HTTP - 404 - User Id supplied could not be found (the response body text is ```400- NOT OK```)
    HTTP - 500 - Unexpected failure (problem document, detail starts "User subscription not renewed - ")
````

```[PATCH] /v2/users/{{identifier}}/renew```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

| Route Parameter        | Type | Required | Description               |
| ----------        | ---- | -------- | -------------               |
| identifier      | number | Yes | The identifier of the user - use lookup Apis, to get User Id (or use the `Identifier` returned when the user was created) |

Extending a membership is done by PATCHing to the following JSON body to the endpoint:

````json

{
    "RenewDate" : "2027-05-26T00:00:00Z"
}
````

| Field        | Type | Required | Description               | Rules |
| ----------   | ---- | -------- | -------------             | ----- |
| RenewDate         | date-time or null | The property must be present | ```UTC Date Time``` - the new renewal date. Set it to ```null``` to default to a year from now (less one day) | ISO 8601 e.g. `2027-05-26T00:00:00Z`. Omitting the property entirely (or sending an empty body) is an error. The API does not check the date is in the future |

## Examples

Minimal (default one year from today):

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/15006401/renew' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{ "RenewDate": null }'
````

Full (specific date):

````json
{ "RenewDate": "2027-05-26T00:00:00Z" }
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

### Response fields

The `200` body is a single object. All properties are always present. `ExternalMemberId`, `OrgUnits` and `Action` are always `null` on this endpoint (`OrgUnits` is never populated here, so there are no nested org unit objects).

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
| OrgUnits | array of org unit objects | Yes | Top level org units the user belongs to, with children nested under `Children` | `null` here |
| Action | string | Yes | Which operation was carried out. Only set by [Upsert User](Upsert-(Create-or-Update)-User) | `null` here |


`ExternalMemberId` and `OrgUnits` are not populated in this response (they are null even when the user has them). `RenewalDate` shows only the date part.

## Errors

| Status | Body | Cause |
| ------ | ---- | ----- |
| 404 | `Result`: `400- NOT OK`, `ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id` | No user in your account with that identifier |
| 400 | (platform error) | Missing body, missing `RenewDate` property, or invalid date |
| 500 | Problem document, `User subscription not renewed - <reason>` | Unexpected failure |
| 401 | (no body) | Missing, invalid or expired Bearer token |

### Error response examples

`404 Not Found` (two string properties, never null):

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
    "detail": "User subscription not renewed - <reason>"
}
```


## Common mistakes and tips

- Sending `{}` or no body: `RenewDate` must be present - send `{ "RenewDate": null }` for the default.
- Sending a non-UTC time. Always use UTC.
- Using the PartnerMemberId in the route: only the numeric EZ Loyalty identifier works here; use [Renew User](Renew-User) for PartnerMemberId.
- This also reactivates a cancelled user, so make sure that is what you want.
- Related: [Renew User](Renew-User), [Cancel User](Cancel-User), [Manage User](Manage-User), [Lookup User](Lookup-User).
