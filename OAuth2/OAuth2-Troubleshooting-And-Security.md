# OAuth2 Troubleshooting, Security and FAQ

This page covers both roles. Sections say which role they apply to.

## Table of contents

- [Error reference](#error-reference)
- [Common problems and fixes (Provider role)](#common-problems-and-fixes-provider-role)
- [Security checklist](#security-checklist)
- [Frequently asked questions](#frequently-asked-questions)
- [Glossary](#glossary)
- [Getting help](#getting-help)

## Error reference

### Errors returned to your `redirect_uri` (Provider role)

Delivered as query parameters: `?error=...&error_description=...&state=...`

| `error` | Meaning | What to do |
|---|---|---|
| `access_denied` | The member pressed **Cancel** on the consent screen | Not a fault. Return them to your sign-in page with a friendly message |
| `login_required` | You sent `prompt=none` and the member is not signed in | Retry without `prompt=none` |
| `invalid_scope` | You asked for a scope that does not exist or is not allowed | Use only [published scopes](OAuth2-Tokens-Scopes-And-Claims#scopes) |
| `unsupported_response_type` | The `response_type` is not allowed for your client | Use `response_type=code` |
| `invalid_request` | A required parameter is missing, repeated or malformed (for example a bad `code_challenge`) | Check the parameters against the [Endpoint Reference](OAuth2-Provider-Endpoints#authorization-endpoint) |
| `server_error` | A fault on the EZ Loyalty side | Retry; if it persists, contact support with the time and `client_id` |

If the `client_id` or `redirect_uri` is itself wrong the member sees an **error page on the EZ Loyalty site** instead, because EZ Loyalty will not redirect to an address it cannot trust.

### Errors from the token endpoint (Provider role)

JSON body `{"error": "...", "error_description": "..."}`.

| HTTP | `error` | Cause | Fix |
|---|---|---|---|
| 400 | `invalid_grant` | Code already used, older than 60 seconds, issued to a different client, `redirect_uri` differs from the authorization request, wrong or missing `code_verifier`, or an old (already rotated) refresh token | Exchange the code once and quickly; send the identical `redirect_uri`; keep the newest refresh token; or send the member through sign-in again |
| 401 | `invalid_client` | Wrong client ID or secret, or the client authenticated in a way it is not registered for | Check credentials and that you are using test credentials on test and production on production |
| 400 | `invalid_request` | Missing `grant_type`, `code` or other required field; wrong content type | Send `application/x-www-form-urlencoded` with all required fields |
| 400 | `unsupported_grant_type` | Your client is not registered for that grant | Use `authorization_code` or `refresh_token`, or ask EZ Loyalty |
| 400 | `invalid_scope` | You asked for more than was originally granted when refreshing | Omit `scope`, or ask for a subset |

### Errors from `userinfo` (Provider role)

| HTTP | Cause | Fix |
|---|---|---|
| 401 | Missing, wrong, expired or revoked access token | Refresh the token (access tokens last 10 hours) or sign in again |
| 403 | Token does not have the `openid` scope | Request `openid` |
| 405 | Wrong method | Use `GET` or `POST` |

### Errors on EZ Loyalty's side (Client role)

See [Errors members may see](OAuth2-Client-Guide#errors-members-may-see).

## Common problems and fixes (Provider role)

**"I keep getting `invalid_grant`."**
Check, in order: (1) are you using the code more than once (browsers and libraries sometimes call the callback twice, for example a prefetch or a double refresh)? (2) Is more than 60 seconds passing between receiving the code and exchanging it? (3) Is `redirect_uri` byte-for-byte identical to the one in the authorization request, including `https`, case and trailing slash? (4) If you use PKCE, is the `code_verifier` the one that produced the challenge?

**"The redirect goes to an EZ Loyalty error page."**
Almost always the `redirect_uri` is not registered exactly as sent, or the `client_id` is wrong (or belongs to the other environment: a test application does not exist on production, and vice versa). Open your application at `{base}/o/applications/` and compare it with what you send.

**"The member has to sign in every time."**
The sign-in uses the member's EZ Loyalty browser session. If the browser blocks cookies for EZ Loyalty (typical in embedded web views, privacy modes, or when the sign-in runs in an iframe), the session cannot be kept. Open the authorization URL in a full browser window, or the system browser from a mobile app.

**"Stuck in a loop between my site and EZ Loyalty."**
Your site is not keeping its own session after the callback, usually because your session cookie is blocked (wrong `SameSite` or `Secure` setting on your callback cookie) or you are checking `state` against a value you did not store.

**"My OIDC library rejects the ID token with an issuer error."**
See [Issuer value](OAuth2-Tokens-Scopes-And-Claims#issuer-iss-value).

**"`email` is missing."**
The member is an anonymous member (check the `anonymous_members` claim). Use `sub`.

**"`userinfo` returns `401` straight after the token exchange."**
You are probably using the ID token, or a different token, as the bearer. Use the **`access_token`**.

**"The profile has fields I do not expect."**
Fields are added over time, and the profile is not limited by scope. Ignore unknown fields.

**"I need to find out why a sign-in failed."**
Send EZ Loyalty support the **approximate time (with time zone)**, your `client_id`, the partner slug and the error shown. Do not send secrets, codes or tokens.

## Security checklist

### Both roles

- [ ] **Everything over HTTPS.** Never register or use `http://` redirect or callback URLs, except `localhost` during local development with a test client
- [ ] **Secrets stay on the server.** Keep `client_secret` in a secrets manager or environment variable, not in code, front-end bundles, mobile apps, logs, tickets or chat. Rotate it immediately if exposed (see [How do I rotate a secret?](#frequently-asked-questions))
- [ ] **Register exact redirect URIs.** No wildcards and no open redirects on your own site
- [ ] **Use and verify `state`** (random, unguessable, single use, tied to the browser session that started the sign-in)

### Provider role (you consume EZ Loyalty sign-in)

- [ ] **Use PKCE** (`S256`) for mobile and single-page apps, and consider it for server apps too
- [ ] **Never use the implicit flow**, and never put tokens in URLs you log
- [ ] **Validate ID tokens fully:** signature, `alg`, `iss`, `aud`, `exp`, `nonce`
- [ ] **Key members on `sub`**, not `email`
- [ ] **Do not store the `key` claim** (a member credential) unless EZ Loyalty has told you to
- [ ] **Store only the profile data you need.** Members' personal data is subject to privacy law (GDPR and similar). Delete what you no longer need
- [ ] **Save tokens securely** (server-side session or encrypted store). Never in `localStorage` for refresh tokens
- [ ] **Revoke tokens on sign-out**
- [ ] **Request the minimum scopes** you need and be honest with the member on the consent screen

### Client role (EZ Loyalty signs in through your server)

- [ ] **Treat a successful sign-in as authority.** EZ Loyalty marks the member Active and updates their level; only let people authenticate whom you want to have an active membership
- [ ] **Return a verified, stable email** for each member and never reuse one for a different person
- [ ] **Use multi-factor and your normal protections** on your identity server; EZ Loyalty relies on them
- [ ] **Create a dedicated client** for EZ Loyalty, so you can rotate or disable it without affecting other apps

### What EZ Loyalty does for you

| Protection | Detail |
|---|---|
| Single-use, short-lived codes | Authorization codes live 60 seconds and are used once |
| Exact redirect URI matching | Codes are only sent to registered addresses |
| CSRF protection with `state` | Enforced when EZ Loyalty is the client; supported when it is the provider |
| Secrets stored hashed (default) | Unless you untick **Hash client secret** when registering, your client secret is not stored in readable form |
| Rotating refresh tokens | A leaked old refresh token stops working once the newest one is used |
| Signed ID tokens | RS256 with published keys, or HS256 with your client secret |
| Secure cookies | Session cookies are `Secure`, and HSTS is enabled |

## Frequently asked questions

**Which flow should I use?**
Authorization Code, with PKCE where you can. It is the only flow we recommend.

**Is "master / slave" an official term?**
No. It is internal shorthand. "Master" = EZ Loyalty is the **Identity Provider**. "Slave" = EZ Loyalty is the **Client**. See the [overview](oauth2-home#the-two-roles-we-support).

**Can one partner use both roles?**
Yes. For example you might let members sign in to EZ Loyalty through your identity server (Client role) **and** use EZ Loyalty sign-in on your own app (Provider role). The two are configured separately.

**Do I need an API key for this?**
No. OAuth2 uses a `client_id` and `client_secret`. The [Admin](Authorisation-v2), [Points](Authentication-API-Documentation) and [Reporting](Reporting-Api-Authentication) APIs use partner **API keys** and short-lived Bearer tokens; those are separate and the OAuth2 access token is **not** accepted by them.

**Can I use the OAuth2 access token to call the Points API?**
No. The access token from this section is only for reading the member's profile at `userinfo`.

**How long do members stay signed in?**
The EZ Loyalty member session lasts up to 90 days. Access tokens last 10 hours. Refresh tokens do not expire on a timer. The lifetime of *your* app's session is up to you.

**Why is the partner slug in the URL?**
So the member sees the right partner branding and login page. Always use your own slug.

**Can members sign in without an email address?**
Yes for partners using anonymous members: use `sub` and expect no `email`.

**Does signing out of my app sign the member out of EZ Loyalty?**
No. Single logout is not enabled. Revoke tokens and clear your own session.

**Can I use a custom domain?**
EZ Loyalty can serve a partner's member site from its own domain. If your partner uses one, you will be given the exact base URL (and callback host for the Client role).

**What happens if I change my redirect URI?**
Edit your application at `{base}/o/applications/` and add the new one before you deploy. Keep the old one listed until the change is live.

**How do I rotate a secret?**
Register a second application at `{base}/o/applications/`, deploy its credentials, then delete the old application.

**What about test data?**
Test and production are separate: separate clients, secrets, members and sign-in pages.

## Glossary

| Term | Meaning |
|---|---|
| **Access token** | Short-lived credential used to read the member's profile |
| **Authorization code** | One-time, 60-second code swapped for tokens |
| **Authorization Code flow** | The standard browser sign-in flow described in this section |
| **Bearer token** | A token sent as `Authorization: Bearer ...`; whoever holds it can use it |
| **Claim** | One piece of information about the member (name, email, level...) |
| **Client** | An application registered with an identity provider to sign members in |
| **Client ID / secret** | The identifier and password of a client |
| **Confidential / public client** | Can / cannot keep a secret. Servers are confidential; mobile and browser apps are public |
| **Consent screen** | The page where the member approves what a client may read |
| **Discovery document** | A JSON file listing a provider's endpoints and capabilities |
| **ID token** | Signed JWT stating who the member is |
| **Identity Provider (IdP)** | The system that holds the member's login |
| **JWKS** | JSON Web Key Set: the public keys used to verify signed tokens |
| **JWT** | JSON Web Token: a signed, Base64URL-encoded token |
| **Nonce** | Random value tying an ID token to the request that caused it |
| **OIDC** | OpenID Connect, an identity layer on top of OAuth2 |
| **PKCE** | Proof Key for Code Exchange; protects the code in transit |
| **Redirect URI** | Registered address that receives the code |
| **Refresh token** | Long-lived credential used to get new access tokens |
| **Relying Party (RP)** | OIDC term for a client |
| **Scope** | A category of information a client asks for |
| **State** | Random value checked on return to prevent CSRF |
| **`sub`** | "Subject": the member's unique ID |

## Getting help

When you contact EZ Loyalty about an OAuth2 problem, include:

1. Which role (EZ Loyalty as Identity Provider or as Client) and which environment (test or production).
2. Your partner slug and `client_id`. **Never** the secret, a code or a token.
3. The approximate time of the failure with time zone.
4. The exact error shown (a screenshot of the browser address bar helps if the error is in the URL).
5. What you expected to happen.

Return to the [OAuth2 overview](oauth2-home).
