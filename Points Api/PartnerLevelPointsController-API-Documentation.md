# Partner Level Points API Documentation

This page documents the Partner Level Points endpoints of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Important notes before you integrate](#important-notes-before-you-integrate)
- [Model: Partner level point](#model-partner-level-point)
- [Endpoints](#endpoints)
  - [Add or Edit Partner Level Point](#add-or-edit-partner-level-point)
  - [Delete Partner Level](#delete-partner-level)
  - [Get Partner Points](#get-partner-points)
  - [Get Partner Point by ID](#get-partner-point-by-id)
  - [Get Partner Points by Level](#get-partner-points-by-level)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the Partner Level Points API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

A **partner level point** says how many points a member at a given **membership level** earns for an activity, and optionally the cap on those points. For example: "Gold members earn 10 points per run, up to 500". Use the read endpoints to show members what they can earn at each level. Related pages: [Partner Activities End Points](PartnerActivitiesController-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation), [Reward Points End Points](RewardPointsController-API-Documentation).

## Important notes before you integrate

- **Add/Edit and Delete are not available yet.** Both currently fail with `500 Internal Server Error` whatever you send. They are listed below so you know the routes exist. Do not build features on them.
- **Get Partner Point by ID and Get Partner Points by Level read their values from the query string.** On these two endpoints you must repeat the IDs as query string values in addition to the path, otherwise they are read as `0` and you get an empty result. See the examples. Get Partner Points (the list) is not affected.

## Model: Partner level point

JSON property names are camelCase, except `point_Value`, which is returned exactly as spelled. Enumerations are returned as numbers.

| Field | Type | Description |
|-------|------|-------------|
| id | integer (int64) | ID of the partner level point |
| activityType | object or `null` | The activity this applies to (same fields as in [Partner Activities](PartnerActivitiesController-API-Documentation#activity-type-returned-by-get-activity)). Only filled in by [Get Partner Points](#get-partner-points); `null` on the other endpoints. |
| rewardLevel | object or `null` | The membership level: `id`, `level` (name, for example `Basic`), `active` (boolean), `whiteLabelLevelMap` (string or `null`) |
| partner | object or `null` | Always `null` on [Get Partner Points](#get-partner-points). On the by-ID and by-level endpoints it refers to the partner record. |
| point_Value | number (decimal) | Points awarded |
| pointCap | number (decimal) | Maximum points that can be earned |
| order | integer | Display order (lowest first; default `1`) |
| highlight | boolean | Whether this entry should be highlighted |
| blurb | string or `null` | Short marketing text |

## Endpoints

### Add or Edit Partner Level Point

Intended to create or update a partner level point. **Currently not implemented: always returns `500 Internal Server Error`.**

**URL**: `/api/PartnerLevelPoints/{partnerId}`

**Method**: `POST`

**Auth required**: Yes (bearer token)

**Parameters**:

| Name | Where | Type | Required | Description |
|------|-------|------|----------|-------------|
| `partnerId` | path (and read from query string as `?partnerId=`) | integer (int64) | Yes | The partner ID |
| body | JSON | object | Yes | A partner level point using the fields in the [model](#model-partner-level-point) |

**Success Response**: none at present.

**Error Response**: `500 Internal Server Error` (the operation is not implemented). A missing or malformed body returns `400` first.

**Example Request**:
```http
POST /api/PartnerLevelPoints/{partnerId}?partnerId={partnerId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "id": 0,
  "activityType": null,
  "rewardLevel": { "id": 1, "level": "Basic", "active": true, "whiteLabelLevelMap": null },
  "partner": null,
  "point_Value": 10.0,
  "pointCap": 500.0,
  "order": 1,
  "highlight": false,
  "blurb": "Earn 10 points per run"
}
```

**Example Response**:
```http
HTTP/1.1 500 Internal Server Error
```

### Delete Partner Level

Intended to delete a partner level point. **Currently not implemented: always returns `500 Internal Server Error`.**

**URL**: `/api/PartnerLevelPoints/{partnerId}/{id}`

**Method**: `DELETE`

**Auth required**: Yes (bearer token)

**Parameters**:

| Name | Where | Type | Required | Description |
|------|-------|------|----------|-------------|
| `partnerId` | path (and read from query string as `?partnerId=`) | integer (int64) | Yes | The partner ID |
| `id` | path | integer (int64) | Yes | The ID of the partner level point |

**Success Response**: none at present.

**Error Response**: `500 Internal Server Error`.

**Example Request**:
```http
DELETE /api/PartnerLevelPoints/{partnerId}/{id}?partnerId={partnerId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```http
HTTP/1.1 500 Internal Server Error
```

### Get Partner Points

Retrieves all level points for a partner, sorted by `order`.

**URL**: `/api/PartnerLevelPoints/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [partner level point](#model-partner-level-point) objects, sorted by `order` ascending. Empty array `[]` if none (or the partner does not exist). Each item includes `rewardLevel` and `activityType`; `partner` is `null`.

**Example Request**:
```http
GET /api/PartnerLevelPoints/{partnerId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 101,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "id": 1,
    "rewardLevel": { "active": true, "id": 1, "level": "Basic", "whiteLabelLevelMap": null },
    "partner": null,
    "point_Value": 10.0,
    "pointCap": 500.0,
    "order": 1,
    "highlight": false,
    "blurb": "Earn 10 points per run"
  }
]
```

### Get Partner Point by ID

Retrieves one partner level point by its ID.

**URL**: `/api/PartnerLevelPoints/{partnerId}/{id}?partnerId={partnerId}&id={id}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**Parameters**:

| Name | Where | Type | Required | Description | Rules |
|------|-------|------|----------|-------------|-------|
| `partnerId` | path **and** query string | integer (int64) | Yes | The ID of the partner | Must be given in both places with the same value. |
| `id` | path **and** query string | integer (int64) | Yes | The ID of the partner level point | Must be given in both places with the same value. |

**Success Response**:
- **Code**: 200 OK
- **Content**: a single [partner level point](#model-partner-level-point) object, with `rewardLevel` filled in and `activityType` `null`.
- If it is not found (or if the query string values are missing, so they are read as `0`), you still get `200 OK` with an empty default object: `id` `0`, `point_Value` `0`, `pointCap` `0`, `order` `1`, `highlight` `false`, all other fields `null`. Check that `id` is not `0`.

**Example Request**:
```http
GET /api/PartnerLevelPoints/{partnerId}/{id}?partnerId={partnerId}&id={id} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "activityType": null,
  "id": 1,
  "rewardLevel": { "active": true, "id": 1, "level": "Basic", "whiteLabelLevelMap": null },
  "partner": { "id": 123, "name": "Example Partner" },
  "point_Value": 10.0,
  "pointCap": 500.0,
  "order": 1,
  "highlight": false,
  "blurb": "Earn 10 points per run"
}
```

### Get Partner Points by Level

Retrieves the partner level points that apply to one membership level.

**URL**: `/api/PartnerLevelPoints/{partnerId}/level/{levelId}?partnerId={partnerId}&levelId={levelId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**Parameters**:

| Name | Where | Type | Required | Description | Rules |
|------|-------|------|----------|-------------|-------|
| `partnerId` | path **and** query string | integer (int64) | Yes | The ID of the partner | Must be given in both places with the same value. |
| `levelId` | path **and** query string | integer (int64) | Yes | The ID of the membership level (`rewardLevel.id`) | Must be given in both places with the same value. |

**Success Response**:
- **Code**: 200 OK
- **Content**: **array** of [partner level point](#model-partner-level-point) objects (a level can have several, one per activity). Empty array `[]` if none match, or if the query string values are missing. `activityType` is `null`.

**Example Request**:
```http
GET /api/PartnerLevelPoints/{partnerId}/level/{levelId}?partnerId={partnerId}&levelId={levelId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": null,
    "id": 1,
    "rewardLevel": { "active": true, "id": 1, "level": "Basic", "whiteLabelLevelMap": null },
    "partner": { "id": 123, "name": "Example Partner" },
    "point_Value": 10.0,
    "pointCap": 500.0,
    "order": 1,
    "highlight": false,
    "blurb": "Earn 10 points per run"
  }
]
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | Read endpoints succeeded. Also returned for unknown IDs (empty array, or empty default object for Get Partner Point by ID) | See each endpoint |
| 400 Bad Request | A path or query value is not a whole number, or the body of the POST is missing or not valid JSON | Standard problem-details JSON |
| 401 Unauthorized | Token missing, malformed or expired | Empty |
| 500 Internal Server Error | Any call to Add or Edit, or Delete (not implemented) | Error response |

## Common mistakes / tips

- **Calling POST or DELETE.** They are not implemented yet and always fail with `500`.
- **Forgetting the query string on Get Partner Point by ID / by Level.** Without `?partnerId=...&id=...` (or `&levelId=...`) you get an empty result even though the path looks right.
- **Expecting a single object from Get Partner Points by Level.** It returns an array.
- **Using the old field names.** Fields such as `levelId`, `pointsRequired`, `description`, `isActive` and `partnerId` do not exist. The level is in `rewardLevel`, the points in `point_Value` and `pointCap`.
- **Misspelling `point_Value`.** The property name keeps its underscore and capital V.
- **Treating `200` as proof the record exists.** Check that `id` is not `0`.
