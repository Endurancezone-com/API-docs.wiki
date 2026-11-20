# Authentication API Documentation

This page explains how to authenticate with the EZ Loyalty Points API and how to get the access token that every other call needs.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Auth Token](#get-auth-token)
- [Authentication Handler](#authentication-handler)
- [JWT Token Structure](#jwt-token-structure)
- [Errors you can receive on any call](#errors-you-can-receive-on-any-call)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

The Points API uses a two-step authentication process:

1. **API key**: you send the API key EZ Loyalty issued to your partner account in a request header (`apikey`) to the Get Auth Token endpoint.
2. **Bearer token (JWT)**: the Get Auth Token endpoint returns a short-lived token. You send that token as `Authorization: Bearer {token}` on every other call.

Almost every endpoint in the Points API needs the bearer token. The API key is only ever used on the Get Auth Token call. The only calls that work without a token are listed on the relevant endpoint pages (for example looking a partner up by its slug, see [Partner End Points](PartnerController-API-Documentation)).

## What this does / when to use it

Call Get Auth Token when your integration starts and again whenever your token is about to expire (or any call returns `401 Unauthorized`). Cache the token in memory and reuse it for all calls until it expires. You do not need to request a new token for every API call.

## Endpoints

### Get Auth Token

Exchanges your partner API key for a bearer token.

**URL**: `/api/Authentication/getauthtoken`

**Method**: `GET`

**Auth required**: Yes (API key in the `apikey` header; no bearer token)

**Headers**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `apikey` | string | Yes | The API key issued to your partner account | Header name is not case sensitive. Keep the key secret. |

**Request body**: none.

**Success Response**:
- **Code**: 200 OK
- **Content**: JSON object with a single `token` property

| Field | Type | Description |
|-------|------|-------------|
| `token` | string | The bearer token (a JWT): three Base64URL parts separated by dots (header, payload, signature). Never `null` on a `200`. Valid for 5 minutes from the moment it is issued. |

The `token` property is the only property in the response. The example below uses a placeholder token; yours will have a different payload and signature.
**Error Responses**:

| Code | When | Body |
|------|------|------|
| 401 Unauthorized | The `apikey` header is missing | Empty |
| 500 Internal Server Error | The key is not recognised | Error response |

> Note: an unrecognised API key does not currently return a clean `401`; the call fails with a server error instead. In your client treat any response other than `200` as "authentication failed" and check the key before retrying.

**Example Request**:
```http
GET /api/Authentication/getauthtoken HTTP/1.1
Host: your-api-domain.com
apikey: your-partner-api-key
```

**Example Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJQYXJ0bmVySWQiOiI0NTYiLCJQYXJ0bmVyTmFtZSI6IkV4YW1wbGUgUGFydG5lciIsImV4cCI6MTc2NzIyNTYwMCwiaXNzIjoiaHR0cHM6Ly9hcGkuZXhhbXBsZS5jb20iLCJhdWQiOiJodHRwczovL2FwaS5leGFtcGxlLmNvbSJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
}
```

## Authentication Handler

How the API key is checked:

1. The client includes the API key in the `apikey` request header.
2. The API looks the key up against the registered partners.
3. If it matches a partner, the token that is returned identifies that partner (see [JWT Token Structure](#jwt-token-structure)).
4. The client sends that token in the `Authorization` header on every subsequent request.

Partner details are looked up and kept for several hours, so a change to a partner (for example a replaced API key) may take a while to take effect. Contact EZ Loyalty if you need a key rotated.

## JWT Token Structure

The token returned by Get Auth Token has the following characteristics:

- **Algorithm**: HMAC SHA-256 (HS256)
- **Expiration**: 5 minutes from issuance
- **Claims**:

| Claim | Description |
|-------|-------------|
| `PartnerId` | The ID of your partner account |
| `PartnerName` | The name of your partner account |
| `exp` | Expiry time (standard JWT claim) |
| `iss` / `aud` | Issuer and audience (standard JWT claims) |

The token is signed by EZ Loyalty. Your integration should treat it as an opaque string: you do not need to read or validate it.

### Using the JWT Token

After obtaining a token, include it in the `Authorization` header of subsequent requests:

```
Authorization: Bearer {your_jwt_token}
```

The token is valid for 5 minutes, after which a new one must be obtained.

Example of a call that uses the token:

```http
GET /api/Country HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJQYXJ0bmVySWQiOiI0NTYiLCJQYXJ0bmVyTmFtZSI6IkV4YW1wbGUgUGFydG5lciIsImV4cCI6MTc2NzIyNTYwMCwiaXNzIjoiaHR0cHM6Ly9hcGkuZXhhbXBsZS5jb20iLCJhdWQiOiJodHRwczovL2FwaS5leGFtcGxlLmNvbSJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

### Security Considerations

- Keep API keys secret. Never put them in client-side (browser or mobile app) code; call Get Auth Token from your server.
- Tokens have a short lifetime (5 minutes) to limit the risk of theft.
- Always use HTTPS so that keys and tokens cannot be intercepted.

## Errors you can receive on any call

| Code | Meaning | What to do |
|------|---------|------------|
| 400 Bad Request | The request could not be understood or failed validation (for example a missing required body field or an invalid value). Validation failures return a standard problem-details JSON body listing the fields at fault. | Fix the request. Some endpoints return a plain JSON string message instead; see each endpoint page. |
| 401 Unauthorized | The bearer token is missing, malformed, expired or not accepted | Get a new token with Get Auth Token and retry once |
| 403 Forbidden | A token was supplied but does not identify a valid partner | Check you are using a token obtained from your own API key |
| 500 Internal Server Error | Unexpected error | Retry later; contact EZ Loyalty if it persists |

Error responses for `401` and `403` have an empty body.

## Common mistakes / tips

- **Sending the API key on every call.** The `apikey` header is only used on Get Auth Token. All other endpoints need `Authorization: Bearer {token}`.
- **Forgetting the word `Bearer`.** The header value must be `Bearer ` followed by the token.
- **Using an expired token.** Tokens last only 5 minutes. On a `401`, request a new token and retry the call once.
- **Requesting a token per call.** Reuse the token until it is close to expiry.
- **Calling from a browser.** Keep the API key on your server.

See also: [API Controllers Summary](API-Controllers-Summary), [Users End Points](UsersController-API-Documentation), [User Points End Points](UsersPointsController-API-Documentation).
