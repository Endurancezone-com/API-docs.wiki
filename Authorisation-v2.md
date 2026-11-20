
# Authorization

In order to use the EZ Loyalty API your application will need a valid API key to create a Bearer Token, which can then be used for all Api Calls. For security reasons different keys are required for different environments.

The API key should be used in calls to GetAuthToken (`[GET] /v2/GetAuthToken`) by providing it in the ```ApiKey``` header (the header name is not case sensitive). All other endpoints require the Bearer token in the ```Authorization``` header.

Endpoints will return a ```401``` status code if the API Key (for GetAuthToken) or Bearer token (for all other calls) provided is missing, invalid or expired.  

```text
NOTE: Bearer tokens have a life span of 5 minutes before they expire and a new one needs generating.
```

## How it works (summary)

1. Call `GET /v2/GetAuthToken` with your `apikey` header. No request body is needed.
2. You receive `{ "token": "..." }`.
3. Send that token as `Authorization: Bearer <token>` on every other call (create, upsert, manage, cancel, renew, extend, lookup, org units, etc.).
4. Tokens last 5 minutes. Request a new one when the old one is close to expiring, or when any call returns `401`, then retry the call once.

Every call you make acts on **your** account only. The token identifies which partner account the API key belongs to, so you can never read or change another partner's users.

## Request and response reference

| Item | Value |
| ---- | ----- |
| Method and route | `[GET] /v2/GetAuthToken` (route is not case sensitive) |
| Required header | `apikey: <your API key>` |
| Request body | None |
| Success | `200 OK` with body `{ "token": "<bearer token>" }` |
| Token lifetime | 5 minutes from the moment it is issued |
| Token contents | A signed token that identifies your partner account (partner id and partner name) and carries its expiry time. Treat the token as an opaque string - do not parse it or depend on its contents |

## Status codes

| Status | When |
| ------ | ---- |
| 200 | API key accepted, token returned |
| 401 | `apikey` header missing, or the key is not recognised (on GetAuthToken); `Authorization` header missing, token malformed, signature invalid or token expired (on every other endpoint). The response has no JSON body |

## Common mistakes

- Sending the API key to endpoints other than GetAuthToken. Other endpoints need the Bearer token, not the key.
- Sending the Bearer token without the `Bearer ` prefix, or putting it in the `apikey` header.
- Caching a token for longer than 5 minutes. Refresh on expiry or on a `401`.
- Using a test API key against the production host (or vice versa). Keys are environment specific.
- Calling GetAuthToken before every request. This is not necessary - reuse one token for up to 5 minutes.
- Embedding the API key in browser or mobile app code. Keep it on your server.

See below for an example of an API key being used

## Curl

````text
curl --location 'https://api.test.myezrewards.com/v2/GetAuthToken' \
--header 'apikey: {{your-api-key}}'
````

## HTTP

````text
GET /v2/GetAuthToken HTTP/1.1
Host: api.test.myezrewards.com
apikey: {{your-api-key}}

````

The response that is returned from the GetAuthToken Api, will be as follows:-

````json
{
    "token": "<bearer-token-placeholder>"
}
````

The response body is an object with exactly one property:

| Field | Type | Nullable | Description | Allowed values |
| ----- | ---- | -------- | ----------- | -------------- |
| token | string | No | The Bearer token to send in the `Authorization` header. Valid for 5 minutes. Note the property name is lower case | Opaque string, do not parse it |

A `401 Unauthorized` response (missing or invalid API key) has no body. Example:

````text
HTTP/1.1 401 Unauthorized
Content-Length: 0
````


Use this token in proceeding Api calls such as

## Curl (Bearer)

````text
curl --location 'https://api.test.myezrewards.com/v2/users?emailAddress={{emailAddress}}' \
--header 'Authorization: Bearer {{token}}'
````

## HTTP (Bearer)

````text
GET /v2/users?emailAddress={{emailAddress}} HTTP/1.1
Host: api.test.myezrewards.com
Authorization: Bearer {{token}}

````

## Next steps

- [Create New user](Create-New-User) / [Upsert User](Upsert-(Create-or-Update)-User)
- [Lookup User](Lookup-User)
- [Manage User](Manage-User), [Cancel User](Cancel-User), [Renew User](Renew-User), [Extend User](Extend-User)
- [Org units](Org-Units), [Country List](Country-List)
