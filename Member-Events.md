# Member Events

Use this endpoint when you want a single call that "makes sure this person is an active member" without first checking whether they already exist. Send the member's details and the API decides what to do:

* If **no matching member** exists for your account, a **new member is created** (the same behaviour as [Create New User](Create-New-User)).
* If a **matching member already exists**, that member is **renewed / reactivated** (similar to [Renew User](Renew-User)).

This is useful for event-driven integrations (for example a "membership purchased" or "membership renewed" event from your own system) where you do not want to track whether the member is already in EZ Loyalty.

See also: [Version 2 endpoints](Version-2), [Upsert (Create or Update) User](Upsert-(Create-or-Update)-User), [Lookup User](Lookup-User), [Org units](Org-Units), [Country List](Country-List), [FAQ](FAQ).

## Authentication

Send a Bearer token obtained from `[GET] /v2/GetAuthToken` in the `Authorization` header (see [Authorization](Authorisation-v2)). Tokens last 5 minutes. A missing, invalid or expired token returns `401`. The member is always created or looked up within the account that the token belongs to.

## HTTP Response Values

````text
    200 - The member was created (new) or renewed (existing). The body is the member's details
    400 - (new members only) A required field is missing or invalid, or the Country is not recognised
    401 - Missing, invalid or expired Bearer token
    409 - (new members only) A member with that email address / PartnerMemberId already exists at the point of creation
````

```[POST] /v2/MemberEvent```

Headers: `Authorization: Bearer {{token}}`, `Content-Type: application/json`

## Request body

| Name | Type | Required | Description | Rules |
| ---- | ---- | -------- | ----------- | ----- |
| FirstName | string | Yes for new members* | Member's first name | Not used when an existing member is renewed |
| LastName | string | Yes for new members* | Member's last name | Not used when an existing member is renewed |
| EmailAddress | string | Yes for new members* | Member's email address | Stored lower-case and trimmed. Used (with `PartnerMemberId`) to find an existing member |
| Country | string | Yes for new members | Member's country | See [Country List](Country-List). Matched (not case sensitive) against the country name or code; `US` is treated as `USA`. Unknown values return 400 `Invalid Country`. Not used when an existing member is renewed |
| Level | string | Yes for new members | Membership level | Exactly one of `Basic`, `Basic Plus`, `Premium`, `Premium Plus` (case sensitive, with the space). Returned/stored without the space (for example `BasicPlus`). Not used when an existing member is renewed |
| PartnerMemberId | string | No* | Your own unique identifier for the member | Matched not case sensitive. Used (with `EmailAddress`) to find an existing member |
| OrgUnitLevels | array of strings | No | Sub groups of your organisation the member belongs to | Only applied when a new member is created. See [Org units](Org-Units) |

\* If your account is set up to allow anonymous members, `PartnerMemberId` is required for new members instead of `FirstName`, `LastName` and `EmailAddress`. `Country` and `Level` are always required for new members.

### How an existing member is matched

1. If `PartnerMemberId` is supplied, a member of your account with that PartnerMemberId is looked for.
2. If none was found and `EmailAddress` is supplied, a member of your account with that email address is looked for.
3. If none was found, no `EmailAddress` was supplied and `PartnerMemberId` is a whole number, it is treated as the member's `Identifier` (see [Lookup User](Lookup-User)).
4. If `PartnerMemberId` is not supplied, only the email address is used.

If a match is found the call is a **renewal**; otherwise it is a **new member**.

## What happens

### New member

* The request is validated (see below). Nothing is created if validation fails.
* The member is created with `Status` `Active`, a `JoinDate` of today (UTC) and a `RenewalDate` of one year after today minus one day.
* The member is returned with their `Identifier` and login URLs. Member creation is processed in the background, so the new member may take a short time to appear in other calls such as [Lookup User](Lookup-User).

### Existing member (renewal)

* The member's status is set to `Active` and their `RenewalDate` is set to one year after today (UTC) minus one day. A `RenewDate` cannot be supplied on this endpoint; use [Renew User](Renew-User) / [Extend User](Extend-User) for a specific date.
* A `_cancelled` suffix on the member's email address (added when a member is cancelled, see [Cancel User](Cancel-User)) is removed, so this reactivates a cancelled member.
* **No other member details are changed.** `FirstName`, `LastName`, `Level`, `Country` and `OrgUnitLevels` in the request are ignored, and the request is not validated on this path. To change those, use [Upsert (Create or Update) User](Upsert-(Create-or-Update)-User) or [Manage User](Manage-User).

## Validation rules (new members)

Checked in this order; the first failure is returned:

| Condition | Status | Body `ResultDetails` |
| --------- | ------ | -------------------- |
| `FirstName` empty (account does not allow anonymous members) | 400 | `FirstName is required` |
| `LastName` empty (account does not allow anonymous members) | 400 | `LastName is required` |
| `EmailAddress` empty (account does not allow anonymous members) | 400 | `EmailAddress is required` |
| `PartnerMemberId` empty (account allows anonymous members) | 400 | `PartnerMemberId is required` |
| `Country` empty | 400 | `Country is required` |
| `Level` empty or not one of the allowed values | 400 | `MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus` |
| A member with that email address already exists | 409 | `A User already exists with that email address` |
| A member with that PartnerMemberId already exists (only checked if your account is not configured to check email address only) | 409 | `A User already exists with that PartnerMemberId` |
| `Country` not recognised | 400 | `Invalid Country` |

Error bodies have this shape:

```json
{
    "ResultDetails": "Country is required",
    "Result": "400- NOT OK"
}
```

Note that because an existing member is renewed rather than rejected, the 409 responses are only expected in the rare case where a matching member is found at the moment of creation.

## Response body (200)

The same member object as returned by [Lookup User](Lookup-User). Property names are PascalCase. Dates are `yyyy-MM-dd`.

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| RenewalDate | string (date, `yyyy-MM-dd`) | Yes | Date the membership renews / expires | Date |
| API | string | No | Always `Members` | `Members` |
| JoinDate | string (date, `yyyy-MM-dd`) | No | Date the member joined | Date |
| LoginUrl | string | Yes | Member's login URL for your rewards site. Contains a member specific key - keep it private | URL |
| HubLoginUrl | string | Yes | Member's login URL for the hub site. Keep it private | URL |
| Level | string | Yes | Membership level, without spaces | `Basic`, `BasicPlus`, `Premium`, `PremiumPlus` |
| LastName | string | Yes | Member's last name | Free text |
| Status | string | Yes | Member status, `Active` after this call | `Active` |
| FirstName | string | Yes | Member's first name | Free text |
| EmailAddress | string | Yes | Member's email address (lower-case) | Free text |
| Identifier | integer | No | The member's unique id in EZ Loyalty | Whole number |
| ExternalMemberId | string | Yes | Your `PartnerMemberId`. Populated for new members (`null` if none was sent); `null` when an existing member was renewed | Free text |
| OrgUnits | array of org unit objects | Yes | The member's top level org units, with children nested under `Children`. Populated for new members that were given `OrgUnitLevels` that matched; `null` when an existing member was renewed | See below |
| Action | string | Yes | Always `null` on this endpoint | `null` |

Each org unit object (in `OrgUnits` and, nested, in `Children`) has exactly these properties:

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| Id | integer | Yes | The org unit id | Whole number |
| Name | string | No | The org unit name | Free text |
| Children | array of org unit objects | Yes | Child org units, same shape. `null` or `[]` when there are none | See above |

## Examples

### New member

```text
curl --location 'https://api.test.myezrewards.com/v2/MemberEvent' \
--header 'Authorization: Bearer {{token}}' \
--header 'Content-Type: application/json' \
--data '{
    "FirstName": "FirstName",
    "LastName": "LastName",
    "EmailAddress": "member@example.com",
    "PartnerMemberId": "your-identifier",
    "Country": "UK",
    "Level": "Basic Plus",
    "OrgUnitLevels": ["London Gym"]
}'
```

Response (`200 OK`):

```json
{
    "RenewalDate": "2027-11-19",
    "API": "Members",
    "JoinDate": "2026-11-20",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=abc123placeholder",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=abc123placeholder",
    "Level": "BasicPlus",
    "LastName": "LastName",
    "Status": "Active",
    "FirstName": "FirstName",
    "EmailAddress": "member@example.com",
    "Identifier": 15006401,
    "ExternalMemberId": "your-identifier",
    "OrgUnits": [
        { "Children": null, "Id": 101, "Name": "London Gym" }
    ],
    "Action": null
}
```

### Existing member (renewal)

Request (only the matching fields are needed):

```json
{
    "EmailAddress": "member@example.com",
    "PartnerMemberId": "your-identifier"
}
```

Response (`200 OK`):

```json
{
    "RenewalDate": "2027-11-19",
    "API": "Members",
    "JoinDate": "2023-12-06",
    "LoginUrl": "https://rewards.client.com/preload/client?iframe=abc123placeholder",
    "HubLoginUrl": "https://landing.myezrewards.com/client/default/?iframe=abc123placeholder",
    "Level": "Basic",
    "LastName": "LastName",
    "Status": "Active",
    "FirstName": "FirstName",
    "EmailAddress": "member@example.com",
    "Identifier": 15006401,
    "ExternalMemberId": null,
    "OrgUnits": null,
    "Action": null
}
```

### Validation error

```json
{
    "ResultDetails": "MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus",
    "Result": "400- NOT OK"
}
```

### Conflict error (409)

```json
{
    "ResultDetails": "A User already exists with that email address",
    "Result": "400- NOT OK"
}
```

### Other error responses for an existing member (renewal path)

`500 Internal Server Error` (standard problem document):

```json
{
    "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
    "title": "An error occurred while processing your request.",
    "status": 500,
    "detail": "User subscription not renewed - <reason>"
}
```


## Common mistakes / tips

* **Changes to an existing member are ignored.** If the member already exists, only the renewal happens. Sending a new `Level` or `Country` will not change them; use [Upsert (Create or Update) User](Upsert-(Create-or-Update)-User) for that.
* **Always send `Country` and `Level` for new members** even if you expect the member to exist, because if no match is found the full validation applies and the call fails with 400.
* `Level` must include the space and exact casing: `Basic Plus`, not `BasicPlus` or `basic plus`.
* A different spelling of the email address does not matter (matching is not case sensitive), but a changed email address for a known member will not match unless `PartnerMemberId` also matches; send your `PartnerMemberId` whenever you have one.
* Use the returned `Identifier` with [Lookup User](Lookup-User) for later calls.
* The Bearer token expires after 5 minutes; request a new one on `401`.
* `RenewDate` is not accepted here; use [Renew User](Renew-User) or [Extend User](Extend-User) to set a specific renewal date.
