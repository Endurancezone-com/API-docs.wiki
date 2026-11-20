# EZ Loyalty API - Version 2

## Authorization

See [Authorization](Authorisation-v2).

## Endpoints

* Create new user - [POST /v2/users](Create-New-User)
* Upsert (create or update) user - [POST /v2/users/upsert](Upsert-(Create-or-Update)-User)
* Manage user - [PATCH /v2/users](Manage-User)
  * Manage user by identifier - [PATCH /v2/users/{identifier}](Manage-User)
* Cancel user - [PATCH /v2/users/{identifier}/cancel](Cancel-User)
* Renew user - [PATCH /v2/users/renew](Renew-User)
* Extend user - [PATCH /v2/users/{identifier}/renew](Extend-User)
* Lookup user - [GET /v2/users](Lookup-User)
  * Lookup user by identifier - [GET /v2/users/{identifier}](Lookup-User)
  * Lookup user by level - [GET /v2/users/{level}/level](Lookup-User-Levels)
  * Lookup users who joined since a date - [GET /v2/users/all/{dateFrom}](Lookup-User#lookup-users-who-joined-since-a-date)
* Org units - [GET, POST, PATCH /v2/meta/OrgUnitLevels](Org-Units)
* Analytics - [GET /v2/meta](Analytics)
* Reporting - [GET /v2/reports/users/activity](Reporting)
* Member events - [POST /v2/MemberEvent](Member-Events)

See also the [Country List](Country-List) for the accepted `Country` values.

## Conventions that apply to every endpoint

* **Base address.** Test: `https://api.test.myezrewards.com/v2/...`, production: `https://api.myezrewards.com/v2/...` (see the [home page](Home)). Test and production data are separate.
* **Authentication.** Exchange your API key for a Bearer token with `GET /v2/GetAuthToken`, then send `Authorization: Bearer <token>`. Tokens last 5 minutes. On a `401`, get a new token and retry once. See [Authorization](Authorisation-v2).
* **Scope.** You only ever see and change your own members and org units.
* **JSON.** Requests and responses are JSON. Response field names are capitalised (`EmailAddress`, `Identifier`). Dates in member responses are `yyyy-MM-dd`. Date-times you send should be ISO 8601 with a `Z` (for example `2026-01-31T23:59:59Z`).
* **Error bodies.** Most errors with a message look like `{"Result": "400- NOT OK", "ResultDetails": "<message>"}`. The `Result` text is always `400- NOT OK`, even on a `404`, so use the HTTP status code to decide what happened. Some `400` and `401` responses have no body.
* **Status codes.** `200` success, `400` invalid request, `401` missing/invalid/expired token, `404` not found, `409` the user already exists (create/upsert).
* **Identifiers.** A member has an `Identifier` (EZ Loyalty's number, used in `/v2/users/{identifier}` paths) and an optional `PartnerMemberId` (your own id, returned as `ExternalMemberId`). Store the `Identifier` when you create a member.
* **Levels.** Sent as `Basic`, `Basic Plus`, `Premium` or `Premium Plus` when creating or updating, and returned (and used in the lookup-by-level route) as `Basic`, `BasicPlus`, `Premium` or `PremiumPlus`.

### Pages in this section

| Page | Covers |
|---|---|
| [Lookup User](Lookup-User) | Find one member, or members who joined since a date |
| [Lookup User Levels](Lookup-User-Levels) | List members at a level, with paging |
| [Org Units](Org-Units) | Read and maintain the org unit tree |
| [Analytics](Analytics) | Summary of logins, reward activity and impressions |
| [Reporting](Reporting) | Per-user login and reward activity |
| [Country List](Country-List) | Accepted `Country` values |
