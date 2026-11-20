# Quick Start Guide - Reporting API

## What this is / when to use it

Use this page to make your first successful call to the EZ Loyalty Reporting API in a few minutes. You will swap your partner API key for a token, then use the token to read some of your data. If you want the full detail on tokens, see [Authentication](Reporting-Api-Authentication). For an overview of every endpoint, see the [home page](reporting-api-home).

Three terms you will see straight away:

- **API key**: a secret string issued to your partner. It is only used to get a token.
- **Token (JWT / Bearer token)**: a temporary pass, valid for 24 hours, that you send with every other request.
- **OData**: a standard way of shaping a response by adding options such as `$top=5` to the URL.

You will need your API key and any tool that can send an HTTP GET request (PowerShell, curl or Postman).

## Authentication Flow (Following ezApi v2 Pattern)

```
1. Get your API Key from EZ Loyalty Operations → 2. Exchange for JWT Token → 3. Use JWT Token for OData requests
```

## Step-by-Step Example

Each step below says what you should see when it works.

### 1. Get Your Partner's API Key

Each partner is issued a unique API key. If you don't already have one, contact the EZ Loyalty Operations team to request it.

### 2. Generate JWT Token

**PowerShell:**
```powershell
$apiKey = "YOUR_API_KEY"
$headers = @{ "apikey" = $apiKey }
$auth = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers
$token = $auth.token
```

**curl:**
```bash
curl -H "apikey: YOUR_API_KEY" https://reporting.api.myezrewards.com/api/authentication/getauthtoken
```

**Postman:**
- URL: `https://reporting.api.myezrewards.com/api/authentication/getauthtoken`
- Method: GET
- Headers: `apikey: YOUR_API_KEY`

A successful call returns JSON containing your token and a few details about it. The values below are placeholders:

```json
{
  "token": "eyJ...your-token...",
  "partnerId": "123",
  "partnerName": "Your Partner Name",
  "expiresIn": "24 hours",
  "usage": "Add to request header: Authorization: Bearer {token}"
}
```

Copy the `token` value. If you get `401 Unauthorized` instead, see Troubleshooting at the bottom of this page.

### 3. Use JWT Token for OData Requests

Now send the token in an `Authorization` header, written exactly as `Bearer ` followed by the token. The `$top=5` option asks for only the first five users, which is a good way to test.

**PowerShell:**
```powershell
$headers = @{ "Authorization" = "Bearer $token" }
Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$top=5" -Headers $headers
```

**curl:**
```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" https://reporting.api.myezrewards.com/odata/Users
```

**Postman:**
- URL: `https://reporting.api.myezrewards.com/odata/Users`
- Method: GET
- Authorization: Bearer Token
- Token: YOUR_JWT_TOKEN

What you should see: a JSON object with a `value` array holding up to five user records, each with all of the member fields. For example (first record, with `$top=1`):

```json
{
  "value": [
    {
      "id": 456,
      "email": "member@example.com",
      "firstName": "Alex",
      "lastName": "Smith",
      "isActive": true,
      "createdAt": null,
      "updatedAt": null,
      "partnerId": 123,
      "dateJoined": "2023-06-01T00:00:00Z",
      "dateRenewed": null,
      "countryName": "United Kingdom",
      "renewalDate": "2024-06-01T00:00:00Z",
      "dateCancelled": null,
      "status": "active",
      "memberLevel": "Gold",
      "cancelMethod": null,
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=1&$top=1"
}
```

If the response includes an `@odata.nextLink`, there is more data. See "Next steps" below.

## Complete PowerShell Example

```powershell
# Step 1: Set API Key
$apiKey = "YOUR_API_KEY"

# Step 2: Get JWT Token
$apiKeyHeaders = @{ "apikey" = $apiKey }
$auth = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $apiKeyHeaders
Write-Host "Partner: $($auth.partnerName)"
Write-Host "Token expires in: $($auth.expiresIn)"

# Step 3: Use JWT Token
$bearerHeaders = @{ "Authorization" = "Bearer $($auth.token)" }

# Query OData endpoints
$users = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Users?`$top=5" -Headers $bearerHeaders
$users.value | Format-Table

$partners = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Partners" -Headers $bearerHeaders
$partners.value | Format-Table

$rewards = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/odata/Rewards?`$filter=IsActive eq true" -Headers $bearerHeaders
$rewards.value | Format-Table
```

## Next steps

- **Paging.** List endpoints return pages of up to 1000 records by default. If the response contains an `@odata.nextLink` URL, call that URL (with the same `Authorization` header) to get the next page. Keep going until there is no `@odata.nextLink`. If you never follow it, you will only ever see the first page.
- **Count.** Add `$count=true` to include the total as `@odata.count`. Add `$top=0` as well if you only want the number.
- **Choose fields.** `$select=Id,Email` returns only those fields.
- **Filter.** `$filter=IsActive eq true` on `/odata/Rewards` returns only active rewards.
- More patterns: [OData Examples](Reporting-Api-OData-Examples) and the [Field Query Guide](Reporting-Api-Field-Query-Guide).
- Your token works for 24 hours. When calls start returning `401`, repeat step 2 to get a new one.
- Everything you get back is limited to your own partner's data. See [Partner Filtering](Reporting-Api-Partner-Filtering).
- Data can be up to 30 minutes old because results are cached. See [Cache Management](Reporting-Api-Cache-Management).

## Key Differences from Previous Version

- ✅ **Now**: Requires API key in `apikey` header (follows ezApi v2 pattern)
- ❌ **Before**: Used partnerId query parameter (less secure)

## Authentication Schemes

1. **ApiAuthentication** - Uses `apikey` header, validated against your partner's issued API key
2. **Bearer** - Uses JWT token in `Authorization: Bearer {token}` header

## Endpoints

| Endpoint | Auth Required | Description |
|----------|--------------|-------------|
| `GET /api/authentication/getauthtoken` | API Key | Generate JWT token |
| `GET /api/authentication/partners` | API Key | Check your API key (returns your own partner only) |
| `GET /odata/*` | Bearer Token | All OData endpoints |

## Token Lifetime

- **JWT Token**: 24 hours
- **API Key**: Permanent (issued by EZ Loyalty Operations)

## Troubleshooting

Quick guide to the status codes:

| Code | Meaning | Typical cause |
|---|---|---|
| `401 Unauthorized` | You are not authenticated | Missing or wrong `apikey` (when asking for a token), or a missing, wrong or expired Bearer token (everywhere else) |
| `400 Bad Request` | Your request was understood but the query is not valid | A typo in a field name, or a `$filter` the endpoint does not support. The body is `{"error":{"code":"BadRequest","message":"..."}}` and the `message` says what is wrong |
| `404 Not Found` | Nothing at that URL or ID | A mistyped path, or an ID that does not exist for your partner |

Other common mistakes:

- **Using the API key on data endpoints.** The `apikey` header only works on `/api/authentication/...`. Data endpoints need `Authorization: Bearer {token}`.
- **Pasting the whole JSON response as the token.** Use only the value of the `token` field.
- **Forgetting the word `Bearer` and the space** before the token.
- **Only getting some of the data.** Follow `@odata.nextLink` until it is absent.
- **Forgetting the backtick in PowerShell.** In PowerShell, write `` `$top `` inside double-quoted URLs, as in the examples above, otherwise PowerShell treats `$top` as a variable.

### "Provide API key in header 'APIKEY'"
- Add `apikey` header with your partner's API key

### "Invalid API key provided"
- Check for typos in the API key
- Contact EZ Loyalty Operations to confirm your API key is active

### 401 Unauthorized on OData endpoints
- Ensure you're using `Authorization: Bearer {token}` header
- Check token hasn't expired (24 hours)
- Verify token was generated successfully
