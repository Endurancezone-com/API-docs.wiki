# API Documentation & Testing Tools

## 📚 Documentation Navigation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[Field Query Guide →](Reporting-Api-Field-Query-Guide)** - Detailed field-level queries
- **[Testing Examples →](Reporting-Api-Testing-Examples)** - Practical code examples

---

## Built-in Documentation Options

The API ships with several ways to learn what it offers and to try it out, and they all serve different purposes. In short:

- **Swagger UI** answers "what can I call, and let me try it". It is a web page that lists the endpoints.
- **`$metadata`** answers "what exactly does each data type look like". It is a machine-readable description of every field.
- **The service document** answers "which data sets exist". It is a short list of the entity sets.
- **The `/docs` site** answers "how do I use this in practice". It hosts the written guides, and the API serves it at `/docs` on the same host.

Swagger and the written guides are served by the API itself, in every environment, so you do not need to install anything to read them.

### 1. Swagger UI (Interactive API Documentation)

**What it is:** a web page, generated from the API's own code, that lists every endpoint with its parameters and example responses, and lets you run requests from your browser. **Use it when** you are exploring for the first time, checking what an endpoint returns, or showing a colleague how the API behaves. Because it is generated from the code, it is always in step with the running API.

**URL**: `https://reporting.api.myezrewards.com/swagger`

**Available in**: All environments

**Features**:
- Interactive API testing
- View all endpoints
- Test authentication
- See request/response schemas
- Try out queries directly in browser

**How to Use**:
1. Run the API: `dotnet run`
2. Navigate to `https://reporting.api.myezrewards.com/swagger`
3. Click "Authorize" button
4. Enter your `apikey` in the ApiKey field
5. Enter your JWT token in the Bearer field (without "Bearer" prefix)
6. Click "Authorize"
7. Try out any endpoint

**Limitations**: 
- Standard Swagger doesn't provide OData query builder UI
- You'll need to manually construct OData queries in the URL

---

### 2. OData Metadata Endpoint (Standard OData Documentation)

**What it is:** the OData "schema". It is an XML document listing every entity (such as `Rewards` or `TrackingLogins`), each property with its data type, and the relationships you can `$expand`. **Use it when** you need the exact spelling or type of a field before writing a `$filter` or `$select`, or when a tool (such as Power BI or an OData client library) needs to read the model. It is aimed at tools and developers rather than at casual reading. Remember that the metadata describes what the model contains, but some endpoints (the high-volume ones) accept only a limited `$filter` even though the field exists.

**URL**: `https://reporting.api.myezrewards.com/odata/$metadata`

**Available in**: All environments

**Features**:
- Complete EDM (Entity Data Model) in XML format
- Lists all entity types and their properties
- Shows relationships between entities
- Describes navigation properties
- Standard OData format

**Example Response** (the block for one entity type, showing every property of the Partners record; the real document contains one such block for each entity type, plus a container listing the entity sets):
```xml
<?xml version="1.0" encoding="utf-8"?>
<edmx:Edmx Version="4.0" xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx">
  <edmx:DataServices>
    <Schema Namespace="Default" xmlns="http://docs.oasis-open.org/odata/ns/edm">
      <EntityType Name="RewardPartner">
        <Key>
          <PropertyRef Name="Id"/>
        </Key>
        <Property Name="Id" Type="Edm.Int64" Nullable="false"/>
        <Property Name="Name" Type="Edm.String"/>
        <Property Name="Description" Type="Edm.String"/>
        <Property Name="LogoUrl" Type="Edm.String"/>
        <Property Name="WebsiteUrl" Type="Edm.String"/>
        <Property Name="IsActive" Type="Edm.Boolean"/>
        <Property Name="CreatedAt" Type="Edm.DateTimeOffset"/>
        <Property Name="UpdatedAt" Type="Edm.DateTimeOffset"/>
        <Property Name="CategoryId" Type="Edm.Int64"/>
      </EntityType>
    </Schema>
  </edmx:DataServices>
</edmx:Edmx>
```

**How to Use**:
- Open in browser with authentication headers
- Use tools like Postman or curl
- Import into OData client tools

---

### 3. OData Service Document

**What it is:** a small JSON list of the entity sets (the "tables") the API exposes. **Use it when** you want a quick answer to "which entities can I query?" or want to check that the API and your credentials are working before running something bigger. It contains names and URLs only: no field details (use `$metadata` for those).

**URL**: `https://reporting.api.myezrewards.com/odata/`

**Available in**: All environments

**Features**:
- Lists all available entity sets
- JSON format
- Quick reference of endpoints

**Example Response**:
```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata",
  "value": [
    { "name": "Partners", "kind": "EntitySet", "url": "Partners" },
    { "name": "PartnerCategories", "kind": "EntitySet", "url": "PartnerCategories" },
    { "name": "Rewards", "kind": "EntitySet", "url": "Rewards" },
    { "name": "RewardCountries", "kind": "EntitySet", "url": "RewardCountries" },
    { "name": "RewardBrands", "kind": "EntitySet", "url": "RewardBrands" },
    { "name": "TrackingActivities", "kind": "EntitySet", "url": "TrackingActivities" },
    { "name": "TrackingLogins", "kind": "EntitySet", "url": "TrackingLogins" },
    { "name": "TrackingImpressions", "kind": "EntitySet", "url": "TrackingImpressions" },
    { "name": "Users", "kind": "EntitySet", "url": "Users" },
    { "name": "UsersElastic", "kind": "EntitySet", "url": "UsersElastic" }
  ]
}
```

---

## Recommended Tools for OData APIs

You can call the API from any HTTP client, so the right tool depends on what you are doing:

| If you want to... | Pick | Why |
|---|---|---|
| Explore the API for the first time | **Swagger UI** | Nothing to install; fill in the Authorize box and click Try it out. |
| Check exact field names and types | **`$metadata`** | The authoritative schema. |
| See which data sets exist | **Service document** | One short call. |
| Save and re-run a set of requests, share with a team | **Postman** | Collections and environment variables. |
| Keep requests in source control alongside code | **REST Client** (VS Code) | Plain `.http` files that can be committed (use placeholders, not real tokens). |
| Build queries visually | **OData Explorer** | Point-and-click filters. |
| Query from .NET with LINQ | **LINQPad** | Strongly-typed queries and IntelliSense. |
| Feed a dashboard | See [Power BI Integration](Reporting-Api-Power-BI-Integration) | Scheduled refresh into reports. |

For copy-and-paste examples in PowerShell, curl and C#, see [Testing Examples](Reporting-Api-Testing-Examples).

### 1. **Postman** (Best for Testing)

Postman is a desktop application for building, saving and re-running HTTP requests. **Choose it when** you will be calling the API repeatedly, want to organise requests into folders, or want a team to share the same set of queries. Using an environment for the base URL, API key and token means you only update the token in one place when it expires (every 24 hours).

**Setup**:
1. Create new collection
2. Add environment variables:
   - `baseUrl`: `https://reporting.api.myezrewards.com`
   - `apiKey`: Your API key
   - `bearerToken`: Your JWT token
3. Set headers on collection level:
   - `apikey`: `{{apiKey}}`
   - `Authorization`: `Bearer {{bearerToken}}`

**Benefits**:
- Save and organize requests
- Environment variables
- Test automation
- Response visualization
- Collection sharing

**Example Collection Structure**:
```
Reporting API
├── Partners
│   ├── Get All Partners
│   ├── Get Partner by ID
│   ├── Filter Partners by Country
│   └── Search Partners
├── Rewards
│   ├── Get All Rewards
│   ├── Get Active Rewards
│   └── Filter by Country
└── Tracking
    ├── Get Activities
    ├── Get Logins
    └── Get Impressions
```

---

### 2. **OData Explorer** (Browser Extension)

A browser extension that offers a point-and-click query builder. **Choose it when** you prefer building filters visually over typing them. Note that it is a third-party tool, so check how it handles custom headers: the API needs your Bearer token on every request.

**Chrome Extension**: "OData Explorer"

**Features**:
- Visual query builder
- Browse entity sets
- Build filters visually
- See relationships
- Generate query URLs

---

### 3. **LINQPad** (For .NET Developers)

A third-party .NET scratchpad that can talk to OData services using LINQ. **Choose it when** you are a .NET developer who wants to write queries as code and see results in a grid.

**URL**: https://www.linqpad.net/

**Features**:
- Connect directly to OData services
- Write LINQ queries
- IntelliSense support
- Result visualization

**Example**:
```csharp
var context = new Container(new Uri("https://reporting.api.myezrewards.com/odata"));
context.SendingRequest2 += (s, e) => {
    e.RequestMessage.SetHeader("apikey", "your-api-key");
    e.RequestMessage.SetHeader("Authorization", "Bearer your-token");
};

var partners = context.Partners
    .Where(p => p.IsActive == true)
    .OrderBy(p => p.Name)
    .Take(10);
```

---

### 4. **REST Client (VS Code Extension)**

Lets you write requests in a plain text `.http` file and run them with a click inside VS Code. **Choose it when** you want lightweight, version-controllable requests without leaving your editor. Keep real keys and tokens out of files you commit.

**Extension**: "REST Client" by Huachao Mao

**Create file**: `api-tests.http`

**Example**:
```http
### Variables
@baseUrl = https://reporting.api.myezrewards.com
@apiKey = your-api-key-here
@bearerToken = your-jwt-token-here

### Get Token (exchange API key once)
GET {{baseUrl}}/api/authentication/getauthtoken
apikey: {{apiKey}}

### Get Partners
GET {{baseUrl}}/odata/Partners
Authorization: Bearer {{bearerToken}}

### Get Users with Filter
GET {{baseUrl}}/odata/Users?$filter=IsActive eq true
Authorization: Bearer {{bearerToken}}

### Get Tracking Activities
GET {{baseUrl}}/odata/TrackingActivities?$top=50&$orderby=CreatedAt desc
Authorization: Bearer {{bearerToken}}
```

---

## Quick Reference: Available Endpoints

A cheat sheet of the addresses you will use most. Entity sets under `/odata/` are queried with OData options (`$filter`, `$top`, and so on) and are paged: follow `@odata.nextLink` for more results. `$top` is capped at 1000 (`UsersElastic` differs). Entity sets marked high-volume accept only a limited `$filter` and use `searchAfter` for deep paging. Tokens last 24 hours, and some results are cached for 30 minutes. If you send a malformed OData query you get a `400` response with a JSON `{"error": {"code", "message"}}` body.

### When API is Running

**Swagger UI**:
```
https://reporting.api.myezrewards.com/swagger
```

**OData Metadata**:
```
https://reporting.api.myezrewards.com/odata/$metadata
```

**OData Service Document**:
```
https://reporting.api.myezrewards.com/odata/
```

**Entity Sets**:
```
https://reporting.api.myezrewards.com/odata/Partners
https://reporting.api.myezrewards.com/odata/PartnerCategories
https://reporting.api.myezrewards.com/odata/Rewards
https://reporting.api.myezrewards.com/odata/RewardCountries
https://reporting.api.myezrewards.com/odata/RewardBrands
https://reporting.api.myezrewards.com/odata/TrackingActivities    (high-volume)
https://reporting.api.myezrewards.com/odata/TrackingLogins         (high-volume)
https://reporting.api.myezrewards.com/odata/TrackingImpressions
https://reporting.api.myezrewards.com/odata/Users
https://reporting.api.myezrewards.com/odata/UsersElastic           (high-volume)
```

**REST Endpoints**:
```
https://reporting.api.myezrewards.com/api/authentication/getauthtoken
https://reporting.api.myezrewards.com/api/users/counts
https://reporting.api.myezrewards.com/api/users/cohorts
https://reporting.api.myezrewards.com/api/users/segments
https://reporting.api.myezrewards.com/api/users/elastic
https://reporting.api.myezrewards.com/api/authentication/partners
DELETE https://reporting.api.myezrewards.com/api/cache/clear
DELETE https://reporting.api.myezrewards.com/api/cache/clear/{cacheType}
DELETE https://reporting.api.myezrewards.com/api/cache/clear-all
```

---

## Testing Workflow

A simple end-to-end routine for verifying your access: start with Swagger to confirm your credentials work, then move to a saved tool such as Postman once you know which queries you need.

### Step 1: Start the API
```bash
cd C:\dev\Api\Reporting.Api\Reporting.Api
dotnet run
```

### Step 2: Open Swagger
Navigate to: `https://reporting.api.myezrewards.com/swagger`

### Step 3: Authenticate
1. Click "Authorize" button (top right)
2. Enter API Key in "ApiKey" section
3. Enter JWT token in "Bearer" section
4. Click "Authorize"

### Step 4: Test Endpoints
- Expand any endpoint
- Click "Try it out"
- Modify parameters if needed
- Click "Execute"
- View response

### Step 5: Build OData Queries
Use the endpoint URL and add OData query parameters:
```
/odata/Partners?$filter=IsActive eq true&$select=Id,Name&$top=20
```

---

## OData Query Cheat Sheet

OData query options are added to the URL after a `?` and joined with `&`. This is a quick reminder of the operators. Remember that the URL must be percent-encoded when sent by some tools (spaces become `%20`); most tools do this for you. The `/$count` path form is not supported, so use `$count=true&$top=0` to get a count.

### Filter Operators
```
eq  - Equal                    : $filter=Id eq 123
ne  - Not equal               : $filter=Id ne 123
gt  - Greater than            : $filter=CreatedAt gt 2024-01-01
ge  - Greater than or equal   : $filter=CreatedAt ge 2024-01-01
lt  - Less than               : $filter=CreatedAt lt 2024-12-31
le  - Less than or equal      : $filter=CreatedAt le 2024-12-31
and - Logical and             : $filter=Id eq 123 and IsActive eq true
or  - Logical or              : $filter=Type eq 'click' or Type eq 'view'
not - Logical not             : $filter=not (IsActive eq false)
```

### String Functions
```
contains    : $filter=contains(Name,'fitness')
startswith  : $filter=startswith(Name,'Gold')
endswith    : $filter=endswith(Name,'Gym')
tolower     : $filter=tolower(Name) eq 'gold gym'
toupper     : $filter=toupper(Name) eq 'GOLD GYM'
```

### Query Options
```
$select     : Choose fields           : $select=Id,Name
$filter     : Filter results          : $filter=IsActive eq true
$orderby    : Sort results            : $orderby=CreatedAt desc
$top        : Limit results           : $top=20
$skip       : Skip results            : $skip=40
$count      : Include count           : $count=true
$expand     : Include related data    : $expand=Partner
```

---

## Documentation Best Practices

A few habits that will save you time:


1. **Always check Swagger first** - It's the easiest way to explore the API
2. **Use $metadata for schema details** - When you need exact property types
3. **Save common queries in Postman** - Build a collection for your team
4. **Test incrementally** - Start simple, add complexity
5. **Check response structure** - OData wraps results in `value` array

---

## Troubleshooting Documentation Access

If you cannot reach or read one of the documentation pages, check the common causes below. If a request returns JSON with an `error` object, read its `message` first: it usually names the problem.

### Swagger Not Loading
- Verify URL: `https://reporting.api.myezrewards.com/swagger`

### 401 on Metadata Endpoint
- Metadata endpoint requires authentication
- Add `apikey` and `Authorization` headers
- Use Postman or curl with headers

### Can't See Entity Properties
- Check `$metadata` endpoint
- If a property is missing, check it against `$metadata` and the [Field Query Guide](Reporting-Api-Field-Query-Guide)

---

## Additional Resources

- **OData Documentation**: https://www.odata.org/documentation/
- **OData Query Tutorial**: https://www.odata.org/getting-started/basic-tutorial/
- **Swagger Documentation**: https://swagger.io/docs/
- **Postman Learning**: https://learning.postman.com/

---

## Summary

**For Interactive Testing**: Use **Swagger UI** at `/swagger`
- Best for quick testing and exploration
- Visual interface
- No additional tools needed

**For OData Schema**: Use **$metadata** endpoint
- Complete entity model
- Standard OData format
- Can be imported into tools

**For Production Use**: Use **Postman** or **REST Client**
- Save and organize requests
- Team collaboration
- Automated testing

All three options are available when you run the API!

---

## 📚 Related Documentation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[Field Query Guide →](Reporting-Api-Field-Query-Guide)** - Detailed field queries for each endpoint
- **[Testing Examples →](Reporting-Api-Testing-Examples)** - PowerShell, curl, and C# examples
