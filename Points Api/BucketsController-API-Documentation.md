# Buckets API Documentation

## What this does / when to use it

A **points bucket** is a named group of activity types for one partner (for example "Fitness" or "Nutrition"). Buckets let you group the activities that earn points so they can be shown together. The Buckets API lets you list a partner's buckets, create a new bucket and add activity types to an existing bucket.

Use it when you are configuring how a partner's activities are grouped. It does not award points and it does not return point balances. To award or read points see [User Points End Points](UsersPointsController-API-Documentation).

## Table of Contents

- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Get Points Buckets](#get-points-buckets)
  - [Update Points Buckets](#update-points-buckets)
  - [Create Points Buckets](#create-points-buckets)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)
- [Models](#models)
  - [PointBucket](#pointbucket)
  - [PointBucketResponse](#pointbucketresponse)
  - [ActivityTypeSmallResponse](#activitytypesmallresponse)

## Authentication

All endpoints require a JWT Bearer token. Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens are short lived (5 minutes), so request a new one when you receive a `401 Unauthorized`.

```
Authorization: Bearer {your_jwt_token}
```

A missing, invalid or expired token returns `401 Unauthorized` with an empty body.

All JSON property names are camelCase. Dates are ISO 8601 (for example `2026-01-01T00:00:00Z`).

## Endpoints

### Get Points Buckets

Retrieves all point buckets for a partner, including the activity types in each bucket.

**URL**: `/api/Buckets/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Use your own partner ID. A partner with no buckets returns an empty array |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointBucket](#pointbucket) objects (an empty array `[]` if the partner has no buckets)

**Example Request**:
```http
GET /api/Buckets/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "bucketName": "Fitness",
    "description": "Points earned from fitness activities",
    "expiryDate": null,
    "id": 1,
    "pointBucketsActivityTypes": [
      {
        "active": true,
        "id": 11,
        "name": "Running",
        "activityTypeId": 1,
        "showOnEarnPointsPage": false,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "allowToBeUsedForTimeStreak": false,
        "earnPointsCmsContent": null,
        "expireInDaysOfCollecting": null,
        "displayPointValue": 0,
        "pointValue": 0
      }
    ],
    "showInUi": true
  }
]
```

In this list response only `active`, `id`, `name` and `activityTypeId` of each activity type are populated. The other activity-type fields are returned with their default values (`false`, `0` or `null`). Note that the activity item's `id` is the id of the link between the bucket and the activity type, while `activityTypeId` is the id of the activity type itself.

### Update Points Buckets

Updates a bucket's name and description, and adds any new activity types to it.

**URL**: `/api/Buckets/{partnerId}`

**Method**: `PATCH`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | The bucket must belong to this partner |

**Request Body**: a [PointBucket](#pointbucket) object. Fields used by this endpoint:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| id | long | Yes | ID of the bucket to update | Must be an existing bucket of this partner, otherwise `404 Not Found` |
| bucketName | string | Yes | New name for the bucket | Required by the request model. The value is saved as sent |
| description | string | No | New description | Saved as sent. Omitting it clears the description |
| pointBucketsActivityTypes | array | No | Activity types to add | See below |
| pointBucketsActivityTypes[].id | long | No | Link id of an activity type already in the bucket | An item whose `id` matches an activity type already in the bucket is ignored. Use `0` for new items |
| pointBucketsActivityTypes[].activityTypeId | long | Yes, for new items | ID of the activity type to add | A new item without `activityTypeId` returns an error |
| expiryDate, showInUi | | | | Accepted in the body but **not changed** by this endpoint |

Activity types are only ever **added** by this endpoint. Leaving an activity type out of the request does not remove it from the bucket.

**Success Response**:
- **Code**: 200 OK
- **Content**: the updated [PointBucket](#pointbucket)

**Example Request**:
```http
PATCH /api/Buckets/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "id": 1,
  "bucketName": "Fitness Plus",
  "description": "Enhanced points earned from fitness activities",
  "pointBucketsActivityTypes": [
    { "id": 0, "activityTypeId": 2 }
  ]
}
```

**Example Response**:
```json
{
  "bucketName": "Fitness Plus",
  "description": "Enhanced points earned from fitness activities",
  "expiryDate": null,
  "id": 1,
  "pointBucketsActivityTypes": [
    { "active": true, "id": 11, "name": "Running", "activityTypeId": 1, "showOnEarnPointsPage": false, "earnPointsRedirectUrl": null, "earnPointsExtraInfo": null, "earnPointsImageUrl": null, "allowToBeUsedForTimeStreak": false, "earnPointsCmsContent": null, "expireInDaysOfCollecting": null, "displayPointValue": 0, "pointValue": 0 },
    { "active": true, "id": 12, "name": "Cycling", "activityTypeId": 2, "showOnEarnPointsPage": false, "earnPointsRedirectUrl": null, "earnPointsExtraInfo": null, "earnPointsImageUrl": null, "allowToBeUsedForTimeStreak": false, "earnPointsCmsContent": null, "expireInDaysOfCollecting": null, "displayPointValue": 0, "pointValue": 0 }
  ],
  "showInUi": true
}
```

If the request makes no change at all (same name, same description, nothing new to add) the endpoint returns a `500` problem response rather than `200`.

### Create Points Buckets

Creates a new bucket for a partner, optionally with activity types.

**URL**: `/api/Buckets/{partnerId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | The bucket is created for this partner |

**Request Body**: a [PointBucket](#pointbucket) object. Fields used by this endpoint:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| bucketName | string | Yes | Name of the bucket | Must not be empty or whitespace (`"Name is required"`) |
| description | string | No | Description of the bucket | |
| pointBucketsActivityTypes | array | No | Activity types to put in the bucket | Every item must have an `activityTypeId` (`"ActivityTypeId is required"`) |
| pointBucketsActivityTypes[].activityTypeId | long | Yes, per item | ID of an existing activity type | An id that does not exist returns a `500` problem response |
| id, expiryDate, showInUi, other item fields | | | | Accepted but ignored on create. New buckets are created with the default `showInUi` of `true` and no expiry date |

**Success Response**:
- **Code**: 200 OK
- **Content**: the created [PointBucket](#pointbucket) including its new `id`

**Example Request**:
```http
POST /api/Buckets/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "bucketName": "Nutrition",
  "description": "Points earned from nutrition tracking",
  "pointBucketsActivityTypes": [
    { "activityTypeId": 5 },
    { "activityTypeId": 6 }
  ]
}
```

**Example Response**:
```json
{
  "bucketName": "Nutrition",
  "description": "Points earned from nutrition tracking",
  "expiryDate": null,
  "id": 7,
  "pointBucketsActivityTypes": [
    { "active": true, "id": 31, "name": "Meal Logging", "activityTypeId": 5, "showOnEarnPointsPage": false, "earnPointsRedirectUrl": null, "earnPointsExtraInfo": null, "earnPointsImageUrl": null, "allowToBeUsedForTimeStreak": false, "earnPointsCmsContent": null, "expireInDaysOfCollecting": null, "displayPointValue": 0, "pointValue": 0 },
    { "active": true, "id": 32, "name": "Water Intake", "activityTypeId": 6, "showOnEarnPointsPage": false, "earnPointsRedirectUrl": null, "earnPointsExtraInfo": null, "earnPointsImageUrl": null, "allowToBeUsedForTimeStreak": false, "earnPointsCmsContent": null, "expireInDaysOfCollecting": null, "displayPointValue": 0, "pointValue": 0 }
  ],
  "showInUi": true
}
```

## Validation rules and errors

| Endpoint | Condition | Status | Body |
|----------|-----------|--------|------|
| All | Missing, invalid or expired token | 401 | Empty |
| All | `partnerId` (or the body) is not valid for its type, for example `abc` | 400 | Standard validation problem response (`title`: "One or more validation errors occurred.", with an `errors` object) |
| POST | `bucketName` empty or whitespace | 500 | Problem response with `detail`: `Name is required` |
| POST / PATCH | A new activity type item has no `activityTypeId` | 500 | Problem response with `detail`: `ActivityTypeId is required` |
| POST | `activityTypeId` does not exist | 500 | Problem response (`detail` contains an error message) |
| PATCH | Bucket `id` not found for this partner | 404 | Empty |
| PATCH | Nothing changed | 500 | Problem response with no detail |

A problem response looks like:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.6.1",
  "title": "An error occurred while processing your request.",
  "status": 500,
  "detail": "Name is required"
}
```

Validation failures from this API are returned with status `500` rather than `400`, so check the `detail` text as well as the status code.

## Common mistakes / tips

- Send your own `partnerId` in the URL. Buckets are looked up by partner, so a bucket id from another partner is reported as not found on `PATCH`.
- `POST` and `PATCH` both use `activityTypeId` to say which activity to add. The `id` and `name` of activity items in the request are not used to find activities.
- Setting `expiryDate` or `showInUi` in a request has no effect. Send them only if you also read them back from `GET`.
- `PATCH` cannot remove an activity from a bucket and cannot rename an activity.
- The `id` inside `pointBucketsActivityTypes` in responses is the link id, not the activity type id. Use `activityTypeId` when you refer to the activity elsewhere, for example in [Partner Activities End Points](PartnerActivitiesController-API-Documentation).
- The JSON uses the property name `bucketName` in both requests and responses.

Related pages: [Partner Activities End Points](PartnerActivitiesController-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation), [Authorization](Authentication-API-Documentation).

## Models

### PointBucket

The bucket object used in requests and responses.

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| id | long | On `PATCH` | The unique identifier for the bucket | Ignored on create |
| bucketName | string | Yes | The name of the bucket | |
| description | string | No | A description of the bucket | May be `null` |
| expiryDate | string (date-time) | No | The expiration date of the bucket | May be `null`. Not settable through this API |
| showInUi | boolean | No | Whether to show the bucket in the UI | Defaults to `true`. Not settable through this API |
| pointBucketsActivityTypes | array of [ActivityTypeSmallResponse](#activitytypesmallresponse) | No | The activity types associated with this bucket | Empty array if none |

### PointBucketResponse

A simplified bucket shape (`id`, `name`, `description`, `points`). It is **not returned by any of the current Buckets endpoints**; all three endpoints use [PointBucket](#pointbucket). It is kept here for reference only.

| Field | Type | Description |
|-------|------|-------------|
| id | long | The unique identifier for the bucket |
| name | string | The name of the bucket (default: empty string) |
| description | string | A description of the bucket (default: empty string) |
| points | integer | The number of points in the bucket (default: 0) |

### ActivityTypeSmallResponse

An activity type inside a bucket.

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| id | long | No | Link id between the bucket and the activity type | Assigned by the system |
| name | string | No | Name of the activity | Max length 500. Returned in responses; not used on requests |
| active | boolean | No | Whether the activity is active | Default `true`. Returned in responses |
| activityTypeId | long | Yes, when adding | ID of the activity type | `null` is rejected on create or when adding to a bucket |
| showOnEarnPointsPage | boolean | No | Whether to display the activity on the earn points page | Not populated by the Buckets endpoints (always `false`) |
| earnPointsRedirectUrl | string | No | URL to redirect to for earning points | Not populated (`null`) |
| earnPointsExtraInfo | string | No | Additional information about earning points | Not populated (`null`) |
| earnPointsImageUrl | string | No | URL to an image representing the activity | Not populated (`null`) |
| allowToBeUsedForTimeStreak | boolean | No | Whether the activity can be used for time streak calculations | Not populated (`false`) |
| earnPointsCmsContent | string | No | Content for the earn points display | Not populated (`null`) |
| expireInDaysOfCollecting | long | No | Days after which collected points expire | Not populated (`null`) |
| displayPointValue | decimal | No | The point value to display to users | Not populated (`0`) |
| pointValue | decimal | No | The point value awarded | Not populated (`0`) |
