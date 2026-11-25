# OAuth2 Code Examples

Examples for the **Provider** role, where your app signs members in with EZ Loyalty. See the [Provider Guide](OAuth2-Provider-Guide) for what each step means.

> These samples are illustrations. They show the shape of each call, not production-ready code: add your own error handling, logging and secret storage. They have not been run against your client. Test on the **test** environment first.

Throughout, replace:

| Placeholder | Meaning |
|---|---|
| `BASE` | Member-site base URL, e.g. `https://members.myezrewards.com` |
| `SLUG` | Your partner slug |
| `CLIENT_ID`, `CLIENT_SECRET` | Issued by EZ Loyalty |
| `REDIRECT_URI` | A redirect URI registered for your client |

## Table of contents

- [curl: the four calls](#curl-the-four-calls)
- [PKCE code verifier and challenge](#pkce-code-verifier-and-challenge)
- [Node.js (Express, openid-client)](#nodejs-express-openid-client)
- [Python (Flask, requests-oauthlib)](#python-flask-requests-oauthlib)
- [C# (ASP.NET Core)](#c-aspnet-core)

## curl: the four calls

Useful for checking your client works before writing any code.

**1. Authorization URL**: paste into a browser (not curl):

```text
https://members.myezrewards.com/o/authorize/SLUG?response_type=code&client_id=CLIENT_ID&redirect_uri=https%3A%2F%2Fapp.example.com%2Fauth%2Fcallback&scope=openid%20profile%20email&state=test123&nonce=n-0S6_WzA2Mj
```

Sign in, approve, and copy the `code` from the address your browser lands on. You have 60 seconds.

**2. Exchange the code**

```text
curl -X POST "https://members.myezrewards.com/o/token/SLUG" \
  -u "CLIENT_ID:CLIENT_SECRET" \
  -d "grant_type=authorization_code" \
  -d "code=PASTE_CODE_HERE" \
  --data-urlencode "redirect_uri=https://app.example.com/auth/callback"
```

**3. Read the profile**

```text
curl "https://members.myezrewards.com/o/userinfo/SLUG" \
  -H "Authorization: Bearer ACCESS_TOKEN"
```

**4. Refresh, then revoke**

```text
curl -X POST "https://members.myezrewards.com/o/token/SLUG" \
  -u "CLIENT_ID:CLIENT_SECRET" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=REFRESH_TOKEN"

curl -X POST "https://members.myezrewards.com/o/revoke_token/SLUG" \
  -d "token=REFRESH_TOKEN" \
  -d "token_type_hint=refresh_token" \
  -d "client_id=CLIENT_ID" \
  -d "client_secret=CLIENT_SECRET"
```

Remember the refresh response includes a **new** refresh token. The old one no longer works.

## PKCE code verifier and challenge

**JavaScript (Node.js)**

```javascript
import crypto from 'node:crypto';

const base64url = (buf) =>
  buf.toString('base64').replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

const codeVerifier  = base64url(crypto.randomBytes(32));            // keep this secret, in the member's session
const codeChallenge = base64url(crypto.createHash('sha256').update(codeVerifier).digest());

// add to the authorization URL:  &code_challenge=<codeChallenge>&code_challenge_method=S256
// add to the token request:      code_verifier=<codeVerifier>
```

**Python**

```python
import base64, hashlib, secrets

code_verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode()
code_challenge = base64.urlsafe_b64encode(
    hashlib.sha256(code_verifier.encode()).digest()
).rstrip(b"=").decode()
```

## Node.js (Express, openid-client)

The `openid-client` library reads the [discovery document](OAuth2-Provider-Endpoints#discovery-document) and does the state, nonce, PKCE and ID token checks for you.

> The ID token `iss` and the discovery `issuer` differ (see [Issuer value](OAuth2-Tokens-Scopes-And-Claims#issuer-iss-value)). The example builds the client configuration by hand, with the issuer as it appears in ID tokens, so strict checking still works.

```javascript
import express from 'express';
import session from 'express-session';
import * as client from 'openid-client';

const BASE = 'https://members.myezrewards.com';
const SLUG = 'acme';

// Configure from explicit endpoints; the issuer is the value used in ID tokens.
const config = new client.Configuration(
  {
    issuer: `${BASE}/o`,
    authorization_endpoint: `${BASE}/o/authorize/${SLUG}`,
    token_endpoint: `${BASE}/o/token/${SLUG}`,
    userinfo_endpoint: `${BASE}/o/userinfo/${SLUG}`,
    jwks_uri: `${BASE}/o/.well-known/jwks.json/${SLUG}`,
  },
  process.env.CLIENT_ID,
  process.env.CLIENT_SECRET,
);

const app = express();
app.use(session({ secret: process.env.SESSION_SECRET, resave: false, saveUninitialized: false,
                  cookie: { secure: true, httpOnly: true, sameSite: 'lax' } }));

const REDIRECT_URI = 'https://app.example.com/auth/callback';

app.get('/login', async (req, res) => {
  req.session.codeVerifier = client.randomPKCECodeVerifier();
  req.session.state = client.randomState();
  req.session.nonce = client.randomNonce();
  const url = client.buildAuthorizationUrl(config, {
    redirect_uri: REDIRECT_URI,
    scope: 'openid profile email',
    code_challenge: await client.calculatePKCECodeChallenge(req.session.codeVerifier),
    code_challenge_method: 'S256',
    state: req.session.state,
    nonce: req.session.nonce,
  });
  res.redirect(url.href);
});

app.get('/auth/callback', async (req, res) => {
  const current = new URL(req.originalUrl, 'https://app.example.com');
  const tokens = await client.authorizationCodeGrant(config, current, {
    pkceCodeVerifier: req.session.codeVerifier,
    expectedState: req.session.state,
    expectedNonce: req.session.nonce,
  });
  const claims = tokens.claims();                        // validated ID token claims
  const profile = await client.fetchUserInfo(config, tokens.access_token, claims.sub);
  req.session.member = { id: profile.sub, email: profile.email ?? null, name: profile.name };
  res.redirect('/');
});

app.listen(3000);
```

## Python (Flask, requests-oauthlib)

```python
import os
from flask import Flask, redirect, request, session
from requests_oauthlib import OAuth2Session

BASE = "https://members.myezrewards.com"
SLUG = "acme"
CLIENT_ID = os.environ["CLIENT_ID"]
CLIENT_SECRET = os.environ["CLIENT_SECRET"]
REDIRECT_URI = "https://app.example.com/auth/callback"

app = Flask(__name__)
app.secret_key = os.environ["SESSION_SECRET"]

@app.route("/login")
def login():
    oauth = OAuth2Session(CLIENT_ID, redirect_uri=REDIRECT_URI,
                          scope=["openid", "profile", "email"])
    url, state = oauth.authorization_url(f"{BASE}/o/authorize/{SLUG}")
    session["oauth_state"] = state            # checked automatically on return
    return redirect(url)

@app.route("/auth/callback")
def callback():
    oauth = OAuth2Session(CLIENT_ID, redirect_uri=REDIRECT_URI,
                          state=session.pop("oauth_state", None))
    token = oauth.fetch_token(
        f"{BASE}/o/token/{SLUG}",
        client_secret=CLIENT_SECRET,
        authorization_response=request.url,   # raises if state does not match
    )
    profile = oauth.get(f"{BASE}/o/userinfo/{SLUG}").json()
    session["member"] = {"id": profile["sub"], "email": profile.get("email")}
    session["refresh_token"] = token.get("refresh_token")
    return redirect("/")
```

This version does not read the ID token, since `userinfo` over TLS gives the same data. If you need to validate the ID token, use a JWT library as described in [Verifying an ID token](OAuth2-Tokens-Scopes-And-Claims#verifying-an-id-token).

## C# (ASP.NET Core)

Using the built-in OpenID Connect handler (`Microsoft.AspNetCore.Authentication.OpenIdConnect`):

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);
const string BASE = "https://members.myezrewards.com";
const string SLUG = "acme";

builder.Services
    .AddAuthentication(o =>
    {
        o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddOpenIdConnect(o =>
    {
        o.ClientId = builder.Configuration["Ez:ClientId"];
        o.ClientSecret = builder.Configuration["Ez:ClientSecret"];   // user-secrets / key vault, not source control
        o.ResponseType = "code";
        o.UsePkce = true;
        o.CallbackPath = "/auth/callback";                           // must match a registered redirect URI
        o.SaveTokens = true;
        o.GetClaimsFromUserInfoEndpoint = true;

        o.Scope.Clear();
        o.Scope.Add("openid"); o.Scope.Add("profile"); o.Scope.Add("email");

        // Explicit configuration; the issuer matches the "iss" in ID tokens.
        o.Configuration = new Microsoft.IdentityModel.Protocols.OpenIdConnect.OpenIdConnectConfiguration
        {
            Issuer = $"{BASE}/o",
            AuthorizationEndpoint = $"{BASE}/o/authorize/{SLUG}",
            TokenEndpoint = $"{BASE}/o/token/{SLUG}",
            UserInfoEndpoint = $"{BASE}/o/userinfo/{SLUG}",
            JwksUri = $"{BASE}/o/.well-known/jwks.json/{SLUG}",
        };
    });

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/login", () => Results.Challenge(new() { RedirectUri = "/" }));
app.Run();
```

Supplying the JWKS URI alone is not enough for signature checking in some versions of this handler: if token validation fails with a signing-key error, load the keys from `JwksUri` into `o.Configuration.SigningKeys` (or use a `ConfigurationManager`) at start-up.
