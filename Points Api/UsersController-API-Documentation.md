# Users API Documentation

This page documents the Users endpoints of the EZ Loyalty Points API: looking up members, updating their profile details, and upgrading a member's level using points.

## Table of Contents

- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Authentication](#authentication)
- [How members are identified](#how-members-are-identified)
- [Endpoints](#endpoints)
  - [Get Token Claims](#get-token-claims)
  - [Get User](#get-user)
  - [Get User By Email](#get-user-by-email)
  - [Get User By API Key and Slug](#get-user-by-api-key-and-slug)
  - [Get User By API Key (Raw)](#get-user-by-api-key-raw)
  - [Get User By Keys](#get-user-by-keys)
  - [Update User](#update-user)
  - [Upgrade User](#upgrade-user)
- [Models](#models)
  - [UserUpdateModel](#userupdatemodel)
  - [UserResponse](#userresponse)
  - [UserDefinedLeaderboards](#userdefinedleaderboards)
  - [LeaderBoard](#leaderboard)
  - [LeaderBoardEntry](#leaderboardentry)
  - [Invite](#invite)
  - [Member](#member)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## What this does / when to use it

Use these endpoints to:

- find a member (by member id, by email, or by the member's API key) and read their profile, level and activity counts;
- keep a member's name, email, gender, birth year and country up to date;
- move a member to a higher level by spending points (Upgrade User).

To read a member's points, use the [User Points End Points](UsersPointsController-API-Documentation). To find the level definitions used by Upgrade User, see [Partner Level Points End Points](PartnerLevelPointsController-API-Documentation).

## Authentication

All endpoints on this page require a bearer token. Get one with the [Authentication](Authentication-API-Documentation) endpoint and send it in the `Authorization` header:

```
Authorization: Bearer {your_jwt_token}
```

A missing, malformed or expired token returns `401 Unauthorized`.

## How members are identified

- `userId` is the member's numeric id as issued by EZ Loyalty. Very long ids (more than 17 digits) are treated as the member's unique id; shorter ids as the standard member id. Either is accepted and mapped to the same member.
- `apiKey` on these endpoints is the **member's** API key (not your partner API key).
- `partnerId` is your partner id.
- An id that does not match any member does **not** return `404`. For most lookups you get `200 OK` with an empty/default object (for example `id` = `0`). Check the returned `id` (or `partnerId`) before trusting the data.

## Endpoints

### Get Token Claims

Returns the claims contained in the bearer token you are calling with. Useful as a quick check that your token is accepted and identifies the partner you expect.

**URL**: `/api/Users`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**Parameters**: none.

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of claim objects, one per claim in your token. See [Claim](#claim) below for every property.

**Example Request**:
```http
GET /api/Users HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "issuer": "https://api.example.com",
    "originalIssuer": "https://api.example.com",
    "properties": {},
    "subject": {
      "authenticationType": "AuthenticationTypes.Federation",
      "isAuthenticated": true,
      "actor": null,
      "bootstrapContext": null,
      "claims": [
        null,
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerName",
          "value": "Example Partner",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "exp",
          "value": "1767225600",
          "valueType": "http://www.w3.org/2001/XMLSchema#integer"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "iss",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "aud",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        }
      ],
      "label": null,
      "name": null,
      "nameClaimType": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
      "roleClaimType": "http://schemas.microsoft.com/ws/2008/06/identity/claims/role"
    },
    "type": "PartnerId",
    "value": "456",
    "valueType": "http://www.w3.org/2001/XMLSchema#string"
  },
  {
    "issuer": "https://api.example.com",
    "originalIssuer": "https://api.example.com",
    "properties": {},
    "subject": {
      "authenticationType": "AuthenticationTypes.Federation",
      "isAuthenticated": true,
      "actor": null,
      "bootstrapContext": null,
      "claims": [
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerId",
          "value": "456",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        null,
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "exp",
          "value": "1767225600",
          "valueType": "http://www.w3.org/2001/XMLSchema#integer"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "iss",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "aud",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        }
      ],
      "label": null,
      "name": null,
      "nameClaimType": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
      "roleClaimType": "http://schemas.microsoft.com/ws/2008/06/identity/claims/role"
    },
    "type": "PartnerName",
    "value": "Example Partner",
    "valueType": "http://www.w3.org/2001/XMLSchema#string"
  },
  {
    "issuer": "https://api.example.com",
    "originalIssuer": "https://api.example.com",
    "properties": {},
    "subject": {
      "authenticationType": "AuthenticationTypes.Federation",
      "isAuthenticated": true,
      "actor": null,
      "bootstrapContext": null,
      "claims": [
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerId",
          "value": "456",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerName",
          "value": "Example Partner",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        null,
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "iss",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "aud",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        }
      ],
      "label": null,
      "name": null,
      "nameClaimType": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
      "roleClaimType": "http://schemas.microsoft.com/ws/2008/06/identity/claims/role"
    },
    "type": "exp",
    "value": "1767225600",
    "valueType": "http://www.w3.org/2001/XMLSchema#integer"
  },
  {
    "issuer": "https://api.example.com",
    "originalIssuer": "https://api.example.com",
    "properties": {},
    "subject": {
      "authenticationType": "AuthenticationTypes.Federation",
      "isAuthenticated": true,
      "actor": null,
      "bootstrapContext": null,
      "claims": [
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerId",
          "value": "456",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerName",
          "value": "Example Partner",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "exp",
          "value": "1767225600",
          "valueType": "http://www.w3.org/2001/XMLSchema#integer"
        },
        null,
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "aud",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        }
      ],
      "label": null,
      "name": null,
      "nameClaimType": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
      "roleClaimType": "http://schemas.microsoft.com/ws/2008/06/identity/claims/role"
    },
    "type": "iss",
    "value": "https://api.example.com",
    "valueType": "http://www.w3.org/2001/XMLSchema#string"
  },
  {
    "issuer": "https://api.example.com",
    "originalIssuer": "https://api.example.com",
    "properties": {},
    "subject": {
      "authenticationType": "AuthenticationTypes.Federation",
      "isAuthenticated": true,
      "actor": null,
      "bootstrapContext": null,
      "claims": [
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerId",
          "value": "456",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "PartnerName",
          "value": "Example Partner",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "exp",
          "value": "1767225600",
          "valueType": "http://www.w3.org/2001/XMLSchema#integer"
        },
        {
          "issuer": "https://api.example.com",
          "originalIssuer": "https://api.example.com",
          "properties": {},
          "subject": null,
          "type": "iss",
          "value": "https://api.example.com",
          "valueType": "http://www.w3.org/2001/XMLSchema#string"
        },
        null
      ],
      "label": null,
      "name": null,
      "nameClaimType": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name",
      "roleClaimType": "http://schemas.microsoft.com/ws/2008/06/identity/claims/role"
    },
    "type": "aud",
    "value": "https://api.example.com",
    "valueType": "http://www.w3.org/2001/XMLSchema#string"
  }
]
```

Each claim object describes one claim and also carries a `subject` object listing every claim of the token. Inside `subject.claims`, the claim being described is shown as `null`, and the other claims have `subject` set to `null`. The only values you normally need are `type` and `value`: `PartnerId` and `PartnerName` identify your partner account, and `exp`, `iss` and `aud` are the standard expiry, issuer and audience claims (see [JWT Token Structure](Authentication-API-Documentation#jwt-token-structure)).

#### Claim

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| issuer | string | No | Who issued the claim | The token issuer |
| originalIssuer | string | No | The original issuer of the claim | The token issuer |
| properties | object | No | Extra claim properties | Empty object `{}` for the claims in your token |
| subject | object | Yes | The identity the claim belongs to (see below) | `null` for claims nested inside `subject.claims` |
| type | string | No | The claim type | `PartnerId`, `PartnerName`, `exp`, `iss`, `aud` |
| value | string | No | The claim value | Text; `exp` is a Unix time in seconds |
| valueType | string | No | The data type of `value` | `http://www.w3.org/2001/XMLSchema#string`, `http://www.w3.org/2001/XMLSchema#integer` |

#### Claim subject

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| authenticationType | string | Yes | How the token was authenticated | `AuthenticationTypes.Federation` |
| isAuthenticated | boolean | No | Whether the identity is authenticated | `true` |
| actor | object | Yes | Delegating identity | Always `null` |
| bootstrapContext | any | Yes | Original token context | Always `null` |
| claims | array | No | All claims of the token (the claim being described appears as `null`) | Claim objects |
| label | string | Yes | Identity label | Always `null` |
| name | string | Yes | Identity name | Always `null` |
| nameClaimType | string | No | The claim type treated as the name | A fixed URI |
| roleClaimType | string | No | The claim type treated as the role | A fixed URI |

### Get User

Retrieves a member by id.

**URL**: `/api/Users/{userId}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member's id | Must be a number. Unknown ids return a default (empty) object, not 404. |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse) object

**Behaviour notes**:
- If the member exists but has not been seen by the points system before, their points record is created automatically on this call.
- `pointSets` is not populated by this endpoint (it is always empty). Use the [User Points End Points](UsersPointsController-API-Documentation) to read point sets.
- `level` is the member's current level name. `competitionsEntered`, `leaderBoardsEntered` and `rewardsUnlocked` are counts for this member.
- `loginUrl`, `rewardsUrl` and `pointsUrl` are links into the member experience for this partner (the `rewardsUrl` contains the member's own key, so treat it as a personal link).

**Example Request**:
```http
GET /api/Users/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "avatar": null,
  "birthYear": 1985,
  "competitionsEntered": 5,
  "countryId": 1,
  "dateJoined": "2024-01-15T08:30:00Z",
  "email": "member@example.com",
  "firstName": "Alex",
  "gender": "Male",
  "id": 123,
  "isActive": true,
  "lastName": "Example",
  "leaderBoardsEntered": 3,
  "level": "Gold",
  "loginUrl": "https://members.example.com/index/example-partner",
  "partnerId": 456,
  "pointSets": [],
  "pointsUrl": "https://points.example.com/example-partner",
  "rewardsUnlocked": 2,
  "rewardsUrl": "https://members.example.com/preload/example-partner?iframe={member_key}",
  "username": "example-username"
}
```

### Get User By Email

Retrieves a member of your partner by email address.

**URL**: `/api/Users/partner/{partnerId}/email/{emailAddress}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | long | Yes | Your partner id | Number |
| `emailAddress` | string | Yes | The member's email address | Exact match for that partner. URL-encode special characters (for example `+` as `%2B`). |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse) object. If no member has that email for the partner, a default (empty) object is returned (`id` is `0`).

Same behaviour notes as [Get User](#get-user).

**Example Request**:
```http
GET /api/Users/partner/456/email/member%40example.com HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: as for [Get User](#get-user).

### Get User By API Key and Slug

Retrieves a member by the member's API key and the partner slug.

**URL**: `/api/Users/{apiKey}/slug/{slug}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `apiKey` | string | Yes | The member's API key | Must belong to a member of the partner identified by `slug` |
| `slug` | string | Yes | The partner's slug (its short URL name) | Must match a partner exactly |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse) object, or an empty body (`null`) if the slug is unknown or no member with that key belongs to the partner.

**Example Request**:
```http
GET /api/Users/abc123def456/slug/example-partner HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: as for [Get User](#get-user).

### Get User By API Key (Raw)

Retrieves a member by the member's API key and your partner id.

**URL**: `/api/Users/partner/{partnerId}/user/{apiKey}/raw`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | long | Yes | The partner id | Number |
| `apiKey` | string | Yes | The member's API key | Must belong to a member of that partner |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserResponse](#userresponse) object, or an empty body (`null`) if no member with that key belongs to the partner.

**Example Request**:
```http
GET /api/Users/partner/456/user/abc123def456/raw HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: as for [Get User](#get-user).

### Get User By Keys

Used by the invitation link flow for user-created leaderboards. Takes the member's API key and the invitation key from an invite link, accepts the invitation and joins the member to that leaderboard.

**URL**: `/api/Users/{apikey}/{magickey}`

**Method**: `GET`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `apikey` | string | Yes | The member's API key | Must belong to a member |
| `magickey` | string | Yes | The key contained in the member's leaderboard invite link | Must match an invite issued to that member |

**Success Response**:
- **Code**: 200 OK
- **Content**: [UserDefinedLeaderboards](#userdefinedleaderboards) object.

**Behaviour notes** (this call changes data):
- If the invite matches and the member is not yet on that leaderboard, the invite is marked as accepted, the member is added to the leaderboard with 0 points, and the leaderboard is returned.
- If the member is already on the leaderboard, a result with `id` = `-2` is returned (with `owner` and `leaderBoards` filled in).
- If the keys do not match anything, a default object with `id` = `0` is returned.

**Example Request**:
```http
GET /api/Users/abc123def456/xyz789invitekey HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response** (invite accepted):
```json
{
  "id": 12,
  "invites": [
    {
      "acceptedOn": "2025-03-02T10:15:00Z",
      "emailAddress": "member@example.com",
      "id": 40,
      "inviteLink": "https://members.example.com/invite/{invite_key}",
      "inviteSentOn": "2025-03-01T09:00:00Z",
      "user": {
        "dateJoined": "2024-01-15T08:30:00Z",
        "email": "member@example.com",
        "firstName": "Alex",
        "wearables": null,
        "id": 123,
        "isActive": true,
        "lastName": "Example",
        "pointSets": null,
        "username": "example-username",
        "partner": null
      },
      "userDefinedLeaderboard": null
    }
  ],
  "leaderBoards": {
    "activityType": null,
    "country": null,
    "endDate": "2025-03-31T23:59:59Z",
    "id": 1,
    "leadersHistory": [
      {
        "currentPosition": 3,
        "dateOfChange": "2025-03-02T10:15:00Z",
        "id": 900,
        "leaderBoards": null,
        "previousPosition": 3,
        "user": {
          "dateJoined": "2024-01-15T08:30:00Z",
          "email": "member@example.com",
          "firstName": "Alex",
          "wearables": null,
          "id": 123,
          "isActive": true,
          "lastName": "Example",
          "pointSets": null,
          "username": "example-username",
          "partner": null
        },
        "runNumber": 1,
        "leaderBoardHistoryPointsSets": [],
        "pointValue": 0
      }
    ],
    "name": "Monthly Running Challenge",
    "partner": null,
    "startDate": "2025-03-01T00:00:00Z",
    "weekStartDay": 1,
    "leaderBoardInfoImage": "https://example.com/images/info.png",
    "leaderBoardSplashImage": "https://example.com/images/splash.png",
    "blurb": "Run the most kilometres this month",
    "runNumber": 1,
    "hotClimberDifferenceValue": 2,
    "isUserDefined": true,
    "leaderBoardsMultipleActivties": [],
    "orgUntilLevels": [],
    "totalUsers": 8,
    "showWhenNotActiveYet": false,
    "allowEntriesWhenNotActive": false
  },
  "owner": {
    "dateJoined": "2024-01-15T08:30:00Z",
    "email": "owner@example.com",
    "firstName": "Sam",
    "wearables": null,
    "id": 789,
    "isActive": true,
    "lastName": "Example",
    "pointSets": null,
    "username": "example-owner",
    "partner": null
  }
}
```

**Example Response** (keys do not match anything):
```json
{
  "id": 0,
  "invites": null,
  "leaderBoards": null,
  "owner": null
}
```

When the member is already on the leaderboard (`id` = `-2`) the response has the same shape as the first example with `id` set to `-2`, `owner` set to the member, `leaderBoards` filled in and `invites` an empty array (`[]`). Every property is described in [UserDefinedLeaderboards](#userdefinedleaderboards) and the tables that follow it.

### Update User

Updates a member's profile details.

**URL**: `/api/Users`

**Method**: `PATCH`

**Auth required**: Yes (Bearer token)

**Request Body**: [UserUpdateModel](#userupdatemodel) (JSON, `Content-Type: application/json`)

**Behaviour notes**:
- Despite using `PATCH`, this is a **full overwrite** of the listed fields: any optional field you leave out is saved as empty (`gender` and `countryId` become empty, `birthYear` becomes `0`). Always send the member's complete current details.
- `firstName`, `lastName` and `emailAddress` are updated on the member's profile and in the points system. The other fields are updated on the member's profile.
- If `id` does not match a member, nothing is changed and the call still returns `200 OK`. Check the member afterwards with Get User if you need to confirm.

**Success Response**:
- **Code**: 200 OK
- **Content**: an empty JSON string (`""`). The 200 does not by itself prove a member was found.

**Example Request**:
```http
PATCH /api/Users HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "id": 123,
  "firstName": "Alex",
  "lastName": "Example",
  "emailAddress": "member@example.com",
  "birthYear": 1985,
  "gender": "Male",
  "countryId": 1
}
```

**Example Response**:
```json
""
```

### Upgrade User

Upgrades a member to the level attached to a partner level-points definition, spending the points that level costs.

**URL**: `/api/Users/{userId}/upgrade/{partnerPointsId}`

**Method**: `PUT`

**Auth required**: Yes (Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `userId` | long | Yes | The member's id | Number |
| `partnerPointsId` | long | Yes | The id of the partner level-points definition for the level (see [Partner Level Points End Points](PartnerLevelPointsController-API-Documentation)) | Must exist and be linked to a level |

**Request body**: none.

**Behaviour notes** (this call changes data):
- The cost of the level (its point value) is taken from the member's point sets, oldest first. Only point sets for the level's activity type (and point sets with no activity type) are used.
- A spend record is added to the history of each point set used, linked to the level definition.
- The member's level is then set to the level in the definition.
- The call does not check that the member has enough points before upgrading; check the member's balance first (see [User Points End Points](UsersPointsController-API-Documentation)).
- Calling it again spends the points again; it is not idempotent.

**Success Response**:
- **Code**: 200 OK
- **Content**: `true` when the member and level definition were found and the upgrade was applied; `false` when the member or the definition (or its level) could not be found. Nothing is changed when `false`.

**Example Request**:
```http
PUT /api/Users/123/upgrade/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
true
```

## Models

### UserUpdateModel

Request body of [Update User](#update-user).

| Property | Type | Required | Description | Rules |
|----------|------|----------|-------------|-------|
| id | long | Yes (in practice) | The member's id | If it matches no member nothing is updated |
| firstName | string | Yes | First name | Property must be present, else `400` |
| lastName | string | Yes | Last name | Property must be present, else `400` |
| emailAddress | string | Yes | Email address | Property must be present, else `400` |
| birthYear | int | No | Birth year | Omitted is saved as `0` |
| gender | string | No | Gender | Free text; omitted is saved as empty |
| countryId | long? | No | Country id (see [Country End Points](CountryController-API-Documentation)) | Omitted is saved as empty |

### UserResponse

Returned by Get User, Get User By Email, Get User By API Key and Slug, and Get User By API Key (Raw). All properties are always present in the response.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| avatar | string | Yes | URL to the member's avatar | URL or `null` |
| birthYear | int | Yes | Birth year | `null` if not set |
| competitionsEntered | int | No | Number of competitions the member has entered | 0 or more |
| countryId | long | Yes | Country id (see [Country End Points](CountryController-API-Documentation)) | `null` if not set |
| dateJoined | DateTime | No | When the member joined | ISO 8601 |
| email | string | Yes | Email address | |
| firstName | string | Yes | First name | |
| gender | string | Yes | Gender | Free text; `null` if not set |
| id | long | No | The member's id | `0` if the member was not found |
| isActive | boolean | No | Whether the member is active | `true`, `false` |
| lastName | string | Yes | Last name | |
| leaderBoardsEntered | int | No | Number of leaderboards the member has taken part in | 0 or more |
| level | string | Yes | The member's current level name | `null` if the member has no level |
| loginUrl | string | Yes | Link to the member login page for the partner | URL |
| partnerId | long | No | The member's partner id | `0` if the member was not found |
| pointSets | array | No | Always empty on the Users endpoints; use the User Points endpoints | `[]` |
| pointsUrl | string | Yes | Link to the member points page for the partner | URL |
| rewardsUnlocked | int | No | Number of rewards the member has unlocked | 0 or more |
| rewardsUrl | string | Yes | Personal link to the member's rewards hub | URL |
| username | string | Yes | Username | |

### UserDefinedLeaderboards

Returned by [Get User By Keys](#get-user-by-keys). Describes a user-created (private) leaderboard that a member has been invited to.

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| id | long | No | Id of the user-created leaderboard | `0` = nothing matched, `-2` = member was already on the leaderboard |
| invites | array of [Invite](#invite) | Yes | The invitations for the leaderboard | `null` when nothing matched (`id` = `0`); `[]` when `id` = `-2` |
| leaderBoards | [LeaderBoard](#leaderboard) | Yes | The leaderboard itself | `null` when nothing matched |
| owner | [Member](#member) | Yes | The member who created the leaderboard | `null` when nothing matched |

### LeaderBoard

See also [Leader Boards End Points](LeaderBoardsController-API-Documentation).

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| activityType | object | Yes | Activity type the leaderboard is limited to | `null` in this response |
| country | object | Yes | Country the leaderboard is limited to | `null` in this response |
| endDate | DateTime | Yes | When the leaderboard ends | ISO 8601 |
| id | long | No | Leaderboard id | |
| leadersHistory | array of [LeaderBoardEntry](#leaderboardentry) | No | The positions recorded on the leaderboard | |
| name | string | No | Leaderboard name | |
| partner | object | Yes | The owning partner | Always `null` in this response |
| startDate | DateTime | Yes | When the leaderboard starts | ISO 8601 |
| weekStartDay | int | Yes | Day the week starts on | 0 Sunday, 1 Monday, 2 Tuesday, 3 Wednesday, 4 Thursday, 5 Friday, 6 Saturday |
| leaderBoardInfoImage | string | Yes | Info image URL | URL |
| leaderBoardSplashImage | string | Yes | Splash image URL | URL |
| blurb | string | Yes | Short description | |
| runNumber | int | No | Current run (repeat) number of the leaderboard | 1 or more |
| hotClimberDifferenceValue | int | No | Number of places a member must climb to be flagged as a hot climber | |
| isUserDefined | boolean | No | Whether members created the leaderboard | `true` for these leaderboards |
| leaderBoardsMultipleActivties | array | No | Extra activities counted | `[]` in this response |
| orgUntilLevels | array | No | Organisation levels the leaderboard is limited to | `[]` in this response |
| totalUsers | int | No | Number of members on the leaderboard | 0 or more |
| showWhenNotActiveYet | boolean | No | Show the leaderboard before its start date | `true`, `false` |
| allowEntriesWhenNotActive | boolean | No | Allow members to join before its start date | `true`, `false` |

### LeaderBoardEntry

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| currentPosition | int | No | The member's current position | 1 or more |
| dateOfChange | DateTime | No | When the entry was recorded | ISO 8601 |
| id | long | No | Entry id | |
| leaderBoards | object | Yes | The leaderboard | Always `null` here (it is the parent object) |
| previousPosition | int | No | The member's previous position | |
| user | [Member](#member) | Yes | The member the entry belongs to | May be `null` |
| runNumber | int | No | The run number the entry belongs to | |
| leaderBoardHistoryPointsSets | array | No | Point sets behind the entry | `[]` in this response |
| pointValue | int | No | Points the member has on the leaderboard | 0 for a member who has just joined |

### Invite

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| acceptedOn | DateTime | Yes | When the invitation was accepted | ISO 8601 |
| emailAddress | string | Yes | Email address the invitation was sent to | |
| id | long | No | Invite id | |
| inviteLink | string | Yes | The invitation link (contains the invite key) | URL |
| inviteSentOn | DateTime | Yes | When the invitation was sent | ISO 8601 |
| user | [Member](#member) | Yes | The member invited | |
| userDefinedLeaderboard | object | Yes | The leaderboard the invite belongs to | Always `null` here (it is the parent object) |

### Member

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| dateJoined | DateTime | No | When the member joined | ISO 8601 |
| email | string | Yes | Email address | |
| firstName | string | Yes | First name | |
| wearables | array | Yes | Connected devices | Always `null` here |
| id | long | No | Member id | |
| isActive | boolean | No | Whether the member is active | `true`, `false` |
| lastName | string | Yes | Last name | |
| pointSets | array | Yes | Point sets | Always `null` here |
| username | string | Yes | Username | |
| partner | object | Yes | The member's partner | Always `null` here |

## Validation rules and errors

| Situation | Result |
|-----------|--------|
| Missing/expired/invalid bearer token | `401 Unauthorized`, empty body |
| Token that does not identify a valid partner | `403 Forbidden`, empty body |
| `userId`, `partnerId` or `partnerPointsId` not a whole number | `400 Bad Request` (problem-details body) |
| Update User: body missing, not valid JSON, or missing `firstName`/`lastName`/`emailAddress` | `400 Bad Request` (problem-details body listing the fields) |
| Member / key / email not found on a lookup | `200 OK` with a default object (`id` = `0`) or, for the two API key lookups, an empty body |
| Update User: member not found | `200 OK`, nothing changed |
| Upgrade User: member or level definition not found | `200 OK` with `false` |

## Common mistakes / tips

- **Expecting 404 for unknown members.** Check `id` / `partnerId` in the response instead.
- **Treating Update User as a partial update.** Send every field each time or you will blank the ones you leave out.
- **Using your partner API key where a member API key is expected.** `apiKey` in the URL is the member's key.
- **Reading points from Get User.** `pointSets` is empty here; use [User Points End Points](UsersPointsController-API-Documentation).
- **Upgrading without checking the balance first.** Upgrade User will apply the level change regardless of the member's balance.
- **Not URL-encoding email addresses** in Get User By Email.

See also: [Authentication](Authentication-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation), [Partner Level Points End Points](PartnerLevelPointsController-API-Documentation), [API Controllers Summary](API-Controllers-Summary).
