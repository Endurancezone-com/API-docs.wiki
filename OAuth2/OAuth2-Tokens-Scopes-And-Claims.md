# OAuth2 Tokens, Scopes and Claims

This page describes what EZ Loyalty issues when it acts as the **Identity Provider**: the tokens, how long they last, the scopes you can request and every profile field you receive. See the [Provider Guide](OAuth2-Provider-Guide) for the flow itself.

## Table of contents

- [Tokens at a glance](#tokens-at-a-glance)
- [Lifetimes](#lifetimes)
- [Scopes](#scopes)
- [Profile claims reference](#profile-claims-reference)
- [The ID token](#the-id-token)
- [Issuer (`iss`) value](#issuer-iss-value)
- [Verifying an ID token](#verifying-an-id-token)
- [Member levels and statuses](#member-levels-and-statuses)

## Tokens at a glance

| Token | Format | Purpose | Where to send it |
|---|---|---|---|
| Authorization code | Opaque | One-time proof the member approved you | Token endpoint (once) |
| Access token | Opaque string (not a JWT) | Read the member's profile | `userinfo`, as `Authorization: Bearer` |
| Refresh token | Opaque string | Get a new access token | Token endpoint |
| ID token | Signed JWT | Signed statement of who the member is and when they signed in | You validate it yourself; never send it to an API |

**Treat the access token as an opaque string.** Do not decode it or depend on its length or format.

## Lifetimes

| Item | Lifetime | Notes |
|---|---|---|
| Authorization code | 60 seconds | Single use |
| Access token | 10 hours (36000 s) | `expires_in` in the token response tells you exactly |
| ID token | 10 hours | See `exp` inside the token |
| Refresh token | No fixed expiry | **Rotates**: each refresh returns a new one and invalidates the old one |
| EZ Loyalty member session | Up to 90 days | This is the browser session used at the sign-in step, not an OAuth2 token |

Refresh a little before expiry, or treat a `401` from `userinfo` as the signal to refresh. If refresh fails with `invalid_grant`, send the member through sign-in again.

## Scopes

Request scopes as a space-separated list in the `scope` parameter. The member sees a plain-English line for each one on the consent screen.

| Scope | Consent screen wording | Purpose |
|---|---|---|
| `openid` | "Share your login details with *your app*" | **Required for OpenID Connect.** Gives you an ID token and permission to call `userinfo` |
| `profile` | "Read your profile and share them with *your app*" | Name, avatar, country, gender, birth year, level |
| `email` | "Read your email address and share them with *your app*" | Email address |
| `read` | "Read your user details and share them with *your app*" | General read access |
| `write` | "Write scope" | General write access (no member-writable APIs are currently exposed through OAuth2) |

A typical sign-in asks for: `openid profile email`.

> **Important: scopes do not currently limit which fields you receive.** EZ Loyalty returns the full set of profile claims shown below to any client holding a valid access token with the `openid` scope, whatever other scopes were requested. Do not rely on omitting `email` from `scope` to avoid receiving the email address. Request only what you genuinely need so the consent screen is honest with the member, and **only store what you need**.

## Profile claims reference

These fields appear in the `userinfo` response and are also placed in the ID token.

| Claim | Type | Description | Notes |
|---|---|---|---|
| `sub` | string | The member's unique identifier | **Use this as your key.** Permanent, never reused |
| `id` | integer | EZ Loyalty's numeric member ID | Same member as `sub` |
| `email` | string | The member's email address | **Only present when it is a valid email.** Absent for anonymous members |
| `given_name` | string | First name | |
| `family_name` | string | Last name | |
| `name` | string | First and last name joined with a space | |
| `avatar` | string | Path or URL of the member's picture | If the member has none, a default image path (`/static/images/default-avatar.svg`) is returned. It is relative to the member site; prefix it with the base URL to display it |
| `gender` | string | Gender | Empty string if "Not Provided" |
| `birthyear` | integer or null | Year of birth | |
| `country_id` | integer or string | EZ Loyalty's internal identifier for the member's country | Not an ISO code. Use `country_name` for display. Empty string if no country is set |
| `country_name` | string | Country name | Empty string if no country is set |
| `level` | string | The member's EZ Loyalty level (for example `Basic`, `Gold`) | See [Member levels](#member-levels-and-statuses) |
| `status` | string | Membership status | Only active members can sign in |
| `slug` | string | The member's partner slug | |
| `anonymous_members` | boolean | `true` if the partner uses anonymous members | When `true`, `email` is omitted |
| `new_email` | string | An email change the member has requested in the last 24 hours | Empty string otherwise |
| `change_email_pending` | boolean | Intended to flag an outstanding email change | **Currently always `false`.** Do not rely on it |
| `key` | string | The member's EZ Loyalty member key | **Sensitive.** See the warning below |

> **`key` is a secret.** It is an internal EZ Loyalty credential for the member. Do not log it, display it, send it to a browser or store it unless EZ Loyalty has told you that you need it. If you do not need it, discard it as soon as you receive the response.

**Example response**

```json
{
  "sub": "48213",
  "id": 48213,
  "email": "jane@example.com",
  "given_name": "Jane",
  "family_name": "Smith",
  "name": "Jane Smith",
  "avatar": "/static/images/default-avatar.svg",
  "gender": "",
  "birthyear": 1988,
  "country_id": 77,
  "country_name": "United Kingdom",
  "level": "Gold",
  "status": "Active",
  "slug": "acme",
  "anonymous_members": false,
  "new_email": "",
  "change_email_pending": false,
  "key": "(secret - member key)"
}
```

New fields may be added over time. **Ignore fields you do not recognise** rather than failing.

## The ID token

When `openid` is granted, the token response contains an `id_token`: a **JSON Web Token (JWT)**, three Base64URL parts separated by dots (`header.payload.signature`).

Typical payload (profile claims as above are also included):

```json
{
  "iss": "https://members.myezrewards.com/o",
  "sub": "48213",
  "aud": "Xk2...your client id...",
  "iat": 1767190000,
  "exp": 1767226000,
  "auth_time": 1767189990,
  "nonce": "the-nonce-you-sent",
  "at_hash": "..."
}
```

| Claim | Meaning |
|---|---|
| `iss` | Who issued the token. See [Issuer value](#issuer-iss-value) |
| `sub` | The member |
| `aud` | Your client ID. Reject tokens where this is not you |
| `iat` / `exp` | Issued at / expires (seconds since 1970-01-01 UTC) |
| `auth_time` | When the member last signed in to EZ Loyalty. For a member who has never signed in the server uses the current time |
| `nonce` | Copy of your `nonce` request parameter |
| `at_hash` | Hash of the access token, for binding the two together |

**Signing:** each client is registered for **RS256** (asymmetric; verify with the public keys at [JWKS](OAuth2-Provider-Endpoints#jwks-signing-keys)) or **HS256** (symmetric; verify with your `client_secret`, which requires the application to have been registered with **Hash client secret** unticked; see [Registering your application](OAuth2-Provider-Guide#registering-your-application)). RS256 is recommended because you never need to share a secret to verify tokens. An application left on the default "No OIDC support" algorithm receives no ID token. The algorithm is in the token header's `alg` field. **Always check the algorithm is the one you expect.** Never accept `none`.

### Issuer (`iss`) value

The `iss` inside ID tokens and the `issuer` in the discovery document currently differ:

| Where | Value | Example |
|---|---|---|
| ID token `iss` | Member-site base URL plus `/o` | `https://members.myezrewards.com/o` |
| Discovery document `issuer` | The same plus `/{partnerSlug}` | `https://members.myezrewards.com/o/acme` |

Some OIDC libraries compare the two automatically and will reject the token. If yours does, either **configure the expected issuer manually** as `{base}/o`, or disable the automatic discovery-issuer comparison for this provider while still checking signature, `aud`, `exp` and `nonce`. Test this on the test environment. If your library cannot be made to work, contact EZ Loyalty.

### Verifying an ID token

You should only trust an ID token after checking **all** of these (any OIDC/JWT library does this for you if configured correctly):

1. The signature is valid, using the key identified by `kid` (RS256) or your client secret (HS256).
2. The `alg` is the algorithm you registered.
3. `iss` is the expected issuer.
4. `aud` equals your client ID.
5. `exp` is in the future (allow a few seconds of clock difference).
6. `nonce` equals the value you sent in the authorization request.

In many integrations you can skip ID token handling and call `userinfo` over TLS instead; the data is the same.

## Member levels and statuses

- **`level`** is the member's EZ Loyalty level for the partner (see [Lookup User Levels](Lookup-User-Levels) in the Admin API for how levels are defined). The values are partner-specific: do not hard-code a list, and handle values you have not seen before.
- **`status`** is the membership status. Members whose status is not `Active` cannot sign in to EZ Loyalty and therefore cannot complete an authorization.
