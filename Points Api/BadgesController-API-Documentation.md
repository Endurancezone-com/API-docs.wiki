# Badges API Documentation

## What this does / when to use it

A **badge** is an achievement that a partner defines for its members, for example "Run 50 km this month". Each badge has a target (`valueToAchieve`), the activity types that count towards it, an optional date window and optional days of the week on which it applies. A member **starts** a badge to begin working towards it. The Badges API lets you list a partner's badges, read a single badge, start a badge for a member, cancel a badge a member has started but not yet earned, and read a member's badge history.

Use it when you want to show a member the badges available to them, let them opt in to a badge, or show the badges they have started and earned. It does not award points and it does not return point balances. To read or award points see [User Points End Points](UsersPointsController-API-Documentation). To read a member's profile see [Users End Points](UsersController-API-Documentation).

## Table of Contents

- [Authentication](#authentication)
- [Key concepts](#key-concepts)
- [Endpoints](#endpoints)
  - [Get Badges For A User](#get-badges-for-a-user)
  - [Get Badge By Id](#get-badge-by-id)
  - [Get User Badge History](#get-user-badge-history)
  - [Start User Badge](#start-user-badge)
  - [Cancel User Badge](#cancel-user-badge)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)
- [Models](#models)
  - [PartnerBadgeResponse](#partnerbadgeresponse)
  - [BadgeActivityResponse](#badgeactivityresponse)
  - [PartnerBadgeHistoryResponse](#partnerbadgehistoryresponse)

## Authentication

All endpoints require a JWT Bearer token. Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens are short lived (5 minutes), so request a new one when you receive a `401 Unauthorized`.

```
Authorization: Bearer {your_jwt_token}
```

A missing, invalid or expired token returns `401 Unauthorized` with an empty body.

All JSON property names are camelCase. Dates are ISO 8601 (for example `2026-01-01T00:00:00`).

## Key concepts

- **Badge**: defined by the partner. It has a name, description, image URL (`badgeUrl`), an optional `startDate` and `endDate`, a target `valueToAchieve`, a list of qualifying `activities` and a list of `validDays`.
- **Member id (`userId`)**: the member's numeric id as issued by EZ Loyalty. Very long ids (more than 17 digits) are treated as the member's unique id, shorter ids as the standard member id. If the id matches no member, the read endpoints do not return `404` (see each endpoint), while Start and Cancel return `404` with `"User not found."`.
- **Badge history record**: one record per member per badge. It is created when the member starts the badge. While `badgeEarnedOn` is `null` the badge is **in progress**; once `badgeEarnedOn` has a date the badge has been **earned**.
- **Badge states for a member**: not started (no history record), in progress (record with `badgeEarnedOn` = `null`), earned (record with `badgeEarnedOn` set). Only in-progress badges can be cancelled. A member can have only one record per badge, so an earned badge cannot be started again.
- **Activities**: the activity types that count towards a badge. A badge with no activities returns an empty `activities` array.
- **Valid days**: the days of the week on which the badge applies, sent as numbers: `0` Sunday, `1` Monday, `2` Tuesday, `3` Wednesday, `4` Thursday, `5` Friday, `6` Saturday. An empty array means no days are listed.
- **Organisation unit filtering**: if your partner is set up to restrict badges by organisation unit, [Get Badges For A User](#get-badges-for-a-user) only returns the badges that match the member's organisation units. See that endpoint for details.

## Endpoints

### Get Badges For A User

Returns the badges available for a partner, ordered by badge name.

**URL**: `/api/partners/{partnerId}/badges/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Must be a whole number. A partner with no badges, or an unknown partner, returns an empty array |
| userId | long | Yes | The member's id | Must be a whole number. Used only for organisation unit filtering. An id that matches no member does not cause an error |

**Behaviour**:

- Returns every badge of the partner, whether or not the member has started it. This endpoint does not say whether the member has started or earned a badge. Use [Get User Badge History](#get-user-badge-history) for that.
- Badges are not filtered by `startDate`, `endDate` or `validDays`; those values are returned for you to apply.
- If your partner restricts badges by organisation unit, the list is filtered using the member's organisation units. Where the partner uses exact matching, a badge is returned when it has no organisation unit tags or when all of its tags are among the member's organisation units. Where the partner uses partial matching, a badge is returned only when at least one of its tags is among the member's organisation units. Badges are matched on tags only, so with partial matching a badge that has no tags is not returned. A member id that matches no member has no organisation units.

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PartnerBadgeResponse](#partnerbadgeresponse) objects (an empty array `[]` if there are none)

**Example Request**:
```http
GET /api/partners/123/badges/user/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "id": 10,
    "name": "50 km Runner",
    "description": "Run a total of 50 km",
    "badgeUrl": "https://example.com/badges/50km-runner.png",
    "startDate": "2026-01-01T00:00:00",
    "endDate": null,
    "valueToAchieve": 50,
    "activities": [
      {
        "id": 101,
        "activityTypeId": 1,
        "activityTypeName": "Running",
        "deviceSource": "Standalone"
      }
    ],
    "validDays": [1, 2, 3, 4, 5]
  }
]
```

### Get Badge By Id

Returns a single badge of a partner.

**URL**: `/api/partners/{partnerId}/badges/{badgeId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Must be a whole number. The badge must belong to this partner |
| badgeId | long | Yes | The ID of the badge | Must be a whole number. If it does not exist for this partner the response is `404 Not Found` |

**Behaviour**: this endpoint is not filtered by organisation unit; it returns the badge whenever it belongs to the partner.

**Success Response**:
- **Code**: 200 OK
- **Content**: a [PartnerBadgeResponse](#partnerbadgeresponse) object

**Example Request**:
```http
GET /api/partners/123/badges/10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "id": 10,
  "name": "50 km Runner",
  "description": "Run a total of 50 km",
  "badgeUrl": "https://example.com/badges/50km-runner.png",
  "startDate": "2026-01-01T00:00:00",
  "endDate": null,
  "valueToAchieve": 50,
  "activities": [
    {
      "id": 101,
      "activityTypeId": 1,
      "activityTypeName": "Running",
      "deviceSource": "Standalone"
    }
  ],
  "validDays": [1, 2, 3, 4, 5]
}
```

**Error Response**:
- **Code**: 404 Not Found, empty body (badge not found for this partner)

### Get User Badge History

Returns the badges a member has started or earned for a partner.

**URL**: `/api/partners/{partnerId}/badges/user/{userId}/history`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Must be a whole number. Only badges of this partner are returned |
| userId | long | Yes | The member's id | Must be a whole number. An id that matches no member returns an empty array, not `404` |

**Behaviour**:

- Returns one record for each badge the member has started or earned, including in-progress badges (`badgeEarnedOn` is `null`).
- The list is ordered by `badgeEarnedOn`, most recent first.
- There is no paging or filtering. A member who has not started any badge returns an empty array.

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PartnerBadgeHistoryResponse](#partnerbadgehistoryresponse) objects (an empty array `[]` if there are none)

**Example Request**:
```http
GET /api/partners/123/badges/user/456/history HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "id": 900,
    "badgeEarnedOn": "2026-03-15T09:30:00",
    "dateOfChange": "2026-03-15T09:30:00",
    "pointValue": 100,
    "actionPoints": 50,
    "badgeId": 10,
    "badgeName": "50 km Runner",
    "badgeUrl": "https://example.com/badges/50km-runner.png",
    "badgeDescription": "Run a total of 50 km",
    "valueToAchieve": 50
  },
  {
    "id": 901,
    "badgeEarnedOn": null,
    "dateOfChange": "2026-03-20T08:00:00",
    "pointValue": 0,
    "actionPoints": 0,
    "badgeId": 11,
    "badgeName": "Weekly Cyclist",
    "badgeUrl": null,
    "badgeDescription": null,
    "valueToAchieve": 100
  }
]
```

### Start User Badge

Starts a badge for a member. This creates an in-progress badge history record for the member.

**URL**: `/api/partners/{partnerId}/badges/user/{userId}/start/{badgeId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Must be a whole number. The badge must belong to this partner |
| userId | long | Yes | The member's id | Must be a whole number. Must match an existing member, otherwise `404` |
| badgeId | long | Yes | The ID of the badge to start | Must be a whole number. Must be a badge of this partner, otherwise `404` |

**Request Body**: none.

**Behaviour**:

- Checks, in this order: the badge exists for the partner (`404`), the member exists (`404`), the member has not already got a record for this badge (`409`).
- On success a new record is created with `badgeEarnedOn` = `null`, `pointValue` = `0`, `actionPoints` = `0` and `dateOfChange` set to the current time (UTC). The record is returned.
- The call is **not idempotent**. Starting a badge the member has already started, or has already earned, returns `409 Conflict`.
- Starting does not check the badge's `startDate`, `endDate` or `validDays`, and does not check organisation unit filtering. Apply those rules in your own application if you need them.

**Success Response**:
- **Code**: 200 OK
- **Content**: a [PartnerBadgeHistoryResponse](#partnerbadgehistoryresponse) object

**Example Request**:
```http
POST /api/partners/123/badges/user/456/start/10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "id": 902,
  "badgeEarnedOn": null,
  "dateOfChange": "2026-03-21T10:30:00.123456Z",
  "pointValue": 0,
  "actionPoints": 0,
  "badgeId": 10,
  "badgeName": "50 km Runner",
  "badgeUrl": "https://example.com/badges/50km-runner.png",
  "badgeDescription": "Run a total of 50 km",
  "valueToAchieve": 50
}
```

**Error Responses**:

| Code | Body | When |
|------|------|------|
| 404 Not Found | `"Badge not found for this partner."` | The badge does not exist, or belongs to another partner |
| 404 Not Found | `"User not found."` | The member id matches no member |
| 409 Conflict | `"User has already started this badge."` | The member already has a record for this badge (in progress or earned) |

### Cancel User Badge

Cancels a badge that a member has started but not yet earned. The member's in-progress record for the badge is removed.

**URL**: `/api/partners/{partnerId}/badges/user/{userId}/cancel/{badgeId}`

**Method**: `DELETE`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of your partner | Must be a whole number. The badge must belong to this partner |
| userId | long | Yes | The member's id | Must be a whole number. Must match an existing member, otherwise `404` |
| badgeId | long | Yes | The ID of the badge to cancel | Must be a whole number. Must be a badge of this partner, otherwise `404` |

**Request Body**: none.

**Behaviour**:

- Only in-progress records (`badgeEarnedOn` = `null`) are removed. An earned badge cannot be cancelled and returns `404` with `"No active badge attempt found to cancel."`.
- Cancelling removes the member's progress record for that badge, and the links between that record and the point entries recorded against it. After cancelling, the member can start the badge again.
- Calling it a second time returns `404` because there is nothing left to cancel, so the call is not idempotent.

**Success Response**:
- **Code**: 200 OK
- **Content**: empty body

**Example Request**:
```http
DELETE /api/partners/123/badges/user/456/cancel/10 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```http
HTTP/1.1 200 OK
Content-Length: 0
```

**Error Responses**:

| Code | Body | When |
|------|------|------|
| 404 Not Found | `"Badge not found for this partner."` | The badge does not exist, or belongs to another partner |
| 404 Not Found | `"User not found."` | The member id matches no member |
| 404 Not Found | `"No active badge attempt found to cancel."` | The member has not started the badge, or has already earned it |

## Validation rules and errors

| Endpoint | Condition | Status | Body |
|----------|-----------|--------|------|
| All | Missing, invalid or expired token | 401 | Empty |
| All | `partnerId`, `userId` or `badgeId` is not a whole number, for example `abc` | 400 | Standard validation problem response (`title`: "One or more validation errors occurred.", with an `errors` object) |
| Get Badge By Id | Badge not found for this partner | 404 | Empty |
| Get Badges For A User, Get User Badge History | Member or partner not found | 200 | Empty array or the partner's badges (no error) |
| Start, Cancel | Badge not found for this partner | 404 | `"Badge not found for this partner."` |
| Start, Cancel | Member not found | 404 | `"User not found."` |
| Start | Member already has a record for the badge | 409 | `"User has already started this badge."` |
| Cancel | No in-progress record for the badge | 404 | `"No active badge attempt found to cancel."` |

The 404 and 409 bodies on Start and Cancel are returned as a JSON string, for example `"User not found."` (including the quotation marks).

## Common mistakes / tips

- **Expecting the badge list to show progress.** [Get Badges For A User](#get-badges-for-a-user) returns badge definitions only. Combine it with [Get User Badge History](#get-user-badge-history) to see which badges a member has started or earned.
- **Treating `badgeEarnedOn` = `null` as "not started".** A history record with `badgeEarnedOn` = `null` means the badge is in progress. A badge that does not appear in the history has not been started.
- **Starting a badge twice.** A second start returns `409`. A member also cannot start a badge again after earning it.
- **Trying to cancel an earned badge.** Only in-progress badges can be cancelled; an earned badge returns `404`.
- **Expecting `404` for an unknown member on the read endpoints.** Get Badges and Get History return `200`. Start and Cancel return `404`.
- **Not applying the date window yourself.** `startDate`, `endDate` and `validDays` are informational: the list endpoints do not filter on them and Start does not enforce them.
- **Using a badge id from another partner.** Badges are looked up per partner, so the id is reported as not found.
- **Reading `validDays` as text.** Values are numbers, `0` = Sunday through `6` = Saturday.
- Request a new token when you receive `401`, because tokens last 5 minutes.

Related pages: [Authorization](Authentication-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation), [Users End Points](UsersController-API-Documentation), [Summary](API-Controllers-Summary).

## Models

### PartnerBadgeResponse

A badge definition, returned by Get Badges For A User and Get Badge By Id.

| Name | Type | Nullable | Description | Allowed values |
|------|------|----------|-------------|----------------|
| id | long | No | The unique identifier of the badge | |
| name | string | Yes | The name of the badge | Up to 500 characters |
| description | string | Yes | A description of the badge | |
| badgeUrl | string | Yes | URL of the badge image | |
| startDate | string (date-time) | Yes | Date the badge becomes available. Informational | `null` if there is no start date |
| endDate | string (date-time) | Yes | Date the badge stops being available. Informational | `null` if there is no end date |
| valueToAchieve | decimal | No | The target a member must reach to earn the badge | `0` if not set |
| activities | array of [BadgeActivityResponse](#badgeactivityresponse) | No | The activity types that count towards the badge | Empty array if none |
| validDays | array of integer | No | Days of the week on which the badge applies | `0` Sunday, `1` Monday, `2` Tuesday, `3` Wednesday, `4` Thursday, `5` Friday, `6` Saturday. Empty array if none |

### BadgeActivityResponse

An activity type that counts towards a badge.

| Name | Type | Nullable | Description | Allowed values |
|------|------|----------|-------------|----------------|
| id | long | No | Id of the link between the badge and the activity type | |
| activityTypeId | long | No | The ID of the activity type | `0` if the activity type is not available |
| activityTypeName | string | Yes | The name of the activity type | |
| deviceSource | string | Yes | The name of the device or source the activity comes from | `"Standalone"` when the activity has no device source |

### PartnerBadgeHistoryResponse

A member's record for a badge, returned by Get User Badge History and Start User Badge.

| Name | Type | Nullable | Description | Allowed values |
|------|------|----------|-------------|----------------|
| id | long | No | The unique identifier of the history record | |
| badgeEarnedOn | string (date-time) | Yes | When the member earned the badge | `null` while the badge is in progress |
| dateOfChange | string (date-time) | No | When the record was created or last changed | |
| pointValue | integer | No | Points recorded against this record | `0` when the badge has just been started |
| actionPoints | decimal | No | Progress recorded against this record towards `valueToAchieve` | `0` when the badge has just been started |
| badgeId | long | No | The ID of the badge | |
| badgeName | string | Yes | The name of the badge | |
| badgeUrl | string | Yes | URL of the badge image | |
| badgeDescription | string | Yes | A description of the badge | |
| valueToAchieve | decimal | No | The target a member must reach to earn the badge | `0` if not set |
