# OAuth2 Provider Guide: "Sign in with EZ Loyalty"

In this guide **EZ Loyalty is the Identity Provider** (also called the Authorization Server). Your website or app is the **client**. Members sign in on the EZ Loyalty member site, approve your access, and you receive their profile.

For exact URLs and parameters see the [Provider Endpoint Reference](OAuth2-Provider-Endpoints). For the fields you receive see [Tokens, Scopes and Claims](OAuth2-Tokens-Scopes-And-Claims). New to OAuth2? Read [OAuth2 in plain English](oauth2-home#oauth2-in-plain-english) first.

## Table of contents

- [What you get](#what-you-get)
- [Before you start](#before-you-start)
- [How the flow works](#how-the-flow-works)
- [Step 1: send the member to EZ Loyalty](#step-1-send-the-member-to-ez-loyalty)
- [Step 2: the member signs in and approves](#step-2-the-member-signs-in-and-approves)
- [Step 3: receive the code](#step-3-receive-the-code)
- [Step 4: exchange the code for tokens](#step-4-exchange-the-code-for-tokens)
- [Step 5: read the member's profile](#step-5-read-the-members-profile)
- [Step 6: keep the member signed in (refresh)](#step-6-keep-the-member-signed-in-refresh)
- [Step 7: sign out and revoke](#step-7-sign-out-and-revoke)
- [Using PKCE](#using-pkce)
- [Using OpenID Connect discovery](#using-openid-connect-discovery)
- [Skipping the consent screen](#skipping-the-consent-screen)
- [Anonymous members](#anonymous-members)
- [Checklist before go-live](#checklist-before-go-live)

## What you get

After a member signs in and approves, your server receives:

- an **access token** (valid for 10 hours),
- a **refresh token** (to get new access tokens without another sign-in),
- an **ID token** (a signed statement of who the member is), when you requested the `openid` scope,
- and can call **userinfo** to read the member's profile: name, email, level, country and more.

You never see the member's password or verification code.

## Before you start

You need:

| Item | Example | Notes |
|---|---|---|
| Partner slug | `acme` | Supplied by EZ Loyalty. Goes in the URL of every OAuth2 endpoint |
| Client ID | `Xk2...` | Public identifier of your app, created when you [register your application](#registering-your-application) |
| Client secret | A long random string | Created at the same time. Secret. Server-side only. Never put it in a web page, mobile app or public repository |
| Registered redirect URI(s) | `https://app.example.com/auth/callback` | The `redirect_uri` you send must match one of these **exactly** (scheme, host, path, case) |
| Base URL | Production `https://members.myezrewards.com`; test `https://members.test.myezrewards.com` | Register a separate application in each |

### Registering your application

You create your own OAuth2 credentials on the member site. First EZ Loyalty must have set up a member-site account for you; ask your account manager if you do not have one.

1. Sign in to the member site and open **`{base}/o/applications/`**: [test](https://members.test.myezrewards.com/o/applications/) or [production](https://members.myezrewards.com/o/applications/). This lists your registered applications.
2. Choose **New Application** (`/o/applications/register/`) and fill in the form:

| Field | What to enter |
|---|---|
| **Name** | The name members will see on the consent screen ("Authorize *Name*?"). Use your app's recognisable name |
| **Client id** | Generated for you. Leave as is |
| **Client secret** | Generated for you. **Copy it before you save.** What happens next depends on the **Hash client secret** option below |
| **Hash client secret** | **Ticked (default, recommended):** the secret is stored hashed and **cannot be shown again**. If you lose it, register a new application. **Unticked:** the secret is stored as plain text and stays visible on your application's detail page. Choose this only if you need to look the secret up later, and remember anyone who can sign in to your account can then read it |
| **Client type** | **Confidential** for a server-side app that can keep a secret. **Public** for a mobile or single-page app, which must then use [PKCE](#using-pkce) |
| **Authorization grant type** | **Authorization code** (recommended). See [Grant types](OAuth2-Provider-Endpoints#grant-types) |
| **Redirect uris** | One or more addresses on your site that receive the `code`, separated by spaces or new lines. Must be `https` and are matched exactly |
| **Post logout redirect uris** | Not used today (single logout is not enabled). Leave blank |
| **Allowed origins** | Only for browser-based (single-page) apps calling the token endpoint with CORS. Leave blank for server-side apps |
| **Algorithm** | ID token signing: **RS256** (recommended) or HS256. **The default is "No OIDC support"; leave it there and you will not receive an ID token.** Choose RS256 or HS256 if you use the `openid` scope. **HS256 signs with the secret exactly as stored, so it only works usefully if you also untick Hash client secret**; with a hashed secret the signing key is the hash, which you do not have. Prefer RS256. See [The ID token](OAuth2-Tokens-Scopes-And-Claims#the-id-token) |

3. Save, then keep your client ID and secret safe (secrets manager or environment variable, never source control). Each application belongs to the account that created it, and you only see your own in the list.

To change a redirect URI later, open the application from the list and use **Edit**. To retire credentials, use **Delete**. To rotate a secret, register a second application, switch your app over, then delete the old one.

The "trusted application" setting that skips the consent screen is **not** on this form; it can only be set by EZ Loyalty.

In the examples below, `{base}` is the member-site base URL and `{partnerSlug}` is your slug.

## How the flow works

```text
 Member            Your server                    EZ Loyalty ({base})
   |                    |                                  |
   | 1. click Sign in   |                                  |
   |------------------->|                                  |
   |  302 to GET /o/authorize/{partnerSlug}?...            |
   |<-------------------|                                  |
   |------------------------------------------------------>|
   |                    |      not signed in? ->           |
   |                    |      EZ Loyalty login page       |
   |                    |      (email + verification code) |
   |                    |      then consent screen         |
   |  302 to your redirect_uri?code=...&state=...          |
   |<------------------------------------------------------|
   |------------------->|                                  |
   |                    | 2. POST /o/token/{partnerSlug}   |
   |                    |    (code + client credentials)-->|
   |                    |<-- access_token, refresh_token,  |
   |                    |    id_token                      |
   |                    | 3. GET /o/userinfo/{partnerSlug} |
   |                    |    (Bearer access_token) ------->|
   |                    |<-- member profile (JSON)         |
   |<-- signed in ------|                                  |
```

## Step 1: send the member to EZ Loyalty

Redirect the member's browser (HTTP `302`, or a link) to the **authorization endpoint**:

```text
GET {base}/o/authorize/{partnerSlug}
    ?response_type=code
    &client_id={client_id}
    &redirect_uri={url-encoded redirect_uri}
    &scope=openid%20profile%20email
    &state={random-value}
    &nonce={random-value}
```

| Parameter | Required | Description |
|---|---|---|
| `response_type` | Yes | Use `code`. This is the Authorization Code flow, which is the one you should use |
| `client_id` | Yes | Your client ID |
| `redirect_uri` | Yes | Must exactly match a registered redirect URI |
| `scope` | Recommended | Space-separated list. See [Scopes](OAuth2-Tokens-Scopes-And-Claims#scopes). Include `openid` if you want an ID token and to call `userinfo` |
| `state` | Strongly recommended | A random, unguessable value you create and remember for this sign-in (for example in the member's session on your site). It is returned to you unchanged. **Check it matches** when the member comes back; this prevents cross-site request forgery |
| `nonce` | Recommended with `openid` | A random value that will be copied into the ID token. Check it matches to prevent token replay |
| `code_challenge`, `code_challenge_method` | Optional | PKCE. See [Using PKCE](#using-pkce) |
| `prompt` | Optional | `login` forces the member to sign in again. `none` never shows a screen: you get `error=login_required` if they are not already signed in |
| `approval_prompt` | Optional | `force` always shows the consent screen. The default is `auto` (see [Step 2](#step-2-the-member-signs-in-and-approves)) |

Build the URL with a proper URL-encoding library; do not concatenate strings by hand.

## Step 2: the member signs in and approves

This step is handled entirely by EZ Loyalty. Your code does nothing during it.

1. **Sign in.** If the member does not have an active EZ Loyalty session, they are sent to the partner's EZ Loyalty login page (`/index/{partnerSlug}`), where they sign in with their email address and a verification code. They are then returned to the authorization URL automatically.
2. **Consent.** The member sees a page branded with the partner's logo and colours that says "Authorize *your app name*?" and lists the permissions you asked for (see [Scopes](OAuth2-Tokens-Scopes-And-Claims#scopes)). They choose **Authorize** or **Cancel**.

The consent screen is skipped when:

- your client is registered as **trusted** (`skip_authorization`), usually only for EZ Loyalty's own applications, or
- `approval_prompt` is `auto` (the default) **and** the member has already approved your client for at least the scopes you are now asking for, and that earlier access token has not expired.

Only members whose EZ Loyalty account is active can sign in.

## Step 3: receive the code

EZ Loyalty redirects the member's browser to your `redirect_uri`.

**Success:**

```text
https://app.example.com/auth/callback?code=Yp3n...&state=abc123
```

**The member pressed Cancel, or something went wrong:**

```text
https://app.example.com/auth/callback?error=access_denied&state=abc123
```

On every return:

1. If `error` is present, stop and show a friendly message. See the [error table](OAuth2-Troubleshooting-And-Security#error-reference).
2. Check that `state` equals the value you stored in Step 1. If not, reject the request.
3. Take the `code`.

**The code is valid for 60 seconds and can be used once.** Exchange it immediately.

If the `client_id` or `redirect_uri` is invalid, EZ Loyalty does **not** redirect (it cannot trust the address); the member sees an error page on EZ Loyalty instead.

## Step 4: exchange the code for tokens

From your **server** (never the browser), make a `POST` to the token endpoint.

```text
POST {base}/o/token/{partnerSlug}
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)

grant_type=authorization_code
&code={code}
&redirect_uri={same redirect_uri as in Step 1}
```

Instead of the `Authorization: Basic` header you may send `client_id` and `client_secret` in the form body. The header is preferred. Public clients using PKCE send `client_id` and `code_verifier` instead of a secret.

**Response (`200 OK`):**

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

| Field | Description |
|---|---|
| `access_token` | Send as `Authorization: Bearer ...` to `userinfo`. Valid for `expires_in` seconds (36000 = 10 hours) |
| `token_type` | Always `Bearer` |
| `scope` | The scopes that were actually granted |
| `refresh_token` | Use to get a new access token. See [Step 6](#step-6-keep-the-member-signed-in-refresh) |
| `id_token` | A signed JWT (only if `openid` was granted). Verify it before trusting it. See [The ID token](OAuth2-Tokens-Scopes-And-Claims#the-id-token) |

Common failure: `400 {"error":"invalid_grant"}`. The code was already used, expired (over 60 seconds), or the `redirect_uri` differs from Step 1. `401 {"error":"invalid_client"}` means the client ID or secret is wrong.

## Step 5: read the member's profile

```text
GET {base}/o/userinfo/{partnerSlug}
Authorization: Bearer {access_token}
```

Response (`200 OK`), abbreviated:

```json
{
  "sub": "48213",
  "email": "jane@example.com",
  "given_name": "Jane",
  "family_name": "Smith",
  "name": "Jane Smith",
  "level": "Gold",
  "status": "Active",
  "country_id": "GB",
  "country_name": "United Kingdom",
  "slug": "acme"
}
```

`sub` ("subject") is the member's unique, permanent identifier. **Use `sub` as the key for the member in your own database, not their email address**, because email addresses can change. The full list of fields is in [Tokens, Scopes and Claims](OAuth2-Tokens-Scopes-And-Claims#profile-claims-reference).

Your app can now create its own session for the member.

## Step 6: keep the member signed in (refresh)

Access tokens last 10 hours. When one expires (or `userinfo` returns `401`), get a new one with the refresh token instead of asking the member to sign in again:

```text
POST {base}/o/token/{partnerSlug}
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)

grant_type=refresh_token
&refresh_token={refresh_token}
```

The response has the same shape as Step 4. **Refresh tokens rotate**: each successful refresh returns a **new** `refresh_token` and the old one stops working. Always save the newest one. If you reuse an old refresh token you will get `invalid_grant` and the member must sign in again.

Refresh tokens have no fixed expiry, but they stop working once they have been used (rotation) or revoked.

## Step 7: sign out and revoke

When a member signs out of **your** app, revoke their tokens so they cannot be reused:

```text
POST {base}/o/revoke_token/{partnerSlug}
Content-Type: application/x-www-form-urlencoded

token={refresh_token or access_token}
&token_type_hint=refresh_token
&client_id={client_id}
&client_secret={client_secret}
```

A successful revoke returns `200` with an empty body. Revoking a refresh token also invalidates its access token.

Signing out of your app does **not** sign the member out of the EZ Loyalty member site. The OpenID Connect "end session" (single logout) endpoint is **not enabled**.

## Using PKCE

PKCE ("pixie", Proof Key for Code Exchange) protects the code if it is intercepted. It is **optional** at EZ Loyalty, but **strongly recommended** for public clients (mobile apps, single-page apps) and a good idea for everyone.

1. Create a random string 43-128 characters long (the **code verifier**).
2. Compute `code_challenge = BASE64URL(SHA256(code_verifier))` (no `=` padding). This is the `S256` method. A `plain` method also exists but is weaker and should not be used.
3. Add `code_challenge=...&code_challenge_method=S256` to the Step 1 URL.
4. Add `code_verifier=...` (the original string) to the Step 4 token request.

If you send a `code_challenge` and then omit or mismatch the `code_verifier`, the token request fails with `invalid_grant`. A runnable example is in [Code Examples](OAuth2-Code-Examples#pkce-code-verifier-and-challenge).

## Using OpenID Connect discovery

Many OAuth2/OIDC libraries can configure themselves from a **discovery document**:

```text
GET {base}/o/.well-known/openid-configuration/{partnerSlug}
```

It returns the endpoint URLs, supported scopes, signing algorithms and claims. Point your library at it instead of copying URLs by hand. Details and a sample response are in the [Endpoint Reference](OAuth2-Provider-Endpoints#discovery-document).

> **Check the issuer when validating ID tokens.** Read [Issuer (`iss`) value](OAuth2-Tokens-Scopes-And-Claims#issuer-iss-value) before enabling strict issuer checking in a library.

## Skipping the consent screen

Members normally see the consent page the first time. It is skipped on later sign-ins while their previous access token is still valid and covers the requested scopes (`approval_prompt=auto`). First-party EZ Loyalty applications can be registered to skip consent entirely. If you believe your client qualifies as a trusted first-party application, ask EZ Loyalty; the setting is made on the client registration, not in your request.

## Anonymous members

Some partners run **anonymous members**, who have no real email address. For these partners:

- the `anonymous_members` claim is `true`,
- the `email` claim is **omitted** (EZ Loyalty only returns `email` when it is a genuine, valid address),
- use `sub` to identify the member.

Never assume `email` is present. Code defensively.

## Checklist before go-live

- [ ] You use `https` everywhere, including the redirect URI
- [ ] `client_secret` is only on your server and not in source control
- [ ] You generate and check `state` on every sign-in
- [ ] You exchange the code within 60 seconds and only once
- [ ] You key members on `sub`, not `email`
- [ ] You handle a missing `email` claim
- [ ] You verify the ID token signature, `aud`, `exp` and `nonce` (if you rely on it)
- [ ] You save the newest `refresh_token` after every refresh
- [ ] You handle `error=access_denied` (member pressed Cancel) gracefully
- [ ] You have tested the whole flow on the **test** environment with a test member
- [ ] You have your **production** client ID, secret and redirect URI from EZ Loyalty

See [Troubleshooting and Security](OAuth2-Troubleshooting-And-Security) for a fuller security checklist.
