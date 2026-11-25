# OAuth2 Provider Endpoint Reference

This page lists every endpoint EZ Loyalty exposes when it acts as the **Identity Provider**. For a walk-through, see the [Provider Guide](OAuth2-Provider-Guide).

## Table of contents

- [Base URL and the partner slug](#base-url-and-the-partner-slug)
- [Endpoint summary](#endpoint-summary)
- [Authorization endpoint](#authorization-endpoint)
- [Token endpoint](#token-endpoint)
- [UserInfo endpoint](#userinfo-endpoint)
- [Revocation endpoint](#revocation-endpoint)
- [Introspection endpoint](#introspection-endpoint)
- [Discovery document](#discovery-document)
- [JWKS (signing keys)](#jwks-signing-keys)
- [End session (logout)](#end-session-logout)
- [Grant types](#grant-types)
- [Client authentication methods](#client-authentication-methods)
- [CORS, cookies and embedding](#cors-cookies-and-embedding)
- [Errors](#errors)

## Base URL and the partner slug

| Environment | Base URL (`{base}`) |
|---|---|
| Production | `https://members.myezrewards.com` |
| Test | `https://members.test.myezrewards.com` |

Application registration is at `{base}/o/applications/` (see [Registering your application](OAuth2-Provider-Guide#registering-your-application)). Examples in these pages use the production host; substitute the test host while testing.

Every endpoint ends with your **partner slug** (`{partnerSlug}`), for example `https://members.myezrewards.com/o/token/acme`. Use the URLs on this page exactly. Unlike most REST APIs the slug is the **last path segment**, and (except for JWKS and discovery) there is **no trailing slash** after it.

The default OAuth2 routes without a slug (for example `/o/token/`) exist on the server as a side effect of the underlying library. They are not partner-aware, are not supported for integrations, and may change. Always use the slug versions.

## Endpoint summary

| Purpose | Method | Path |
|---|---|---|
| [Authorization](#authorization-endpoint) | `GET` (then `POST` from the consent form) | `/o/authorize/{partnerSlug}` |
| [Token](#token-endpoint) | `POST` | `/o/token/{partnerSlug}` |
| [UserInfo](#userinfo-endpoint) | `GET` or `POST` | `/o/userinfo/{partnerSlug}` |
| [Revoke token](#revocation-endpoint) | `POST` | `/o/revoke_token/{partnerSlug}` |
| [Introspect token](#introspection-endpoint) | `GET` or `POST` | `/o/introspect/{partnerSlug}` |
| [Discovery document](#discovery-document) | `GET` | `/o/.well-known/openid-configuration/{partnerSlug}` |
| [JWKS](#jwks-signing-keys) | `GET` | `/o/.well-known/jwks.json/{partnerSlug}` |
| [End session](#end-session-logout) | `GET` / `POST` | `/logout/{partnerSlug}` (currently disabled) |

## Authorization endpoint

Starts a sign-in. The member's **browser** is redirected here; do not call it from your server.

`GET {base}/o/authorize/{partnerSlug}`

**Query parameters**

| Name | Required | Description |
|---|---|---|
| `response_type` | Yes | `code` (recommended). The server also advertises hybrid and implicit response types in discovery, but only `code` is recommended and supported for integrations |
| `client_id` | Yes | Your client ID |
| `redirect_uri` | Yes (see note) | Exact match to a registered redirect URI. If you registered exactly one you may omit it, but always send it |
| `scope` | No | Space-separated scopes. If omitted, the client's default scopes apply |
| `state` | Recommended | Opaque value returned unchanged on the redirect |
| `nonce` | Recommended with `openid` | Copied into the ID token |
| `code_challenge` | Optional | PKCE challenge |
| `code_challenge_method` | Optional | `S256` (recommended) or `plain` |
| `prompt` | Optional | `login`: force a fresh sign-in. `none`: never show UI; returns `error=login_required` if the member is not signed in |
| `approval_prompt` | Optional | `auto` (default) or `force` |
| `claims` | Optional | OIDC `claims` request object. Accepted, but all claims are returned regardless (see [Scopes](OAuth2-Tokens-Scopes-And-Claims#scopes)) |
| `ui_locales` | Optional | Accepted and passed through; the pages are not currently translated based on it |

**Behaviour**

1. Request validated. A bad `client_id` or `redirect_uri` shows an error page on EZ Loyalty, with no redirect.
2. Not signed in: the member is redirected to `/index/{partnerSlug}` (the partner login page), then back here.
3. Consent page shown unless skipped (see [Skipping the consent screen](OAuth2-Provider-Guide#skipping-the-consent-screen)). The form is submitted as a `POST` to the same URL; this is part of the EZ Loyalty page and not something your code calls.
4. Redirect to your `redirect_uri`.

**Redirect on success**

```text
{redirect_uri}?code={authorization_code}&state={state}
```

The code is valid for **60 seconds**, single use.

**Redirect on failure** (only when the `redirect_uri` is valid)

```text
{redirect_uri}?error={error}&error_description={text}&state={state}
```

## Token endpoint

Swaps a code or refresh token for tokens. **Server-to-server only.**

`POST {base}/o/token/{partnerSlug}`

`Content-Type: application/x-www-form-urlencoded`. The endpoint does not require a CSRF token or session cookie.

**Authorization Code exchange**

| Name | Required | Description |
|---|---|---|
| `grant_type` | Yes | `authorization_code` |
| `code` | Yes | The code from the redirect |
| `redirect_uri` | Yes | Identical to the one used in the authorization request |
| `client_id` | If not using Basic auth | |
| `client_secret` | Confidential clients, if not using Basic auth | |
| `code_verifier` | If you sent a `code_challenge` | The original PKCE verifier |

**Refresh**

| Name | Required | Description |
|---|---|---|
| `grant_type` | Yes | `refresh_token` |
| `refresh_token` | Yes | The newest refresh token you hold |
| `scope` | No | May only narrow the original scope, never widen it |
| client credentials | As above | |

**Success (`200`)**

```json
{
  "access_token": "uU3Zq...",
  "expires_in": 36000,
  "token_type": "Bearer",
  "scope": "openid profile email",
  "refresh_token": "k9Hs...",
  "id_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

`id_token` is present only when `openid` was granted. The response is sent with `Cache-Control: no-store`.

**Failure** returns a JSON body `{"error": "...", "error_description": "..."}`. See [Errors](#errors).

## UserInfo endpoint

Returns the signed-in member's profile.

`GET {base}/o/userinfo/{partnerSlug}` or `POST` with the same header.

```text
Authorization: Bearer {access_token}
```

- The access token must have been issued with the `openid` scope.
- The response is a JSON object whose fields are listed in [Profile claims reference](OAuth2-Tokens-Scopes-And-Claims#profile-claims-reference).
- Errors: `401` with a `WWW-Authenticate: Bearer ...` header for a missing, expired or revoked token; `403` for a token without the `openid` scope.

## Revocation endpoint

Invalidates an access or refresh token (RFC 7009).

`POST {base}/o/revoke_token/{partnerSlug}`

| Name | Required | Description |
|---|---|---|
| `token` | Yes | The token to revoke |
| `token_type_hint` | No | `access_token` or `refresh_token` |
| `client_id` | Yes | Your client ID |
| `client_secret` | Confidential clients | Your client secret |

Success is `200` with an empty body. Revoking an unknown or already revoked token also returns `200`, by design, so callers cannot probe for valid tokens. Revoking a refresh token revokes the access token it was issued with.

## Introspection endpoint

Lets a **resource server** ask whether a token is still valid (RFC 7662).

`GET {base}/o/introspect/{partnerSlug}?token={token}` or `POST` with body `token={token}`.

**Response (`200`)**

```json
{ "active": true, "scope": "openid profile email", "exp": 1767225600, "client_id": "Xk2...", "username": "jane@example.com" }
```

For an unknown, expired or revoked token the response is `{"active": false}`.

> **Availability.** The endpoint requires the calling client to be allowed the `introspection` scope, which is not part of the public scope list. If you need to introspect tokens, ask EZ Loyalty to enable it for your client. Most integrations do not need it: calling `userinfo` and treating `401` as "not valid" gives the same answer.

## Discovery document

`GET {base}/o/.well-known/openid-configuration/{partnerSlug}`

No authentication. Sent with `Access-Control-Allow-Origin: *`.

Sample (abbreviated):

```json
{
  "issuer": "https://members.myezrewards.com/o/acme",
  "authorization_endpoint": "https://members.myezrewards.com/o/authorize/acme",
  "token_endpoint": "https://members.myezrewards.com/o/token/acme",
  "userinfo_endpoint": "https://members.myezrewards.com/o/userinfo/acme",
  "jwks_uri": "https://members.myezrewards.com/o/.well-known/jwks.json/acme",
  "scopes_supported": ["openid", "read", "write", "profile", "email"],
  "response_types_supported": ["code", "token", "id_token", "id_token token", "code token", "code id_token", "code id_token token"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256", "HS256"],
  "token_endpoint_auth_methods_supported": ["client_secret_post", "client_secret_basic"],
  "code_challenge_methods_supported": ["plain", "S256"],
  "claims_supported": ["sub", "avatar", "given_name", "family_name", "name", "email", "..."]
}
```

> `response_types_supported` and `code_challenge_methods_supported` list everything the server software can do, not what is recommended. Use `code` with `S256`.
>
> The `issuer` in this document and the `iss` inside ID tokens are not identical. See [Issuer (`iss`) value](OAuth2-Tokens-Scopes-And-Claims#issuer-iss-value).

## JWKS (signing keys)

`GET {base}/o/.well-known/jwks.json/{partnerSlug}`

Returns the public keys used to verify **RS256** ID tokens:

```json
{ "keys": [ { "kty": "RSA", "alg": "RS256", "use": "sig", "kid": "...", "n": "...", "e": "AQAB" } ] }
```

Responses are cacheable for one hour (`max-age=3600`) and sent with `Access-Control-Allow-Origin: *`. Use the `kid` in the ID token header to choose the key. If you see an unknown `kid`, re-fetch the document, since keys rotate. HS256 tokens are signed with your `client_secret` and have no entry here.

## End session (logout)

`/logout/{partnerSlug}` is the OIDC RP-Initiated Logout endpoint. It is **not currently enabled** and returns `404`; the discovery document does not contain an `end_session_endpoint`. To sign a member out of your own app, clear your own session and [revoke their tokens](#revocation-endpoint).

## Grant types

What your client may use depends on the **Authorization grant type** chosen when you register it:

| Grant type | Use |
|---|---|
| Authorization code | **Default and recommended.** Server-side and (with PKCE) mobile/SPA apps |
| OpenID hybrid | Rarely needed |
| Implicit | Legacy. Do not use |
| Resource owner password | Available in the software but not intended for partner integrations. Do not use |
| Client credentials | Machine-to-machine, with no member involved. Only if EZ Loyalty registers your client for it |

## Client authentication methods

At the token and revocation endpoints a confidential client proves who it is in one of two ways:

| Method | How | Notes |
|---|---|---|
| `client_secret_basic` | `Authorization: Basic base64(client_id:client_secret)` | Preferred. Base64 the **un-URL-encoded** values joined by `:` |
| `client_secret_post` | `client_id` and `client_secret` as form fields | Accepted for clients that cannot send the header |

Public clients (no secret) send only `client_id` plus a PKCE `code_verifier`.

## CORS, cookies and embedding

- The discovery document, JWKS and the server's CORS policy allow cross-origin requests. Do not rely on this to call the token endpoint from a browser: that exposes your secret. Use your server.
- The sign-in uses the member's **EZ Loyalty session cookie** (set `Secure` and `SameSite=None`, so it works inside an iframe or in-app browser over HTTPS). If the member's browser blocks third-party cookies, or the sign-in runs in an embedded web view that cannot store cookies, the member may be asked to sign in again at the authorization step. Open the authorization URL in a top-level browser window (or the system browser on mobile) wherever possible.
- EZ Loyalty sessions last up to 90 days, so many returning members will not see a sign-in screen.

## Errors

See the full [Error reference](OAuth2-Troubleshooting-And-Security#error-reference) with causes and fixes.
