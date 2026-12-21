# Authentication Guide for Reporting API

## What this is / when to use it

Every call to the Reporting API (apart from asking for a token) must prove who you are. This page explains how, and what to do when it goes wrong. Read it if you are building an integration, or if you are seeing `401` errors.

### Key terms

- **API key**: a secret string issued to your partner by EZ Loyalty Operations. It identifies your partner and is permanent until Operations change it. Treat it like a password and never put it in client-side code, screenshots or shared documents.
- **JWT (JSON Web Token)**: a temporary, digitally signed pass. The API creates one for you when you present a valid API key. It contains your partner ID and name, and it stops working after 24 hours.
- **Bearer token**: just the way the JWT is sent. The `Authorization` header is written `Bearer ` followed by the token. "Bearer" means whoever holds the token is let in, so keep tokens private too.

### Why two steps?

The API key is long-lived and powerful, so it is used only once to get a token. The token is short-lived, so if it leaks the damage is limited to 24 hours. Your app should call the token endpoint, keep the token in memory, and reuse it for all requests until it is close to expiring.

### How it works

1. You call `GET /api/authentication/getauthtoken` with an `apikey` header.
2. The API looks the key up (ignoring upper or lower case) and finds your partner.
3. It returns a signed token containing your partner ID and name, valid for 24 hours.
4. On every later request the API checks the token's signature, issuer, audience and expiry. It then reads your partner ID from the token and limits the data to your partner. See [Partner Filtering](Reporting-Api-Partner-Filtering).

## Quick Start

Your API is now running on: **https://reporting.api.myezrewards.com**

## Authentication Flow

This API uses a two-step authentication process:
1. **API Key Authentication** - Use your partner's API key to authenticate
2. **JWT Token Generation** - Exchange your API key for a JWT token
3. **Use JWT Token** - Use the JWT token to access protected OData endpoints

## Step 1: Get Your Partner's API Key

Each partner is issued a unique API key. If you don't already have one, contact the EZ Loyalty Operations team to request it.

Once you have your API key, you can verify it works by listing your partner details:
```powershell
$headers = @{ "apikey" = "YOUR_PARTNER_API_KEY" }
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/partners" -Headers $headers -Method Get
```

## Step 2: Generate a JWT Token Using API Key

What you should see: a JSON response with a `token` field (a long string of letters, numbers and dots), plus `partnerId`, `partnerName`, `expiresIn` (`"24 hours"`) and a `usage` reminder. Placeholder example:

```json
{
  "token": "eyJ...your-token...",
  "partnerId": "123",
  "partnerName": "Your Partner Name",
  "expiresIn": "24 hours",
  "usage": "Add to request header: Authorization: Bearer {token}"
}
```

Use your partner's API key in the `apikey` header:

```powershell
$headers = @{ "apikey" = "YOUR_PARTNER_API_KEY" }
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers -Method Get
$token = $response.token
Write-Host "Token: $token"
```

## Step 3: Use the Token to Access Protected Endpoints

Send the token in the `Authorization` header as `Bearer YOUR_TOKEN_HERE` on every request. You do not send the `apikey` header again. What you should see: a `200 OK` with JSON, typically `{ "value": [ ... ] }` for lists. If there is more data the JSON also has an `@odata.nextLink` URL to follow for the next page.

### PowerShell Example:
```powershell
# Store the token
$token = "YOUR_TOKEN_HERE"

# Create headers
$headers = @{
    "Authorization" = "Bearer $token"
}

# Make authenticated requests
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users" -Headers $headers -Method Get
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners" -Headers $headers -Method Get
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Rewards" -Headers $headers -Method Get
```

### Postman Example:
1. Create a new request
2. Set URL to: `https://reporting.api.myezrewards.com/odata/Users`
3. Go to **Authorization** tab
4. Select **Bearer Token** type
5. Paste your token
6. Send request

### curl Example:
```bash
curl -H "Authorization: Bearer YOUR_TOKEN_HERE" https://reporting.api.myezrewards.com/odata/Users
```

## Complete PowerShell Workflow

```powershell
# 1. Set your partner's API key
$apiKey = "YOUR_PARTNER_API_KEY"

# 2. Generate JWT token using API key
$apiKeyHeaders = @{ "apikey" = $apiKey }
$authResponse = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $apiKeyHeaders
$token = $authResponse.token

Write-Host "Generated Token for Partner: $($authResponse.partnerName)"
Write-Host "Token: $token"

# 3. Use JWT token to access OData endpoints
$bearerHeaders = @{
    "Authorization" = "Bearer $token"
}

# Get users
$users = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$top=5" -Headers $bearerHeaders
$users.value

# Get partners
$partners = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners?`$top=5" -Headers $bearerHeaders
$partners.value

# Get rewards
$rewards = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Rewards?`$top=5" -Headers $bearerHeaders
$rewards.value
```

## How to Get Your API Key

Contact the EZ Loyalty Operations team to request or confirm your partner API key.

## OData Query Examples

Once authenticated, you can use OData query options:

```powershell
$headers = @{ "Authorization" = "Bearer $token" }

# Get top 10 users
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$top=10" -Headers $headers

# Filter by ID
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$filter=Id eq 1" -Headers $headers

# Select specific fields
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$select=Id,Email,FirstName" -Headers $headers

# Order by
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$orderby=CreatedAt desc" -Headers $headers

# Count
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$count=true" -Headers $headers

# Expand related data
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners?`$expand=RewardRewards" -Headers $headers
```

## Available Endpoints

### Authentication (Requires API Key in `apikey` header):
- `GET /api/authentication/partners` - Returns your own partner record (Id, name and the last four characters of your API key), useful for checking that your API key is valid
- `GET /api/authentication/getauthtoken` - Generate JWT token

### OData Endpoints (Require Bearer token):
- `GET /odata/Users`
- `GET /odata/Partners`
- `GET /odata/Rewards`
- `GET /odata/RewardCountries`
- `GET /odata/RewardBrands`
- `GET /odata/PartnerCategories`
- `GET /odata/TrackingActivities`
- `GET /odata/TrackingLogins`
- `GET /odata/TrackingImpressions`

### Get Single Item:
- `GET /odata/Users/{id}`
- `GET /odata/Partners/{id}`
- etc.

## Token Lifetime and Refreshing

A token lasts 24 hours from the moment it is issued, and the API will reject it after that. There is no refresh call: you simply request a new token the same way as before. A simple approach for an app is to request a token when it starts, and request a fresh one whenever a call returns `401`. For a scheduled job, request a new token at the start of each run.

Requesting a new token does not invalidate older tokens; each one works until its own 24 hours are up.

## Token Details

- **Issuer**: EnduranceZoneReportingApi
- **Audience**: EnduranceZoneReportingApi
- **Expiration**: 24 hours
- **Claims**: PartnerId, PartnerName

## Which error means what

| Status | What it tells you | What to do |
|---|---|---|
| `401 Unauthorized` | The API does not accept who you are | Check the header (see below). Get a fresh token if yours is more than 24 hours old |
| `400 Bad Request` | You are authenticated, but the query is invalid | Read the `message` in the JSON body. It is a problem with `$filter`, `$select` and so on, not with your login |
| `404 Not Found` | You are authenticated, but there is nothing at that URL or ID for your partner | Check the path and the ID |

The most useful rule: `401` means fix your credentials, `400` means fix your query, `404` means fix your URL or ID.

In rare cases (for example a correctly signed token that does not identify a known partner) the API can answer `403 Forbidden` instead of `401`. Treat it the same way: request a fresh token, and if it persists, contact EZ Loyalty support.

## Troubleshooting

### Wrong header for the endpoint
- `/api/authentication/getauthtoken` and `/api/authentication/partners` want the `apikey` header.
- Everything else (`/odata/...`, `/api/users/...`, `/api/cache/...`) wants `Authorization: Bearer {token}`.
- Sending your API key to a data endpoint, or a token to the token endpoint, gives `401`.

### Expired token
- Symptom: calls that worked yesterday now return `401`.
- Cause: tokens last 24 hours.
- Fix: call `getauthtoken` again and use the new token.

### Malformed Authorization header
- It must read `Authorization: Bearer <token>` with one space and no quotes.
- Paste only the `token` value, not the whole JSON response.
- If the token has been cut or has an extra character, the signature check fails and you get `401`.

### Missing or wrong API key (token endpoint)
- Missing `apikey` header: the API says it expects the key in the `apikey` header.
- Unknown key: the API says the key is invalid. Check for stray spaces or a mistyped character, then ask EZ Loyalty Operations to confirm the key is active.
- Both of these return `401`.

### 401 Unauthorized (summary)
- Make sure you're including the `Authorization: Bearer {token}` header
- Check that your token hasn't expired (24 hour lifetime)
- Verify your API key is active by contacting EZ Loyalty Operations

### 404 Not Found
- Check the endpoint URL is correct
- Ensure the API is running on https://reporting.api.myezrewards.com

### Empty Results
- The partner may not have access to certain data
- Check OData filters aren't too restrictive
