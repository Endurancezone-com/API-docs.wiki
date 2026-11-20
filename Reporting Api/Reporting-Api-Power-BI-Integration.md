# Power BI Integration with OData API

## Overview

Power BI has native OData connector support, making it perfect for showcasing your API's capabilities. Users can create interactive reports and dashboards that automatically refresh from your API.

## Benefits of Power BI + OData

✅ **No Custom Code** - Power BI's OData connector handles everything
✅ **Automatic Refresh** - Schedule data refreshes (hourly, daily, etc.)
✅ **Interactive Filtering** - Users can filter data in real-time
✅ **Relationship Mapping** - Power BI auto-detects relationships between entities
✅ **Advanced Analytics** - DAX formulas, calculated columns, measures
✅ **Sharing** - Publish to Power BI Service for organization-wide access
✅ **Mobile Support** - View reports on mobile devices

## Prerequisites

1. **Power BI Desktop** (free download from Microsoft)
2. **Partner API Key** - Provided by your administrator
3. **API URL** - Your OData endpoint (e.g., `https://reporting.api.myezrewards.com/odata`)

## Authentication Flow

Your API uses a two-step authentication process:

### Step 1: Get JWT Token with API Key

First, exchange your API key for a JWT token:

**PowerShell:**
```powershell
# Your partner API key
$apiKey = "your-partner-api-key-here"

# Get JWT token
$headers = @{ "apikey" = $apiKey }
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers -Method Get

# Extract token
$token = $response.token
Write-Host "Token: $token"
Write-Host "Expires in: 24 hours"
```

**cURL:**
```bash
curl -X GET "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" \
  -H "apikey: your-partner-api-key-here"
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "partnerId": "9740111",
  "partnerName": "Your Partner Name",
  "expiresIn": "24 hours",
  "usage": "Add to request header: Authorization: Bearer {token}"
}
```

### Step 2: Use JWT Token for API Calls

Use the JWT token in the `Authorization` header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Important Notes:**
- ✅ JWT tokens are valid for **24 hours**
- ✅ After 24 hours, get a new token using your API key
- ✅ Store your API key securely (never commit to source control)
- ✅ Use the JWT token for all OData queries

## Step 1: Get Power BI Desktop

Download from: https://powerbi.microsoft.com/desktop/

## Step 2: Get Your JWT Token

Before connecting Power BI, get a fresh JWT token:

1. Open PowerShell
2. Run the authentication script (see above)
3. Copy the token value
4. Token is valid for 24 hours

## Step 3: Connect to OData Feed

### Option A: Using OData Feed Connector (Recommended)

1. Open Power BI Desktop
2. Click **Get Data** → **OData Feed**
3. Enter your OData URL:
   ```
   https://reporting.api.myezrewards.com/odata
   ```
4. Click **OK**

### Option B: Using Web Connector with JWT Token (Recommended for Authentication)

Since the API requires JWT Bearer token authentication, use the Web connector:

1. Open Power BI Desktop
2. Click **Get Data** → **Web**
3. Select **Advanced**
4. Enter URL:
   ```
   https://reporting.api.myezrewards.com/odata/Users
   ```
5. Add HTTP request header:
   - **Header name**: `Authorization`
   - **Header value**: `Bearer YOUR_JWT_TOKEN_HERE`
6. Click **OK**

**Visual Guide:**
```
┌─────────────────────────────────────────┐
│ From Web - Advanced                     │
├─────────────────────────────────────────┤
│ URL parts:                              │
│ https://reporting.api.myezrewards.com/odata/Users        │
│                                         │
│ HTTP request header parameters:         │
│ ┌─────────────┬─────────────────────┐  │
│ │ Name        │ Value               │  │
│ ├─────────────┼─────────────────────┤  │
│ │Authorization│ Bearer eyJhbGci...  │  │
│ └─────────────┴─────────────────────┘  │
│                                         │
│ [OK]  [Cancel]                          │
└─────────────────────────────────────────┘
```

## Step 4: Authenticate in Power BI

When prompted for authentication:

1. Select **Anonymous** authentication
2. Click **Connect**

**Why Anonymous?** 
- The JWT token is already in the Authorization header
- Power BI doesn't need additional authentication
- This prevents double authentication issues

## Step 5: Create Reusable Connection Function

To avoid repeating the token in every query, create a function:

### Create Token Parameter:

1. In Power Query Editor, click **Home** → **Manage Parameters** → **New Parameter**
2. Configure:
   - **Name**: `JWTToken`
   - **Description**: `JWT Bearer Token (valid 24 hours)`
   - **Type**: Text
   - **Current Value**: Paste your JWT token
3. Click **OK**

### Create Connection Function:

```m
let
    GetODataWithAuth = (entityName as text) =>
    let
        url = "https://reporting.api.myezrewards.com/odata/" & entityName,
        headers = [
            Authorization = "Bearer " & JWTToken,
            #"Content-Type" = "application/json"
        ],
        source = Json.Document(Web.Contents(url, [Headers=headers])),
        value = source[value],
        toTable = Table.FromRecords(value)
    in
        toTable
in
    GetODataWithAuth
```

### Use the Function:

```m
// Get Users
let
    Source = GetODataWithAuth("Users")
in
    Source

// Get TrackingLogins with expansion
let
    Source = GetODataWithAuth("TrackingLogins?$expand=User")
in
    Source
```

### Benefits:
- ✅ Update token in one place (parameter)
- ✅ Reuse across all queries
- ✅ Easy token refresh when expired
- ✅ Cleaner, more maintainable code

## Step 4: Load Available Entities

Power BI will show all available OData entities:

- ✅ Users
- ✅ TrackingLogins
- ✅ TrackingActivities
- ✅ TrackingImpressions
- ✅ Rewards
- ✅ RewardBrands
- ✅ RewardCountries
- ✅ Partners
- ✅ PartnerCategories

Select the entities you want to import and click **Load**.

## Step 5: Transform Data (Power Query)

### Apply OData Filters in Power Query

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/Users?$filter=IsActive eq true"),
    value = Source[value]
in
    value
```

### Expand Related Entities

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/TrackingLogins?$expand=User"),
    value = Source[value],
    expanded = Table.ExpandRecordColumn(value, "User", 
        {"Id", "Email", "FirstName", "LastName"}, 
        {"User.Id", "User.Email", "User.FirstName", "User.LastName"})
in
    expanded
```

### Apply Date Filters

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/TrackingActivities?$filter=CreatedAt gt 2024-01-01"),
    value = Source[value]
in
    value
```

## Step 6: Create Relationships

Power BI can auto-detect relationships, or create manually:

1. Click **Model** view (left sidebar)
2. Drag from `TrackingLogins[UserId]` to `Users[Id]`
3. Set cardinality: **Many to One**
4. Set cross-filter direction: **Single** or **Both**

### Common Relationships:

```
TrackingLogins[UserId] → Users[Id]
TrackingActivities[UserId] → Users[Id]
TrackingActivities[RewardId] → Rewards[Id]
TrackingImpressions[UserId] → Users[Id]
TrackingImpressions[RewardId] → Rewards[Id]
Users[PartnerId] → Partners[Id]
```

## Step 7: Create Visualizations

### Example 1: User Login Trends

**Visual**: Line Chart
- **X-Axis**: `LoginTime` (by Month)
- **Y-Axis**: Count of `Id`
- **Legend**: None
- **Title**: "User Logins Over Time"

### Example 2: Top Rewards by Activity

**Visual**: Bar Chart
- **Y-Axis**: `Reward.Name`
- **X-Axis**: Count of `TrackingActivities[Id]`
- **Sort**: Descending by count
- **Title**: "Most Popular Rewards"

### Example 3: Active Users by Organization

**Visual**: Treemap
- **Group**: `AccountsUsersOrgUnits.Name`
- **Values**: Count of `Users[Id]`
- **Title**: "Users by Organization Unit"

### Example 4: User Activity Heatmap

**Visual**: Matrix
- **Rows**: `User.Email`
- **Columns**: `CreatedAt` (by Month)
- **Values**: Count of activities
- **Title**: "User Activity Heatmap"

### Example 5: Reward Impressions vs Activities

**Visual**: Scatter Chart
- **X-Axis**: Count of `TrackingImpressions`
- **Y-Axis**: Count of `TrackingActivities`
- **Details**: `Reward.Name`
- **Title**: "Reward Engagement Analysis"

## Step 8: Add DAX Measures

### Total Active Users

```dax
Total Active Users = 
CALCULATE(
    DISTINCTCOUNT(Users[Id]),
    Users[IsActive] = TRUE
)
```

### Login Rate (Last 30 Days)

```dax
Recent Logins = 
CALCULATE(
    COUNT(TrackingLogins[Id]),
    TrackingLogins[LoginTime] >= TODAY() - 30
)
```

### Average Activities Per User

```dax
Avg Activities Per User = 
DIVIDE(
    COUNT(TrackingActivities[Id]),
    DISTINCTCOUNT(TrackingActivities[UserId])
)
```

### Cache Age Indicator

```dax
Cache Age (Minutes) = 
DATEDIFF(
    MAX(Users[CachedAt]),
    NOW(),
    MINUTE
)
```

### Most Active Day of Week

```dax
Activity by Day = 
CALCULATE(
    COUNT(TrackingActivities[Id]),
    ALLEXCEPT(TrackingActivities, TrackingActivities[CreatedAt])
)
```

## Step 9: Create Dashboard

### Sample Dashboard Layout:

```
┌─────────────────────────────────────────────────────┐
│  EZ Loyalty Analytics Dashboard                     │
├─────────────────────────────────────────────────────┤
│  KPI Cards:                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │  10,523  │ │  45,231  │ │   892    │           │
│  │  Users   │ │  Logins  │ │ Rewards  │           │
│  └──────────┘ └──────────┘ └──────────┘           │
├─────────────────────────────────────────────────────┤
│  ┌────────────────────┐  ┌────────────────────┐   │
│  │ Login Trends       │  │ Top Rewards        │   │
│  │ (Line Chart)       │  │ (Bar Chart)        │   │
│  │                    │  │                    │   │
│  └────────────────────┘  └────────────────────┘   │
├─────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────┐   │
│  │ User Activity Heatmap (Matrix)             │   │
│  │                                            │   │
│  └────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────────────────┐   │
│  │ Org Units    │  │ Activity Timeline        │   │
│  │ (Treemap)    │  │ (Area Chart)             │   │
│  └──────────────┘  └──────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

## Step 10: Add Slicers (Filters)

Add interactive filters:

1. **Date Range Slicer**
   - Field: `TrackingActivities[CreatedAt]`
   - Type: Between

2. **Organization Unit Slicer**
   - Field: `AccountsUsersOrgUnits[Name]`
   - Type: Dropdown

3. **Active Users Only**
   - Field: `Users[IsActive]`
   - Type: Checkbox

4. **Reward Category**
   - Field: `Rewards[Category]`
   - Type: List

## Step 11: Publish to Power BI Service

### Publish Report:

1. Click **File** → **Publish** → **Publish to Power BI**
2. Select workspace (e.g., "EZ Loyalty Reports")
3. Click **Select**

### Set Up Scheduled Refresh:

1. Go to Power BI Service (app.powerbi.com)
2. Find your dataset
3. Click **Settings** → **Scheduled refresh**
4. Configure:
   - **Refresh frequency**: Daily, Hourly, etc.
   - **Time zone**: Your timezone
   - **Time**: When to refresh
5. Add **Gateway** if using on-premises data
6. Click **Apply**

### Configure Data Source Credentials:

1. In dataset settings
2. Click **Edit credentials**
3. Enter your JWT token or API key
4. Set **Privacy level**: Organizational
5. Click **Sign in**

## Step 12: Share with Users

### Option A: Share Report

1. Open report in Power BI Service
2. Click **Share**
3. Enter email addresses
4. Set permissions:
   - ✅ Allow recipients to share
   - ✅ Allow recipients to build content
5. Click **Share**

### Option B: Create App

1. In workspace, click **Create app**
2. Add reports and dashboards
3. Configure navigation
4. Set permissions
5. Click **Publish app**

### Option C: Embed in Website

1. Click **File** → **Embed** → **Publish to web**
2. Copy embed code
3. Add to your website

## Advanced Features

### Row-Level Security (RLS)

Ensure users only see their partner's data:

```dax
[PartnerId] = USERNAME()
```

Or use dynamic security with Azure AD groups.

### Incremental Refresh

For large datasets:

1. Define date range parameter
2. Set refresh policy:
   - **Archive data**: Older than 1 year
   - **Incrementally refresh**: Last 30 days

### Real-Time Streaming

Use Power BI streaming datasets for real-time updates:

1. Create streaming dataset
2. Push data via REST API
3. Display in real-time dashboard

## Sample Power Query Templates

### Template 1: All Active Users with Org Units

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/Users?$filter=IsActive eq true&$expand=AccountsUsersOrgUnits"),
    value = Source[value],
    expanded = Table.ExpandListColumn(value, "AccountsUsersOrgUnits"),
    expandedOrgUnits = Table.ExpandRecordColumn(expanded, "AccountsUsersOrgUnits", 
        {"Id", "Name", "OrgUnitId"}, 
        {"OrgUnit.Id", "OrgUnit.Name", "OrgUnit.OrgUnitId"})
in
    expandedOrgUnits
```

### Template 2: Recent Activities with User and Reward

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/TrackingActivities?$filter=CreatedAt gt 2024-01-01&$expand=User,Reward"),
    value = Source[value],
    expandedUser = Table.ExpandRecordColumn(value, "User", 
        {"Id", "Email", "FirstName", "LastName"}, 
        {"User.Id", "User.Email", "User.FirstName", "User.LastName"}),
    expandedReward = Table.ExpandRecordColumn(expandedUser, "Reward", 
        {"Id", "Name", "Description"}, 
        {"Reward.Id", "Reward.Name", "Reward.Description"})
in
    expandedReward
```

### Template 3: Login Summary by Month

```m
let
    Source = OData.Feed("https://reporting.api.myezrewards.com/odata/TrackingLogins?$expand=User"),
    value = Source[value],
    addedMonth = Table.AddColumn(value, "Month", each Date.StartOfMonth([loginTime])),
    addedYear = Table.AddColumn(addedMonth, "Year", each Date.Year([loginTime])),
    grouped = Table.Group(addedYear, {"Month", "Year"}, {
        {"LoginCount", each Table.RowCount(_), Int64.Type},
        {"UniqueUsers", each List.Count(List.Distinct([userId])), Int64.Type}
    })
in
    grouped
```

## Complete Walkthrough: From API Key to Power BI Report

### Step-by-Step Guide:

#### 1. Get Your API Key
Contact your administrator to get your partner API key.

#### 2. Exchange API Key for JWT Token

**PowerShell:**
```powershell
# Replace with your actual API key
$apiKey = "your-partner-api-key-here"

# Get JWT token
$headers = @{ "apikey" = $apiKey }
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers -Method Get

# Display token
Write-Host "JWT Token:"
Write-Host $response.token
Write-Host "`nPartner ID: $($response.partnerId)"
Write-Host "Partner Name: $($response.partnerName)"
Write-Host "Valid for: 24 hours"

# Copy token to clipboard (Windows)
$response.token | Set-Clipboard
Write-Host "`nToken copied to clipboard!"
```

#### 3. Open Power BI Desktop
- Download from: https://powerbi.microsoft.com/desktop/
- Launch Power BI Desktop

#### 4. Connect to Your API

**Method 1: Quick Connect (Single Entity)**

1. Click **Get Data** → **Web**
2. Select **Advanced**
3. URL: `https://reporting.api.myezrewards.com/odata/Users`
4. Add header:
   - Name: `Authorization`
   - Value: `Bearer [paste-your-token-here]`
5. Click **OK**
6. Select **Anonymous** authentication
7. Click **Connect**

**Method 2: Parameterized Connection (Recommended)**

1. Click **Home** → **Manage Parameters** → **New Parameter**
2. Create parameter:
   - Name: `JWTToken`
   - Type: Text
   - Current Value: [paste your JWT token]
3. Click **OK**

4. Click **Get Data** → **Blank Query**
5. Open **Advanced Editor**
6. Paste this code:
```m
let
    url = "https://reporting.api.myezrewards.com/odata/Users",
    headers = [
        Authorization = "Bearer " & JWTToken
    ],
    source = Json.Document(Web.Contents(url, [Headers=headers])),
    value = source[value],
    toTable = Table.FromRecords(value)
in
    toTable
```
7. Click **Done**
8. Rename query to "Users"

#### 5. Load More Entities

Repeat for each entity you need:

**TrackingLogins:**
```m
let
    url = "https://reporting.api.myezrewards.com/odata/TrackingLogins?$expand=User",
    headers = [Authorization = "Bearer " & JWTToken],
    source = Json.Document(Web.Contents(url, [Headers=headers])),
    value = source[value],
    toTable = Table.FromRecords(value)
in
    toTable
```

**TrackingActivities:**
```m
let
    url = "https://reporting.api.myezrewards.com/odata/TrackingActivities?$expand=User,Reward",
    headers = [Authorization = "Bearer " & JWTToken],
    source = Json.Document(Web.Contents(url, [Headers=headers])),
    value = source[value],
    toTable = Table.FromRecords(value)
in
    toTable
```

#### 6. Create Relationships

1. Click **Model** view (left sidebar)
2. Drag from `TrackingLogins[userId]` to `Users[id]`
3. Repeat for other relationships

#### 7. Build Your First Visual

1. Click **Report** view
2. Select **Line Chart**
3. Drag `TrackingLogins[loginTime]` to X-axis
4. Drag `TrackingLogins[id]` to Y-axis (will auto-count)
5. Your first chart is ready!

#### 8. Refresh Token (After 24 Hours)

When token expires:

1. Run PowerShell script again to get new token
2. In Power BI: **Home** → **Manage Parameters**
3. Update `JWTToken` parameter with new token
4. Click **OK**
5. Click **Refresh** to reload data

## Troubleshooting

### Issue: "Unable to connect to data source"

**Solution**: Check JWT token expiration. Tokens expire after 24 hours.

```powershell
# Get new token
$apiKey = "YOUR_API_KEY"
$headers = @{ "apikey" = $apiKey }
$response = Invoke-RestMethod -Uri "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" -Headers $headers -Method Get
$token = $response.token

# Update in Power BI: Home → Manage Parameters → JWTToken
```

### Issue: "Query timeout"

**Solution**: Use OData filters to reduce data volume:

```
?$filter=CreatedAt gt 2024-01-01&$top=10000
```

### Issue: "Relationship not detected"

**Solution**: Manually create relationships in Model view. Ensure key columns have matching data types.

### Issue: "Refresh fails in Power BI Service"

**Solution**: 
1. Check data source credentials
2. Verify API is accessible from Power BI Service
3. Use Power BI Gateway if API is on-premises

## Best Practices

1. **Use OData Filters** - Filter data at source, not in Power BI
2. **Limit Data Volume** - Use `$top` and date filters
3. **Cache Awareness** - Display `cachedAt` field to show data freshness
4. **Incremental Refresh** - For large historical datasets
5. **Parameterize Tokens** - Store JWT tokens as parameters for easy updates
6. **Test Performance** - Monitor query times and optimize
7. **Document Formulas** - Add descriptions to DAX measures
8. **Version Control** - Save .pbix files in source control

## Demo Report Ideas

### 1. Executive Dashboard
- Total users, logins, activities
- Trends over time
- Top rewards
- Organization breakdown

### 2. User Engagement Report
- Active vs inactive users
- Login frequency
- Activity heatmap
- Engagement scores

### 3. Reward Performance
- Most viewed rewards
- Conversion rates (impressions → activities)
- Popular categories
- Brand analysis

### 4. Organization Analytics
- Users by org unit
- Activity by department
- Comparative analysis
- Growth trends

## Resources

- **Power BI Documentation**: https://docs.microsoft.com/power-bi/
- **OData Connector**: https://docs.microsoft.com/power-bi/connect-data/desktop-connect-odata
- **DAX Reference**: https://dax.guide/
- **Power Query M**: https://docs.microsoft.com/powerquery-m/

## Next Steps

1. ✅ Download Power BI Desktop
2. ✅ Get JWT token from your API
3. ✅ Connect to OData feed
4. ✅ Load Users and TrackingLogins entities
5. ✅ Create relationships
6. ✅ Build first visualization
7. ✅ Publish to Power BI Service
8. ✅ Share with stakeholders

Power BI + OData is a powerful combination that showcases your API's capabilities with zero custom code! 🚀
