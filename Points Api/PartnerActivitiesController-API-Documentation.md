# Partner Activities API Documentation

This page documents the Partner Activities endpoints of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Model Definitions](#model-definitions)
  - [ActivityTypeSmallResponse](#activitytypesmallresponse)
  - [Activity type (returned by Get Activity)](#activity-type-returned-by-get-activity)
  - [Partner activity (returned by Get Activities)](#partner-activity-returned-by-get-activities)
- [Endpoints](#endpoints)
  - [Get Activity](#get-activity)
  - [Get Activities](#get-activities)
  - [Create Activity](#create-activity)
  - [Update Activity](#update-activity)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the Partner Activities API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

An **activity** is something a member can do to earn points (for example "Running" or "Referral"). Each partner has its own list of activities, with the points each one is worth and the text and image shown on the "earn points" page.

Use these endpoints to read a partner's activities (to build an earn-points page) and to create or edit them. Related pages: [Partner End Points](PartnerController-API-Documentation) (`GET /api/Partner/{partnerId}/activity` returns the same list as Get Activities), [Reward Points End Points](RewardPointsController-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation).

Always use your own partner ID.

## Model Definitions

### ActivityTypeSmallResponse

This is the body you send to [Create Activity](#create-activity) and [Update Activity](#update-activity), and the body returned by Create Activity. JSON property names are camelCase.

| Field | Type | Required | Description | Rules |
|-------|------|----------|-------------|-------|
| id | integer (int64) | No | Activity type ID | Ignored on input. Returned on output. |
| name | string | Yes | Name of the activity | Maximum 500 characters. Required in practice: a missing name makes the call fail with `500`. |
| active | boolean | No | Whether the activity is active | Default `true` if omitted. |
| activityTypeId | integer (int64, nullable) | No | Activity type ID | Ignored on input. On output it equals `id`. |
| showOnEarnPointsPage | boolean | No | Show this activity on the earn points page | Default `false` if omitted. |
| earnPointsRedirectUrl | string | No | URL members are sent to in order to earn points | Free text, not validated. |
| earnPointsExtraInfo | string | No | Additional information about earning points | Free text. |
| earnPointsImageUrl | string | No | URL of an image for the activity | Free text, not validated. |
| allowToBeUsedForTimeStreak | boolean | No | Whether the activity can count towards time based streaks | Default `false`. |
| earnPointsCmsContent | string | No | HTML/text content shown on the earn points page | Free text. |
| expireInDaysOfCollecting | integer (int64, nullable) | No | Days after which collected points expire | `null` means no expiry set. |
| displayPointValue | number (decimal) | No | Point value shown to members | Default `0`. |
| pointValue | number (decimal) | No | Points actually awarded | Default `0`. |

### Activity type (returned by Get Activity)

[Get Activity](#get-activity) returns the activity type record itself:

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Activity type ID |
| name | string | Name of the activity |
| active | boolean | Whether the activity is active |
| showOnEarnPointsPage | boolean | Shown on the earn points page |
| earnPointsRedirectUrl | string | Redirect URL for earning points |
| earnPointsExtraInfo | string | Extra information |
| earnPointsImageUrl | string | Image URL |
| earnPointsCmsContent | string | Page content |
| expireInDaysOfCollecting | integer (nullable) | Days after which collected points expire |
| allowToBeUsedForTimeStreak | boolean | Can be used for time based streaks |
| emojiImageForType | string | Emoji or image associated with the type |
| deviceActivityFieldToMapToo | string | Name of the device field that this activity is matched on (for connected-device activities) |
| deviceActivityValueToMapToo | string | Value of that device field this activity is matched on |
| wearableIntegrationId | integer (nullable) | ID of the connected device/service the activity comes from |
| deviceSource | object | Always `null` on this endpoint |
| activityTypeUnits | array | Always `null` on this endpoint |
| deviceFieldSelectionForDetails | array | Always `null` on this endpoint |

It does **not** contain `pointValue` or `displayPointValue`; those belong to the partner activity (see next).

### Partner activity (returned by Get Activities)

[Get Activities](#get-activities) returns one object per activity the partner has:

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Partner activity ID (this is **not** the activity type ID; the activity type ID is `activityType.id`) |
| activityType | object | The activity type, with the same fields as in [Activity type](#activity-type-returned-by-get-activity) except that `deviceSource` is filled in for device-based activities (see below) |
| pointValue | number | Points awarded for the activity |
| displayPointValue | number | Point value shown to members |
| titleText | string | Optional title text |
| earnPointsCmsContent | string | Content for the earn points page |
| earnPointsImageUrl | string | Image URL |
| createdDate | string (date-time, UTC) | When the partner activity was created |
| partner | object | Always `null` |

`activityType.deviceSource` (when the activity comes from a connected device or service) contains: `id`, `deviceName`, `deviceImageUrl`, `connectionType` (number), `serviceProvider` (number), `serviceType` (number), plus `apiKeySettings`, `basicSettings`, `oAuthSettings` and `scopes` which are always `null`. It is `null` for activities that do not come from a device.

## Endpoints

### Get Activity

Retrieves one activity type by its ID.

**URL**: `/api/PartnerActivities/{partnerId}/activity/{activityId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. Not used to filter the result. |
| `activityId` | integer (int64) | Yes | The activity type ID (`activityType.id` from Get Activities, or `id` returned by Create Activity) | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: An [activity type](#activity-type-returned-by-get-activity) object.
- If no activity type has that ID you still get `200 OK`, with an empty default object (`id` `0`, `name` `null`, `active` `true`, other values `false`/`null`). There is no `404`. Check that `id` is not `0`.

**Example Request**:
```http
GET /api/PartnerActivities/{partnerId}/activity/{activityId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "active": true,
  "activityTypeUnits": null,
  "deviceActivityFieldToMapToo": null,
  "deviceActivityValueToMapToo": null,
  "deviceFieldSelectionForDetails": null,
  "deviceSource": null,
  "earnPointsCmsContent": "<div>Run to earn points!</div>",
  "expireInDaysOfCollecting": 30,
  "id": 456,
  "name": "Running",
  "showOnEarnPointsPage": true,
  "earnPointsRedirectUrl": "https://example.com/earn/running",
  "earnPointsExtraInfo": "Earn points for every kilometre you run",
  "earnPointsImageUrl": "https://example.com/images/running.jpg",
  "wearableIntegrationId": null,
  "allowToBeUsedForTimeStreak": true,
  "emojiImageForType": null
}
```

### Get Activities

Retrieves all activities the partner has, with the points each is worth.

**URL**: `/api/PartnerActivities/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [partner activity](#partner-activity-returned-by-get-activities) objects. Empty array `[]` if the partner has none (or does not exist). The order is not guaranteed.

**Example Request**:
```http
GET /api/PartnerActivities/{partnerId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "id": 101,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": "https://example.com/earn/running",
      "earnPointsExtraInfo": "Earn points for every kilometre you run",
      "earnPointsImageUrl": "https://example.com/images/running.jpg",
      "earnPointsCmsContent": "<div>Run to earn points!</div>",
      "expireInDaysOfCollecting": 30,
      "allowToBeUsedForTimeStreak": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "wearableIntegrationId": 7,
      "emojiImageForType": null,
      "deviceSource": {
        "id": 7,
        "deviceName": "Example Device",
        "deviceImageUrl": "https://example.com/device.png",
        "connectionType": 1,
        "serviceProvider": 1,
        "serviceType": 0,
        "apiKeySettings": null,
        "basicSettings": null,
        "oAuthSettings": null,
        "scopes": null
      }
    },
    "displayPointValue": 10.0,
    "id": 1,
    "partner": null,
    "pointValue": 10.0,
    "titleText": null,
    "earnPointsCmsContent": "<div>Run to earn points!</div>",
    "earnPointsImageUrl": "https://example.com/images/running.jpg",
    "createdDate": "2025-01-15T09:30:00Z"
  }
]
```

### Create Activity

Creates a new activity and attaches it to the partner with the point value you supply.

**URL**: `/api/PartnerActivities/{partnerId}/activity/`

**Method**: `POST`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | The partner must exist, otherwise the call fails with `500`. |

**Request Body** (`Content-Type: application/json`): an [ActivityTypeSmallResponse](#activitytypesmallresponse). `name` is required in practice. `id` and `activityTypeId` are ignored; a new ID is always assigned.

**Success Response**:
- **Code**: 200 OK (not `201`)
- **Content**: an [ActivityTypeSmallResponse](#activitytypesmallresponse) with the new `id` (and `activityTypeId` equal to it). `pointValue`, `displayPointValue`, `earnPointsCmsContent` and `earnPointsImageUrl` are those saved for the partner.

**Example Request**:
```http
POST /api/PartnerActivities/{partnerId}/activity/ HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "name": "Walking",
  "active": true,
  "showOnEarnPointsPage": true,
  "earnPointsRedirectUrl": "https://example.com/earn/walking",
  "earnPointsExtraInfo": "Earn points for every kilometre you walk",
  "earnPointsImageUrl": "https://example.com/images/walking.jpg",
  "allowToBeUsedForTimeStreak": true,
  "earnPointsCmsContent": "<div>Walk to earn points!</div>",
  "expireInDaysOfCollecting": 30,
  "displayPointValue": 5.0,
  "pointValue": 5.0
}
```

**Example Response**:
```json
{
  "active": true,
  "id": 789,
  "name": "Walking",
  "activityTypeId": 789,
  "showOnEarnPointsPage": true,
  "earnPointsRedirectUrl": "https://example.com/earn/walking",
  "earnPointsExtraInfo": "Earn points for every kilometre you walk",
  "earnPointsImageUrl": "https://example.com/images/walking.jpg",
  "allowToBeUsedForTimeStreak": true,
  "earnPointsCmsContent": "<div>Walk to earn points!</div>",
  "expireInDaysOfCollecting": 30,
  "displayPointValue": 5.0,
  "pointValue": 5.0
}
```

Calling Create Activity twice creates two activities; it is not idempotent.

### Update Activity

Changes an existing activity and, if the partner has it, its point value and page content.

**URL**: `/api/PartnerActivities/{partnerId}/activity/{activityId}`

**Method**: `PATCH`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `activityId` | integer (int64) | Yes | The activity type ID (the `id` returned by Create Activity, or `activityType.id` from Get Activities) | Must exist, otherwise `404`. |

**Request Body** (`Content-Type: application/json`): an [ActivityTypeSmallResponse](#activitytypesmallresponse). `id` and `activityTypeId` are ignored.

> **This is a full replace, not a partial update.** Despite using `PATCH`, every field is overwritten with the value you send. A field you leave out is reset to its default (text fields to `null`, `active` to `true`, other booleans to `false`, numbers to `0`). Always send the complete object, ideally the one you read back first.

**What changes**:
- The activity type: `name`, `active`, `showOnEarnPointsPage`, `allowToBeUsedForTimeStreak`, `earnPointsCmsContent`, `earnPointsExtraInfo`, `earnPointsRedirectUrl`, `expireInDaysOfCollecting`, `earnPointsImageUrl`.
- The partner's activity (only if the partner has this activity): `pointValue`, `displayPointValue`, `earnPointsCmsContent`, `earnPointsImageUrl`. If the partner does not have this activity, the point values are **not** saved but the call still returns `200`.

**Success Response**:
- **Code**: 200 OK
- **Content**: empty body (the updated activity is not returned; call [Get Activities](#get-activities) to read it back).

**Error Responses**:
- **Code**: 404 Not Found, **Content**: the JSON string `"No ActivityType found with supplied Id"`.

**Example Request**:
```http
PATCH /api/PartnerActivities/{partnerId}/activity/{activityId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "name": "Fast Walking",
  "active": true,
  "showOnEarnPointsPage": true,
  "earnPointsRedirectUrl": "https://example.com/earn/fast-walking",
  "earnPointsExtraInfo": "Earn more points for fast walking",
  "earnPointsImageUrl": "https://example.com/images/fast-walking.jpg",
  "allowToBeUsedForTimeStreak": true,
  "earnPointsCmsContent": "<div>Fast walk to earn more points!</div>",
  "expireInDaysOfCollecting": 30,
  "displayPointValue": 7.0,
  "pointValue": 7.0
}
```

**Example Response**:
```http
HTTP/1.1 200 OK
Content-Length: 0
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | Success. Also returned by Get Activity for an unknown activity ID (empty default object) and by Update Activity when the partner does not have the activity (point values not saved) | See each endpoint |
| 400 Bad Request | A path value is not a whole number, or the body is missing / not valid JSON / has a value of the wrong type (for example `"pointValue": "abc"`) | Standard problem-details JSON listing the field at fault |
| 401 Unauthorized | Token missing, malformed or expired | Empty |
| 404 Not Found | Update Activity only: no activity type with that ID | JSON string `"No ActivityType found with supplied Id"` |
| 500 Internal Server Error | Create Activity with a missing `name`, a `name` longer than 500 characters, or a `partnerId` that does not exist | Error response |

## Common mistakes / tips

- **Treating PATCH as partial.** Omitted fields are reset. Read the activity first and send the full object back with your change.
- **Mixing up the two IDs.** `id` in Get Activities is the partner activity; `activityType.id` is the activity type you pass to Get Activity and Update Activity. Create Activity returns the activity type ID.
- **Expecting the updated object back from PATCH.** It returns an empty `200`.
- **Expecting `pointValue` from Get Activity.** Point values only appear in Get Activities (and Create Activity's response).
- **Expecting `201` from POST.** It returns `200`.
- **Retrying a failed Create blindly.** A failed Create (`500`) can leave the activity partly created; call Get Activities before retrying to avoid duplicates.
- **Using the old example fields.** Fields such as `description`, `pointsPerUnit`, `unit` and `isActive` do not exist; use the fields in the table above.
