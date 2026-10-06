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
* Org units - [GET, POST, PATCH /v2/meta/OrgUnitLevels](Org-Units)
* Analytics - [GET /v2/meta](Analytics)
* Reporting - [GET /v2/reports/users/activity](Reporting)

See also the [Country List](Country-List) for the accepted `Country` values.
