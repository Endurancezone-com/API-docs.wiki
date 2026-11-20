# Authentication Guide for Reporting API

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

Use your partner's API key in the `apikey` header:

```powershell
$headers = @{ "apikey" = "YOUR_PARTNER_API_KEY" }
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers -Method Get
$token = $response.token
Write-Host "Token: $token"
```

## Step 3: Use the Token to Access Protected Endpoints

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
- `GET /api/authentication/partners` - List available partners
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

## Token Details

- **Issuer**: EnduranceZoneReportingApi
- **Audience**: EnduranceZoneReportingApi
- **Expiration**: 24 hours
- **Claims**: PartnerId, PartnerName

## Troubleshooting

### 401 Unauthorized
- Make sure you're including the `Authorization: Bearer {token}` header
- Check that your token hasn't expired (24 hour lifetime)
- Verify your API key is active by contacting EZ Loyalty Operations

### 404 Not Found
- Check the endpoint URL is correct
- Ensure the API is running on https://reporting.api.myezrewards.com

### Empty Results
- The partner may not have access to certain data
- Check OData filters aren't too restrictive
