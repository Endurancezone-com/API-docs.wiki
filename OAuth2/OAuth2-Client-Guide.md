# OAuth2 Client Guide: signing members in through your identity server

In this guide **EZ Loyalty is the OAuth2 client** (the "slave", or Relying Party). **You** run the identity server that knows your members, such as Okta, Azure AD / Entra ID, Auth0, Keycloak, Ping, or your own OAuth2 server. When a member opens their rewards site, EZ Loyalty sends them to **your** login, and when they come back signed in, EZ Loyalty creates or updates their membership and signs them in automatically.

If instead you want to sign members in to **your** site using their EZ Loyalty account, see the [Provider Guide](OAuth2-Provider-Guide).

## Table of contents

- [What members experience](#what-members-experience)
- [What we need from you](#what-we-need-from-you)
- [What your identity server must provide](#what-your-identity-server-must-provide)
- [The flow step by step](#the-flow-step-by-step)
- [How members are created and updated](#how-members-are-created-and-updated)
- [Mapping your levels to EZ Loyalty levels](#mapping-your-levels-to-ez-loyalty-levels)
- [Endpoints on the EZ Loyalty side](#endpoints-on-the-ez-loyalty-side)
- [Logging out](#logging-out)
- [Errors members may see](#errors-members-may-see)
- [Behaviours to be aware of](#behaviours-to-be-aware-of)
- [Testing your setup](#testing-your-setup)
- [Checklist](#checklist)

## What members experience

1. The member opens their rewards site, for example `https://members.myezrewards.com/p/acme`.
2. They are not signed in, so they are redirected straight to **your** login page. They never see an EZ Loyalty login screen or need an EZ Loyalty password or code.
3. They sign in with their usual credentials (and your multi-factor, if you use it).
4. Your server redirects them back to EZ Loyalty. A moment later they are on their rewards home page, signed in.

If they are already signed in with your identity server, step 3 is usually invisible to them and the whole sequence takes a second or two.

## What we need from you

EZ Loyalty configures this for each partner. Send the following to your EZ Loyalty contact:

| Item | Example | Notes |
|---|---|---|
| Authorization endpoint URL | `https://login.example.com/oauth2/authorize` | Where we send the member's browser |
| Token endpoint URL | `https://login.example.com/oauth2/token` | Where we swap the code for tokens (server to server) |
| UserInfo endpoint URL | `https://login.example.com/oauth2/userinfo` | Where we read the member's profile (server to server) |
| Client ID | `ez-loyalty-acme` | You create a client/application for EZ Loyalty and give us its ID |
| Client secret | | Create a **confidential** client. Send it through a secure channel, never email |
| Scopes | `openid, profile, email` | The scopes we should request. Default if none are given: `openid`, `profile`, `email` |

**What you need to do on your side:** register EZ Loyalty as an application/client and add this as an allowed **redirect URI** (callback URL):

```text
https://{member-site-domain}/oauth/callback/{partnerSlug}
```

For example `https://members.myezrewards.com/oauth/callback/acme` (production) or `https://members.test.myezrewards.com/oauth/callback/acme` (test). Register both if you have a separate identity-server client for each. EZ Loyalty will tell you the exact `{member-site-domain}` for your programme. It is the partner's configured member-site domain, and it is always `https`. Register the URI **exactly**, with no trailing slash.

Choose the **Authorization Code** grant for the client. Implicit, password and client-credentials grants are not used.

Once configured, EZ Loyalty turns on **"use OAuth client for login"** for your partner. Until that switch is on, members continue to use the standard EZ Loyalty login.

## What your identity server must provide

### Standard endpoints

An OAuth2 authorization endpoint, a token endpoint and a `userinfo` endpoint that accepts `Authorization: Bearer {access_token}` and returns JSON. OpenID Connect providers all offer these.

### Client authentication

EZ Loyalty authenticates to your token endpoint with its client ID and client secret using the standard library defaults: usually HTTP Basic, with the client ID also in the request body. Standard providers accept this. If yours accepts only one specific method, tell us.

### Required profile fields

The `userinfo` response **must** contain:

| Field | Required | Used for |
|---|---|---|
| `sub` (or `id`) | **Yes** | The member's unique ID at your server |
| `email` | **Yes** | The member's EZ Loyalty username and contact email. **Unique per member** |

If either is missing, the sign-in fails with "Insufficient user info for provisioning" and the member sees an error. Make sure the `email` scope is requested and the member's email is verified at your end.

### Optional profile fields

| Field(s) | Used for |
|---|---|
| `given_name` or `first_name` | First name |
| `family_name` or `last_name` | Last name |
| `level` | The member's level in your programme. Mapped to an EZ Loyalty level (see [Mapping levels](#mapping-your-levels-to-ez-loyalty-levels)) |
| `picture` | Avatar image URL |
| `name` | Read but not used (we use first and last name) |
| `country` or `locale` | Read but not currently used to set the member's country |

If your server uses different claim names, ask us. Mappings can be adapted.

## The flow step by step

```text
 Member            EZ Loyalty                      Your identity server
   |                    |                                  |
   | 1. open /p/{slug}  |                                  |
   |------------------->|                                  |
   |   not signed in, partner uses OAuth sign-in           |
   | 2. 302 /oauth/login/{slug}/                           |
   |<-------------------|                                  |
   |------------------->|                                  |
   |   creates random `state`, saves it in the member's    |
   |   session, builds the authorization URL               |
   | 3. 302 to your authorization endpoint                 |
   |    ?response_type=code&client_id=..&redirect_uri=..   |
   |    &scope=..&state=..                                 |
   |<-------------------|                                  |
   |------------------------------------------------------>|
   |                    |            4. member signs in    |
   | 5. 302 to https://{member-site}/oauth/callback/{slug} |
   |    ?code=..&state=..                                  |
   |<------------------------------------------------------|
   |------------------->|                                  |
   |                    | 6. checks state matches session  |
   |                    | 7. POST token endpoint           |
   |                    |    (code + client credentials)-->|
   |                    |<----- access_token (+refresh)    |
   |                    | 8. GET userinfo (Bearer) ------->|
   |                    |<----- profile JSON               |
   |                    | 9. find or create the member,    |
   |                    |    start EZ Loyalty session      |
   | 10. 302 /p/{slug}  |                                  |
   |<-------------------|                                  |
   | rewards home page  |                                  |
```

### Detail of each EZ Loyalty step

**2-3. Start (`/oauth/login/{partnerSlug}/`).** EZ Loyalty loads the partner's OAuth client configuration, builds the authorization URL using an OAuth2 library, and redirects the browser. It sends `response_type=code`, your `client_id`, the `redirect_uri` above, your configured `scope` and a random `state`. PKCE is not used. The `state`, the provider ID and the partner slug are saved in the member's session.

**6. State check.** On return, EZ Loyalty compares the `state` in the URL with the one saved in the session. If they do not match, or no sign-in was in progress, the request is rejected with a "not found" page. The state is deleted once used, so a callback link cannot be replayed.

**7. Token exchange.** EZ Loyalty posts the `code` and its client credentials to your token endpoint. It receives an `access_token` and, if you issue one, a `refresh_token`.

**8. Profile.** EZ Loyalty calls your `userinfo` endpoint with `Authorization: Bearer {access_token}`. A non-`200` response or a body that is not JSON causes the sign-in to fail.

**9. Provisioning.** See below.

**10. Signed in.** The member is logged in to EZ Loyalty, a "login" is recorded for the member (this appears in login reporting) and they are redirected to `/p/{partnerSlug}`.

## How members are created and updated

On every successful sign-in EZ Loyalty looks for an existing member whose username equals the `email` your server returned.

### New member

If none is found, EZ Loyalty creates one:

| Field | Value |
|---|---|
| Username and email | The `email` from your server |
| First name, last name | From your profile, or blank |
| Partner | The partner whose sign-in was used |
| Level | `Basic`, unless your `level` maps to something else (see below) |
| Account type | `Standard` |
| Status | Not set when the member is first created. It is set to `Active` the next time the member signs in (see below). The member is signed in on the first visit regardless |
| Source | `OAuth2`, so you can tell these members from others in reporting |
| Avatar | `picture` if provided |
| Country | The default country (the United Kingdom) |
| Password | None. The member can only sign in through your identity server |

### Existing member

If a member with that email already exists, their record is **updated** on every sign-in:

- first and last name are replaced if your profile contains them,
- level is re-evaluated (see below),
- status is set to **Active** (this is also what makes a newly created member `Active` on their second sign-in),
- partner is set to the partner whose sign-in was used,
- country is set to the default country,
- source is set to `OAuth2`,
- avatar is replaced if `picture` is provided,
- last login time is updated.

So your identity server is the source of truth for name and level, and members who were cancelled or inactive in EZ Loyalty are reactivated when they sign in through your server. See [Behaviours to be aware of](#behaviours-to-be-aware-of).

## Mapping your levels to EZ Loyalty levels

If your programme has levels (for example `bronze`, `silver`, `gold`) return the member's level in a `level` claim. EZ Loyalty converts it using a **level mapping** table kept for your partner: an active row says "your value `gold` becomes EZ Loyalty level `Gold`".

| Your `level` claim | Result |
|---|---|
| Matches an **active** mapping row for your partner | The member's EZ Loyalty level is set to the mapped level |
| Does not match any active mapping | The member's level is set to `Basic` |
| Not returned at all | The member's level is set to `Basic` |

The level is re-evaluated on every sign-in, so promotions and demotions in your system flow through at the next sign-in. Ask your EZ Loyalty contact to set up the mappings; matching is **exact** and case-sensitive (`Gold` and `gold` are different).

## Endpoints on the EZ Loyalty side

These are the URLs involved. You normally do not call them yourself, but you need the callback URL.

| Purpose | Method | Path |
|---|---|---|
| Start sign-in | `GET` | `/oauth/login/{partnerSlug}/` (also `/oauth/login/{providerId}/{partnerSlug}/`) |
| Callback (register this with your identity server) | `GET` | `/oauth/callback/{partnerSlug}` (also `/oauth/callback/{providerId}/{partnerSlug}/`) |
| Log out | `GET` | `/oauth/logout/{partnerSlug}/` |
| Simple sign-in landing page | `GET` | `/oauth-login/{partnerSlug}/` (legacy, rarely used) |

The `providerId` path variants are accepted but the partner's configured client is always used. Use the `{partnerSlug}` forms.

**Where members land.** After sign-in the member always lands on the rewards home page `/p/{partnerSlug}`. EZ Loyalty does not currently return them to a deeper page they may have opened first.

## Logging out

`GET /oauth/logout/{partnerSlug}/` clears the OAuth data held in the member's session, signs them out of EZ Loyalty and then redirects to `/oauth/login/{partnerSlug}/`.

This means:

- Logging out of EZ Loyalty **does not log the member out of your identity server** (no end-session call is made).
- Because of that, and because the logout redirects into sign-in, a member whose session at your server is still active will be **signed straight back in**. If you need a true logout, provide your own sign-out page and link to it from your own site or app.
- EZ Loyalty keeps the access token (and refresh token, if any) in the member's session until logout. It does not currently call your server again, so it does not use the refresh token.

## Errors members may see

| What happens | Likely cause | Fix |
|---|---|---|
| Redirected to `/login-error/{partnerSlug}?error=Error initiating OAuth flow...` | No OAuth client configuration for the partner, or the partner has no member-site domain set | Contact EZ Loyalty to check the configuration |
| "Not found" page that includes your provider's error text (for example `access_denied`) | Your server sent `error=...` to the callback (member denied access, or server problem) | Check your identity server logs for that sign-in |
| "Not found" page: "Invalid state parameter" | The member opened the callback link out of sequence, used a stale tab, blocked cookies, or the session cookie was lost during the redirects | Retry from the start. Make sure cookies are allowed. Sign-in must start and finish in the same browser |
| Generic error page after sign-in at your server | The token or `userinfo` call failed: wrong client secret, wrong endpoint URL, redirect URI mismatch at your server, or `userinfo` not returning `200` JSON | Check the endpoint URLs and secret; run the call manually (see [Testing](#testing-your-setup)) |
| "Insufficient user info for provisioning" in EZ Loyalty logs | `userinfo` has no `sub`/`id` or no `email` | Return both; request the `email` scope |
| Redirect loop between the two sites | Your server did not keep the session, or cookies are blocked | Check cookie settings on both sites |

## Behaviours to be aware of

These follow directly from how the integration works. Raise them with your EZ Loyalty contact **before** go-live if any is a concern.

1. **Email is the identity.** Members are matched by the email address, not by `sub`. If a member changes their email in your system, they appear as a **new** EZ Loyalty member, with their points and history left on the old one. Keep emails stable, or ask EZ Loyalty about migrating members.
2. **Existing members are overwritten on every sign-in** (name, level, status, partner, source, avatar, country), as listed above.
3. **Matching does not consider the partner.** If an email already exists as a member under another partner, signing in through your server will move that member to **your** partner. Make sure your members' email addresses are not shared with another partner's programme on the same platform.
4. **Sign-in re-activates members.** A member that was cancelled or expired in EZ Loyalty becomes `Active` the next time they sign in through your server. If you control membership validity, stop them authenticating at your identity server, because EZ Loyalty will trust a successful sign-in.
5. **Country defaults to the United Kingdom** for every OAuth2-provisioned member. A `country` or `locale` claim is read but not used to set it today.
6. **The standard login is bypassed.** When the partner has OAuth sign-in on, opening the rewards home page while signed out goes to your server instead of the usual email-and-verification-code login.

## Testing your setup

1. **Start on the test environment** with a test client at your identity server.
2. **Check the callback.** Make sure `https://{test-member-site}/oauth/callback/{partnerSlug}` is registered, exactly.
3. **Open the member site while signed out**: `https://{test-member-site}/p/{partnerSlug}`. You should be redirected to your login, then back to the rewards home page.
4. **Check the member** was created: the source is `OAuth2`, the level is what you expected and the name is correct.
5. **Test the unhappy paths:** a member with no `level`, a member with an unmapped `level`, a member who presses Cancel at your server, and a member whose profile has no `email`.
6. **Test logout** and confirm you are happy with the behaviour described [above](#logging-out).

You can check your own `userinfo` endpoint independently with:

```text
curl -H "Authorization: Bearer {a-valid-access-token}" https://login.example.com/oauth2/userinfo
```

It must return `200`, JSON, and include `sub` and `email`.

## Checklist

- [ ] Client/application created at your identity server for EZ Loyalty (confidential, Authorization Code)
- [ ] Callback URL registered exactly: `https://{member-site-domain}/oauth/callback/{partnerSlug}`
- [ ] Authorization, token and `userinfo` URLs, client ID, secret and scopes sent to EZ Loyalty securely
- [ ] `userinfo` returns `sub` (or `id`) and a unique, stable `email` for every member
- [ ] Level values agreed and mapped (if you use levels)
- [ ] You have accepted the [behaviours above](#behaviours-to-be-aware-of)
- [ ] Tested end to end on the **test** environment
- [ ] EZ Loyalty has switched on OAuth sign-in for your **production** partner
