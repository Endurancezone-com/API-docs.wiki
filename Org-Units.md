# Organisation Units

## What this does / when to use it

Org units let you break your members down into sub groups of your organisation (for example locations, regions or departments). They form a tree: a top level unit can have children, which can have their own children.

Members are assigned to org units through the `OrgUnitLevels` field when you [create or update a user](Create-New-User). The endpoints on this page manage the org unit tree itself. Use them to:

* read the tree (and find the `Id` of each unit)
* add new units without disturbing existing ones (`PATCH`, the safe option)
* replace units that are not in use yet (`POST`, use with care)

You only need org units if you want to sub-categorise your members.

All endpoints require a bearer token (see [Authorization](Authorisation-v2)) and only ever see or change your own org units.

| Method | Path                       | Purpose                                      |
|--------|----------------------------|----------------------------------------------|
| GET    | `/v2/meta/OrgUnitLevels`   | Get the org unit tree                        |
| PATCH  | `/v2/meta/OrgUnitLevels`   | Add org units, leaving existing ones in place |
| POST   | `/v2/meta/OrgUnitLevels`   | Replace org units with the supplied tree     |

## Org Unit Model

Every endpoint reads and/or returns a list of `OrgUnits`.

| Field      | Type                | Nullable | Description                                                                                                         | Allowed values |
|------------|---------------------|----------|---------------------------------------------------------------------------------------------------------------------|----------------|
| `Id`       | integer (64 bit)    | Yes      | The org unit Id. In requests, omit or `null` to let the system assign one. Always present in responses.             | Whole number   |
| `Name`     | string              | No       | The org unit name.                                                                                                  | Free text      |
| `Children` | array of org units  | Yes      | Child org units nested under this unit, using the same model. In responses: `[]` for a unit with no children on the first three levels, `null` on the fourth (deepest) level. | Same model |
| `Parent`   | object (nullable)   | Yes      | Optional, requests only. Only `Parent.Id` is used, to attach the unit to an existing parent. Never returned in responses. | Org unit with an existing `Id` |

> There is no `OrgUnitId` field. Use `Id`.

Property names in requests are not case sensitive, but use the capitalisation shown.

## Get Organizational Unit Levels

Returns every org unit configured for your partner as a tree, up to four levels deep.

`[GET] /v2/meta/OrgUnitLevels`

### HTTP Response Values

````text
    200 - Successful retrieval of organizational unit levels (an empty list [] if you have none)
    401 - Missing, invalid or expired Bearer token
````

This call does not return `404`: if you have no org units the answer is `200` with `[]`.

### Example Response

`HTTP/1.1 200 Ok`

```json
[
    {
        "Id": 101,
        "Name": "Locations",
        "Children": [
            {
                "Id": 102,
                "Name": "Leamington",
                "Children": []
            },
            {
                "Id": 103,
                "Name": "Leicester",
                "Children": []
            }
        ]
    }
]
```

### Example response showing all four levels

```json
[
    {
        "Id": 101,
        "Name": "Locations",
        "Children": [
            {
                "Id": 102,
                "Name": "North",
                "Children": [
                    {
                        "Id": 103,
                        "Name": "Leeds",
                        "Children": [
                            { "Id": 104, "Name": "City Centre", "Children": null }
                        ]
                    }
                ]
            }
        ]
    }
]
```

When you have no org units the body is an empty list:

```json
[]
```


Units on the first three levels show `"Children": []` when they have no children. Units on the fourth (deepest) level always show `"Children": null`. Units nested deeper than four levels are not returned.

## Update Organizational Unit Levels

Adds org units that do not already exist. Existing units are left in place, they are not renamed, moved or removed, so this is safe to use when members or rewards are already attached. If a unit in your request already exists, any new children listed under it are still added to it.

`[PATCH] /v2/meta/OrgUnitLevels?useIds=false`

### Query Parameters

| Parameter | Type    | Required | Default | Description |
|-----------|---------|----------|---------|-------------|
| `useIds`  | boolean | No       | `false` | `false`: an incoming unit is matched to an existing one by `Name` **or** `Id`; if neither matches it is created. `true`: units are matched by `Id` only, so a unit whose `Id` does not exist is created even if the name already exists. Use this to add a same-named unit under a different parent. |

If your tree contains the same name more than once, use `useIds=true`, as matching by name cannot tell them apart (and a name that matches more than one existing unit makes the call fail with a server error). Name matching is case sensitive here and applies across all levels.

### Request Body

A JSON list of org units (the model above). For a brand new unit leave `Id` out (or `null`).

```json
[
    {
        "Name": "Locations",
        "Children": [
            {
                "Name": "Leamington",
                "Children": []
            }
        ]
    }
]
```

To put a new unit under a unit that already exists, give `Parent.Id` the real `Id` of that existing unit (from the GET call). Do not send `Parent` with an `Id` that does not exist (including `0`).

```json
[
    {
        "Name": "Coventry",
        "Parent": { "Id": 101 }
    }
]
```

Nesting is processed to three levels (unit, child, grandchild). Anything deeper is ignored.

### HTTP Response Values

````text
    200 - Successful update, the body is the full org unit tree
    400 - The request body is missing or is not valid JSON in the expected shape
    401 - Missing, invalid or expired Bearer token
````

A unit is only matched against units that existed before the call. If your request lists the same new name twice, two units are created.

## Save Organizational Unit Levels

Replaces the org units whose `Id` appears in the request with the supplied tree.

`[POST] /v2/meta/OrgUnitLevels`

> Use with care. Existing units that share an `Id` with the request are removed before the new tree is saved. If any of them already has members or rewards attached, nothing is removed and the call returns an error telling you to use PATCH instead. Units whose `Id` is not in the request are never removed, so posting a tree without `Id` values adds new units (and duplicates of any existing ones) rather than replacing anything.

### Request Body

```json
[
    {
        "Name": "Locations",
        "Children": [
            {
                "Name": "Leamington",
                "Children": []
            }
        ]
    }
]
```

Nesting is processed to five levels. Note that only four levels are returned by the GET call (and shown on members), so a fifth level is saved but not visible through the API.

### HTTP Response Values

````text
    200 - Successful save, the body is the full org unit tree
    400 - The request body is missing or is not valid JSON in the expected shape
    401 - Missing, invalid or expired Bearer token
    404 - Members/rewards already on an org unit (the body contains the error message)
````

## Validation rules and errors

| Situation | Status | Body |
|---|---|---|
| No Bearer token, or token expired (they last 5 minutes) | 401 | None. Request a new token and retry. |
| Body missing or not valid JSON | 400 | None |
| POST: an org unit in the request (same `Id`) already has members | 404 | `{"Result": "400- NOT OK", "ResultDetails": "Users already on this orgunit, cannot change, use patch instead"}` |
| POST: an org unit in the request (same `Id`) already has rewards | 404 | `{"Result": "400- NOT OK", "ResultDetails": "Rewards already on this orgunit, cannot change, use patch instead"}` |

## Error Response

Failures that carry a message return a body in this shape. Note that the status code is `404` even though the `Result` text says `400`.

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "Users already on this orgunit, cannot change, use patch instead"
}
```

## Assigning Members to Org Units

When creating or updating a user, `OrgUnitLevels` is a list of strings. Each entry is matched to one of your org units by name (not case sensitive) or by numeric `Id`; a name match is tried first. Entries that match nothing are ignored.

* On **create**, the matched units are attached to the new member.
* On an **update**, supplying a **non-empty** list replaces the member's existing org units with the matched ones (even if none of the entries matched). Supplying an empty or missing list leaves the member's existing org units unchanged. Org units that the member received by answering one of your surveys are never removed by an update.

### How org units appear on a member

When you look up a member ([Lookup user](Lookup-User), [Lookup users by level](Lookup-User-Levels)), `OrgUnits` lists the member's **top level** units (units with no parent), each with `Id`, `Name` and `Children`. It is `null` when the member has no org units. A member who is only attached to a lower level unit does not show that unit in `OrgUnits` as a top level entry.

## Examples

### Example 1: add a region and two locations

```text
PATCH /v2/meta/OrgUnitLevels HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer <token>
Content-Type: application/json
```

```json
[
    {
        "Name": "North",
        "Children": [
            { "Name": "Leeds" },
            { "Name": "York" }
        ]
    }
]
```

`HTTP/1.1 200 OK` with the full tree:

```json
[
    {
        "Id": 201,
        "Name": "North",
        "Children": [
            { "Id": 202, "Name": "Leeds", "Children": [] },
            { "Id": 203, "Name": "York", "Children": [] }
        ]
    }
]
```

### Example 2: add a same-named unit under a different parent

Both "North" and "South" can have a "Central" office if you match by `Id`:

```text
PATCH /v2/meta/OrgUnitLevels?useIds=true HTTP/1.1
```

```json
[
    {
        "Name": "Central",
        "Parent": { "Id": 301 }
    }
]
```

Response (`200 OK`, the full tree, assuming "North" is `301`, "South" is `302` and "Central" was added under "North" only so far):

```json
[
    {
        "Id": 301,
        "Name": "North",
        "Children": [
            { "Id": 303, "Name": "Central", "Children": [] }
        ]
    },
    {
        "Id": 302,
        "Name": "South",
        "Children": []
    }
]
```


### Example 3: POST refused because members are attached

```text
POST /v2/meta/OrgUnitLevels HTTP/1.1
```

```json
[ { "Id": 201, "Name": "North", "Children": [] } ]
```

`HTTP/1.1 404 Not Found`

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "Users already on this orgunit, cannot change, use patch instead"
}
```

### Example 4: POST saves a new tree

```text
POST /v2/meta/OrgUnitLevels HTTP/1.1
```

```json
[
    {
        "Name": "East",
        "Children": [
            { "Name": "Norwich", "Children": [] }
        ]
    }
]
```

`HTTP/1.1 200 OK` with the full tree (every org unit you have, not just the ones you posted):

```json
[
    {
        "Id": 401,
        "Name": "East",
        "Children": [
            { "Id": 402, "Name": "Norwich", "Children": [] }
        ]
    }
]
```


## Common mistakes and tips

* **Prefer PATCH.** It never removes anything. Use POST only for units that have no members or rewards yet.
* **Read the tree first** (GET) so you know the real `Id` values before you use `Parent.Id` or `useIds=true`.
* **Do not send `"Parent": {"Id": 0}`.** Leave `Parent` out unless you are attaching to a real existing unit.
* **Duplicate names** make name matching unreliable: use `useIds=true`.
* **There is no `OrgUnitId` field**; use `Id`.
* **`OrgUnitLevels` on a member is a list of strings** (names or ids), not objects.
* To remove a unit from a member, send the member's full new list of org units (a non-empty list replaces the old one).

## Related pages

[Version 2 endpoints](Version-2) | [Lookup user](Lookup-User) | [Create New User](Create-New-User) | [Analytics](Analytics) | [Reporting](Reporting) | [Country List](Country-List) | [Authorization](Authorisation-v2)
