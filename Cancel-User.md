# Cancel user

## What this does / when to use it

Use these endpoints when a member leaves your programme or their membership lapses. Cancelling stops the user being an active member; the record is kept so it can be reinstated later with [Renew User](Renew-User) or [Extend User](Extend-User). There are three ways to cancel:

| Endpoint | Identifies the user by | Effect on personal data |
| -------- | ---------------------- | ----------------------- |
| `[PATCH] /v2/users/{{identifier}}/cancel` | identifier in the route | Email gets `_cancelled` appended; name kept |
| `[POST] /v2/users/cancel` | `PartnerMemberId` and/or `EmailAddress` in the body | Same as above |
| `[PATCH] /v2/users/{{identifier}}/cancelanom` | identifier in the route | Name and email replaced with anonymous placeholders |

All calls need a Bearer token - see [Authorization](Authorisation-v2). To check a user first see [Lookup User](Lookup-User).

## Cancel by identifier

To cancel a user use the following endpoint specify the identifier of the user that should be cancelled. The user's status is set to ```Cancelled``` and ```_cancelled``` is appended to their email address. The cancellation date is recorded.

`[PATCH] /v2/users/{{identifier}}/cancel`

Headers: `Authorization: Bearer {{token}}`. No request body.

## HTTP Response Values

````text
    200 - Successful cancellation of the user
    401 - Missing, invalid or expired Bearer token
    404 - User identifier supplied could not be found, or the user could not be cancelled (the response body text is ```400- NOT OK```)
````

| Route Parameter        | Type | Required | Description               |
| ----------        | ---- | -------- | -------------               |
| identifier      | number | Yes | User's identifier, can be retrieved from look up Apis or from the response when the user was created          |

Example:

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/15140131/cancel' \
--header 'Authorization: Bearer {{token}}'
````

A successful response looks like:

```json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "",
    "HubLoginUrl": null,
    "Level": "Basic",
    "LastName": "LastName",
    "Status": "Cancelled",
    "FirstName": "FirstName",
    "EmailAddress": "test@ez-loyalty.com_cancelled",
    "Identifier": 15140131,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
```

`LoginUrl` is empty, and `HubLoginUrl`, `ExternalMemberId` and `OrgUnits` are not populated on cancel responses (they are null even if the user has them stored).

### Response fields

The `200` body (for all three cancel routes) is a single object. All properties are always present. In cancel responses `LoginUrl` is an empty string `""`, and `HubLoginUrl`, `ExternalMemberId`, `OrgUnits` and `Action` are always `null`.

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

Error response for an unknown identifier (`404`):

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "No matching User found with provided email address/RewardPartner AccountsUser id"
}
```

If the cancellation could not be saved the body's `ResultDetails` is `User subscription cancelled unsuccessfully` (status 404 on this endpoint):

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "User subscription cancelled unsuccessfully"
}
```

For the cancel and anonymise route (below) the same body is returned with status `400`.

## Cancel by email address or PartnerMemberId

Use this if you do not store the EZ Loyalty identifier.

`[POST] /v2/users/cancel`

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

````json
{
    "PartnerMemberId": "your-identifier",
    "EmailAddress": "test@ez-loyalty.com"
}
````

| Field | Type | Required | Description | Rules |
| ----- | ---- | -------- | ----------- | ----- |
| PartnerMemberId | string | One of the two | Your identifier for the user | Takes precedence: if a user has this PartnerMemberId (not case sensitive) they are cancelled. If none does and an EmailAddress was also sent, the email is tried next |
| EmailAddress | string | One of the two | The user's email address | Not case sensitive. Used only when PartnerMemberId is absent or finds no user |

Other fields of the user body (name, country, level) are accepted but ignored; no other validation is applied. If neither field is supplied no user is found and `404` is returned.

Minimal example (by email):

````json
{ "EmailAddress": "test@ez-loyalty.com" }
````

The `200` response has the same shape as the cancel by identifier response above.

Error body examples for the cancel by email address or PartnerMemberId route. Both have exactly two string properties (`Result`, `ResultDetails`), never null.

`404 Not Found`:

```json
{
    "Result": "404- NOT OK",
    "ResultDetails": "No matching User found with provided email address/RewardPartner AccountsUser id"
}
```

`400 Bad Request`:

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "User subscription cancelled unsuccessfully"
}
```


| Status | Body | Cause |
| ------ | ---- | ----- |
| 200 | User, status `Cancelled` | Cancelled |
| 404 | `Result`: `404- NOT OK`, `ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id` | No user found |
| 400 | `Result`: `400- NOT OK`, `ResultDetails`: `User subscription cancelled unsuccessfully` | The cancellation could not be saved |
| 401 | (no body) | Missing, invalid or expired Bearer token |

## Cancel and anonymise

Use this when the user has asked for their personal details to be removed. As well as cancelling the user it overwrites their personal details with placeholders.

`[PATCH] /v2/users/{{identifier}}/cancelanom`

Headers: `Authorization: Bearer {{token}}`. No request body.

Effect on the user, where `15140131` stands for the user's identifier:

| Field | Becomes |
| ----- | ------- |
| EmailAddress | `15140131@cancelled.com` |
| FirstName | `15140131_first_cancelled` |
| LastName | `15140131_last_cancelled` |
| Status | `Cancelled` |

This cannot be undone through the API: the original name and email are overwritten.

Example:

````bash
curl --request PATCH 'https://api.test.myezrewards.com/v2/users/15140131/cancelanom' \
--header 'Authorization: Bearer {{token}}'
````

Response (`200 OK`):

```json
{
    "RenewalDate": "2027-05-26",
    "API": "Members",
    "JoinDate": "2026-05-27",
    "LoginUrl": "",
    "HubLoginUrl": null,
    "Level": "Basic",
    "LastName": "15140131_last_cancelled",
    "Status": "Cancelled",
    "FirstName": "15140131_first_cancelled",
    "EmailAddress": "15140131@cancelled.com",
    "Identifier": 15140131,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
```

| Status | Body | Cause |
| ------ | ---- | ----- |
| 200 | User as above | Anonymised and cancelled |
| 404 | `Result`: `400- NOT OK`, `ResultDetails`: `No matching User found with provided email address/RewardPartner AccountsUser id` | Identifier not found |
| 400 | `Result`: `400- NOT OK`, `ResultDetails`: `User subscription cancelled unsuccessfully` | The change could not be saved |
| 401 | (no body) | Missing, invalid or expired Bearer token |

## Common mistakes and tips

- Cancelling is reversible, anonymising is not. Only use `cancelanom` when personal data really must be removed.
- After a normal cancel, the user's email is `<original>_cancelled`, so a lookup by the original email address will no longer find them (look up by identifier or PartnerMemberId), and the original email can be used to [create a new user](Create-New-User).
- To reinstate a cancelled user use [Renew User](Renew-User) (by email or PartnerMemberId) or [Extend User](Extend-User) (by identifier); both set the status back to `Active` and remove `_cancelled` from the email. Anonymised names are not restored.
- Cancelling the same identifier twice is not blocked and returns `200` again; avoid repeating the call.
- A `404` means the user was not found in your account (users of other partners are never visible).
- Related: [Create New user](Create-New-User), [Manage User](Manage-User), [Renew User](Renew-User), [Extend User](Extend-User), [Lookup User](Lookup-User).
