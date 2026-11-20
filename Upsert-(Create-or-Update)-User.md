## Upsert (Create or Update) User

### What this does / when to use it

Use this endpoint when you want to keep EZ Loyalty in sync with your own member list and do not want to track whether a user has already been sent. One call either creates the user (if no matching user exists) or updates the existing one. The `Action` field in the response tells you which happened. If you know the user is new use [Create New user](Create-New-User); to edit a known user by identifier use [Manage User](Manage-User).

You must first obtain a Bearer token - see [Authorization](Authorisation-v2).

A user can be created or updated (upsert operation) by POSTing the following JSON body to the endpoint:

### HTTP Response Values
- 200 - Successful creation or update of a user
- 400 - The payload sent is not correct or valid (missing required field, invalid Level or Country)
- 401 - Missing, invalid or expired Bearer token
- 409 - The same user was being updated by another request at the same moment - retry the call
- 500 - Unexpected error

An existing user is matched on ```PartnerMemberId``` (if supplied, not case sensitive) and, if no user has that PartnerMemberId, on ```EmailAddress``` (not case sensitive). If your account is configured to check email only, matching uses ```EmailAddress``` only.

[POST] /v2/users/upsert

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

```json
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
```

### Request fields

Field names are not case sensitive.

| Field | Type | Required | Description | Rules / Allowed values |
|-------|------|----------|-------------|------------------------|
| FirstName | string | Yes (see anonymous note) | User first name | Must not be empty |
| LastName | string | Yes (see anonymous note) | User last name | Must not be empty |
| EmailAddress | string | Yes (see anonymous note) | User's email address | Must not be empty. Stored in lower case. The API does not check the format |
| PartnerMemberId | string | No (Yes for anonymous accounts) | Your unique identifier for this user | Free text. Strongly recommended - it is the primary match key. Note that omitting it on an update clears the stored value |
| Country | string | Yes | The user's country | See [Country List](Country-List) - Use a country name or code from the [Country List](Country-List). Additional countries can be enabled as part of onboarding. Not case sensitive; `US` is treated as `USA`. Unknown values return 400 `Invalid Country` |
| Level | string | Yes | Membership level | Exactly one of `Basic`, `Basic Plus`, `Premium`, `Premium Plus` (case sensitive, with the space) |
| OrgUnitLevels | array of strings | No | Sub groups of your company (org unit names or numeric ids, see [Org units](Org-Units)) | Not case sensitive. Names that do not match one of your org units are silently ignored. Only needed if you are sub categorizing your members |

If your account is set up to allow anonymous users, ```PartnerMemberId``` is required instead of ```FirstName```, ```LastName``` and ```EmailAddress```. ```Country``` and ```Level``` are always required.

### Examples

#### Minimal request

```json
{
    "EmailAddress": "jane@example.com",
    "FirstName": "Jane",
    "LastName": "Doe",
    "Country": "UK",
    "Level": "Basic"
}
```

Creates the user if no user has that email address, otherwise updates that user. Response `Action` is `New` or `Update`.

#### Full request

```bash
curl --location 'https://api.test.myezrewards.com/v2/users/upsert' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "EmailAddress": "john@example.com",
    "PartnerMemberId": "your-identifier",
    "FirstName": "John",
    "LastName": "Smith",
    "Country": "UK",
    "Level": "Premium",
    "OrgUnitLevels": ["London Gymn"]
}'
```

### A successful response looks like:
```
HTTP/1.1 200 OK
```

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
    "Identifier": 15140131,
    "ExternalMemberId": "your-identifier",
    "OrgUnits": [
        { "Children": null, "Id": 101, "Name": "London Gymn" },
        { "Children": null, "Id": 102, "Name": "Bristol Gymn" }
    ],
    "Action": "Update"
}
```

The "Action" field in the response indicates whether a new user was created ("New") or an existing user was updated ("Update").

When a new user is created the behaviour is the same as [Create New user](Create-New-User) (status `Active`, renewal date one year ahead, `Level` returned without spaces).

When an existing user is updated:
- first name, last name, email address, level, country and PartnerMemberId are overwritten with the submitted values (the PartnerMemberId is cleared if it is omitted);
- the user's status is set to ```Active``` (so a cancelled user matched by PartnerMemberId is reactivated);
- org units are replaced with the submitted ```OrgUnitLevels``` only when that list is supplied and not empty. If ```OrgUnitLevels``` is empty or omitted the existing org units are left untouched. Org units a member received by answering one of your surveys are never removed;
- the renewal date is not changed - use [Renew User](Renew-User) or [Extend User](Extend-User) for that.

### Validation rules and errors

Error bodies are `{ "ResultDetails": "<message>", "Result": "400- NOT OK" }`.

| Status | Message | Cause |
|--------|---------|-------|
| 400 | `FirstName is required` | Empty/missing (non anonymous accounts) |
| 400 | `LastName is required` | Empty/missing (non anonymous accounts) |
| 400 | `EmailAddress is required` | Empty/missing (non anonymous accounts) |
| 400 | `PartnerMemberId is required` | Empty/missing (anonymous accounts) |
| 400 | `Country is required` | Empty/missing |
| 400 | `MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus` | Level empty or not an allowed value |
| 400 | `Invalid Country` | Country not recognised for your account |
| 409 | `{ "message": "Member was modified by another request, please retry" }` | The same user was upserted concurrently; retry |
| 401 | (no body) | Missing, invalid or expired Bearer token |

### Common mistakes and tips

- Always send `PartnerMemberId` so the same person is matched even if their email address changes. If you send a new email address with a known PartnerMemberId, the user's email is updated to the new address.
- Leaving `PartnerMemberId` out of an update call removes the stored value.
- Sending the same user twice in quick succession can return `409` - wait a moment and retry.
- To clear a user's org units you cannot send an empty list on this endpoint; org units are only replaced when at least one valid value is supplied.
- Related: [Create New user](Create-New-User), [Manage User](Manage-User), [Lookup User](Lookup-User), [Org units](Org-Units), [Country List](Country-List), [Authorization](Authorisation-v2).
