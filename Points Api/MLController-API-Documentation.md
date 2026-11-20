# Machine Learning API Documentation

This page documents the Machine Learning (ML) endpoint of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Partner Flags](#get-partner-flags)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the ML API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

**This endpoint is a placeholder and does not return any data yet.** It is reserved for future leader board predictions. At present it accepts a partner ID and a board ID and always answers `200 OK` with an empty body, whatever values you send. Do not build features that depend on it. It is documented so that you know the route exists.

Do not confuse it with [Get Partner Flags](PartnerController-API-Documentation#get-partner-flags) on the Partner page, which returns a partner's feature flags. (The heading below keeps its original name only so that existing links keep working.)

## Endpoints

### Get Partner Flags

Intended to return machine learning prediction results for a partner and a leader board. Currently returns nothing.

**URL**: `/api/ML/{partnerId}/board/{boardId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. Not used. |
| `boardId` | integer (int64) | Yes | The ID of the leader board (see [Leader Boards End Points](LeaderBoardsController-API-Documentation)) | Whole number, otherwise `400`. Not used. |

**Success Response**:
- **Code**: 200 OK
- **Content**: empty body (no JSON). Do not try to parse the body.

**Example Request**:
```http
GET /api/ML/{partnerId}/board/{boardId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```http
HTTP/1.1 200 OK
Content-Length: 0
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | Always, for valid whole-number IDs | Empty |
| 400 Bad Request | A path value is not a whole number | Standard problem-details JSON |
| 401 Unauthorized | Token missing, malformed or expired | Empty |

## Common mistakes / tips

- **Expecting predictions.** There is no prediction data; the response body is empty.
- **Parsing the response as JSON.** An empty body is not valid JSON; check the status code only.
- **Treating `200` as proof that the partner or board exists.** The IDs are not checked.
