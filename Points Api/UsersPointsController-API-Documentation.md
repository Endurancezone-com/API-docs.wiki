# Users Points API Documentation

This page documents the User Points endpoints of the EZ Loyalty Points API: reading a member's points (balances, point sets, history, buckets) and adding points to a member.

## Table of Contents

- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Authentication](#authentication)
- [Key concepts](#key-concepts)
- [Which endpoint should I use?](#which-endpoint-should-i-use)
- [Endpoints](#endpoints)
  - [Get All User Point Sets By Partner And Month](#get-all-user-point-sets-by-partner-and-month)
  - [Get All User Point Sets By Partner And Month Spread](#get-all-user-point-sets-by-partner-and-month-spread)
  - [Get Device Data](#get-device-data)
  - [Get User Device Data And Values](#get-user-device-data-and-values)
  - [Get User Points By Bucket](#get-user-points-by-bucket)
  - [Get User Point Sets](#get-user-point-sets)
  - [Get User Point Sets Paged](#get-user-point-sets-paged)
  - [Get User Point Sets By Activity](#get-user-point-sets-by-activity)
  - [Get User Point Sets Active](#get-user-point-sets-active)
  - [Get User Point Sets Active By Activity](#get-user-point-sets-active-by-activity)
  - [Get User Point Sets By Partner](#get-user-point-sets-by-partner)
  - [Get User Point Sets By Reward](#get-user-point-sets-by-reward)
  - [Get User Point Sets By Source](#get-user-point-sets-by-source)
  - [Get User Point Sets History](#get-user-point-sets-history)
  - [Get User Total Points](#get-user-total-points)
  - [Get User Total Points Buckets](#get-user-total-points-buckets)
  - [Update Point Value](#update-point-value)
- [Models](#models)
  - [PointsUpdateRequest](#pointsupdaterequest)
  - [AccountsPointSetsResponse](#accountspointsetsresponse)
  - [AccountsPointsResponse](#accountspointsresponse)
  - [ActivityTypeResponse](#activitytyperesponse)
  - [WearableIntegration](#wearableintegration)
  - [DeviceFieldSelection](#devicefieldselection)
  - [DevicePointSetSummary](#devicepointsetsummary)
  - [PointSource](#pointsource)
  - [Reward](#reward)
  - [RewardWithVoucherDetails](#rewardwithvoucherdetails)
  - [UserDeviceData](#userdevicedata)
  - [PolylinePoint](#polylinepoint)
  - [AccountsPointSetsHistoryResponse](#accountspointsetshistoryresponse)
  - [PartnerLevelPointResponse](#partnerlevelpointresponse)
  - [RewardLevel](#rewardlevel)
  - [PointSet](#pointset)
  - [PointEntry](#pointentry)
  - [PointSetSpend](#pointsetspend)
  - [ActivityType](#activitytype)
  - [PointSetMember](#pointsetmember)
  - [Partner](#partner)
  - [PartnerPointComparison](#partnerpointcomparison)
  - [PartnerPointComparisonSpread](#partnerpointcomparisonspread)
  - [PartnerPointComparisonSpreadUserDetails](#partnerpointcomparisonspreaduserdetails)
  - [PointBucketResponse](#pointbucketresponse)
  - [UserResponse](#userresponse)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## What this does / when to use it

Use these endpoints to show a member their points and to award points from your own system:

- show a member's total balance (Get User Total Points) or balance per bucket (Get User Total Points Buckets);
- list the member's point sets (each earning event) with paging (Get User Point Sets);
- show what the member has spent points on (Get User Point Sets History);
- add points to a member (Update Point Value);
- compare a member against other members of the same partner (the "by Partner And Month" endpoints).

## Authentication

All endpoints on this page require a bearer token. Get one with the [Authentication](Authentication-API-Documentation) endpoint and send it in the `Authorization` header:

```
Authorization: Bearer {your_jwt_token}
```

A missing, malformed or expired token returns `401 Unauthorized`. A token that does not identify a valid partner returns `403 Forbidden`.

## Key concepts

- **Member id (`userId`)**: the member's numeric id as issued by EZ Loyalty. Very long ids (more than 17 digits) are treated as the member's unique id, shorter ids as the standard member id. If the id matches no member the call does not return `404`: list endpoints return an empty array, total endpoints return `0`, and Get User Point Sets returns a default object with `id` = `0`.
- **Point set**: one earning event (for example "Running activity, 12 km"). A point set has a creation date, an optional expiry date, an activity type, a source, and one or more point entries.
- **Point entry**: holds `totalPointValue` (points earned), `totalPointsUsed` (points already spent) and `totalPointsLeft` (the difference).
- **Spending**: when a member spends points on a reward or a level upgrade, a history record is added to the point set(s) used. See [Reward Points End Points](RewardPointsController-API-Documentation) and [Users End Points](UsersController-API-Documentation) (Upgrade User).
- **Bucket**: a named group of activity types used to total points separately. See [Buckets End Points](BucketsController-API-Documentation).
- **Activity type**: the kind of activity that earned the points. Activity names in responses use the partner's own display title where the partner has set one (see [Partner Activities End Points](PartnerActivitiesController-API-Documentation)).
- **JSON**: property names are camelCase. Dates are ISO 8601 (for example `2025-03-21T10:30:00Z`). Enumerations such as `serviceProvider` are sent and returned as numbers.

## Which endpoint should I use?

| I want to... | Use |
|--------------|-----|
| The member's total points | [Get User Total Points](#get-user-total-points) |
| The member's points per bucket | [Get User Total Points Buckets](#get-user-total-points-buckets) |
| A page of the member's earning events with balances | [Get User Point Sets](#get-user-point-sets) (with `skip` and `pageSize`) |
| What the member has spent | [Get User Point Sets History](#get-user-point-sets-history) |
| Add points to a member | [Update Point Value](#update-point-value) |
| A member's profile | [Get User](UsersController-API-Documentation#get-user) |

## Endpoints

### Get All User Point Sets By Partner And Month

Compares activity points across the members of a partner. For each activity it returns the average points earned per member, excluding one member (normally the member you are showing the comparison to).

**URL**: `/api/UsersPoints/partner/{partnerId}/month/{date}/allusers/{ignoreUserId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | long | Yes | The partner id | Number |
| `date` | DateTime | Yes | Any date in the month to compare | ISO date such as `2025-03-01`. Point sets created after the 1st of that month are counted, with no upper limit. |
| `ignoreUserId` | long | Yes | Member to leave out | Member id. If it matches no member, nobody is excluded. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PartnerPointComparison](#partnerpointcomparison), one per activity. `totalPoints` is the average, across members who earned points for that activity, of each member's total points earned (`totalPointValue`, spent or not). `user` is always `null`.

**Example Request**:
```http
GET /api/UsersPoints/partner/456/month/2025-03-01/allusers/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  { "activityName": "Running", "totalPoints": 250.5, "user": null },
  { "activityName": "Cycling", "totalPoints": 180, "user": null }
]
```

Every property is described in [PartnerPointComparison](#partnerpointcomparison).

### Get All User Point Sets By Partner And Month Spread

Like the endpoint above, but returns each member's total and average for every activity (anonymously) so you can draw a distribution.

**URL**: `/api/UsersPoints/partner/{partnerId}/month/{date}/allusers/{ignoreUserId}/spread`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | long | Yes | The partner id | Number |
| `date` | DateTime | Yes | Start date | ISO date such as `2025-03-01`. Unlike the endpoint above, the exact date is used (point sets created after the start of that day), not the first of the month. |
| `ignoreUserId` | long | Yes | Member to leave out | Member id |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PartnerPointComparisonSpread](#partnerpointcomparisonspread), one per activity, each holding one entry per member (no member identity is included): `totalPoints` is the sum of the member's points earned for the activity and `averagePoints` the average per point set.

**Example Request**:
```http
GET /api/UsersPoints/partner/456/month/2025-03-01/allusers/123/spread HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityName": "Running",
    "spreads": [
      { "averagePoints": 50, "totalPoints": 250 },
      { "averagePoints": 30, "totalPoints": 90 }
    ]
  }
]
```

Every property is described in [PartnerPointComparisonSpread](#partnerpointcomparisonspread).

### Get Device Data

Gets one point set together with the wearable device data behind it (for example the route of a run).

**URL**: `/api/UsersPoints/devicedata/{pointsSetId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `pointsSetId` | long | Yes | Id of the point set (the `id` of an item returned by the other endpoints) | Number. Unknown ids return a default object with `id` = `0`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: [AccountsPointSetsResponse](#accountspointsetsresponse) including `points`, `activityType` (with its `deviceSource` and `extraServiceProvider` list), `userDeviceData` ([UserDeviceData](#userdevicedata), the stored device record) and `polylinePoints` (the decoded route as a list of [PolylinePoint](#polylinepoint), when the device supplied one). `pointSource` and `reward` are `null` on this endpoint and `user` is always `null`. If the id matches nothing, a default object with `id` = `0` is returned (lists `null`, `dateCreated` set to the time of the request).

**Example Request**:
```http
GET /api/UsersPoints/devicedata/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "accountsPointSetsHistories": [],
  "activityType": {
    "active": true,
    "activityTypeUnits": [],
    "allowToBeUsedForTimeStreak": false,
    "deviceActivityFieldToMapToo": null,
    "deviceActivityValueToMapToo": null,
    "deviceFieldSelectionForDetails": [],
    "deviceSource": {
      "apiKeySettings": null,
      "basicSettings": null,
      "connectionType": 1,
      "deviceImageUrl": "https://example.com/images/device.png",
      "deviceName": "Strava",
      "id": 2,
      "oAuthSettings": null,
      "serviceProvider": 1,
      "serviceType": 0,
      "scopes": null
    },
    "extraServiceProvider": [
      {
        "apiKeySettings": null,
        "basicSettings": null,
        "connectionType": 0,
        "deviceImageUrl": "https://example.com/images/device2.png",
        "deviceName": "Garmin",
        "id": 1,
        "oAuthSettings": null,
        "serviceProvider": 0,
        "serviceType": 0,
        "scopes": null
      }
    ],
    "id": 5,
    "emojiImageForType": null,
    "name": "Running"
  },
  "dateCreated": "2025-03-15T10:30:00Z",
  "description": "Morning run",
  "devicePointSetSummary": [],
  "expiryDate": null,
  "hasMapData": true,
  "id": 789,
  "points": [
    {
      "dateCreated": "2025-03-15T10:31:00Z",
      "id": 101,
      "totalPointsLeft": 60,
      "totalPointsUsed": 40,
      "totalPointValue": 100
    }
  ],
  "pointSource": null,
  "polylinePoints": [
    {
      "latitude": 51.5007,
      "longitude": -0.1246
    }
  ],
  "reward": null,
  "serviceProvider": 1,
  "user": null,
  "userDeviceData": {
    "accountsPointSets": null,
    "created": "2025-03-15T10:30:00Z",
    "decodedPolyLine": "[{\"latitude\":51.5007,\"longitude\":-0.1246}]",
    "decodedPolyLineBinary": "H4sIAAAAAAAC/4uuVspJLMksKU1JVbIyNdQzNTAw11HKyc9Lh4rpGugZGpmY1cYCAIh1otYqAAAA",
    "id": 77,
    "isCompressed": false,
    "jsonData": "{\"distance\":12000}",
    "jsonDataBinary": "H4sIAAAAAAAC/6tWSsksLknMS05VsjI0MjAwqAUADfkAhxIAAAA=",
    "serviceProvider": 1,
    "type": "Run",
    "user": null
  }
}
```

Every property is described in [AccountsPointSetsResponse](#accountspointsetsresponse) and the models it refers to.

### Get User Device Data And Values

Gets all of a member's point sets with the device summary values (distance, duration and so on) that explain each one.

**URL**: `/api/UsersPoints/partner/{partnerId}/devicedataandvalues/{userId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | long | Yes | The partner id. Used to apply that partner's own activity titles. | Number |
| `userId` | long | Yes | The member id | Number. Unknown ids return an empty array. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [AccountsPointSetsResponse](#accountspointsetsresponse) with `points`, `activityType` (including its `deviceFieldSelectionForDetails`) and `devicePointSetSummary` populated. No paging or ordering is applied.

`devicePointSetSummary` items are described in [DevicePointSetSummary](#devicepointsetsummary). On this endpoint `activityType.deviceSource` and `activityType.extraServiceProvider` are `null`, and each `deviceFieldSelectionForDetails` item has `integration` set to `null`.

**Example Request**:
```http
GET /api/UsersPoints/partner/456/devicedataandvalues/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "accountsPointSetsHistories": [],
    "activityType": {
      "active": true,
      "activityTypeUnits": [],
      "allowToBeUsedForTimeStreak": false,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": [
        {
          "activityType": null,
          "scalerDivder": 1000,
          "labelDescriber": "km",
          "fieldDescription": "Distance",
          "fieldName": "distance",
          "id": 1,
          "integration": null
        }
      ],
      "deviceSource": null,
      "extraServiceProvider": null,
      "id": 5,
      "emojiImageForType": null,
      "name": "Running"
    },
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "devicePointSetSummary": [
      {
        "id": 1,
        "pointSet": null,
        "unitType": "distance",
        "unitvalue": 12000,
        "unitTypeDisplayText": "km",
        "unitValueScaled": 12
      }
    ],
    "expiryDate": "2026-03-15T10:30:00Z",
    "hasMapData": false,
    "id": 789,
    "points": [
      {
        "dateCreated": "2025-03-15T10:31:00Z",
        "id": 101,
        "totalPointsLeft": 60,
        "totalPointsUsed": 40,
        "totalPointValue": 100
      }
    ],
    "pointSource": null,
    "polylinePoints": null,
    "reward": null,
    "serviceProvider": 1,
    "user": null,
    "userDeviceData": null
  }
]
```

Every property is described in [AccountsPointSetsResponse](#accountspointsetsresponse) and the models it refers to.

### Get User Points By Bucket

Gets a member's point sets for one bucket.

**URL**: `/api/UsersPoints/{userId}/Bucket/{bucketId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `bucketId` | long | Yes | The bucket id from [Buckets End Points](BucketsController-API-Documentation) or Get User Total Points Buckets | `-1` means "everything not in a bucket" (the General bucket) |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [AccountsPointSetsResponse](#accountspointsetsresponse) (with `points`), newest first, containing only point sets whose activity type belongs to the bucket. Empty array if the bucket or member is not found.

**Example Request**:
```http
GET /api/UsersPoints/123/Bucket/10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "accountsPointSetsHistories": [],
    "activityType": {
      "active": true,
      "activityTypeUnits": [],
      "allowToBeUsedForTimeStreak": false,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": [],
      "deviceSource": null,
      "extraServiceProvider": null,
      "id": 5,
      "emojiImageForType": null,
      "name": "Running"
    },
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "devicePointSetSummary": [],
    "expiryDate": "2026-03-15T10:30:00Z",
    "hasMapData": false,
    "id": 789,
    "points": [
      {
        "dateCreated": "2025-03-15T10:31:00Z",
        "id": 101,
        "totalPointsLeft": 60,
        "totalPointsUsed": 40,
        "totalPointValue": 100
      }
    ],
    "pointSource": null,
    "polylinePoints": null,
    "reward": null,
    "serviceProvider": 1,
    "user": null,
    "userDeviceData": null
  }
]
```

Every property is described in [AccountsPointSetsResponse](#accountspointsetsresponse). On this endpoint `pointSource`, `reward`, `polylinePoints`, `userDeviceData` and `user` are `null`, `devicePointSetSummary` and `accountsPointSetsHistories` are empty, and `activityType.deviceSource` and `activityType.extraServiceProvider` are `null`.

### Get User Point Sets

Gets a member's profile summary together with their point sets, newest first. This is the main endpoint for showing a member's points, and the only one that supports paging in a single call.

**URL**: `/api/UsersPoints/{userId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |

**Query Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `pageSize` | int | No | Number of point sets to return | If omitted, up to 9999 point sets are returned (effectively all). If supplied it is limited to between 1 and 9999. |
| `skip` | int | No | Number of point sets to skip | Only used when `pageSize` is also supplied; negative values are treated as 0. Sending `skip` without `pageSize` is ignored. |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse) with `pointSets` filled in (newest first; each with `points`, `pointSource`, `reward`, `activityType` and its `deviceSource`). If the member is not found, a default object is returned (`id` = `0`, `pointSets` an empty array).

**Behaviour notes**:
- If the member exists but has not been seen by the points system before, their points record is created on this call.
- In this response `loginUrl`, `pointsUrl`, `avatar`, `gender`, `birthYear` and `countryId` are not filled in; use [Get User](UsersController-API-Documentation#get-user) for them. `userDeviceData` and `polylinePoints` on the point sets are not filled in either; use [Get Device Data](#get-device-data).
- To page, request `?pageSize=20&skip=0`, then `skip=20`, `skip=40` and so on until fewer than `pageSize` point sets come back.

**Example Request**:
```http
GET /api/UsersPoints/123?pageSize=20&skip=0 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "avatar": null,
  "birthYear": null,
  "competitionsEntered": 5,
  "countryId": null,
  "dateJoined": "2024-01-15T08:30:00Z",
  "email": "member@example.com",
  "firstName": "Alex",
  "gender": null,
  "id": 123,
  "isActive": true,
  "lastName": "Example",
  "leaderBoardsEntered": 0,
  "level": "Gold",
  "loginUrl": null,
  "partnerId": 456,
  "pointSets": [
    {
      "accountsPointSetsHistories": [],
      "activityType": {
        "active": true,
        "activityTypeUnits": [],
        "allowToBeUsedForTimeStreak": false,
        "deviceActivityFieldToMapToo": null,
        "deviceActivityValueToMapToo": null,
        "deviceFieldSelectionForDetails": [
          {
            "activityType": null,
            "scalerDivder": 1000,
            "labelDescriber": "km",
            "fieldDescription": "Distance",
            "fieldName": "distance",
            "id": 1,
            "integration": {
              "apiKeySettings": null,
              "basicSettings": null,
              "connectionType": 1,
              "deviceImageUrl": "https://example.com/images/device.png",
              "deviceName": "Strava",
              "id": 2,
              "oAuthSettings": null,
              "serviceProvider": 1,
              "serviceType": 0,
              "scopes": null
            }
          }
        ],
        "deviceSource": {
          "apiKeySettings": null,
          "basicSettings": null,
          "connectionType": 1,
          "deviceImageUrl": "https://example.com/images/device.png",
          "deviceName": "Strava",
          "id": 2,
          "oAuthSettings": null,
          "serviceProvider": 1,
          "serviceType": 0,
          "scopes": null
        },
        "extraServiceProvider": [
          {
            "apiKeySettings": null,
            "basicSettings": null,
            "connectionType": 0,
            "deviceImageUrl": "https://example.com/images/device2.png",
            "deviceName": "Garmin",
            "id": 1,
            "oAuthSettings": null,
            "serviceProvider": 0,
            "serviceType": 0,
            "scopes": null
          }
        ],
        "id": 5,
        "emojiImageForType": null,
        "name": "Running"
      },
      "dateCreated": "2025-03-15T10:30:00Z",
      "description": "Morning run",
      "devicePointSetSummary": [],
      "expiryDate": "2026-03-15T10:30:00Z",
      "hasMapData": false,
      "id": 789,
      "points": [
        {
          "dateCreated": "2025-03-15T10:31:00Z",
          "id": 101,
          "totalPointsLeft": 60,
          "totalPointsUsed": 40,
          "totalPointValue": 100
        }
      ],
      "pointSource": {
        "active": true,
        "id": 2,
        "name": "Wearable"
      },
      "polylinePoints": null,
      "reward": {
        "id": 3,
        "rewardLevelPoint": null,
        "title": "10% off",
        "brandImage": "https://example.com/images/brand.png",
        "imageUrl": "https://example.com/images/reward-hero.png",
        "rewardImageUrl": "https://example.com/images/reward.png",
        "brandName": "Example Brand"
      },
      "serviceProvider": 1,
      "user": null,
      "userDeviceData": null
    }
  ],
  "pointsUrl": null,
  "rewardsUnlocked": 2,
  "rewardsUrl": "https://members.example.com/preload/example-partner?iframe={member_key}",
  "username": "example-username"
}
```

Every property is described in [UserResponse](#userresponse) and [AccountsPointSetsResponse](#accountspointsetsresponse). On this endpoint `userDeviceData`, `polylinePoints` and `user` on each point set are `null`, and `devicePointSetSummary` and `accountsPointSetsHistories` are empty arrays.

### Get User Point Sets Paged

Same data as Get User Point Sets, with paging parameters that are always applied.

**URL**: `/api/UsersPoints/{userId}/Paged/`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |

**Query Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `skip` | int | Yes (in practice) | Point sets to skip | `0` or more. If omitted it is `0`. |
| `pageSize` | int | Yes (in practice) | Point sets to return | `1` or more. If omitted it is `0`, which returns **no** point sets. Negative values cause an error. There is no upper limit applied. |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse), same shape as [Get User Point Sets](#get-user-point-sets).

**Example Request**:
```http
GET /api/UsersPoints/123/Paged/?skip=0&pageSize=20 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: as for [Get User Point Sets](#get-user-point-sets).

### Get User Point Sets By Activity

Lists a member's point sets for one activity type.

**URL**: `/api/UsersPoints/{userId}/activity/{activityId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `activityId` | long | Yes | The activity type id (see [Partner Activities End Points](PartnerActivitiesController-API-Documentation)) | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointSet](#pointset) objects (empty array if none).

> Note: the `points` array (earned / used amounts) is **not** filled in by this endpoint (it is `null`). To read balances use [Get User Point Sets](#get-user-point-sets).

**Example Request**:
```http
GET /api/UsersPoints/123/activity/5 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "hasMapData": false,
    "accountsPointSetsHistories": [
      {
        "id": 55,
        "partner": null,
        "partnerLevelPoint": null,
        "pointSet": null,
        "pointsUsed": 40,
        "pointsUsedOn": "2025-03-20T14:00:00Z",
        "rewardUsedOn": null
      }
    ],
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "expiryDate": "2026-03-15T10:30:00Z",
    "id": 789,
    "partner": null,
    "serviceProvider": 1,
    "points": null,
    "devicePointSetSummary": null,
    "actionValue": 12.0,
    "pointSource": null,
    "reward": null,
    "competitions": null,
    "user": {
      "dateJoined": "2024-01-15T08:30:00Z",
      "email": "member@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 123,
      "isActive": true,
      "lastName": "Example",
      "pointSets": [
        null
      ],
      "username": "example-username",
      "partner": null
    },
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 5,
      "name": "Running",
      "showOnEarnPointsPage": false,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": 2,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "userDeviceData": null,
    "hasDeviceData": true,
    "hasDeviceDataBeenSummarised": true,
    "hasBeenSentToWebHooks": false
  }
]
```

Every property is described in [PointSet](#pointset) and the models it refers to. In `user.pointSets` the point set being described appears as `null`; if the call returns several point sets for the member, the others are listed there in full.

### Get User Point Sets Active

Returns the member record with their point sets, provided the member has at least one point set that has not expired.

**URL**: `/api/UsersPoints/{userId}/current`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: A [PointSetMember](#pointsetmember) object with `pointSets` (each a [PointSet](#pointset) with `points`, `pointSource` and `reward` filled in). If the member has no unexpired point set (or does not exist) a default object is returned: `id` = `0`, `isActive` = `false`, `dateJoined` set to the time of the request, and all other properties `null`.

> Note: when the member has at least one unexpired point set, **all** of their point sets are returned, including expired ones. Filter on `expiryDate` yourself (`null` or a future date means still active), or use [Get User Point Sets Active By Activity](#get-user-point-sets-active-by-activity), which does filter.

**Example Request**:
```http
GET /api/UsersPoints/123/current HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "dateJoined": "2024-01-15T08:30:00Z",
  "email": "member@example.com",
  "firstName": "Alex",
  "wearables": null,
  "id": 123,
  "isActive": true,
  "lastName": "Example",
  "pointSets": [
    {
      "hasMapData": false,
      "accountsPointSetsHistories": null,
      "dateCreated": "2025-03-15T10:30:00Z",
      "description": "Morning run",
      "expiryDate": "2026-03-15T10:30:00Z",
      "id": 789,
      "partner": null,
      "serviceProvider": 1,
      "points": [
        {
          "dateCreated": "2025-03-15T10:31:00Z",
          "id": 101,
          "pointSet": null,
          "totalPointsLeft": 100,
          "totalPointsUsed": 0,
          "totalPointValue": 100
        }
      ],
      "devicePointSetSummary": null,
      "actionValue": 12.0,
      "pointSource": {
        "active": true,
        "id": 2,
        "name": "Wearable"
      },
      "reward": {
        "id": 3,
        "rewardLevelPoint": null,
        "title": "10% off",
        "brandImage": "https://example.com/images/brand.png",
        "imageUrl": "https://example.com/images/reward-hero.png",
        "rewardImageUrl": "https://example.com/images/reward.png",
        "brandName": "Example Brand"
      },
      "competitions": null,
      "user": null,
      "activityType": null,
      "userDeviceData": null,
      "hasDeviceData": true,
      "hasDeviceDataBeenSummarised": true,
      "hasBeenSentToWebHooks": false
    }
  ],
  "username": "example-username",
  "partner": null
}
```

Every property is described in [PointSetMember](#pointsetmember) and [PointSet](#pointset). On this endpoint `user` and `activityType` on each point set are `null`, and each entry in `points` has `pointSet` set to `null`.

### Get User Point Sets Active By Activity

Lists a member's unexpired point sets for one activity type.

**URL**: `/api/UsersPoints/{userId}/current/activity/{activityId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `activityId` | long | Yes | The activity type id | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of point sets, same shape as [Get User Point Sets By Activity](#get-user-point-sets-by-activity), but only those with no expiry date or an expiry date that has not passed. `points` is not filled in.

**Example Request**:
```http
GET /api/UsersPoints/123/current/activity/5 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: identical in shape to [Get User Point Sets By Activity](#get-user-point-sets-by-activity), listing only point sets that have not expired.

### Get User Point Sets By Partner

Lists a member's point sets that were awarded under a given partner.

**URL**: `/api/UsersPoints/{userId}/partner/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `partnerId` | long | Yes | The partner id | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointSet](#pointset) objects (empty array if none), same shape as [Get User Point Sets By Activity](#get-user-point-sets-by-activity) with `partner` also populated ([Partner](#partner)). `points` is not filled in.

**Example Request**:
```http
GET /api/UsersPoints/123/partner/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "hasMapData": false,
    "accountsPointSetsHistories": [
      {
        "id": 55,
        "partner": null,
        "partnerLevelPoint": null,
        "pointSet": null,
        "pointsUsed": 40,
        "pointsUsedOn": "2025-03-20T14:00:00Z",
        "rewardUsedOn": null
      }
    ],
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "expiryDate": "2026-03-15T10:30:00Z",
    "id": 789,
    "partner": {
      "id": 456,
      "name": "Example Partner",
      "partnerActivities": null,
      "partnerLevelPoints": null,
      "branding": null,
      "partnerReferrals": null
    },
    "serviceProvider": 1,
    "points": null,
    "devicePointSetSummary": null,
    "actionValue": 12.0,
    "pointSource": null,
    "reward": null,
    "competitions": null,
    "user": {
      "dateJoined": "2024-01-15T08:30:00Z",
      "email": "member@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 123,
      "isActive": true,
      "lastName": "Example",
      "pointSets": [
        null
      ],
      "username": "example-username",
      "partner": {
        "id": 456,
        "name": "Example Partner",
        "partnerActivities": null,
        "partnerLevelPoints": null,
        "branding": null,
        "partnerReferrals": null
      }
    },
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 5,
      "name": "Running",
      "showOnEarnPointsPage": false,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": 2,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "userDeviceData": null,
    "hasDeviceData": true,
    "hasDeviceDataBeenSummarised": true,
    "hasBeenSentToWebHooks": false
  }
]
```

Every property is described in [PointSet](#pointset) and the models it refers to.

### Get User Point Sets By Reward

Lists a member's point sets that are linked to a given reward (for example points that were created when the reward was redeemed).

**URL**: `/api/UsersPoints/{userId}/reward/{rewardId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `rewardId` | long | Yes | The reward id | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointSet](#pointset) objects (empty array if none), same shape as [Get User Point Sets By Activity](#get-user-point-sets-by-activity) with `reward` populated. `points` is not filled in.

**Example Request**:
```http
GET /api/UsersPoints/123/reward/3 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "hasMapData": false,
    "accountsPointSetsHistories": [
      {
        "id": 55,
        "partner": null,
        "partnerLevelPoint": null,
        "pointSet": null,
        "pointsUsed": 40,
        "pointsUsedOn": "2025-03-20T14:00:00Z",
        "rewardUsedOn": null
      }
    ],
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "expiryDate": "2026-03-15T10:30:00Z",
    "id": 789,
    "partner": null,
    "serviceProvider": 1,
    "points": null,
    "devicePointSetSummary": null,
    "actionValue": 12.0,
    "pointSource": null,
    "reward": {
      "id": 3,
      "rewardLevelPoint": null,
      "title": "10% off",
      "brandImage": "https://example.com/images/brand.png",
      "imageUrl": "https://example.com/images/reward-hero.png",
      "rewardImageUrl": "https://example.com/images/reward.png",
      "brandName": "Example Brand"
    },
    "competitions": null,
    "user": {
      "dateJoined": "2024-01-15T08:30:00Z",
      "email": "member@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 123,
      "isActive": true,
      "lastName": "Example",
      "pointSets": [
        null
      ],
      "username": "example-username",
      "partner": null
    },
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 5,
      "name": "Running",
      "showOnEarnPointsPage": false,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": 2,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "userDeviceData": null,
    "hasDeviceData": true,
    "hasDeviceDataBeenSummarised": true,
    "hasBeenSentToWebHooks": false
  }
]
```

Every property is described in [PointSet](#pointset) and the models it refers to.

### Get User Point Sets By Source

Lists a member's point sets by the source that created them.

**URL**: `/api/UsersPoints/{userId}/source/{sourceId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number |
| `sourceId` | long | Yes | The id of the points source (the `pointSource.id` seen on point sets) | Number |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointSet](#pointset) objects (empty array if none), same shape as [Get User Point Sets By Activity](#get-user-point-sets-by-activity) with `pointSource` ([PointSource](#pointsource)) populated. `points` is not filled in.

**Example Request**:
```http
GET /api/UsersPoints/123/source/2 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "hasMapData": false,
    "accountsPointSetsHistories": [
      {
        "id": 55,
        "partner": null,
        "partnerLevelPoint": null,
        "pointSet": null,
        "pointsUsed": 40,
        "pointsUsedOn": "2025-03-20T14:00:00Z",
        "rewardUsedOn": null
      }
    ],
    "dateCreated": "2025-03-15T10:30:00Z",
    "description": "Morning run",
    "expiryDate": "2026-03-15T10:30:00Z",
    "id": 789,
    "partner": null,
    "serviceProvider": 1,
    "points": null,
    "devicePointSetSummary": null,
    "actionValue": 12.0,
    "pointSource": {
      "active": true,
      "id": 2,
      "name": "Wearable"
    },
    "reward": null,
    "competitions": null,
    "user": {
      "dateJoined": "2024-01-15T08:30:00Z",
      "email": "member@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 123,
      "isActive": true,
      "lastName": "Example",
      "pointSets": [
        null
      ],
      "username": "example-username",
      "partner": null
    },
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 5,
      "name": "Running",
      "showOnEarnPointsPage": false,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": 2,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "userDeviceData": null,
    "hasDeviceData": true,
    "hasDeviceDataBeenSummarised": true,
    "hasBeenSentToWebHooks": false
  }
]
```

Every property is described in [PointSet](#pointset) and the models it refers to.

### Get User Point Sets History

Lists every time the member has spent points (on rewards or level upgrades).

**URL**: `/api/UsersPoints/{userId}/history`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number. Unknown ids return an empty array. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [AccountsPointSetsHistoryResponse](#accountspointsetshistoryresponse). No paging; one entry per spend against a point set. `rewardUsedOn` carries the reward's title, brand and image links. The full voucher details (description, terms, link, discount code and so on) are on `pointSet.reward`, so a voucher can be shown without another call. The first example item is a spend on a reward, the second a spend on a level upgrade.

**Example Request**:
```http
GET /api/UsersPoints/123/history HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "id": 55,
    "partnerLevelPoint": null,
    "pointSet": {
      "accountsPointSetsHistories": [
        {
          "id": 55,
          "partner": null,
          "partnerLevelPoint": null,
          "pointSet": null,
          "pointsUsed": 40,
          "pointsUsedOn": "2025-03-20T14:00:00Z",
          "rewardUsedOn": {
            "id": 3,
            "rewardLevelPoint": null,
            "title": "10% off",
            "brandImage": "https://example.com/images/brand.png",
            "imageUrl": "https://example.com/images/reward-hero.png",
            "rewardImageUrl": "https://example.com/images/reward.png",
            "brandName": "Example Brand"
          }
        }
      ],
      "activityType": {
        "active": true,
        "activityTypeUnits": [],
        "allowToBeUsedForTimeStreak": false,
        "deviceActivityFieldToMapToo": null,
        "deviceActivityValueToMapToo": null,
        "deviceFieldSelectionForDetails": [],
        "deviceSource": {
          "apiKeySettings": null,
          "basicSettings": null,
          "connectionType": 1,
          "deviceImageUrl": "https://example.com/images/device.png",
          "deviceName": "Strava",
          "id": 2,
          "oAuthSettings": null,
          "serviceProvider": 1,
          "serviceType": 0,
          "scopes": null
        },
        "extraServiceProvider": null,
        "id": 5,
        "emojiImageForType": null,
        "name": "Running"
      },
      "dateCreated": "2025-03-15T10:30:00Z",
      "description": "Morning run",
      "devicePointSetSummary": [],
      "expiryDate": "2026-03-15T10:30:00Z",
      "hasMapData": false,
      "id": 789,
      "points": [
        {
          "dateCreated": "2025-03-15T10:31:00Z",
          "id": 101,
          "totalPointsLeft": 60,
          "totalPointsUsed": 40,
          "totalPointValue": 100
        }
      ],
      "pointSource": null,
      "polylinePoints": null,
      "reward": {
        "id": 3,
        "rewardLevelPoint": null,
        "title": "10% off",
        "brandImage": "https://example.com/images/brand.png",
        "imageUrl": "https://example.com/images/reward-hero.png",
        "rewardImageUrl": "https://example.com/images/reward.png",
        "brandName": "Example Brand",
        "heroImageUrl": "https://example.com/images/hero.png",
        "heroMobileImageUrl": "https://example.com/images/hero-mobile.png",
        "rewardBrandImageUrl": "https://example.com/images/brand-wide.png",
        "brandLogoUrl": "https://example.com/images/logo.png",
        "subTitleText": "On your next order",
        "offerDescription": "10% off your next order",
        "howToClaim": "Enter the code at checkout",
        "rewardTerms": "One use per customer",
        "rewardUrl": "https://example.com/offer",
        "rewardUrlInstruction": "Open the link to claim",
        "discountCode": "EXAMPLE10",
        "qrcodeImageUrl": "https://example.com/images/qr.png",
        "useOneTimeRewardCodes": false,
        "useOneTimeQrRewardCodes": false,
        "masterId": 12
      },
      "serviceProvider": 1,
      "user": null,
      "userDeviceData": null
    },
    "pointsUsed": 40,
    "pointsUsedOn": "2025-03-20T14:00:00Z",
    "rewardUsedOn": {
      "id": 3,
      "rewardLevelPoint": null,
      "title": "10% off",
      "brandImage": "https://example.com/images/brand.png",
      "imageUrl": "https://example.com/images/reward-hero.png",
      "rewardImageUrl": "https://example.com/images/reward.png",
      "brandName": "Example Brand"
    }
  },
  {
    "id": 56,
    "partnerLevelPoint": {
      "activityType": {
        "active": true,
        "activityTypeUnits": [],
        "deviceActivityFieldToMapToo": null,
        "deviceActivityValueToMapToo": null,
        "deviceFieldSelectionForDetails": [],
        "deviceSource": null,
        "earnPointsCmsContent": null,
        "expireInDaysOfCollecting": null,
        "id": 5,
        "name": "Running",
        "showOnEarnPointsPage": false,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": 2,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "blurb": "Reach Gold",
      "highlight": false,
      "id": 456,
      "order": 1,
      "point_Value": 1000,
      "pointCap": 0,
      "rewardLevel": {
        "active": true,
        "id": 4,
        "level": "Gold",
        "whiteLabelLevelMap": null
      }
    },
    "pointSet": {
      "accountsPointSetsHistories": [
        {
          "id": 56,
          "partner": null,
          "partnerLevelPoint": {
            "activityType": {
              "active": true,
              "activityTypeUnits": null,
              "deviceActivityFieldToMapToo": null,
              "deviceActivityValueToMapToo": null,
              "deviceFieldSelectionForDetails": null,
              "deviceSource": null,
              "earnPointsCmsContent": null,
              "expireInDaysOfCollecting": null,
              "id": 5,
              "name": "Running",
              "showOnEarnPointsPage": false,
              "earnPointsRedirectUrl": null,
              "earnPointsExtraInfo": null,
              "earnPointsImageUrl": null,
              "wearableIntegrationId": 2,
              "allowToBeUsedForTimeStreak": false,
              "emojiImageForType": null
            },
            "id": 456,
            "rewardLevel": {
              "active": true,
              "id": 4,
              "level": "Gold",
              "whiteLabelLevelMap": null
            },
            "partner": null,
            "point_Value": 1000,
            "pointCap": 0,
            "order": 1,
            "highlight": false,
            "blurb": "Reach Gold"
          },
          "pointSet": null,
          "pointsUsed": 100,
          "pointsUsedOn": "2025-03-25T09:00:00Z",
          "rewardUsedOn": null
        }
      ],
      "activityType": {
        "active": true,
        "activityTypeUnits": [],
        "allowToBeUsedForTimeStreak": false,
        "deviceActivityFieldToMapToo": null,
        "deviceActivityValueToMapToo": null,
        "deviceFieldSelectionForDetails": [],
        "deviceSource": {
          "apiKeySettings": null,
          "basicSettings": null,
          "connectionType": 1,
          "deviceImageUrl": "https://example.com/images/device.png",
          "deviceName": "Strava",
          "id": 2,
          "oAuthSettings": null,
          "serviceProvider": 1,
          "serviceType": 0,
          "scopes": null
        },
        "extraServiceProvider": null,
        "id": 5,
        "emojiImageForType": null,
        "name": "Running"
      },
      "dateCreated": "2025-03-15T10:30:00Z",
      "description": "Evening ride",
      "devicePointSetSummary": [],
      "expiryDate": "2026-03-15T10:30:00Z",
      "hasMapData": false,
      "id": 790,
      "points": [
        {
          "dateCreated": "2025-03-15T10:31:00Z",
          "id": 102,
          "totalPointsLeft": 0,
          "totalPointsUsed": 100,
          "totalPointValue": 100
        }
      ],
      "pointSource": null,
      "polylinePoints": null,
      "reward": null,
      "serviceProvider": 1,
      "user": null,
      "userDeviceData": null
    },
    "pointsUsed": 100,
    "pointsUsedOn": "2025-03-25T09:00:00Z",
    "rewardUsedOn": null
  }
]
```

Every property is described in [AccountsPointSetsHistoryResponse](#accountspointsetshistoryresponse) and the models it refers to. `pointSet.activityType.name` shows the partner's own title where one is set. `pointSet.accountsPointSetsHistories` lists every spend against that point set (the spend being described is included, with its own `pointSet` set to `null`).

### Get User Total Points

Returns the member's total points left to spend.

**URL**: `/api/UsersPoints/{userId}/Total`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number. Unknown ids return `0`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: A single integer: the sum of `totalPointsLeft` (earned minus used) over all of the member's point sets. Expiry dates are not taken into account, so points in an expired point set that were not spent are still counted.

**Example Request**:
```http
GET /api/UsersPoints/123/Total HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
1250
```

### Get User Total Points Buckets

Returns the member's points left, per bucket.

**URL**: `/api/UsersPoints/{userId}/Total/Buckets`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member id | Number. A member that cannot be found (or that has no partner) returns an empty array. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PointBucketResponse](#pointbucketresponse): one entry per bucket of the member's partner that is shown in the member experience, followed by a final `General` entry (`id` = `-1`) totalling points whose activity type is not in any of those buckets. Points are earned minus used, expiry is not taken into account.

**Example Request**:
```http
GET /api/UsersPoints/123/Total/Buckets HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  { "description": "Points from workouts", "id": 10, "name": "Fitness", "points": 800 },
  { "description": "", "id": -1, "name": "General", "points": 450 }
]
```

Every property is described in [PointBucketResponse](#pointbucketresponse).

### Update Point Value

Adds a point set (an earning event) to a member. Use it to award points from your own system.

**URL**: `/api/UsersPoints/{userId}`

**Method**: `POST`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member to award points to | Number. Must match an existing member who belongs to a partner. |

**Query Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `clean` | boolean | No | If `true`, **all of the member's existing point sets are deleted first**, then the new one is added (spend history is carried across to the new point set) | Default `false`. Use with great care. |
| `int` | boolean | No | Reserved for EZ Loyalty's own systems | Default `false`. Do not send it. |

**Request Body**: [PointsUpdateRequest](#pointsupdaterequest) (JSON, `Content-Type: application/json`)

**Behaviour notes** (this call changes data):
- One new point set is created for the member under the member's own partner. The request is **not idempotent**: sending it twice creates two point sets. Keep track of what you have already sent.
- Only `totalPointValue` and `totalPointsUsed` are used from each entry in `points`; any `dateCreated` inside a `points` entry is ignored and the point set's `dateCreated` is used.
- `activityType.id` and `reward.id` are looked up; if the id does not exist the link is left empty rather than failing.
- After saving, the member's automatic points, leaderboard positions and streaks are recalculated.
- `clean=true` is destructive. It removes all of the member's current point sets (and the leaderboard and streak links to them) before adding the new one.

**Success Response**:
- **Code**: 200 OK
- **Content**: The `points` array you sent, echoed back (`dateCreated`, `totalPointValue`, `totalPointsUsed`, `totalPointsLeft`). It does not contain the new ids. If you sent no `points` the body is empty (`null`).

**Error Response**:
- **Code**: 400 Bad Request
- **Content**: A JSON string message, for example `"User not found"`, `"Partner not found"`, `"Record has not been saved"`, or the text of an error that occurred while saving.

**Example Request**:
```http
POST /api/UsersPoints/123?clean=false HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "actionValue": 10.5,
  "dateCreated": "2025-03-21T10:30:00Z",
  "description": "Points for completing a challenge",
  "expiryDate": "2026-03-21T10:30:00Z",
  "activityType": { "id": 5 },
  "points": [
    { "totalPointValue": 100, "totalPointsUsed": 0 }
  ],
  "serviceProvider": 1
}
```

**Example Response**:
```json
[
  {
    "dateCreated": "2025-03-21T10:30:00Z",
    "totalPointsLeft": 100,
    "totalPointsUsed": 0,
    "totalPointValue": 100
  }
]
```

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| dateCreated | DateTime | No | The `dateCreated` you sent (or the time of the request if you sent none) | ISO 8601 |
| totalPointsLeft | int | No | `totalPointValue` minus `totalPointsUsed` | |
| totalPointsUsed | int | No | The `totalPointsUsed` you sent | 0 or more |
| totalPointValue | int | No | The `totalPointValue` you sent | |

**Example error response** (400):
```json
"User not found"
```

## Models

### PointsUpdateRequest

Request body of [Update Point Value](#update-point-value). All properties are optional in practice, but a point set with no `points` carries no point value.

| Property | Type | Required | Description | Rules / Allowed values |
|----------|------|----------|-------------|------------------------|
| actionValue | decimal? | No | The measured value of the action that earned the points (for example distance) | Free number |
| activityType | object | No | The activity type: `{ "id": 5 }` | Only `id` is used. Unknown ids are ignored. |
| dateCreated | DateTime | No | When the points were earned | ISO 8601. Defaults to the time of the request if omitted. |
| description | string | No | Text shown with the point set | Maximum 1000 characters, otherwise `400` |
| expiryDate | DateTime? | No | When the points expire | Omit for points that never expire |
| points | array | No | The point entries (see below) | Each: `totalPointValue` (int), `totalPointsUsed` (int) |
| pointSource | object | No | The source of the points: `{ "id": 2, "name": "Wearable", "active": true }` | Omit unless EZ Loyalty has told you which value to use |
| reward | object | No | The reward the points relate to: `{ "id": 3 }` | Only `id` is used. Unknown ids are ignored. |
| serviceProvider | int? | No | The wearable service the points came from | Number: 0 Garmin, 1 Strava, 2 FitBit, 3 Apple, 4 Whoop, 5 Oura, 6 Wahoo, 7 MapMyFitness, 8 Suunto. Send as a number, not text. |

### AccountsPointSetsResponse

A point set (one earning event). Used by Get Device Data, Get User Device Data And Values, Get User Points By Bucket, Get User Point Sets, Get User Point Sets Paged and (nested) Get User Point Sets History. Every property is always present.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| accountsPointSetsHistories | array | No | Spends against the set | `[]` except in Get User Point Sets History, where each item is a [PointSetSpend](#pointsetspend) |
| activityType | [ActivityTypeResponse](#activitytyperesponse) | Yes | The activity type. `name` uses the partner's own title where set. | `null` if the point set has no activity type, or on endpoints that do not load it |
| dateCreated | DateTime | No | When the point set was created | ISO 8601 |
| description | string | Yes | Description of the point set | Up to 1000 characters |
| devicePointSetSummary | array of [DevicePointSetSummary](#devicepointsetsummary) | No | Device summary values | `[]` except in Get User Device Data And Values |
| expiryDate | DateTime | Yes | When the point set expires | `null` = never. ISO 8601 |
| hasMapData | boolean | No | Whether route data is available (see [Get Device Data](#get-device-data)) | `true`, `false` |
| id | long | No | Unique identifier of the point set | `0` for a default object |
| points | array of [AccountsPointsResponse](#accountspointsresponse) | No | The point entries in the set | |
| pointSource | [PointSource](#pointsource) | Yes | The source of the points | `null` except in Get User Point Sets |
| polylinePoints | array of [PolylinePoint](#polylinepoint) | Yes | The route | `null` except in Get Device Data, and only when the device supplied a route |
| reward | [Reward](#reward) | Yes | The reward the points relate to | `null` if none. In Get User Point Sets History it also carries the full voucher details ([RewardWithVoucherDetails](#rewardwithvoucherdetails)). |
| serviceProvider | int | Yes | The wearable service the points came from | 0 Garmin, 1 Strava, 2 FitBit, 3 Apple, 4 Whoop, 5 Oura, 6 Wahoo, 7 MapMyFitness, 8 Suunto; `null` if not from a wearable |
| user | object | Yes | Not used | Always `null` |
| userDeviceData | [UserDeviceData](#userdevicedata) | Yes | The stored device record | `null` except in Get Device Data |

### AccountsPointsResponse

A point entry within a point set.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| dateCreated | DateTime | No | When the entry was created | ISO 8601 |
| id | long | No | Unique identifier | |
| totalPointsLeft | int | No | `totalPointValue` minus `totalPointsUsed` | |
| totalPointsUsed | int | No | Points already spent | 0 or more |
| totalPointValue | int | No | Points earned | |

### ActivityTypeResponse

The activity type inside [AccountsPointSetsResponse](#accountspointsetsresponse).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| active | boolean | No | Whether the activity type is active | `true`, `false` |
| activityTypeUnits | array | No | Unit definitions for the activity type | `[]` in these responses |
| allowToBeUsedForTimeStreak | boolean | No | Whether the activity can count towards a time streak | `true`, `false` |
| deviceActivityFieldToMapToo | string | Yes | Device field used to recognise this activity | |
| deviceActivityValueToMapToo | string | Yes | Device value used to recognise this activity | |
| deviceFieldSelectionForDetails | array of [DeviceFieldSelection](#devicefieldselection) | No | Device fields shown in the activity details | `[]` unless loaded (Get User Point Sets, Get User Device Data And Values) |
| deviceSource | [WearableIntegration](#wearableintegration) | Yes | The wearable service that produces this activity | `null` unless loaded (Get Device Data, Get User Point Sets, Get User Point Sets History) |
| extraServiceProvider | array of [WearableIntegration](#wearableintegration) | Yes | Further wearable services that can produce this activity | `[]` or a list in Get Device Data and Get User Point Sets (when `deviceSource` is set); `null` elsewhere |
| id | long | No | Activity type id | |
| emojiImageForType | string | Yes | Emoji or image for the type | |
| name | string | Yes | Name (the partner's own title where set) | |

### WearableIntegration

A wearable service (the `deviceSource` and `extraServiceProvider` items).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| apiKeySettings | object | Yes | Connection settings | Always `null` |
| basicSettings | object | Yes | Connection settings | Always `null` |
| connectionType | int | No | How the service connects | 0 OAuth, 1 OAuth2, 2 ApiKey, 3 Basic, 4 Bearer |
| deviceImageUrl | string | Yes | Logo of the service | URL |
| deviceName | string | Yes | Name of the service | |
| id | long | No | Integration id | |
| oAuthSettings | object | Yes | Connection settings | Always `null` |
| serviceProvider | int | No | The wearable service | 0 Garmin, 1 Strava, 2 FitBit, 3 Apple, 4 Whoop, 5 Oura, 6 Wahoo, 7 MapMyFitness, 8 Suunto |
| serviceType | int | No | Kind of service | 0 DeviceManufacture, 1 Aggregator |
| scopes | array | Yes | Data scopes | Always `null` |

### DeviceFieldSelection

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| activityType | object | Yes | The activity type | Always `null` (it is the parent object) |
| scalerDivder | decimal | Yes | Divide the device value by this to get the displayed value | |
| labelDescriber | string | Yes | Unit label | |
| fieldDescription | string | Yes | Description of the field | |
| fieldName | string | Yes | Device field name | |
| id | long | No | Id | |
| integration | [WearableIntegration](#wearableintegration) | Yes | The wearable service the field comes from | `null` unless loaded (Get User Point Sets only) |

### DevicePointSetSummary

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Id | |
| pointSet | object | Yes | The point set | Always `null` (it is the parent object) |
| unitType | string | No | The kind of value | For example `distance`, `duration` |
| unitvalue | double | No | The raw value from the device | |
| unitTypeDisplayText | string | Yes | Unit label to display | |
| unitValueScaled | double | No | The value scaled for display | |

### PointSource

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| active | boolean | No | Whether the source is active | `true`, `false` |
| id | long | No | Source id | |
| name | string | Yes | Source name | |

### Reward

The reward on a point set, or the reward a spend was made on.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Reward id | |
| rewardLevelPoint | array | Yes | Level point definitions for the reward | Always `null` |
| title | string | Yes | Reward title | |
| brandImage | string | Yes | Brand image URL | URL |
| imageUrl | string | Yes | Image URL | URL |
| rewardImageUrl | string | Yes | Reward image URL | URL |
| brandName | string | Yes | Brand name | |

### RewardWithVoucherDetails

In Get User Point Sets History, `pointSet.reward` has all the properties of [Reward](#reward) plus these.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| heroImageUrl | string | Yes | Hero image | URL |
| heroMobileImageUrl | string | Yes | Hero image for mobile | URL |
| rewardBrandImageUrl | string | Yes | Brand image | URL |
| brandLogoUrl | string | Yes | Brand logo | URL |
| subTitleText | string | Yes | Subtitle | |
| offerDescription | string | Yes | Description of the offer | |
| howToClaim | string | Yes | How to claim the reward | |
| rewardTerms | string | Yes | Terms | |
| rewardUrl | string | Yes | Link to the offer | URL |
| rewardUrlInstruction | string | Yes | Instruction shown with the link | |
| discountCode | string | Yes | Discount code | |
| qrcodeImageUrl | string | Yes | QR code image | URL |
| useOneTimeRewardCodes | boolean | Yes | Whether one-time codes are used | `true`, `false` |
| useOneTimeQrRewardCodes | boolean | Yes | Whether one-time QR codes are used | `true`, `false` |
| masterId | int | Yes | Id of the master reward | |

### UserDeviceData

The stored device record (Get Device Data only).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| accountsPointSets | array | Yes | Point sets | Always `null` |
| created | DateTime | No | When the record was stored | ISO 8601 |
| decodedPolyLine | string | Yes | The route as a JSON text | Empty text if there is no route |
| decodedPolyLineBinary | string | Yes | The same route in compressed form (Base64) | |
| id | long | No | Id | |
| isCompressed | boolean | No | Whether the original payload was compressed | `true`, `false` |
| jsonData | string | Yes | The raw device payload as JSON text | Empty text if none |
| jsonDataBinary | string | Yes | The same payload in compressed form (Base64) | |
| serviceProvider | int | Yes | The wearable service | 0 Garmin, 1 Strava, 2 FitBit, 3 Apple, 4 Whoop, 5 Oura, 6 Wahoo, 7 MapMyFitness, 8 Suunto |
| type | string | Yes | Device record type | |
| user | object | Yes | The member | Always `null` |

### PolylinePoint

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| latitude | number | No | Latitude | |
| longitude | number | No | Longitude | |

### AccountsPointSetsHistoryResponse

One spend of points against a point set (Get User Point Sets History).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Unique identifier of the history record | |
| partnerLevelPoint | [PartnerLevelPointResponse](#partnerlevelpointresponse) | Yes | The level-points definition used, for a level upgrade (see [Partner Level Points End Points](PartnerLevelPointsController-API-Documentation)) | `null` for a reward |
| pointSet | [AccountsPointSetsResponse](#accountspointsetsresponse) | Yes | The point set the points were taken from | |
| pointsUsed | int | No | Points spent | |
| pointsUsedOn | DateTime | No | When the points were spent | ISO 8601 |
| rewardUsedOn | [Reward](#reward) | Yes | The reward the points were spent on (title, brand and images) | `null` for a level upgrade |

### PartnerLevelPointResponse

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| activityType | [ActivityType](#activitytype) | Yes | Activity type the level is earned with | `null` if none; lists inside are `[]`, `deviceSource` is `null` |
| blurb | string | Yes | Description of the level | |
| highlight | boolean | No | Whether the level is highlighted | `true`, `false` |
| id | long | No | Definition id | |
| order | int | No | Display order | |
| point_Value | decimal | No | Points the level costs | |
| pointCap | decimal | No | Points cap | |
| rewardLevel | [RewardLevel](#rewardlevel) | Yes | The level | |

### RewardLevel

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| active | boolean | No | Whether the level is active | `true`, `false` |
| id | long | No | Level id | |
| level | string | No | Level name | |
| whiteLabelLevelMap | string | Yes | Partner's own name for the level | |

### PointSet

A point set as returned by the by-activity, by-partner, by-reward, by-source and current-by-activity endpoints, and inside [PointSetMember](#pointsetmember). `points` is `null` on the list endpoints.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| hasMapData | boolean | No | Whether route data is available | `true`, `false` |
| accountsPointSetsHistories | array of [PointSetSpend](#pointsetspend) | Yes | Spends against the set | `[]` or a list; `null` in Get User Point Sets Active |
| dateCreated | DateTime | No | When the point set was created | ISO 8601 |
| description | string | Yes | Description | |
| expiryDate | DateTime | Yes | When the point set expires | `null` = never |
| id | long | No | Point set id | |
| partner | [Partner](#partner) | Yes | The partner the points were awarded under | Filled in by Get User Point Sets By Partner only |
| serviceProvider | int | Yes | The wearable service | 0 Garmin, 1 Strava, 2 FitBit, 3 Apple, 4 Whoop, 5 Oura, 6 Wahoo, 7 MapMyFitness, 8 Suunto |
| points | array of [PointEntry](#pointentry) | Yes | The point entries | `null` on the list endpoints; filled in by Get User Point Sets Active |
| devicePointSetSummary | array | Yes | Device summary values | Always `null` |
| actionValue | decimal | Yes | The measured value of the action (for example distance) | |
| pointSource | [PointSource](#pointsource) | Yes | The source of the points | Filled in by Get User Point Sets By Source and Get User Point Sets Active |
| reward | [Reward](#reward) | Yes | The reward the points relate to | Filled in by Get User Point Sets By Reward and Get User Point Sets Active |
| competitions | object | Yes | The competition the points relate to | Always `null` |
| user | [PointSetMember](#pointsetmember) | Yes | The member | `null` in Get User Point Sets Active. In the list endpoints `user.pointSets` holds the member's point sets from the same call, with the one being described shown as `null`. |
| activityType | [ActivityType](#activitytype) | Yes | The activity type | `null` in Get User Point Sets Active |
| userDeviceData | object | Yes | The stored device record | Always `null` |
| hasDeviceData | boolean | No | Whether device data exists for the point set | `true`, `false` |
| hasDeviceDataBeenSummarised | boolean | No | Whether device data has been summarised | `true`, `false` |
| hasBeenSentToWebHooks | boolean | No | Whether the point set has been sent to webhook subscribers | `true`, `false` |

### PointEntry

A point entry as returned in [PointSet](#pointset).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| dateCreated | DateTime | No | When the entry was created | ISO 8601 |
| id | long | No | Unique identifier | |
| pointSet | object | Yes | The point set | Always `null` (it is the parent object) |
| totalPointsLeft | int | No | `totalPointValue` minus `totalPointsUsed` | |
| totalPointsUsed | int | No | Points already spent | |
| totalPointValue | int | No | Points earned | |

### PointSetSpend

A spend against a point set, as listed in `accountsPointSetsHistories`.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Spend id | |
| partner | object | Yes | Partner | Always `null` |
| partnerLevelPoint | object | Yes | The level definition used for a level upgrade: `activityType`, `id`, `rewardLevel`, `partner`, `point_Value`, `pointCap`, `order`, `highlight`, `blurb` (as in [PartnerLevelPointResponse](#partnerlevelpointresponse), with `partner` always `null`) | `null` for a reward |
| pointSet | object | Yes | The point set | Always `null` (it is the parent object) |
| pointsUsed | int | No | Points spent | |
| pointsUsedOn | DateTime | No | When the points were spent | ISO 8601 |
| rewardUsedOn | [Reward](#reward) | Yes | The reward the points were spent on | `null` for a level upgrade, and `null` in the by-activity style endpoints |

### ActivityType

The activity type as returned in [PointSet](#pointset) and [PartnerLevelPointResponse](#partnerlevelpointresponse).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| active | boolean | No | Whether the activity type is active | `true`, `false` |
| activityTypeUnits | array | Yes | Unit definitions | `null` in [PointSet](#pointset); `[]` in [PartnerLevelPointResponse](#partnerlevelpointresponse) |
| deviceActivityFieldToMapToo | string | Yes | Device field used to recognise this activity | |
| deviceActivityValueToMapToo | string | Yes | Device value used to recognise this activity | |
| deviceFieldSelectionForDetails | array | Yes | Device fields shown in the details | `null` in [PointSet](#pointset); `[]` in [PartnerLevelPointResponse](#partnerlevelpointresponse) |
| deviceSource | object | Yes | The wearable service | Always `null` here |
| earnPointsCmsContent | string | Yes | Content for the earn points page | |
| expireInDaysOfCollecting | long | Yes | Days after which collected points expire | |
| id | long | No | Activity type id | |
| name | string | Yes | Activity type name | |
| showOnEarnPointsPage | boolean | No | Whether shown on the earn points page | `true`, `false` |
| earnPointsRedirectUrl | string | Yes | Link for the earn points page | URL |
| earnPointsExtraInfo | string | Yes | Extra text for the earn points page | |
| earnPointsImageUrl | string | Yes | Image for the earn points page | URL |
| wearableIntegrationId | long | Yes | Id of the wearable service | |
| allowToBeUsedForTimeStreak | boolean | No | Whether the activity can count towards a time streak | `true`, `false` |
| emojiImageForType | string | Yes | Emoji or image for the type | |

### PointSetMember

The member object inside [PointSet](#pointset), and the top-level object of Get User Point Sets Active.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| dateJoined | DateTime | No | When the member joined | ISO 8601 |
| email | string | Yes | Email address | |
| firstName | string | Yes | First name | |
| wearables | array | Yes | Connected devices | Always `null` |
| id | long | No | Member id | `0` for a default object |
| isActive | boolean | No | Whether the member is active | `true`, `false` |
| lastName | string | Yes | Last name | |
| pointSets | array of [PointSet](#pointset) | Yes | The member's point sets | In Get User Point Sets Active, all of the member's point sets. Inside a [PointSet](#pointset), see the note there. `null` for a default object. |
| username | string | Yes | Username | |
| partner | [Partner](#partner) | Yes | The member's partner | `null` except in Get User Point Sets By Partner |

### Partner

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Partner id | |
| name | string | Yes | Partner name | |
| partnerActivities | array | Yes | Partner activities | Always `null` |
| partnerLevelPoints | array | Yes | Level definitions | Always `null` |
| branding | array | Yes | Branding | Always `null` |
| partnerReferrals | array | Yes | Referral settings | Always `null` |

### PartnerPointComparison

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| activityName | string | Yes | Name of the activity (the partner's title where set) | |
| totalPoints | double | No | Average points earned per member for the activity | |
| user | object | Yes | Not used | Always `null` |

### PartnerPointComparisonSpread

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| activityName | string | Yes | Name of the activity | |
| spreads | array of [PartnerPointComparisonSpreadUserDetails](#partnerpointcomparisonspreaduserdetails) | No | One entry per member | |

### PartnerPointComparisonSpreadUserDetails

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| averagePoints | double | No | Average points per point set for the member | |
| totalPoints | double | No | Total points the member earned for the activity | |

### PointBucketResponse

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| description | string | No | Bucket description | Empty text if none |
| id | long | No | Bucket id | `-1` for General |
| name | string | No | Bucket name | |
| points | int | No | Points left in the bucket | |

### UserResponse

Returned by [Get User Point Sets](#get-user-point-sets) and [Get User Point Sets Paged](#get-user-point-sets-paged). All properties are always present.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| avatar | string | Yes | Avatar URL | Always `null` here; use Get User |
| birthYear | int | Yes | Birth year | Always `null` here; use Get User |
| competitionsEntered | int | No | Competitions entered | 0 or more |
| countryId | long | Yes | Country id | Always `null` here; use Get User |
| dateJoined | DateTime | No | When the member joined | ISO 8601 |
| email | string | Yes | Email address | |
| firstName | string | Yes | First name | |
| gender | string | Yes | Gender | Always `null` here; use Get User |
| id | long | No | Member id | `0` if the member was not found |
| isActive | boolean | No | Whether the member is active | `true`, `false` |
| lastName | string | Yes | Last name | |
| leaderBoardsEntered | int | No | Leaderboards entered | Always `0` here; use Get User |
| level | string | Yes | The member's level | |
| loginUrl | string | Yes | Link to the member login page | Always `null` here; use Get User |
| partnerId | long | No | The member's partner id | `0` if the member was not found |
| pointSets | array of [AccountsPointSetsResponse](#accountspointsetsresponse) | No | The requested page of point sets, newest first | `[]` if none |
| pointsUrl | string | Yes | Link to the member points page | Always `null` here; use Get User |
| rewardsUnlocked | int | No | Rewards unlocked | 0 or more |
| rewardsUrl | string | Yes | Personal link to the rewards hub (use Get User for a reliable value) | URL |
| username | string | Yes | Username | |

## Validation rules and errors

| Situation | Result |
|-----------|--------|
| Missing/expired/invalid bearer token | `401 Unauthorized`, empty body |
| Token that does not identify a valid partner | `403 Forbidden`, empty body |
| An id or number in the URL is not a whole number; `date` is not a valid date | `400 Bad Request` (problem-details body) |
| Update Point Value: invalid JSON, wrong type (for example `serviceProvider` as text), or `description` over 1000 characters | `400 Bad Request` (problem-details body) |
| Update Point Value: member id not found | `400 Bad Request`, `"User not found"` |
| Update Point Value: member has no partner | `400 Bad Request`, `"Partner not found"` |
| Update Point Value: save did not succeed | `400 Bad Request`, `"Record has not been saved"` or the error text |
| Read endpoint, member id not found | `200 OK` with an empty array, `0`, or a default object with `id` = `0` (see each endpoint) |
| Get User Point Sets Paged: negative `skip` or `pageSize` | Error response (`500`) |

## Common mistakes / tips

- **Expecting 404 for unknown members.** Check for `id` = `0`, an empty array, or a total of `0`.
- **Posting the same award twice.** Update Point Value is not idempotent; each call adds a new point set.
- **Using `clean=true` casually.** It deletes all of the member's existing point sets.
- **Reading balances from the by-activity, by-partner, by-reward and by-source lists.** Their `points` array is not filled in. Use Get User Point Sets, Get User Total Points or Get User Total Points Buckets.
- **Assuming "Total" ignores expired points.** It does not; it counts all unspent points in every point set.
- **Forgetting `pageSize` when paging.** On Get User Point Sets `skip` alone is ignored; on the Paged endpoint a missing `pageSize` returns nothing.
- **Sending `serviceProvider` as text.** Use the number.
- **Spent points and rewards.** To spend points on a reward use [Reward Points End Points](RewardPointsController-API-Documentation); to spend them on a level use [Users End Points](UsersController-API-Documentation) (Upgrade User).

See also: [Authentication](Authentication-API-Documentation), [Users End Points](UsersController-API-Documentation), [Buckets End Points](BucketsController-API-Documentation), [Reward Points End Points](RewardPointsController-API-Documentation), [API Controllers Summary](API-Controllers-Summary).
