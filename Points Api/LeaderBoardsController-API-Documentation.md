# LeaderBoards API Documentation

## What this does / when to use it

A **leaderboard** ranks users by the points they earn from one or more activities over a period. An **activity streak** rewards users for repeating an activity. The LeaderBoards API lets you:

- list a partner's leaderboards and streaks, and show a user which ones they are on;
- read a leaderboard's current standings and its history;
- add users to, and remove users from, leaderboards and streaks;
- create **user leaderboards** (friend challenges that a user creates and invites others to), and manage their invitations.

Partner-level leaderboards and streaks are configured for you by EZ Loyalty. Your integration reads them and enrols users. A user's position is calculated by the platform as points are earned; you cannot set positions directly.

## Table of Contents

- [Authentication](#authentication)
- [Identifying users and common behaviour](#identifying-users-and-common-behaviour)
- [Model Definitions](#model-definitions)
  - [CreateUserLeaderboardRequest](#createuserleaderboardrequest)
  - [Leaderboard object](#leaderboard-object)
  - [Leaderboard history object](#leaderboard-history-object)
  - [Streak object](#streak-object)
- [Endpoints](#endpoints)
  - [Add Emails to LeaderBoard](#add-emails-to-leaderboard)
  - [Add or Edit LeaderBoards](#add-or-edit-leaderboards)
  - [Add User to LeaderBoard](#add-user-to-the-leaderboard)
  - [Add Users to LeaderBoard](#add-users-to-the-leaderboard)
  - [Add User to Streak](#add-user-to-the-streak)
  - [Check Email Address](#check-email-address)
  - [Create New User LeaderBoard](#create-new-user-leaderboard)
  - [Delete LeaderBoard](#delete-leaderboard)
  - [Get Current LeaderBoard](#get-current-leaderboard)
  - [Get LeaderBoard Counts](#get-leaderboard-counts)
  - [Get LeaderBoard History](#get-leaderboard-history)
  - [Get LeaderBoard History by Run](#get-leaderboard-history-by-run)
  - [Get LeaderBoards](#get-leaderboards)
  - [Get LeaderBoards by Active Status](#get-leaderboards-by-active-status)
  - [Get LeaderBoards for User](#get-leaderboards-for-user)
  - [Get LeaderBoards for User (Active)](#get-leaderboards-for-user-active)
  - [Get LeaderBoards for User (Past)](#get-leaderboards-for-user-past)
  - [Get LeaderBoards Information](#get-leaderboards-information)
  - [Get Live LeaderBoards](#get-live-leaderboards)
  - [Get Partner Activity Streak](#get-partner-activity-streak)
  - [Get Partner Activity Streaks](#get-partner-activity-streaks)
  - [Get Partner Activity Streaks for User](#get-partner-activity-streaks-for-user)
  - [Get User LeaderBoard Invites](#get-user-leaderboard-invites)
  - [Get User LeaderBoards](#get-user-leaderboards)
  - [Remove User from LeaderBoard](#remove-user-from-the-leaderboard)
  - [Remove User from Streak](#remove-user-from-the-streak)
  - [Resend Invite Email](#resend-invite-email)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the LeaderBoards API require a JWT Bearer token. Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens last 5 minutes; request a new one when you receive `401 Unauthorized` (empty body).

```
Authorization: Bearer {your_jwt_token}
```

## Identifying users and common behaviour

- JSON property names are camelCase. Dates are ISO 8601 UTC. Enumerations are returned as numbers.
- A `userId` can be the user's numeric id or the user's long unique id (an id of more than 17 digits is treated as the unique id). If no matching user is found the id is treated as `0`. The one exception is [Get LeaderBoards for User (Active)](#get-leaderboards-for-user-active), which uses the id exactly as supplied.
- Always use your own `partnerId`. Most endpoints only return or change boards that belong to that partner.
- `weekStartDay` is a day-of-week number: `0` Sunday, `1` Monday, ... `6` Saturday. A board with no `startDate`/`endDate` repeats weekly from that day, and `runNumber` increases each week.
- Collections that are not loaded for a given call are returned as `null`. Empty results are returned as `[]`.

## Model Definitions

### CreateUserLeaderboardRequest

Request body for [Create New User LeaderBoard](#create-new-user-leaderboard).

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| name | string | No (recommended) | Name of the user leaderboard | No validation is applied |
| activityIds | array of string | Yes (in practice) | Activity type ids that count towards the board, as strings | The first id is the main activity; any others are added as extra activities. Each must be a whole number, otherwise the request fails with `500`. Unknown ids are ignored |
| daysToRun | long | No | Number of days the leaderboard runs | Default `0`. The end date is `startTime` plus this many days |
| startTime | date-time | No | Start of the leaderboard | Defaults to the current UTC time |

### Leaderboard object

Returned by most leaderboard endpoints. Every property is shown in the examples.

| Field | Type | Description |
|-------|------|-------------|
| id | long | Leaderboard id |
| name | string | Name |
| startDate / endDate | date-time or null | Period. If null the board runs on a weekly cycle |
| weekStartDay | integer or null | `0`-`6`, see above |
| activityType | object or null | The main activity (see example) |
| leaderBoardsMultipleActivties | array or null | Extra activities for the board (spelling as returned) |
| country | object or null | Country the board is limited to |
| partner | object or null | Owning partner (only on some endpoints) |
| leadersHistory | array or null | Standings rows (only on some endpoints). See [Leaderboard history object](#leaderboard-history-object) |
| orgUntilLevels | array or null | Org-unit restrictions (spelling as returned) |
| blurb, leaderBoardInfoImage, leaderBoardSplashImage | string or null | Display text and images |
| runNumber | integer | Current run (weekly boards increase this each week) |
| hotClimberDifferenceValue | integer | Places gained that count as a "hot climber" (default `2`) |
| isUserDefined | boolean | `true` for friend challenges created with [Create New User LeaderBoard](#create-new-user-leaderboard) |
| totalUsers | integer | Number of users on the board, as last calculated |
| showWhenNotActiveYet | boolean | Show to users before the start date |
| allowEntriesWhenNotActive | boolean | Allow users to join outside the active dates |

### Leaderboard history object

One row of standings for one user.

| Field | Type | Description |
|-------|------|-------------|
| id | long | Row id |
| currentPosition | integer | Rank on the board (1 is first) |
| previousPosition | integer | Rank at the previous calculation |
| pointValue | integer | Points counted for the user on this board |
| runNumber | integer | Run the row belongs to |
| dateOfChange | date-time | When the row was recorded |
| leaderBoards | object or null | The board (summary) |
| user | object or null | The user: `id`, `firstName`, `lastName`, `username`, `email`, `isActive`, `dateJoined` (`wearables`, `pointSets` and `partner` are `null`) |
| leaderBoardHistoryPointsSets | array or null | Always `null` in these endpoints |

### Streak object

| Field | Type | Description |
|-------|------|-------------|
| id | long | Streak id |
| name, description, tableLabel | string or null | Display text |
| startDate / endDate | date-time | Period of the streak |
| valueToAchieve | number | Target value to complete the streak |
| badgeUrl, infoImage | string or null | Images |
| showBadge | boolean | Whether the badge is shown |
| showWhenNotActiveYet | boolean | Show before the start date |
| allowEntriesWhenNotActive | boolean | Allow joining outside the active dates |
| activities | array or null | Activities that count towards the streak |
| tags | array or null | Org-unit tags (`tagId`, `tagName`) that restrict who sees the streak |
| partnerActivityStreakHistory | array or null | The user's progress (only when fetched for a user): `actionPoints`, `pointValue`, `badgeEarnedOn`, `dateOfChange` |
| partner | object or null | Not populated by these endpoints |

## Endpoints

### Add Emails to LeaderBoard

Sends invitations to a user leaderboard for people identified by email address.

**URL**: `/api/LeaderBoards/partner/{partnerId}/user/{userId}/UserleaderBoard/{boardId}`

**Method**: `PUT`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of the partner | |
| userId | long | Yes | ID of the user who owns the board | |
| boardId | long | Yes | ID of the user leaderboard | Must be a user leaderboard created with [Create New User LeaderBoard](#create-new-user-leaderboard) |

**Request Body**: JSON array of email addresses (strings).

**Behaviour**: for each address that belongs to an existing user and has not already been invited to this board, an invitation is recorded and an invitation email is sent. Addresses with no matching user, and addresses already invited, are silently skipped. If the board is not a user leaderboard nothing happens.

**Success Response**:
- **Code**: 200 OK
- **Content**: an empty string `""` in every case. It does not tell you how many invitations were sent. Use [Get User LeaderBoard Invites](#get-user-leaderboard-invites) to see them.

**Example Request**:
```http
PUT /api/LeaderBoards/partner/123/user/789/UserleaderBoard/42 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

["friend1@example.com", "friend2@example.com"]
```

**Example Response**:
```json
""
```

### Add or Edit LeaderBoards

Creates a partner leaderboard or updates an existing one.

**URL**: `/api/LeaderBoards/{partnerId}?partnerId={partnerId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**Parameters**: the partner id is read from the **query string** (`?partnerId=123`) by this endpoint, so send it there as well as in the path. If it is missing it is treated as `0`.

**Request Body** (leaderboard object, fields used):

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| id | long | No | `0` or omitted to create; the id of an existing board to update | |
| name | string | Yes (in practice) | Board name | Updates overwrite it, so always send it |
| startDate | date-time | No | Start of the board | Converted to UTC. On update, omitting it clears it |
| endDate | date-time | No | End of the board | Converted to UTC. On update, omitting it clears it |
| weekStartDay | integer | No | `0`-`6` | On update, omitting it clears it |
| activityType | object | No | `{ "id": 1 }` selects the main activity | `id` of `0` clears it on update; unknown ids give no activity |
| country | object | No | `{ "id": 1 }` limits the board to a country | As above |
| partner | object | Yes, to create | `{ "id": 123 }` owner of the new board | If missing on create, no board is created and an empty board object (`id` `0`) is returned |

Other fields in the leaderboard object (images, blurb and so on) are ignored.

**Success Response**:
- **Code**: 200 OK
- **Content**: the saved [leaderboard object](#leaderboard-object) (with `activityType`, `country` and `partner` filled in)

**Example Request**:
```http
POST /api/LeaderBoards/123?partnerId=123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "id": 0,
  "name": "Spring Step Challenge",
  "startDate": "2026-03-01T00:00:00Z",
  "endDate": "2026-03-31T23:59:59Z",
  "weekStartDay": 1,
  "activityType": { "id": 1 },
  "country": { "id": 1 },
  "partner": { "id": 123 }
}
```

**Example Response**:
```json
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
    "id": 1,
    "name": "Running",
    "showOnEarnPointsPage": true,
    "earnPointsRedirectUrl": null,
    "earnPointsExtraInfo": null,
    "earnPointsImageUrl": null,
    "wearableIntegrationId": null,
    "allowToBeUsedForTimeStreak": false,
    "emojiImageForType": null
  },
  "country": {
    "id": 1,
    "name": "United Kingdom",
    "threeDigitIsoCode": "GBR",
    "twoDigitIsoCode": "GB"
  },
  "endDate": "2026-03-31T23:59:59Z",
  "id": 42,
  "leadersHistory": null,
  "name": "Spring Step Challenge",
  "partner": {
    "id": 123,
    "name": "Example Partner",
    "partnerActivities": null,
    "partnerLevelPoints": null,
    "branding": null,
    "partnerReferrals": null
  },
  "startDate": "2026-03-01T00:00:00Z",
  "weekStartDay": 1,
  "leaderBoardInfoImage": null,
  "leaderBoardSplashImage": null,
  "blurb": "Most steps wins",
  "runNumber": 1,
  "hotClimberDifferenceValue": 2,
  "isUserDefined": false,
  "leaderBoardsMultipleActivties": null,
  "orgUntilLevels": null,
  "totalUsers": 12,
  "showWhenNotActiveYet": false,
  "allowEntriesWhenNotActive": false
}
```

### Add User to the LeaderBoard

Adds a user to a leaderboard. The user is created in the leaderboard system first if they are not already known.

**URL**: `/api/LeaderBoards/{partnerId}/board/{boardId}/user/{userId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of the partner | The board must belong to this partner |
| boardId | long | Yes | ID of the leaderboard | |
| userId | long | Yes | ID of the user to add | |

**Success Response**:
- **Code**: 200 OK
- **Content**: a number

| Value | Meaning |
|-------|---------|
| `0` or more | The user was added. The number is how many users were on the board before this user joined |
| `-1` | The board was not found for this partner, or the user could not be found or created |
| `-2` | The user is already on the board |

**Example Request**:
```http
POST /api/LeaderBoards/123/board/42/user/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
11
```

### Add Users to the LeaderBoard

Adds several users to a leaderboard in one request.

**URL**: `/api/LeaderBoards/{partnerId}/board/{boardId}/users`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `boardId` (long), as above.

**Request Body**: JSON array of user ids (numbers).

```json
[123, 456, 789]
```

**Behaviour**: each user is added as in [Add User to LeaderBoard](#add-user-to-the-leaderboard). Users already on the board, and users or boards that cannot be found, are skipped and not counted.

**Success Response**:
- **Code**: 200 OK
- **Content**: object with `usersAdded` (number actually added) and `leaderBoardId`

**Example Request**:
```http
POST /api/LeaderBoards/123/board/42/users HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

[123, 456, 789]
```

**Example Response**:
```json
{
  "usersAdded": 3,
  "leaderBoardId": 42
}
```

### Add User to the Streak

Adds a user to an activity streak.

**URL**: `/api/LeaderBoards/{partnerId}/streak/{streakId}/user/{userId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `streakId` (long, must belong to the partner), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: a number: `0` or more means added (the number of users on the streak before this user), `-1` streak not found for this partner, `-2` the user is already on the streak.

**Example Request**:
```http
POST /api/LeaderBoards/123/streak/5/user/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
4
```

### Check Email Address

Checks whether an email address belongs to one of your partner's users.

**URL**: `/api/LeaderBoards/{partnerId}/email/{email}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of the partner | |
| email | string | Yes | Email address to check | URL-encode it. Case-insensitive match |

**Success Response**:
- **Code**: 200 OK
- **Content**: `true` if a user with that email exists for the partner, otherwise `false`

**Example Request**:
```http
GET /api/LeaderBoards/123/email/friend%40example.com HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
true
```

### Create New User LeaderBoard

Creates a friend challenge owned by a user. The owner is added as the first participant (position 1).

**URL**: `/api/LeaderBoards/partner/{partnerId}/user/{userId}/UserleaderBoard`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long, the owner).

**Request Body**: [CreateUserLeaderboardRequest](#createuserleaderboardrequest).

**Success Response**:
- **Code**: 200 OK
- **Content**: the new [leaderboard object](#leaderboard-object) (`isUserDefined` is `true`, `runNumber` is `1`, `partner` is `null`)

**Example Request**:
```http
POST /api/LeaderBoards/partner/123/user/789/UserleaderBoard HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "name": "My User Leaderboard",
  "activityIds": ["1", "2"],
  "daysToRun": 30,
  "startTime": "2026-07-14T00:00:00Z"
}
```

**Example Response**:
```json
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
    "id": 1,
    "name": "Running",
    "showOnEarnPointsPage": true,
    "earnPointsRedirectUrl": null,
    "earnPointsExtraInfo": null,
    "earnPointsImageUrl": null,
    "wearableIntegrationId": null,
    "allowToBeUsedForTimeStreak": false,
    "emojiImageForType": null
  },
  "country": null,
  "endDate": "2026-08-13T00:00:00Z",
  "id": 42,
  "leadersHistory": [
    {
      "currentPosition": 1,
      "dateOfChange": "2026-07-14T00:00:00Z",
      "id": 2001,
      "leaderBoards": null,
      "previousPosition": 1,
      "user": null,
      "runNumber": 1,
      "leaderBoardHistoryPointsSets": null,
      "pointValue": 0
    }
  ],
  "name": "My User Leaderboard",
  "partner": null,
  "startDate": "2026-07-14T00:00:00Z",
  "weekStartDay": null,
  "leaderBoardInfoImage": null,
  "leaderBoardSplashImage": null,
  "blurb": "",
  "runNumber": 1,
  "hotClimberDifferenceValue": 2,
  "isUserDefined": true,
  "leaderBoardsMultipleActivties": [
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
        "id": 2,
        "name": "Cycling",
        "showOnEarnPointsPage": true,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": null,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "leaderBoards": null,
      "id": 8
    }
  ],
  "orgUntilLevels": null,
  "totalUsers": 0,
  "showWhenNotActiveYet": false,
  "allowEntriesWhenNotActive": false
}
```

### Delete LeaderBoard

Deletes a leaderboard and its standings.

**URL**: `/api/LeaderBoards/{partnerId}/board/{boardId}`

**Method**: `DELETE`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `boardId` (long). The board is deleted only if it belongs to the partner.

**Success Response**:
- **Code**: 200 OK
- **Content**: `true` in every case, including when no board was deleted

**Example Request**:
```http
DELETE /api/LeaderBoards/123/board/42 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
true
```

### Get Current LeaderBoard

Retrieves the latest standing of each user on a leaderboard.

**URL**: `/api/LeaderBoards/{partnerId}/current/{leaderboardId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `leaderboardId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard history objects](#leaderboard-history-object), one per user (latest row), **ordered by most recent change, not by rank**. Sort by `currentPosition` yourself. `[]` if nobody is on the board.

**Example Request**:
```http
GET /api/LeaderBoards/123/current/42 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "currentPosition": 1,
    "dateOfChange": "2026-03-10T08:00:00Z",
    "id": 1001,
    "leaderBoards": {
      "activityType": null,
      "country": null,
      "endDate": "2026-03-31T23:59:59Z",
      "id": 42,
      "leadersHistory": null,
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": "2026-03-01T00:00:00Z",
      "weekStartDay": 1,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": "Most steps wins",
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 12,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    },
    "previousPosition": 2,
    "user": {
      "dateJoined": "2025-11-02T10:15:00Z",
      "email": "user@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 789,
      "isActive": true,
      "lastName": "Example",
      "pointSets": null,
      "username": "alex.example",
      "partner": null
    },
    "runNumber": 1,
    "leaderBoardHistoryPointsSets": null,
    "pointValue": 1500
  }
]
```

### Get LeaderBoard Counts

Retrieves the number of users on a leaderboard.

**URL**: `/api/LeaderBoards/{partnerId}/board/{boardId}/count`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `boardId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: a number, the count of distinct users who have standings on the board (`0` if none or the board does not exist)

**Example Request**:
```http
GET /api/LeaderBoards/123/board/42/count HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
12
```

### Get LeaderBoard History

Retrieves every standings row recorded for a leaderboard, across all runs.

**URL**: `/api/LeaderBoards/{partnerId}/history/{leaderboardId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `leaderboardId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard history objects](#leaderboard-history-object) (may be large)

**Example Request**:
```http
GET /api/LeaderBoards/123/history/42 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "currentPosition": 1,
    "dateOfChange": "2026-03-10T08:00:00Z",
    "id": 1001,
    "leaderBoards": {
      "activityType": null,
      "country": null,
      "endDate": "2026-03-31T23:59:59Z",
      "id": 42,
      "leadersHistory": null,
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": "2026-03-01T00:00:00Z",
      "weekStartDay": 1,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": "Most steps wins",
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 12,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    },
    "previousPosition": 2,
    "user": {
      "dateJoined": "2025-11-02T10:15:00Z",
      "email": "user@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 789,
      "isActive": true,
      "lastName": "Example",
      "pointSets": null,
      "username": "alex.example",
      "partner": null
    },
    "runNumber": 1,
    "leaderBoardHistoryPointsSets": null,
    "pointValue": 1500
  }
]
```

### Get LeaderBoard History by Run

Retrieves the final standing of each user for one run of a leaderboard.

**URL**: `/api/LeaderBoards/{partnerId}/history/{leaderboardId}/run/{run}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of the partner | |
| leaderboardId | long | Yes | ID of the leaderboard | |
| run | int | Yes | Run number | Whole number |

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard history objects](#leaderboard-history-object), one per user (their latest row in that run). In this endpoint `leaderBoards` only carries `id`, `name`, `leaderBoardInfoImage` and `isUserDefined` (other board properties show defaults), and `runNumber` is not populated (shows `1`).

**Example Request**:
```http
GET /api/LeaderBoards/123/history/42/run/3 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "currentPosition": 1,
    "dateOfChange": "2026-03-10T08:00:00Z",
    "id": 1001,
    "leaderBoards": {
      "activityType": null,
      "country": null,
      "endDate": null,
      "id": 42,
      "leadersHistory": null,
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": null,
      "weekStartDay": null,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": null,
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 0,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    },
    "previousPosition": 2,
    "user": {
      "dateJoined": "2025-11-02T10:15:00Z",
      "email": "user@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 789,
      "isActive": true,
      "lastName": "Example",
      "pointSets": null,
      "username": "alex.example",
      "partner": null
    },
    "runNumber": 1,
    "leaderBoardHistoryPointsSets": null,
    "pointValue": 1500
  }
]
```

### Get LeaderBoards

Retrieves all leaderboards for a partner.

**URL**: `/api/LeaderBoards/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard objects](#leaderboard-object) (including user leaderboards), with `activityType` and `country`; `partner` is `null`. `[]` if none.

**Example Request**:
```http
GET /api/LeaderBoards/123 HTTP/1.1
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
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "country": {
      "id": 1,
      "name": "United Kingdom",
      "threeDigitIsoCode": "GBR",
      "twoDigitIsoCode": "GB"
    },
    "endDate": "2026-03-31T23:59:59Z",
    "id": 42,
    "leadersHistory": null,
    "name": "Spring Step Challenge",
    "partner": null,
    "startDate": "2026-03-01T00:00:00Z",
    "weekStartDay": 1,
    "leaderBoardInfoImage": null,
    "leaderBoardSplashImage": null,
    "blurb": "Most steps wins",
    "runNumber": 1,
    "hotClimberDifferenceValue": 2,
    "isUserDefined": false,
    "leaderBoardsMultipleActivties": null,
    "orgUntilLevels": null,
    "totalUsers": 12,
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Get LeaderBoards by Active Status

Retrieves a partner's leaderboards filtered by whether they are active.

**URL**: `/api/LeaderBoards/{partnerId}/active/{active}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| partnerId | long | Yes | ID of the partner | |
| active | boolean | Yes | `true` or `false` | With `true`: boards whose start date has passed (or is empty) and whose end date has not passed (or is empty). With `false`: boards that have both a start date and an end date set; this can include boards that are running now, so do not use it to find only finished boards |

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard objects](#leaderboard-object) in the same shape as [Get LeaderBoards](#get-leaderboards)

**Example Request**:
```http
GET /api/LeaderBoards/123/active/true HTTP/1.1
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
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "country": {
      "id": 1,
      "name": "United Kingdom",
      "threeDigitIsoCode": "GBR",
      "twoDigitIsoCode": "GB"
    },
    "endDate": "2026-03-31T23:59:59Z",
    "id": 42,
    "leadersHistory": null,
    "name": "Spring Step Challenge",
    "partner": null,
    "startDate": "2026-03-01T00:00:00Z",
    "weekStartDay": 1,
    "leaderBoardInfoImage": null,
    "leaderBoardSplashImage": null,
    "blurb": "Most steps wins",
    "runNumber": 1,
    "hotClimberDifferenceValue": 2,
    "isUserDefined": false,
    "leaderBoardsMultipleActivties": null,
    "orgUntilLevels": null,
    "totalUsers": 12,
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Get LeaderBoards for User

Retrieves the leaderboards and streaks a user is on.

**URL**: `/api/LeaderBoards/{partnerId}/users/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Query Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| totalToShow | int | Yes (in practice) | Maximum number of items | `0` or omitted returns **nothing**. A positive number limits the total; leaderboards are filled first and streaks use any remaining places. `-1` returns up to 1000 of each |

**Behaviour**: returns the partner leaderboards (not user leaderboards) the user has standings on, with the user's own rows in `leadersHistory`, plus the streaks the user is on with the user's progress.

**Success Response**:
- **Code**: 200 OK
- **Content**: object with `leaderBoards` (array of [leaderboard objects](#leaderboard-object)) and `streaks` (array of [streak objects](#streak-object))

**Example Request**:
```http
GET /api/LeaderBoards/123/users/789?totalToShow=10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "leaderBoards": [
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
        "id": 1,
        "name": "Running",
        "showOnEarnPointsPage": true,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": null,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "country": null,
      "endDate": "2026-03-31T23:59:59Z",
      "id": 42,
      "leadersHistory": [
        {
          "currentPosition": 3,
          "dateOfChange": "2026-03-10T08:00:00Z",
          "id": 1001,
          "leaderBoards": null,
          "previousPosition": 4,
          "user": null,
          "runNumber": 1,
          "leaderBoardHistoryPointsSets": null,
          "pointValue": 1500
        }
      ],
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": "2026-03-01T00:00:00Z",
      "weekStartDay": 1,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": "Most steps wins",
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 12,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ],
  "streaks": [
    {
      "activities": [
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
            "id": 1,
            "name": "Running",
            "showOnEarnPointsPage": true,
            "earnPointsRedirectUrl": null,
            "earnPointsExtraInfo": null,
            "earnPointsImageUrl": null,
            "wearableIntegrationId": null,
            "allowToBeUsedForTimeStreak": false,
            "emojiImageForType": null
          },
          "id": 0,
          "partnerActivityStreak": null
        }
      ],
      "badgeUrl": "https://example.com/badge.png",
      "infoImage": null,
      "description": "Be active 7 days in a row",
      "endDate": "2026-03-31T23:59:59Z",
      "id": 5,
      "name": "7 Day Streak",
      "partner": null,
      "partnerActivityStreakHistory": [
        {
          "badgeEarnedOn": null,
          "dateOfChange": "2026-03-05T08:00:00Z",
          "id": 900,
          "partnerActivityStreakHistoryPointsSets": [
            {
              "id": 1,
              "partnerActivityStreakHistory": null,
              "pointsEarned": null
            }
          ],
          "partnerActivityStreaks": null,
          "pointValue": 10,
          "actionPoints": 3,
          "user": null
        }
      ],
      "tags": [
        {
          "id": 1,
          "tagId": 77,
          "tagName": "North Region",
          "partnerActivityStreak": null
        }
      ],
      "startDate": "2026-03-01T00:00:00Z",
      "valueToAchieve": 7,
      "showBadge": true,
      "tableLabel": "Days",
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ]
}
```

### Get LeaderBoards for User (Active)

As [Get LeaderBoards for User](#get-leaderboards-for-user) but only items that are currently running for the user (including user leaderboards).

**URL**: `/api/LeaderBoards/{partnerId}/users/{userId}/active`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long). Unlike the other endpoints, `userId` here is used exactly as supplied, so send the user's numeric id.

**Query Parameters**: `totalToShow` (int), same rules as above (`0` returns nothing, `-1` returns up to 1000).

**Success Response**:
- **Code**: 200 OK
- **Content**: same shape as [Get LeaderBoards for User](#get-leaderboards-for-user)

**Example Request**:
```http
GET /api/LeaderBoards/123/users/789/active?totalToShow=10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "leaderBoards": [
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
        "id": 1,
        "name": "Running",
        "showOnEarnPointsPage": true,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": null,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "country": null,
      "endDate": "2026-03-31T23:59:59Z",
      "id": 42,
      "leadersHistory": [
        {
          "currentPosition": 3,
          "dateOfChange": "2026-03-10T08:00:00Z",
          "id": 1001,
          "leaderBoards": null,
          "previousPosition": 4,
          "user": null,
          "runNumber": 1,
          "leaderBoardHistoryPointsSets": null,
          "pointValue": 1500
        }
      ],
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": "2026-03-01T00:00:00Z",
      "weekStartDay": 1,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": "Most steps wins",
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 12,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ],
  "streaks": [
    {
      "activities": [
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
            "id": 1,
            "name": "Running",
            "showOnEarnPointsPage": true,
            "earnPointsRedirectUrl": null,
            "earnPointsExtraInfo": null,
            "earnPointsImageUrl": null,
            "wearableIntegrationId": null,
            "allowToBeUsedForTimeStreak": false,
            "emojiImageForType": null
          },
          "id": 0,
          "partnerActivityStreak": null
        }
      ],
      "badgeUrl": "https://example.com/badge.png",
      "infoImage": null,
      "description": "Be active 7 days in a row",
      "endDate": "2026-03-31T23:59:59Z",
      "id": 5,
      "name": "7 Day Streak",
      "partner": null,
      "partnerActivityStreakHistory": [
        {
          "badgeEarnedOn": null,
          "dateOfChange": "2026-03-05T08:00:00Z",
          "id": 900,
          "partnerActivityStreakHistoryPointsSets": [
            {
              "id": 1,
              "partnerActivityStreakHistory": null,
              "pointsEarned": null
            }
          ],
          "partnerActivityStreaks": null,
          "pointValue": 10,
          "actionPoints": 3,
          "user": null
        }
      ],
      "tags": [
        {
          "id": 1,
          "tagId": 77,
          "tagName": "North Region",
          "partnerActivityStreak": null
        }
      ],
      "startDate": "2026-03-01T00:00:00Z",
      "valueToAchieve": 7,
      "showBadge": true,
      "tableLabel": "Days",
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ]
}
```

### Get LeaderBoards for User (Past)

As [Get LeaderBoards for User](#get-leaderboards-for-user) but for leaderboards from the user's previous run, and finished user leaderboards.

**URL**: `/api/LeaderBoards/{partnerId}/users/{userId}/past`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Query Parameters**: `totalToShow` (int), same rules as above.

**Success Response**:
- **Code**: 200 OK
- **Content**: same shape as [Get LeaderBoards for User](#get-leaderboards-for-user)

**Example Request**:
```http
GET /api/LeaderBoards/123/users/789/past?totalToShow=10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "leaderBoards": [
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
        "id": 1,
        "name": "Running",
        "showOnEarnPointsPage": true,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": null,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "country": null,
      "endDate": "2026-03-31T23:59:59Z",
      "id": 42,
      "leadersHistory": [
        {
          "currentPosition": 3,
          "dateOfChange": "2026-03-10T08:00:00Z",
          "id": 1001,
          "leaderBoards": null,
          "previousPosition": 4,
          "user": null,
          "runNumber": 1,
          "leaderBoardHistoryPointsSets": null,
          "pointValue": 1500
        }
      ],
      "name": "Spring Step Challenge",
      "partner": null,
      "startDate": "2026-03-01T00:00:00Z",
      "weekStartDay": 1,
      "leaderBoardInfoImage": null,
      "leaderBoardSplashImage": null,
      "blurb": "Most steps wins",
      "runNumber": 1,
      "hotClimberDifferenceValue": 2,
      "isUserDefined": false,
      "leaderBoardsMultipleActivties": null,
      "orgUntilLevels": null,
      "totalUsers": 12,
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ],
  "streaks": [
    {
      "activities": [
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
            "id": 1,
            "name": "Running",
            "showOnEarnPointsPage": true,
            "earnPointsRedirectUrl": null,
            "earnPointsExtraInfo": null,
            "earnPointsImageUrl": null,
            "wearableIntegrationId": null,
            "allowToBeUsedForTimeStreak": false,
            "emojiImageForType": null
          },
          "id": 0,
          "partnerActivityStreak": null
        }
      ],
      "badgeUrl": "https://example.com/badge.png",
      "infoImage": null,
      "description": "Be active 7 days in a row",
      "endDate": "2026-03-31T23:59:59Z",
      "id": 5,
      "name": "7 Day Streak",
      "partner": null,
      "partnerActivityStreakHistory": [
        {
          "badgeEarnedOn": null,
          "dateOfChange": "2026-03-05T08:00:00Z",
          "id": 900,
          "partnerActivityStreakHistoryPointsSets": [
            {
              "id": 1,
              "partnerActivityStreakHistory": null,
              "pointsEarned": null
            }
          ],
          "partnerActivityStreaks": null,
          "pointValue": 10,
          "actionPoints": 3,
          "user": null
        }
      ],
      "tags": [
        {
          "id": 1,
          "tagId": 77,
          "tagName": "North Region",
          "partnerActivityStreak": null
        }
      ],
      "startDate": "2026-03-01T00:00:00Z",
      "valueToAchieve": 7,
      "showBadge": true,
      "tableLabel": "Days",
      "showWhenNotActiveYet": false,
      "allowEntriesWhenNotActive": false
    }
  ]
}
```

### Get LeaderBoards Information

Retrieves the partner's explanatory text and image for user leaderboards.

**URL**: `/api/LeaderBoards/{partnerId}/UserleaderboardDetails`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: object with `id`, `infoImage`, `instructions` and `partner` (always `null`). If nothing is configured: `id` `0` and the other fields `null`.

**Example Request**:
```http
GET /api/LeaderBoards/123/UserleaderboardDetails HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "id": 1,
  "infoImage": "https://example.com/leaderboard-info.png",
  "instructions": "Invite friends to join your challenge",
  "partner": null
}
```

### Get Live LeaderBoards

Retrieves the partner leaderboards a user can currently see.

**URL**: `/api/LeaderBoards/{partnerId}/live/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Behaviour**: partner leaderboards (not user leaderboards) that have started (or are set to show before starting) and have not ended. Boards restricted to particular org units are returned only to users who belong to those org units.

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard objects](#leaderboard-object) including `orgUntilLevels`

**Example Request**:
```http
GET /api/LeaderBoards/123/live/user/789 HTTP/1.1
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
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "country": {
      "id": 1,
      "name": "United Kingdom",
      "threeDigitIsoCode": "GBR",
      "twoDigitIsoCode": "GB"
    },
    "endDate": "2026-03-31T23:59:59Z",
    "id": 42,
    "leadersHistory": null,
    "name": "Spring Step Challenge",
    "partner": null,
    "startDate": "2026-03-01T00:00:00Z",
    "weekStartDay": 1,
    "leaderBoardInfoImage": null,
    "leaderBoardSplashImage": null,
    "blurb": "Most steps wins",
    "runNumber": 1,
    "hotClimberDifferenceValue": 2,
    "isUserDefined": false,
    "leaderBoardsMultipleActivties": null,
    "orgUntilLevels": [
      {
        "partnerOrgUnitLevels": {
          "id": 77,
          "partner": null,
          "active": true,
          "name": "North Region",
          "parent": null
        },
        "leaderBoards": null,
        "id": 3
      }
    ],
    "totalUsers": 12,
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Get Partner Activity Streak

Retrieves one activity streak.

**URL**: `/api/LeaderBoards/{partnerId}/streak/{streakId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `streakId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: a [streak object](#streak-object) with `activities`. If the streak is not found for this partner an empty streak is returned with `id` `0` (still `200 OK`).

**Example Request**:
```http
GET /api/LeaderBoards/123/streak/5 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "activities": [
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
        "id": 1,
        "name": "Running",
        "showOnEarnPointsPage": true,
        "earnPointsRedirectUrl": null,
        "earnPointsExtraInfo": null,
        "earnPointsImageUrl": null,
        "wearableIntegrationId": null,
        "allowToBeUsedForTimeStreak": false,
        "emojiImageForType": null
      },
      "id": 0,
      "partnerActivityStreak": null
    }
  ],
  "badgeUrl": "https://example.com/badge.png",
  "infoImage": null,
  "description": "Be active 7 days in a row",
  "endDate": "2026-03-31T23:59:59Z",
  "id": 5,
  "name": "7 Day Streak",
  "partner": null,
  "partnerActivityStreakHistory": null,
  "tags": null,
  "startDate": "2026-03-01T00:00:00Z",
  "valueToAchieve": 7,
  "showBadge": true,
  "tableLabel": "Days",
  "showWhenNotActiveYet": false,
  "allowEntriesWhenNotActive": false
}
```

### Get Partner Activity Streaks

Retrieves the partner's current activity streaks.

**URL**: `/api/LeaderBoards/{partnerId}/streak/`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [streak objects](#streak-object) that are within their dates (or allow entries when not active). `[]` if none.

**Example Request**:
```http
GET /api/LeaderBoards/123/streak/ HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activities": [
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
          "id": 1,
          "name": "Running",
          "showOnEarnPointsPage": true,
          "earnPointsRedirectUrl": null,
          "earnPointsExtraInfo": null,
          "earnPointsImageUrl": null,
          "wearableIntegrationId": null,
          "allowToBeUsedForTimeStreak": false,
          "emojiImageForType": null
        },
        "id": 0,
        "partnerActivityStreak": null
      }
    ],
    "badgeUrl": "https://example.com/badge.png",
    "infoImage": null,
    "description": "Be active 7 days in a row",
    "endDate": "2026-03-31T23:59:59Z",
    "id": 5,
    "name": "7 Day Streak",
    "partner": null,
    "partnerActivityStreakHistory": null,
    "tags": null,
    "startDate": "2026-03-01T00:00:00Z",
    "valueToAchieve": 7,
    "showBadge": true,
    "tableLabel": "Days",
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Get Partner Activity Streaks for User

Retrieves the partner's current activity streaks with a user's progress on each. This endpoint was not previously listed.

**URL**: `/api/LeaderBoards/{partnerId}/streak/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Behaviour**: as [Get Partner Activity Streaks](#get-partner-activity-streaks), plus the user's own history in `partnerActivityStreakHistory`. If the partner filters content by org unit, only streaks matching the user's org units are returned.

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [streak objects](#streak-object)

**Example Request**:
```http
GET /api/LeaderBoards/123/streak/user/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activities": [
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
          "id": 1,
          "name": "Running",
          "showOnEarnPointsPage": true,
          "earnPointsRedirectUrl": null,
          "earnPointsExtraInfo": null,
          "earnPointsImageUrl": null,
          "wearableIntegrationId": null,
          "allowToBeUsedForTimeStreak": false,
          "emojiImageForType": null
        },
        "id": 0,
        "partnerActivityStreak": null
      }
    ],
    "badgeUrl": "https://example.com/badge.png",
    "infoImage": null,
    "description": "Be active 7 days in a row",
    "endDate": "2026-03-31T23:59:59Z",
    "id": 5,
    "name": "7 Day Streak",
    "partner": null,
    "partnerActivityStreakHistory": [
      {
        "badgeEarnedOn": null,
        "dateOfChange": "2026-03-05T08:00:00Z",
        "id": 900,
        "partnerActivityStreakHistoryPointsSets": [
          {
            "id": 1,
            "partnerActivityStreakHistory": null,
            "pointsEarned": null
          }
        ],
        "partnerActivityStreaks": null,
        "pointValue": 10,
        "actionPoints": 3,
        "user": null
      }
    ],
    "tags": [
      {
        "id": 1,
        "tagId": 77,
        "tagName": "North Region",
        "partnerActivityStreak": null
      }
    ],
    "startDate": "2026-03-01T00:00:00Z",
    "valueToAchieve": 7,
    "showBadge": true,
    "tableLabel": "Days",
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Get User LeaderBoard Invites

Retrieves the invitations for a user leaderboard that the user owns.

**URL**: `/api/LeaderBoards/{partnerId}/Userleaderboards/user/{userId}/board/{boardId}/Invites`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long, the board owner), `boardId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of invites (`[]` if none, or if the user does not own the board)

| Field | Type | Description |
|-------|------|-------------|
| id | long | Invite id (use with [Resend Invite Email](#resend-invite-email)) |
| emailAddress | string | Address invited |
| inviteLink | string | Link sent to the invitee. Treat it as private to the invitee |
| inviteSentOn | date-time | When the invitation was sent |
| acceptedOn | date-time or null | When accepted; `null` if not yet |
| user | object | The invited user (as in the [history object](#leaderboard-history-object)) |
| userDefinedLeaderboard | object or null | Always `null` here |

**Example Request**:
```http
GET /api/LeaderBoards/123/Userleaderboards/user/789/board/42/Invites HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "acceptedOn": null,
    "emailAddress": "friend@example.com",
    "id": 55,
    "inviteLink": "https://points.example.com/partner-slug/invite/{inviteKey}/ABCDEF",
    "inviteSentOn": "2026-07-14T09:00:00Z",
    "user": {
      "dateJoined": "2025-11-02T10:15:00Z",
      "email": "user@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 321,
      "isActive": true,
      "lastName": "Example",
      "pointSets": null,
      "username": "alex.example",
      "partner": null
    },
    "userDefinedLeaderboard": null
  }
]
```

### Get User LeaderBoards

Retrieves the user leaderboards (friend challenges) a user is on that are currently running.

**URL**: `/api/LeaderBoards/{partnerId}/Userleaderboards/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [leaderboard objects](#leaderboard-object) with `isUserDefined` `true`, with the user's rows in `leadersHistory`. `[]` if none.

**Example Request**:
```http
GET /api/LeaderBoards/123/Userleaderboards/user/789 HTTP/1.1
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
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "country": null,
    "endDate": "2026-03-31T23:59:59Z",
    "id": 42,
    "leadersHistory": [
      {
        "currentPosition": 3,
        "dateOfChange": "2026-03-10T08:00:00Z",
        "id": 1001,
        "leaderBoards": null,
        "previousPosition": 4,
        "user": null,
        "runNumber": 1,
        "leaderBoardHistoryPointsSets": null,
        "pointValue": 1500
      }
    ],
    "name": "Spring Step Challenge",
    "partner": null,
    "startDate": "2026-03-01T00:00:00Z",
    "weekStartDay": 1,
    "leaderBoardInfoImage": null,
    "leaderBoardSplashImage": null,
    "blurb": "Most steps wins",
    "runNumber": 1,
    "hotClimberDifferenceValue": 2,
    "isUserDefined": false,
    "leaderBoardsMultipleActivties": null,
    "orgUntilLevels": null,
    "totalUsers": 12,
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  }
]
```

### Remove User from the LeaderBoard

Removes a user from a leaderboard and recalculates the positions of the remaining users.

**URL**: `/api/LeaderBoards/{partnerId}/board/{boardId}/user/{userId}`

**Method**: `DELETE`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `boardId` (long), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: a number, the count of standings rows deleted (`0` if the user was not on the board)

**Example Request**:
```http
DELETE /api/LeaderBoards/123/board/42/user/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
5
```

### Remove User from the Streak

Removes a user from an activity streak.

**URL**: `/api/LeaderBoards/{partnerId}/streak/{streakId}/user/{userId}`

**Method**: `DELETE`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**: `partnerId` (long), `streakId` (long), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: a number, the count of progress rows deleted (`0` if the user was not on the streak)

**Example Request**:
```http
DELETE /api/LeaderBoards/123/streak/5/user/789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
3
```

### Resend Invite Email

Resends an invitation email for a user leaderboard.

**URL**: `/api/LeaderBoards/Userleaderboards/Invite/{id}`

**Method**: `PUT`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| id | long | Yes | ID of the invitation | From [Get User LeaderBoard Invites](#get-user-leaderboard-invites) |

**Success Response**:
- **Code**: 200 OK
- **Content**: `true` if the email was sent, `false` if the invitation (or its board or user) was not found

**Example Request**:
```http
PUT /api/LeaderBoards/Userleaderboards/Invite/55 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
true
```

## Validation rules and errors

| Condition | Status | Body |
|-----------|--------|------|
| Missing, invalid or expired token | 401 | Empty |
| A path or query value is not the right type (for example `boardId=abc`, `active=maybe`) | 400 | Standard validation problem response (`title`: "One or more validation errors occurred.", with an `errors` object) |
| Malformed JSON body | 400 | Standard validation problem response |
| Board, streak, user or invite not found | 200 | Not an error: you get a negative number, `false`, `[]`, `null` fields or an empty object depending on the endpoint (see each endpoint) |
| Non-numeric value in `activityIds` | 500 | No useful body |

## Common mistakes / tips

- Always send `?totalToShow=` on the user endpoints. Without it (or with `0`) you get empty lists. Use `-1` for "everything".
- [Get Current LeaderBoard](#get-current-leaderboard) is not sorted by rank. Sort by `currentPosition`.
- For [Add or Edit LeaderBoards](#add-or-edit-leaderboards), repeat `partnerId` in the query string and include `partner.id` when creating.
- Treat negative numbers from the add endpoints as results, not errors: `-1` not found, `-2` already added.
- `GET .../active/false` does not mean "ended boards".
- Add-user calls create the user in the leaderboard system if needed, so you can enrol a user before they have earned any points.
- Leaderboard responses contain user details (name, username and email). Do not show other users' email addresses to end users.
- `DELETE` of a board always answers `true`.

Related pages: [Competition End Points](CompetitionsController-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation), [Users End Points](UsersController-API-Documentation), [Authorization](Authentication-API-Documentation).
