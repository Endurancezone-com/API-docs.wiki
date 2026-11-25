# EZ Loyalty OAuth2 and Single Sign-On

This section explains how EZ Loyalty uses **OAuth2 and OpenID Connect (OIDC)** to sign members in. It is for developers who need to connect another website or app to an EZ Loyalty member site, or connect an EZ Loyalty member site to their own login system.

If you have never used OAuth2 before, read **[OAuth2 in plain English](#oauth2-in-plain-english)** first. If you already know OAuth2, jump to **[Which role do I need?](#which-role-do-i-need)**.

## The two roles we support

EZ Loyalty works in **both directions**. Which one applies to you depends on who holds the member's login.

| Role | Informal name | What it means | Guide |
|---|---|---|---|
| **EZ Loyalty is the Identity Provider** | "Master" | Members have an EZ Loyalty account. **Your** website or app sends them to EZ Loyalty to sign in, then receives a token and the member's profile. Use this when you want a "Sign in with EZ Loyalty" button on your own site. | [Provider Guide](OAuth2-Provider-Guide) |
| **EZ Loyalty is the Client** | "Slave" | Members have an account with **you** (your own login system). EZ Loyalty sends them to **your** identity server to sign in, then creates or updates their EZ Loyalty membership automatically. Use this to give your members single sign-on into their EZ Loyalty rewards site. | [Client Guide](OAuth2-Client-Guide) |

> **A note on wording.** "Master" and "slave" are informal names for these two roles and are used inside the company. The standard OAuth2 terms are **Authorization Server / Identity Provider (IdP)** for the system that owns the login and **Client / Relying Party (RP)** for the system that wants the member signed in. This documentation uses the standard terms, with "master" and "slave" shown in brackets where it helps.

Both roles can be used at the same time by the same partner, for different purposes.

## Which role do I need?

| Your situation | Role | Start here |
|---|---|---|
| "I run a website or app and want members to log in with their EZ Loyalty account." | EZ Loyalty is the **Identity Provider** | [Provider Guide](OAuth2-Provider-Guide) |
| "I want to show a member's EZ Loyalty name, level or email inside my own app, with their consent." | EZ Loyalty is the **Identity Provider** | [Provider Guide](OAuth2-Provider-Guide), then [Tokens, Scopes and Claims](OAuth2-Tokens-Scopes-And-Claims) |
| "My members already log in to my system (Okta, Azure AD, Keycloak, my own server...) and I want them to land in EZ Loyalty already signed in." | EZ Loyalty is the **Client** | [Client Guide](OAuth2-Client-Guide) |
| "I need the exact URLs and parameters." | Provider | [Provider Endpoint Reference](OAuth2-Provider-Endpoints) |
| "Something is going wrong." | Either | [Troubleshooting and Security](OAuth2-Troubleshooting-And-Security) |

## OAuth2 in plain English

OAuth2 is a standard way for one system to let a member prove who they are to another system **without ever sharing their password** with it.

The key ideas:

- **Resource owner** - the member (the person signing in).
- **Identity Provider / Authorization Server** - the system that knows the member and checks their login. It issues tokens.
- **Client** - the website or app that wants to know who the member is. It is registered with the identity provider and has a `client_id` and, usually, a `client_secret`.
- **Authorization code** - a short-lived, single-use code handed to the client after the member signs in. The client swaps it (privately, server to server) for tokens. This is the **Authorization Code flow**, which is the flow EZ Loyalty uses in both roles.
- **Access token** - a string the client sends to the identity provider's "who is this?" endpoint (`userinfo`) to read the member's profile.
- **Refresh token** - a longer-lived string used to get a new access token without asking the member to sign in again.
- **ID token** - an OpenID Connect extra: a signed token that states who the member is and when they signed in.
- **Scope** - the type of information the client is asking for, such as `profile` or `email`. The member sees these on the consent screen.
- **Redirect URI** - the address on the client that the member is sent back to. It must be registered in advance and match exactly. This stops attackers from stealing codes.
- **State** - a random value the client creates before the redirect and checks when the member returns. It proves the response belongs to the sign-in the client started.
- **OpenID Connect (OIDC)** - a thin layer on top of OAuth2 that adds the ID token, the `userinfo` endpoint and a discovery document. EZ Loyalty supports OIDC in the Identity Provider role.

### The Authorization Code flow in one picture

```text
   Member's browser              Client (your site)              Identity Provider
          |                              |                              |
          | 1. clicks "Sign in"          |                              |
          |----------------------------->|                              |
          | 2. redirect to authorize URL (client_id, redirect_uri,      |
          |    scope, state)             |                              |
          |<-----------------------------|                              |
          | 3. follows the redirect ------------------------------------>|
          |                              |      4. member signs in      |
          |                              |      (and approves access)   |
          | 5. redirect back to redirect_uri?code=...&state=...         |
          |<-------------------------------------------------------------|
          | 6. follows the redirect      |                              |
          |----------------------------->|                              |
          |                              | 7. server-to-server: swap    |
          |                              |    code for tokens --------->|
          |                              |<----- access/id/refresh token|
          |                              | 8. server-to-server: GET     |
          |                              |    userinfo with token ----->|
          |                              |<----- member profile         |
          | 9. member is now signed in   |                              |
          |<-----------------------------|                              |
```

Steps 7 and 8 happen on the server, never in the browser, so the `client_secret` and the tokens are not exposed to the member's browser.

## What EZ Loyalty supports

| Capability | Identity Provider role | Client role |
|---|---|---|
| Authorization Code flow | Yes | Yes |
| OpenID Connect (ID token, `userinfo`, discovery, JWKS) | Yes | Uses `userinfo`; reads the profile it returns |
| PKCE | Supported, optional | Not used |
| Refresh tokens | Yes (rotating) | Stored in the session, not automatically used |
| Token revocation and introspection | Yes (see [Endpoint Reference](OAuth2-Provider-Endpoints)) | Not applicable |
| Per-partner (white label) branding and login | Yes, the partner slug is in every URL | Yes, one external provider configured per partner |
| Single logout | Not enabled | Local logout only |

## How partners (white labels) fit in

EZ Loyalty is multi-tenant: every partner has its own **partner slug** (a short lower-case identifier such as `acme`). The slug appears in the URL of the OAuth2 endpoints so that:

- members see **your** branding and **your** login page,
- the right partner configuration is used when EZ Loyalty is the client.

Your slug is supplied by EZ Loyalty. In this documentation it appears as `{partnerSlug}`.

## Environments

All OAuth2 endpoints are served from the member site:

| Environment | Base URL (`{base}`) | Create OAuth2 credentials at |
|---|---|---|
| Production | `https://members.myezrewards.com` | `https://members.myezrewards.com/o/applications/` |
| Test | `https://members.test.myezrewards.com` | `https://members.test.myezrewards.com/o/applications/` |

Always build and test against the **test** environment first. Test and production are completely separate: credentials, applications, members and sign-in pages created in one do not exist in the other, so you register your application once in each.

All OAuth2 traffic **must use HTTPS**.

## Pages in this section

| Page | What it covers |
|---|---|
| [Provider Guide](OAuth2-Provider-Guide) | Step-by-step: add "Sign in with EZ Loyalty" to your site (EZ Loyalty is the IdP) |
| [Provider Endpoint Reference](OAuth2-Provider-Endpoints) | Every URL, parameter, response and error |
| [Tokens, Scopes and Claims](OAuth2-Tokens-Scopes-And-Claims) | Token lifetimes, scopes, the ID token and every profile field returned |
| [Client Guide](OAuth2-Client-Guide) | How EZ Loyalty signs members in through **your** identity server (EZ Loyalty is the client) |
| [Code Examples](OAuth2-Code-Examples) | curl, Node.js, Python and C# samples |
| [Troubleshooting and Security](OAuth2-Troubleshooting-And-Security) | Error table, security checklist and FAQ |

## Getting set up

**If you want to sign members in with EZ Loyalty (Provider role):**

You create your own OAuth2 credentials on the member site:

1. **Get an account.** EZ Loyalty sets up a member-site account for you first. Contact your EZ Loyalty account manager or support.
2. **Sign in and open the applications page:** [https://members.test.myezrewards.com/o/applications/](https://members.test.myezrewards.com/o/applications/) for test, [https://members.myezrewards.com/o/applications/](https://members.myezrewards.com/o/applications/) for production.
3. **Register a new application.** See [Registering your application](OAuth2-Provider-Guide#registering-your-application) for what to enter in each field.
4. **Copy your `client_id` and `client_secret`.** Treat the secret like a password.

You will also need your **partner slug** (supplied by EZ Loyalty), which goes in the URL of every endpoint.

**If you want EZ Loyalty to sign members in through your identity server (Client role):**

See [What we need from you](OAuth2-Client-Guide#what-we-need-from-you).
