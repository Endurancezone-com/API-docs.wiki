# Field-Level Query Guide

Complete guide for querying specific fields in each API endpoint.

## 📚 Documentation Navigation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[← API Documentation](Reporting-Api-Documentation-And-Testing-Tools)** - Testing tools and Swagger
- **[Testing Examples →](Reporting-Api-Testing-Examples)** - Practical code examples

---

## How to read this guide

This guide lists every endpoint (called an *entity set* in OData), the fields you can ask for, and the queries that work in practice. You do not need to know OData already. These are the ideas you need.

**Entity set.** An entity set is just a named collection of records, like a table. `/odata/Rewards` is the "Rewards" collection. Each record in it is an *entity*. You fetch the whole collection (`/odata/Rewards`) or one record by its ID (`/odata/Rewards(123)`).

**Field and type.** A field is one piece of information on a record, for example `Title` on a reward. Each field has a type, shown in brackets in the lists below:

| Type | What it holds | How to write it in a `$filter` |
|------|---------------|--------------------------------|
| `string` | Text | In single quotes: `Status eq 'Active'` |
| `long` / `int` | Whole number | No quotes: `PartnerId eq 123` |
| `double` | Decimal number | No quotes: `DiscountAmt ge 10.5` |
| `bool` | true or false | Lowercase, no quotes: `IsActive eq true` |
| `DateTime` | Date and time | ISO 8601, no quotes: `CreatedAt ge 2024-01-01T00:00:00Z` |

Most fields can be empty (null). In a filter you test for that with `eq null` or `ne null`.

**Navigation properties and `$expand`.** Some records point to other records. A reward belongs to a brand, a login belongs to a user. These links are called *navigation properties*. By default the API does not load them, because that costs time. Add `$expand=Name` to the request to include them, for example `$expand=RewardBrand`. Expanded data appears nested inside each record. You can expand more than one at once (`$expand=User,Reward`) and sometimes expand inside an expand (`$expand=User($expand=AccountsUsersOrgUnits)`).

**Field names in queries versus responses.** Field names in this guide use PascalCase (`FirstName`, `CreatedAt`). Use exactly that spelling inside `$filter`, `$orderby`, `$select` and `$expand`. The JSON you get back on the collection endpoints uses camelCase (`firstName`, `createdAt`). The name is the same, only the first letter changes. So you filter on `CreatedAt` and read `createdAt`.

> The `Partners` endpoint and the by-ID endpoints for Partners, Rewards, Users, Reward Brands, Reward Countries, Partner Categories and Tracking Impressions go through the standard OData response format: property names start with a capital letter (`Id`, `FirstName`) and the response includes an `@odata.context` line. Their linked items (`RewardBrand`, `AccountsUsersOrgUnits` and so on) appear only when you `$expand` them. Tracking Activities and Tracking Logins by-id responses use the same lower-case style as their lists. Matching JSON keys case-insensitively in your client is the safest approach.

**What a list response looks like.** Collection endpoints return an object, not a bare array:

```json
{
  "@odata.count": 250,
  "value": [ { "id": 1 }, { "id": 2 } ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=1000&$top=1000"
}
```

- `value` always holds the records.
- `@odata.count` appears only when you ask for `$count=true`.
- `@odata.nextLink` appears only when there are more records. Call it as-is to get the next page. See [OData Query Examples](Reporting-Api-OData-Examples) for a full paging walkthrough and what a `400` error means.

**Two kinds of endpoint.** Standard endpoints (Partners, Rewards, TrackingImpressions, Users, RewardCountries, RewardBrands, PartnerCategories) support the whole `$filter` and `$orderby` language: any field, any combination, `and`/`or`, brackets and string functions. high-volume endpoints (TrackingActivities, TrackingLogins, UsersElastic) are built for large volumes and accept only the specific filters and sorts documented in their sections. Anything else returns `400 Bad Request` rather than being silently ignored.

**Dates.** Always write dates in ISO 8601 with a time and a `Z` (UTC), for example `2024-01-01T00:00:00Z`. On the high-volume endpoints a date-only value such as `2024-01-01` is also accepted and treated as midnight UTC, but the full form works everywhere.

**Every request is scoped to you.** The API reads your partner from your token and only returns your own data. You never pass a partner ID.

---

## Partners API - `/odata/Partners`

> The authenticated partner can only access their own partner record. This endpoint always returns one record.

**What it is.** This is your own partner profile: name, logo, website and whether the account is active. Use it as a quick check that your token works and to show partner branding in your own tools. There is only ever one record, so filtering and paging are rarely useful here.

**Fields most people use:** `Id`, `Name`, `LogoUrl`, `WebsiteUrl`, `IsActive`.

**Filtering and sorting.** Everything is supported, but with a single record there is little to filter.

### Available Fields

- `Id` (long) - Partner ID
- `Name` (string) - Partner name
- `Description` (string) - Partner description (mapped from `FooterCopyright`)
- `LogoUrl` (string) - Logo URL
- `WebsiteUrl` (string) - Partner website / rewards URL
- `IsActive` (bool) - True when Status is `'Active'`
- `CategoryId` (long) - Always null in current implementation
- `CreatedAt` (DateTime) - Always null in current implementation
- `UpdatedAt` (DateTime) - Always null in current implementation

### Navigation Properties (use `$expand`)
- `RewardRewards` - Rewards belonging to this partner (available via single-record endpoint)

**Example response, complete** (`GET /odata/Partners`, single record in `value`, no `$select`). This endpoint uses the standard OData format, so property names start with a capital letter and the response includes `@odata.context`:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners",
  "value": [
    {
      "Id": 123,
      "Name": "Example Partner",
      "Description": "(c) Example Partner",
      "LogoUrl": "https://example.com/logo.png",
      "WebsiteUrl": "https://rewards.example.com",
      "IsActive": true,
      "CreatedAt": null,
      "UpdatedAt": null,
      "CategoryId": null
    }
  ]
}
```

**Example response with `$select`** (`GET /odata/Partners?$select=Id,Name,WebsiteUrl,IsActive`). Only the selected fields come back:

```json
{
  "@odata.context": "https://reporting.api.myezrewards.com/odata/$metadata#Partners(Id,Name,WebsiteUrl,IsActive)",
  "value": [
    {
      "Id": 123,
      "Name": "Example Partner",
      "WebsiteUrl": "https://rewards.example.com",
      "IsActive": true
    }
  ]
}
```

**Gotchas**
- `CategoryId`, `CreatedAt` and `UpdatedAt` are always `null`. Do not build reports on them.
- `Description` is not a free-text description. It comes from the partner's footer copyright text.
- `GET /odata/Partners(123)` returns `404 Not Found` if `123` is not your own partner ID.
- `RewardRewards` (the `$expand` target) is only filled in on the single-record call `/odata/Partners(123)`. For all your rewards use the [Rewards endpoint](#rewards-api---odatarewards).
- This endpoint uses the standard OData format, so property names start with a capital letter and the response includes `@odata.context` (as in the examples above).

### Query Examples

#### Get Authenticated Partner
```
GET /odata/Partners
```

#### Get Partner by ID
```
GET /odata/Partners(123)
```

#### Select Specific Fields
```
GET /odata/Partners?$select=Id,Name,WebsiteUrl,IsActive
```

---

## Rewards API - `/odata/Rewards`

**What it is.** Rewards are the offers your members can claim: discounts, codes, deals and perks. Each record holds the title, discount details, where and when it is valid, which member levels can see it and how to claim it. Use this endpoint to list your catalogue, find active or featured offers, or join reward IDs from the tracking endpoints back to a name.

**Fields most people use:** `Id`, `Title`, `BrandName`, `DiscountString`, `IsActive`, `IsFeatured`, `ValidFrom`, `ValidUntil`, `ViewCount`.

**Filtering and sorting.** Standard, so every field listed below can be used in `$filter` and `$orderby`, including `contains()`, `startswith()` and `and`/`or` combinations.

### Available Fields

#### Identity & Basic Info
- `Id` (long) - Reward ID
- `Title` (string) - Reward title
- `Name` (string) - Reward name (same as Title)
- `SubTitleText` (string) - Subtitle text
- `Description` (string) - Offer description (same as OfferDescription)
- `OfferDescription` (string) - Offer description
- `BrandName` (string) - Brand name
- `BrandId` (long) - Associated brand ID
- `PartnerId` (long) - Associated partner ID
- `Status` (string) - Status string (e.g., `'Active'`)
- `IsActive` (bool) - True when Status is `'Active'`

#### Discount Information
- `DiscountAmt` (double) - Discount amount
- `DiscountCode` (string) - Discount code
- `DiscountString` (string) - Discount description

#### URLs & Links
- `BrowseUrl` (string) - Browse URL
- `RewardUrl` (string) - Reward claim URL
- `RewardUrlInstruction` (string) - Instructions for reward URL
- `MoreInfoUrl` (string) - More information URL

#### Status & Features
- `IsFeatured` (bool) - Is featured
- `IsHotOffer` (bool) - Is hot offer
- `PartnerHighlighted` (bool) - Is highlighted by partner
- `UseOneTimeRewardCodes` (bool) - Uses one-time codes
- `UseOneTimeQrRewardCodes` (bool) - Uses one-time QR codes
- `ViewCount` (int) - Number of views
- `SortOrder` (int) - Display sort order

#### Availability
- `LocationAll` (bool) - Available in all locations
- `LocationsList` (string) - Comma-separated location list
- `MemberLevelList` (string) - Comma-separated member level list
- `MinAvailLevel` (string) - Minimum availability level
- `ValidFrom` (DateTime) - Start date
- `ValidUntil` (DateTime) - End date
- `DateAdded` (DateTime) - Date reward was added
- `CreatedAt` (DateTime) - Same as DateAdded

#### Content
- `HowToClaim` (string) - Claim instructions
- `RewardTerms` (string) - Terms and conditions

#### Navigation Properties (use `$expand`)
- `RewardRewardOrgUnit` - Organisation units associated with the reward
- `RewardMemberlevels` - Member levels eligible for the reward
- `RewardLocations` - Locations where the reward is available
- `RewardRewardDiscountCountrys` - Countries where discount is valid
- `RewardBrand` - Brand details
- `RewardPartner` - Partner details

**Example response, complete** (`GET /odata/Rewards?$top=1`, no `$select`, no `$expand`):

```json
{
  "value": [
    {
      "id": 789,
      "name": "10% off sportswear",
      "description": "Get 10% off all sportswear.",
      "pointsCost": null,
      "isActive": true,
      "createdAt": "2023-11-20T09:00:00Z",
      "updatedAt": null,
      "partnerId": 123,
      "brandId": 55,
      "countryId": null,
      "status": "Active",
      "brandName": "Example Brand",
      "subTitleText": "Members only",
      "discountAmt": 10,
      "discountCode": "SAVE10",
      "discountString": "10% off",
      "howToClaim": "Show your membership card in store.",
      "isFeatured": true,
      "isHotOffer": false,
      "browseUrl": "https://rewards.example.com/sportswear",
      "locationAll": true,
      "locationsList": null,
      "memberLevelList": "Gold,Silver",
      "offerDescription": "Get 10% off all sportswear.",
      "partnerHighlighted": false,
      "dateAdded": "2023-11-20T09:00:00Z",
      "rewardTerms": "One use per member.",
      "rewardUrl": "https://rewards.example.com/sportswear/claim",
      "rewardUrlInstruction": "Open the link and enter your code.",
      "sortOrder": 1,
      "title": "10% off sportswear",
      "useOneTimeRewardCodes": false,
      "useOneTimeQrRewardCodes": false,
      "viewCount": 42,
      "minAvailLevel": "Silver",
      "moreInfoUrl": "https://rewards.example.com/sportswear/info",
      "validFrom": "2024-01-01T00:00:00Z",
      "validUntil": "2024-12-31T00:00:00Z",
      "rewardRewardOrgUnit": [],
      "rewardMemberlevels": [],
      "rewardLocations": [],
      "rewardRewardDiscountCountrys": [],
      "rewardBrand": null,
      "rewardPartner": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Rewards?$skip=1&$top=1"
}
```

With `$expand`, the linked items are filled in. For the complete shape of every expanded item and of the by-id response, see [Rewards](Reporting-Api-Rewards-Endpoints).

**Gotchas**
- `Name` and `Title` are the same value, `Description` and `OfferDescription` are the same value, and `CreatedAt` equals `DateAdded`.
- `UpdatedAt`, `PointsCost` and `CountryId` exist in the schema but are not populated (always `null`).
- Navigation properties come back as empty lists (`[]`) or `null` until you `$expand` them.
- `contains()` is case-sensitive. Use `contains(tolower(Title),'discount')` to ignore case.
- `LocationsList` and `MemberLevelList` are single comma-separated strings. Use the `RewardLocations` and `RewardMemberlevels` expands when you need them as proper lists.
- `@odata.nextLink` on this endpoint keeps your `$filter`, `$orderby`, `$select` and `$expand`, so you can follow it as is.
- Write dates in full ISO 8601 form (`2024-01-01T00:00:00Z`).

### Query Examples

#### Search by Title
```
GET /odata/Rewards?$filter=contains(Title,'Discount')
```

#### Get Active Rewards Only
```
GET /odata/Rewards?$filter=IsActive eq true
```

#### Get Featured Rewards
```
GET /odata/Rewards?$filter=IsFeatured eq true&$orderby=Title
```

#### Get Hot Offers
```
GET /odata/Rewards?$filter=IsHotOffer eq true
```

#### Filter by Partner
```
GET /odata/Rewards?$filter=PartnerId eq 123
```

#### Get Rewards with Discount Code
```
GET /odata/Rewards?$filter=DiscountCode ne null
```

#### Get Rewards by Discount Amount Range
```
GET /odata/Rewards?$filter=DiscountAmt ge 10 and DiscountAmt le 50
```

#### Select Specific Fields
```
GET /odata/Rewards?$select=Id,Title,DiscountString,IsActive,IsFeatured
```

#### Expand Brand and Partner
```
GET /odata/Rewards?$expand=RewardBrand,RewardPartner
```

#### Expand Member Levels and Locations
```
GET /odata/Rewards?$expand=RewardMemberlevels,RewardLocations
```

#### Complex Query - Active Featured Rewards
```
GET /odata/Rewards?$filter=IsActive eq true and IsFeatured eq true&$orderby=Title&$select=Id,Title,DiscountString
```

#### Get Rewards Valid in a Date Range
```
GET /odata/Rewards?$filter=ValidFrom le 2024-12-31T00:00:00Z and ValidUntil ge 2024-01-01T00:00:00Z
```

---

## Tracking Activities API - `/odata/TrackingActivities`

> **Built for high volume.** All data is automatically scoped to the authenticated partner. Deep pagination (beyond 10,000 records) uses `searchAfter` tokens automatically via `@odata.nextLink`.

**What it is.** An activity is one thing a member did with a reward, such as a click or a view, with the time it happened. Use it to measure engagement: which rewards get clicked, which members are most active, and how activity changes over time. It is the largest dataset in the API, which is why it accepts fewer filters.

**Fields most people use:** `CreatedAt`, `Type`, `UserId`, `RewardId`.

**Filtering and sorting.** Only the documented predicates work here (see below), and they must be joined with `and`. `or` is allowed only between `Type eq` tests. For `$orderby`, give a single field.

### Available Fields

- `Id` (long) - Activity ID
- `CreatedAt` (DateTime) - Activity timestamp
- `Type` (string) - Activity type (e.g., `'click'`, `'view'`, `'impression'`)
- `UserId` (long) - User ID
- `RewardId` (long) - Reward ID

### Navigation Properties (use `$expand`)
- `User` - User who performed the activity 
- `Reward` - Reward associated with the activity

### Supported `$filter` Fields
This endpoint supports filtering on: `CreatedAt` (gt/ge/lt/le), `UserId` (eq), `RewardId` (eq), `Type` (eq)

### Supported `$orderby` Fields
`CreatedAt` (default, descending), `UserId`, `RewardId`, `Type`

**Example response, complete** (`GET /odata/TrackingActivities?$expand=User,Reward&$top=1&$count=true`, no `$select`):

```json
{
  "@odata.count": 5230,
  "value": [
    {
      "id": 1001,
      "userId": 456,
      "rewardId": 789,
      "createdAt": "2024-01-15T10:32:00Z",
      "user": {
        "id": 456,
        "email": "member@example.com",
        "firstName": "Alex",
        "lastName": "Smith",
        "isActive": true,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": null,
        "dateJoined": null,
        "dateRenewed": null,
        "countryName": null,
        "renewalDate": null,
        "dateCancelled": null,
        "status": null,
        "memberLevel": null,
        "cancelMethod": null,
        "accountsUsersOrgUnits": null,
        "cachedAt": null
      },
      "reward": {
        "id": 789,
        "name": null,
        "description": null,
        "pointsCost": null,
        "isActive": null,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": null,
        "brandId": 55,
        "countryId": null,
        "status": null,
        "brandName": "Example Brand",
        "subTitleText": null,
        "discountAmt": null,
        "discountCode": null,
        "discountString": null,
        "howToClaim": null,
        "isFeatured": null,
        "isHotOffer": null,
        "browseUrl": null,
        "locationAll": null,
        "locationsList": null,
        "memberLevelList": null,
        "offerDescription": null,
        "partnerHighlighted": null,
        "dateAdded": null,
        "rewardTerms": null,
        "rewardUrl": null,
        "rewardUrlInstruction": null,
        "sortOrder": null,
        "title": "10% off sportswear",
        "useOneTimeRewardCodes": null,
        "useOneTimeQrRewardCodes": null,
        "viewCount": null,
        "minAvailLevel": null,
        "moreInfoUrl": null,
        "validFrom": null,
        "validUntil": null,
        "rewardRewardOrgUnit": null,
        "rewardMemberlevels": null,
        "rewardLocations": null,
        "rewardRewardDiscountCountrys": null,
        "rewardBrand": null,
        "rewardPartner": null
      },
      "type": "click",
      "cachedAt": "2024-01-15T10:40:12Z"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingActivities?$top=1&$skip=1&$expand=User,Reward"
}
```

The `user` and `reward` objects are shown complete: they contain every field of a member and of a reward, but only the few fields listed under Gotchas are filled in, and the rest are `null`.

**Gotchas**
- Filter `gt` and `ge` behave the same (both include the date you give), and so do `lt` and `le`. Use `CreatedAt ge ... and CreatedAt le ...` and treat both ends as inclusive.
- `Type eq` is an exact, case-sensitive match. `'click'` will not match `'Click'`.
- `UserId eq` and `RewardId eq` take whole numbers with no quotes.
- Filtering on any other field (for example `Id`, `CachedAt`), using an operator other than the ones listed, using `contains()`, or an `or` between anything other than `Type` returns `400`.
- Default order is newest first (`CreatedAt` descending). Only one `$orderby` field is allowed.
- Expanded `User` contains only `Id`, `Email`, `FirstName`, `LastName`, `IsActive`. Expanded `Reward` contains only `Id`, `Title`, `BrandName`, `BrandId`. Other fields on those objects are `null`.
- `CachedAt` is set to the time of your request on this endpoint, so it is not a data-age indicator here.
- `@odata.count` is only returned while you are inside the first 10,000 records. Once deep paging with `searchAfter` kicks in it is omitted.
- Treat the `searchAfter` token in `@odata.nextLink` as opaque. Do not build or edit it yourself.

### Query Examples

#### Get Activities by Type
```
GET /odata/TrackingActivities?$filter=Type eq 'click'
```

#### Get Activities for Specific User
```
GET /odata/TrackingActivities?$filter=UserId eq 456
```

#### Get Activities for Specific Reward
```
GET /odata/TrackingActivities?$filter=RewardId eq 789
```

#### Get Activities by Date Range
```
GET /odata/TrackingActivities?$filter=CreatedAt ge 2024-01-01T00:00:00Z and CreatedAt le 2024-01-31T23:59:59Z
```

#### Get Recent Activities (Last 24 Hours)
```
GET /odata/TrackingActivities?$filter=CreatedAt ge 2024-11-04T00:00:00Z&$orderby=CreatedAt desc
```

#### Expand User and Reward Data
```
GET /odata/TrackingActivities?$expand=User,Reward&$top=100
```

#### Complex Query - User Activity for a Specific Reward Type
```
GET /odata/TrackingActivities?$filter=UserId eq 456 and Type eq 'click'&$orderby=CreatedAt desc&$top=100
```

#### Get Multiple Activity Types
```
GET /odata/TrackingActivities?$filter=Type eq 'click' or Type eq 'view'
```

---

## Tracking Logins API - `/odata/TrackingLogins`

> **Built for high volume.** All data is automatically scoped to the authenticated partner. Deep pagination (beyond 10,000 records) uses `searchAfter` tokens automatically via `@odata.nextLink`.

**What it is.** One record per member login, with the time it happened. Use it to see how often and how recently members sign in, to build active-user or retention reports, or to find a member's last login.

**Fields most people use:** `LoginTime`, `UserId`.

**Filtering and sorting.** Only the documented predicates work here, joined with `and`: a date range on `LoginTime` and `UserId eq`. For `$orderby`, give a single field (`LoginTime` or `UserId`).

### Available Fields

- `Id` (long) - Login ID
- `LoginTime` (DateTime) - Login timestamp
- `UserId` (long) - User ID
- `CachedAt` (DateTime) - Timestamp when this record was fetched

### Navigation Properties (use `$expand`)
- `User` - User who logged in 

### Supported `$filter` Fields
This endpoint supports filtering on: `LoginTime` (gt/ge/lt/le), `UserId` (eq)

### Supported `$orderby` Fields
`LoginTime` (default, descending), `UserId`

**Example response, complete** (`GET /odata/TrackingLogins?$filter=UserId eq 456&$expand=User&$top=1`, no `$select`):

```json
{
  "value": [
    {
      "id": 5001,
      "userId": 456,
      "loginTime": "2024-01-15T08:05:00Z",
      "user": {
        "id": 456,
        "email": "member@example.com",
        "firstName": "Alex",
        "lastName": "Smith",
        "isActive": true,
        "createdAt": null,
        "updatedAt": null,
        "partnerId": null,
        "dateJoined": null,
        "dateRenewed": null,
        "countryName": null,
        "renewalDate": null,
        "dateCancelled": null,
        "status": null,
        "memberLevel": null,
        "cancelMethod": null,
        "accountsUsersOrgUnits": null,
        "cachedAt": null
      },
      "cachedAt": "2024-01-15T10:40:12Z"
    }
  ]
}
```

The `user` object is shown complete: it contains every field of a member, but only `id`, `email`, `firstName`, `lastName` and `isActive` are filled in, and the rest are `null`.

**Gotchas**
- As with activities, `gt` and `ge` both include the date you give, and `lt` and `le` both include it.
- Any `$filter` field other than `LoginTime` and `UserId`, any operator other than those shown, and any `or` returns `400`.
- Default order is newest login first (`LoginTime` descending).
- Expanded `User` contains only `Id`, `Email`, `FirstName`, `LastName`, `IsActive`.
- `CachedAt` is the time of your request, not an indicator of how old the data is.
- `@odata.count` is dropped once `searchAfter` deep paging starts (after the first 10,000 records).

### Query Examples

#### Get Logins for Specific User
```
GET /odata/TrackingLogins?$filter=UserId eq 456
```

#### Get Logins by Date Range
```
GET /odata/TrackingLogins?$filter=LoginTime ge 2024-01-01T00:00:00Z and LoginTime le 2024-01-31T23:59:59Z
```

#### Get Recent Logins (Last 7 Days)
```
GET /odata/TrackingLogins?$filter=LoginTime ge 2024-10-29T00:00:00Z&$orderby=LoginTime desc
```

#### Expand User Data
```
GET /odata/TrackingLogins?$filter=UserId eq 456&$expand=User
```

#### Get Latest Login for a User
```
GET /odata/TrackingLogins?$filter=UserId eq 456&$orderby=LoginTime desc&$top=1
```

---

## Tracking Impressions API - `/odata/TrackingImpressions`

> Check the `CachedAt` field for cache age. All records are automatically scoped to the authenticated partner. Standard `$skip`/`$top` pagination applies.

**What it is.** An impression is a record that a member was shown a reward, even if they did not click. Compare impressions with activities (clicks) to work out how well a reward converts. Use it for reach and visibility reporting.

**Fields most people use:** `RewardId`, `UserId`, `CreatedAt`.

**Filtering and sorting.** Standard, so any field can be filtered and sorted with the full `$filter` language.

### Available Fields

- `Id` (int) - Impression ID
- `UserId` (string) - User ID (stored as string)
- `RewardId` (long) - Reward ID
- `CreatedAt` (DateTime) - Impression timestamp
- `CachedAt` (DateTime) - Timestamp when this record was cached

### Navigation Properties (use `$expand`)
- `User` - User who viewed the reward
- `Reward` - Reward that was viewed
- `User($expand=AccountsUsersOrgUnits)` - Include user's organisation units

**Example response, complete** (`GET /odata/TrackingImpressions?$expand=User&$top=1`, no `$select`):

```json
{
  "value": [
    {
      "id": 90001,
      "userId": "456",
      "rewardId": 789,
      "createdAt": "2024-01-15T10:30:00Z",
      "user": {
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
        "accountsUsersOrgUnits": [
          { "id": 71, "userId": 456, "orgUnitId": 5, "createdAt": null, "name": "North Region" }
        ],
        "cachedAt": null
      },
      "reward": null,
      "cachedAt": "2024-01-15T10:20:00Z"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/TrackingImpressions?$skip=1&$top=1&$expand=User"
}
```

The `user` object is complete. A member with no org units has `"accountsUsersOrgUnits": []`. Without `$expand=User`, `user` is `null`. `reward` is always `null`.

**Gotchas**
- `UserId` here is a string (`"456"`), unlike the numeric `userId` on activities and logins. In a filter, quote it: `UserId eq '456'`.
- `Id` is a smaller whole number type (`int`) than the `long` IDs used elsewhere.
- The `Reward` expand is not populated on this endpoint and comes back `null`. Fetch reward details from [Rewards](#rewards-api---odatarewards) using `RewardId`.
- `User` is filled in only when you ask for it with `$expand=User` (or the org-unit variant) and the user can be found.
- `CachedAt` shows when this partner's impression data was cached. Data can be up to 30 minutes old.
- Use full ISO 8601 dates (`2024-01-01T00:00:00Z`) in `$filter`.

### Query Examples

#### Get Impressions for Reward
```
GET /odata/TrackingImpressions?$filter=RewardId eq 789
```

#### Get Impressions with User and Reward Details
```
GET /odata/TrackingImpressions?$expand=User,Reward&$select=Id,CreatedAt
```

#### Get Impressions with User and Org Units
```
GET /odata/TrackingImpressions?$expand=User($expand=AccountsUsersOrgUnits)
```

#### Date Range Query
```
GET /odata/TrackingImpressions?$filter=CreatedAt ge 2024-01-01T00:00:00Z&$orderby=CreatedAt desc
```

---

## Users API - `/odata/Users`

> All records are automatically scoped to the authenticated partner. OData `$filter`, `$orderby`, `$select`, `$top`, and `$skip` are all supported.

**What it is.** Your members: who they are, which tier they are on, when they joined, renewed or cancelled, and where they are. Use it as the master member list, for membership and churn reporting, and to look up a user from an ID you saw in the tracking data.

**Fields most people use:** `Id`, `Email`, `FirstName`, `LastName`, `IsActive`, `Status`, `MemberLevel`, `DateJoined`, `RenewalDate`, `DateCancelled`.

**Filtering and sorting.** Standard. Every field below can be filtered and sorted, including `contains()`, `startswith()`, `endswith()`, brackets and `or`.

**Personal data.** This endpoint returns names and email addresses. Handle and store the data in line with your own privacy obligations.

### Available Fields

#### Identity
- `Id` (long) - User ID
- `Email` (string) - Email address

#### Record Timestamps
- `CreatedAt` (DateTime) - Record creation timestamp
- `UpdatedAt` (DateTime) - Record last updated timestamp

#### Personal Info
- `FirstName` (string) - First name
- `LastName` (string) - Last name

#### Account Status
- `IsActive` (bool) - Is active
- `Status` (string) - Account status string (e.g., `'active'`)
- `DateJoined` (DateTime) - Date the member joined
- `RenewalDate` (DateTime) - Renewal date
- `DateRenewed` (DateTime) - Date last renewed
- `DateCancelled` (DateTime) - Date cancelled (if applicable)
- `CancelMethod` (string) - How the membership was cancelled
- `MemberLevel` (string) - Member tier or level

#### Relationships
- `PartnerId` (long) - Partner ID (automatically scoped)
- `CountryName` (string) - Country name

#### Navigation Properties (use `$expand`)
- `AccountsUsersOrgUnits` - Organisation units the user belongs to

#### Cache Metadata
- `CachedAt` (DateTime) - Time data was cached

**Example response, complete** (`GET /odata/Users?$top=2&$count=true`, no `$select`):

```json
{
  "@odata.count": 4800,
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
      "dateRenewed": "2024-06-01T00:00:00Z",
      "countryName": "United Kingdom",
      "renewalDate": "2025-06-01T00:00:00Z",
      "dateCancelled": null,
      "status": "active",
      "memberLevel": "Gold",
      "cancelMethod": null,
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    },
    {
      "id": 457,
      "email": "another@example.com",
      "firstName": "Sam",
      "lastName": "Jones",
      "isActive": false,
      "createdAt": null,
      "updatedAt": null,
      "partnerId": 123,
      "dateJoined": "2023-06-03T00:00:00Z",
      "dateRenewed": null,
      "countryName": "Brazil",
      "renewalDate": "2024-06-03T00:00:00Z",
      "dateCancelled": "2024-07-01T12:00:00Z",
      "status": "cancelled",
      "memberLevel": "Silver",
      "cancelMethod": "member",
      "accountsUsersOrgUnits": [],
      "cachedAt": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=2&$top=2"
}
```

`accountsUsersOrgUnits` is `[]` unless you add `$expand=AccountsUsersOrgUnits`, which fills it with items of the form `{ "id": 71, "userId": 456, "orgUnitId": 5, "createdAt": null, "name": "North Region" }`. `cachedAt` is `null` on list calls.

**Example response with `$select`** (`GET /odata/Users?$select=Id,Email,FirstName,LastName,IsActive,DateJoined&$top=2&$count=true`). Only the selected fields come back:

```json
{
  "@odata.count": 4800,
  "value": [
    {
      "id": 456,
      "email": "member@example.com",
      "firstName": "Alex",
      "lastName": "Smith",
      "isActive": true,
      "dateJoined": "2023-06-01T00:00:00"
    },
    {
      "id": 457,
      "email": "another@example.com",
      "firstName": "Sam",
      "lastName": "Jones",
      "isActive": true,
      "dateJoined": "2023-06-03T00:00:00"
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/Users?$skip=2&$top=2&$select=Id,Email,FirstName,LastName,IsActive,DateJoined"
}
```

**Gotchas**
- `Status` is a free-text string. Compare it exactly, and in the same case it is stored in (for example `'active'`). Use `tolower(Status) eq 'active'` to be safe.
- `contains()` is case-sensitive. Use `contains(tolower(Email),'test')` to ignore case.
- Org units are returned on the list endpoint only when you ask for them with `$expand=AccountsUsersOrgUnits`; on the single-record call `/odata/Users(123)` they also appear only with that `$expand`.
- Dates that were never set (for example `DateCancelled` for active members) are `null`.
- The `@odata.nextLink` keeps `$select`, `$expand`, `$filter` and `$orderby`, so you can follow it as is.
- `CachedAt` is set on the single-record call `/odata/Users(123)`. Data is cached for 30 minutes.

### Query Examples

#### Search by Email
```
GET /odata/Users?$filter=Email eq 'user@example.com'
```

#### Get Active Users Only
```
GET /odata/Users?$filter=IsActive eq true
```

#### Get Recently Joined Users
```
GET /odata/Users?$filter=DateJoined ge 2024-01-01T00:00:00Z&$orderby=DateJoined desc
```

#### Search by Name
```
GET /odata/Users?$filter=contains(FirstName,'John') or contains(LastName,'Smith')
```

#### Filter by Member Level
```
GET /odata/Users?$filter=MemberLevel eq 'Gold'
```

#### Filter by Status
```
GET /odata/Users?$filter=Status eq 'active'
```

#### Select Specific Fields
```
GET /odata/Users?$select=Id,Email,FirstName,LastName,IsActive,DateJoined
```

#### Expand Org Units
```
GET /odata/Users?$expand=AccountsUsersOrgUnits
```

---

## Users Elastic API - `/odata/UsersElastic`

> **Built for high volume.** Returns users who have logged in at least once. Deep pagination uses a `searchAfter` query parameter (a numeric user ID) when `$skip >= 10000`.

**What it is.** A fast, bulk view of members who have logged in at least once. Use it when you need to pull very large member lists for churn or engagement analysis and the [Users](#users-api---odatausers) endpoint is too slow. Members who never logged in do not appear here.

**Fields most people use:** `Id`, `Email`, `MemberLevel`, `Status`, `DateJoined`, `DateCancelled`.

**Filtering and sorting.** Very limited: the only `$filter` is `DateJoined le <date>`, and the only `$orderby` is `Id` ascending (which is also the default, and the order paging relies on).

### Available Fields

- `Id` (long) - User ID
- `Email` (string) - Email address
- `FirstName` (string) - First name
- `LastName` (string) - Last name
- `IsActive` (bool) - Is active
- `Status` (string) - Account status
- `MemberLevel` (string) - Member tier or level
- `AccountType` (string) - Account type
- `CountryName` (string) - Country name
- `DateJoined` (DateTime) - Date joined
- `RenewalDate` (DateTime) - Renewal date
- `DateRenewed` (DateTime) - Date last renewed
- `DateCancelled` (DateTime) - Date cancelled
- `CancelMethod` (string) - How the membership was cancelled

Default `$top` is 10000 for this endpoint (the 1000 cap on other endpoints is not enforced here).

### Supported `$filter` Fields
- `DateJoined` (le) - Filter users who joined on or before this date

**Example response** (`GET /odata/UsersElastic?$top=2`):

```json
{
  "value": [
    {
      "id": 456,
      "email": "member@example.com",
      "firstName": "Alex",
      "lastName": "Smith",
      "isActive": true,
      "status": "active",
      "memberLevel": "Gold",
      "accountType": "Individual",
      "countryName": "United Kingdom",
      "dateJoined": "2023-06-01T00:00:00Z",
      "renewalDate": "2024-06-01T00:00:00Z",
      "dateRenewed": null,
      "dateCancelled": null,
      "cancelMethod": null
    }
  ],
  "@odata.nextLink": "https://reporting.api.myezrewards.com/odata/UsersElastic?$skip=2&$top=2&searchAfter=457"
}
```

(The example shows one record, but with `$top=2` a full page would hold two. The `nextLink` is only returned for a full page.)

**Gotchas**
- Any `$filter` other than `DateJoined le <date>` returns `400` ("Only '$filter=DateJoined le <date>' is supported on UsersElastic"). Filter any other way in your own code once you have the data.
- `$orderby=Id desc` or any other field returns `400`. Only `$orderby=Id` (ascending) is allowed.
- The default `$top` is 10000 here, much larger than on other endpoints. Set `$top` yourself if you want smaller pages.
- If `$skip` is 10000 or more you must also pass `searchAfter`, otherwise you get `400`. The simplest approach is to keep following `@odata.nextLink`, which includes it. `searchAfter` must be a whole number (the last user ID on the previous page). Errors on these two checks use the same JSON error object as other 400 errors.
- A `@odata.nextLink` is only returned when you received a full page.
- Only users who have logged in at least once are returned.

### Query Examples

#### Get All Users with Login Data
```
GET /odata/UsersElastic
```

#### Filter by Join Date
```
GET /odata/UsersElastic?$filter=DateJoined le 2024-01-01T00:00:00Z
```

#### Paginated with Custom Page Size
```
GET /odata/UsersElastic?$top=10000&$skip=0
```

---

## User Analytics REST Endpoints

These three endpoints are plain REST calls (under `/api/users/`), not OData entity sets. They take no `$filter`, `$select` or `$top`. They return pre-calculated summary numbers about your membership, which is what you want for dashboards and churn reports. Calculations are done on your own members only and use the current UTC date and time.

**Gotchas for all three**
- A member counts as *active* when their `Status` is `active` (any capitalisation), they have not cancelled (or their cancellation date is still in the future), and their renewal date plus one year is still in the future.
- The JSON keys are camelCase (`totalUsers`, not `TotalUsers`), even though the fields are listed in PascalCase below.
- Rates are fractions between 0 and 1, so `0.25` means 25%.

### User Counts - `GET /api/users/counts`

Returns aggregated counts for churn metrics.

**Query Parameters:**
- `joinedBefore` (DateTime, optional) - Only include users who joined on or before this date
- `joinedAfter` (DateTime, optional) - Only include users who joined on or after this date

**Response Fields:**
- `TotalUsers` (int) - Total number of users
- `ActiveUsers` (int) - Users who are active, not cancelled, and not expired
- `ChurnedUsers` (int) - Total minus active
- `RenewedUsers` (int) - Users who have a `DateRenewed` value
- `CancelledUsers` (int) - Users who have a `DateCancelled` value
- `ExpiredUsers` (int) - Users with expired renewal who have not renewed
- `AtRiskUsers` (int) - Always 0; calculated separately based on login activity

**Examples:**
```
GET /api/users/counts
GET /api/users/counts?joinedAfter=2024-01-01&joinedBefore=2024-12-31
```

**What it is and when to use it.** A single snapshot of how many members you have and how many have stayed, renewed, cancelled or lapsed. Use the `joinedAfter` and `joinedBefore` filters to look at one intake of members, for example everyone who joined in 2024.

**Example response:**
```json
{
  "totalUsers": 4800,
  "activeUsers": 3900,
  "churnedUsers": 900,
  "renewedUsers": 1500,
  "cancelledUsers": 600,
  "expiredUsers": 300,
  "atRiskUsers": 0
}
```

**Gotchas**
- `atRiskUsers` is always `0`. Use the `highRiskCount` in [User Segments](#user-segments---get-apiuserssegments) instead.
- The groups overlap. A member can be both renewed and cancelled, so do not expect the individual counts to add up to the total.
- `joinedBefore` and `joinedAfter` both include the date you give.

### User Cohorts - `GET /api/users/cohorts`

Returns cohort retention data grouped by the month users joined (last 24 months).

**Response Fields (per cohort):**
- `CohortMonth` (string) - Month in `YYYY-MM` format
- `InitialUsers` (int) - Number of users who joined in this month
- `RemainingUsers` (int) - Currently active users from this cohort
- `ChurnedUsers` (int) - InitialUsers minus RemainingUsers
- `RetentionRate` (double) - Fraction of original cohort still active (0–1)
- `ChurnRate` (double) - Fraction of original cohort who churned (0–1)

**Example:**
```
GET /api/users/cohorts
```

**What it is and when to use it.** A cohort is the group of members who joined in the same calendar month. This view shows, for each month, how many joined and how many are still active today. Use it to see whether newer members stay as long as older ones.

**Example response:**
```json
[
  {
    "cohortMonth": "2024-06",
    "initialUsers": 120,
    "remainingUsers": 96,
    "churnedUsers": 24,
    "retentionRate": 0.8,
    "churnRate": 0.2
  }
]
```

**Gotchas**
- Only the most recent 24 months that have joiners are returned, newest first.
- Months with no new members are not listed.
- It uses the same "active" rule as above, so a member who joined years ago is judged by their status today, not at the end of their first month.

### User Segments - `GET /api/users/segments`

Returns churn rates segmented by country and member level (top 5 of each).

**Response Fields (per segment):**
- `Segment` (string) - Segment name (country name or member level)
- `Category` (string) - `'Country'` or `'MemberLevel'`
- `TotalUsers` (int) - Total users in this segment
- `HighRiskCount` (int) - Users whose renewal is expiring within 30 days
- `ChurnRate` (double) - Fraction of segment that is churned (0–1)

**Example:**
```
GET /api/users/segments
```

**What it is and when to use it.** Breaks your membership into groups (by country and by member level) and tells you which groups are losing members fastest. Use it to decide where to focus retention effort.

**Example response:**
```json
[
  {
    "segment": "United Kingdom",
    "category": "Country",
    "totalUsers": 2100,
    "highRiskCount": 85,
    "churnRate": 0.31
  },
  {
    "segment": "Gold",
    "category": "MemberLevel",
    "totalUsers": 900,
    "highRiskCount": 40,
    "churnRate": 0.18
  }
]
```

**Gotchas**
- At most 10 rows come back: the 5 highest-churn countries and the 5 highest-churn member levels, merged and sorted by `churnRate` (highest first). Small or low-churn segments may not be shown.
- Members with no country or level are grouped under `"Unknown"`.
- Here "churned" means not active, or cancelled, or expired without renewing.

---

## Reward Countries API - `/odata/RewardCountries`

**What it is.** A reference list of countries that rewards can be tied to. Use it to turn a country ID into a name or code, for instance when you expand `RewardRewardDiscountCountrys` on a reward. This is a lookup list, not partner-specific data.

**Fields most people use:** `Id`, `Name`, `Code`.

**Filtering and sorting.** Standard, so any field can be filtered and sorted. Results are cached for 30 minutes per distinct query.

**Example response** (`GET /odata/RewardCountries?$top=2&$orderby=Name asc`):

```json
{
  "value": [
    { "id": 12, "name": "Australia", "code": "AU", "createdAt": null, "updatedAt": null },
    { "id": 77, "name": "United Kingdom", "code": "GB", "createdAt": null, "updatedAt": null }
  ]
}
```

**Gotchas**
- `CreatedAt` and `UpdatedAt` are always `null`.
- `contains()` is case-sensitive. `'united'` will not match `'United Kingdom'`.
- This list is not limited to your partner. You see the shared list of countries.

### Available Fields

- `Id` (long) - Country ID
- `Name` (string) - Country name
- `Code` (string) - Country code
- `CreatedAt` (DateTime) - Always null in current implementation
- `UpdatedAt` (DateTime) - Always null in current implementation

### Query Examples

#### Get Country by Code
```
GET /odata/RewardCountries?$filter=Code eq 'UK'
```

#### Search by Name
```
GET /odata/RewardCountries?$filter=contains(Name,'United')
```

#### Order by Name
```
GET /odata/RewardCountries?$orderby=Name asc
```

---

## Reward Brands API - `/odata/RewardBrands`

> Brands are filtered by the authenticated partner. Data is cached for 30 minutes.

**What it is.** The brands behind your rewards (for example the retailer offering a discount), with a contact person and logo. Use it to group or label rewards by brand, or to show brand logos. Reward records carry a `BrandId` that matches `Id` here.

**Fields most people use:** `Id`, `Name`, `LogoUrl`, `Status`.

**Filtering and sorting.** Standard, so any field can be filtered and sorted.

**Example response** (`GET /odata/RewardBrands?$top=1`):

```json
{
  "value": [
    {
      "id": 55,
      "name": "Example Brand",
      "contactName": "Jo Bloggs",
      "logoUrl": "https://cdn.example.com/brands/example.png",
      "contactEmail": "brand-contact@example.com",
      "status": "Active"
    }
  ]
}
```

**Gotchas**
- `ContactName` and `ContactEmail` are personal data about a brand contact. Treat them accordingly.
- `contains()` is case-sensitive. Use `contains(tolower(Name),'nike')` to ignore case.
- `Status` is exact text. Match the case it is stored in (for example `'Active'`).
- Responses are cached for 30 minutes, so a new or edited brand can take up to that long to appear.

### Available Fields

- `Id` (long) - Brand ID
- `Name` (string) - Brand name
- `ContactName` (string) - Contact person name
- `LogoUrl` (string) - Logo URL
- `ContactEmail` (string) - Contact email address
- `Status` (string) - Status (e.g., `'Active'`)

### Query Examples

#### Search by Brand Name
```
GET /odata/RewardBrands?$filter=contains(Name,'Nike')
```

#### Get Brand by Status
```
GET /odata/RewardBrands?$filter=Status eq 'Active'
```

#### Select Key Fields
```
GET /odata/RewardBrands?$select=Id,Name,ContactName,LogoUrl,ContactEmail,Status
```

#### Order by Name
```
GET /odata/RewardBrands?$orderby=Name asc
```

---

## Partner Categories API - `/odata/PartnerCategories`

> Categories are filtered by the authenticated partner. Data is cached for 30 minutes.

**What it is.** The categories your partner uses to organise the rewards catalogue (for example "Fitness" or "Dining"), including whether each is visible and the order it is shown in. Use it to rebuild your category menu or to label and group rewards.

**Fields most people use:** `Id`, `Name`, `CategoryAlias`, `ShowCategory`, `SortOrder`.

**Filtering and sorting.** Standard, so any field can be filtered and sorted.

**Example response** (`GET /odata/PartnerCategories?$orderby=SortOrder asc&$top=1`):

```json
{
  "value": [
    {
      "id": 3,
      "name": "Fitness",
      "description": "Fitness",
      "categoryAlias": "fitness",
      "categoryImageUrl": "https://cdn.example.com/categories/fitness.png",
      "showCategory": true,
      "sortOrder": 1
    }
  ]
}
```

**Gotchas**
- `Description` is just a copy of `Name`. There is no separate description text.
- `contains()` is case-sensitive.
- Hidden categories are still returned. Filter with `ShowCategory eq true` for the ones that are visible.
- Responses are cached for 30 minutes.

### Available Fields

- `Id` (long) - Category ID
- `Name` (string) - Category name
- `Description` (string) - Category description (same value as Name)
- `CategoryAlias` (string) - Category alias
- `CategoryImageUrl` (string) - Category image URL
- `ShowCategory` (bool) - Whether category is visible
- `SortOrder` (int) - Display sort order

### Query Examples

#### Search by Name
```
GET /odata/PartnerCategories?$filter=contains(Name,'Fitness')
```

#### Get Visible Categories Only
```
GET /odata/PartnerCategories?$filter=ShowCategory eq true
```

#### Select Key Fields
```
GET /odata/PartnerCategories?$select=Id,Name,Description,CategoryAlias,CategoryImageUrl,ShowCategory,SortOrder
```

#### Order by Sort Order
```
GET /odata/PartnerCategories?$orderby=SortOrder asc
```

---

## Common Query Patterns

### Pagination
```
# Get first 20 items
GET /odata/Partners?$top=20

# Get items 21-40
GET /odata/Partners?$top=20&$skip=20
```

**What this does.** `$top` is how many records you want in this response. `$skip` is how many records to jump over first. Together they give you pages: `$top=20&$skip=20` means "skip the first 20 and give me the next 20". **Why use it.** You avoid downloading everything at once, and it keeps responses fast. Add a `$orderby` so the order is the same each time you fetch a page. Most endpoints return up to 1000 records when you do not set `$top`, and 1000 is the most you should ask for per page. You can also just follow `@odata.nextLink` instead of working out `$skip` yourself.

### Sorting
```
# Ascending
GET /odata/Rewards?$orderby=Title asc

# Descending
GET /odata/TrackingActivities?$orderby=CreatedAt desc

# Multiple fields
GET /odata/Users?$orderby=LastName asc,FirstName asc
```

**What this does.** `$orderby` sorts the results by a field. `asc` is smallest or A first, `desc` is largest or newest first. List several fields separated by commas to break ties (here, people with the same last name are sorted by first name). **Why use it.** Pages stay in a predictable order and the newest or alphabetical records come first. **Watch out.** The multi-field example only works on standard endpoints. The high-volume endpoints (TrackingActivities, TrackingLogins, UsersElastic) accept a single field only, and only the ones listed in their sections.

### Field Selection
```
# Select specific fields
GET /odata/Partners?$select=Id,Name,WebsiteUrl

# Select with filter
GET /odata/Rewards?$filter=IsActive eq true&$select=Id,Title,DiscountString
```

**What this does.** `$select` trims each record down to just the fields you list, using the PascalCase names. The JSON that comes back has those fields only, with camelCase keys (`id`, `title`, `discountString`). **Why use it.** Smaller responses are faster and easier to work with. **Watch out.** A field name that does not exist returns `400`. Navigation properties you `$expand` are still included even if you do not list them in `$select`.

### Counting
```
# Include the total number of matching records as "@odata.count"
GET /odata/Users?$count=true

# Count only (no records returned)
GET /odata/Users?$filter=IsActive eq true&$count=true&$top=0
```

> The `/$count` path segment (e.g. `/odata/Users/$count`) is **not** supported - use `$count=true`.
> For TrackingActivities and TrackingLogins, `@odata.count` is returned for pages served with `$skip` (the first 10,000 records); it is omitted once `searchAfter` deep paging is in use.

**What this does.** `$count=true` adds an `@odata.count` number to the response: the total number of records that match your filter, not just the number on this page. Adding `$top=0` returns that total with no records, so it is cheap. **Why use it.** To show "1,240 results" or to size a download before you start. Use the query option form only. The `/$count` URL form will not work.

### String Functions
```
# Contains (case-sensitive)
GET /odata/Partners?$filter=contains(Name,'Gym')

# Contains (case-insensitive)
GET /odata/Partners?$filter=contains(tolower(Name),'gym')

# Starts with
GET /odata/Rewards?$filter=startswith(Title,'Gold')

# Ends with
GET /odata/Users?$filter=endswith(Email,'@example.com')
```

**What this does.** These match part of a text field instead of the whole value. `contains` finds text anywhere, `startswith` and `endswith` check the beginning or end. Wrapping the field in `tolower()` lowercases it first, so search in lowercase to ignore capital letters. **Why use it.** Searching by partial name or email domain. **Watch out.** Plain `contains` is case-sensitive, so `'gym'` will not match `'Gym'`. These functions are for standard endpoints and are not accepted on the high-volume endpoints.

### Date Queries
```
# Greater than
GET /odata/TrackingActivities?$filter=CreatedAt gt 2024-01-01T00:00:00Z

# Date range
GET /odata/TrackingLogins?$filter=LoginTime ge 2024-01-01T00:00:00Z and LoginTime le 2024-01-31T23:59:59Z

# Today's data (example)
GET /odata/TrackingActivities?$filter=CreatedAt ge 2024-11-05T00:00:00Z
```

**What this does.** Compares a date field with a date you supply: `gt` after, `ge` on or after, `lt` before, `le` on or before. Joining a `ge` and an `le` with `and` makes a date range. **Why use it.** To look at one day, week or month rather than all history. **Watch out.** Dates are ISO 8601, never in quotes, and end with `Z` for UTC. The API does not know what "today" is, so put the actual date in. On the high-volume endpoints `gt` behaves like `ge` and `lt` like `le`, so both ends of a range include the boundary.

### Null Checks
```
# Is null
GET /odata/Rewards?$filter=DiscountCode eq null

# Is not null
GET /odata/Rewards?$filter=DiscountCode ne null
```

**What this does.** `eq null` finds records where a field is empty, `ne null` finds records where it has a value. **Why use it.** To find rewards with or without a code, or members who have not cancelled (`DateCancelled eq null`). **Watch out.** Write `null` in lowercase with no quotes. An empty string (`''`) is not the same as `null`. Only standard endpoints support this.

### Combining Filters
```
# AND
GET /odata/Rewards?$filter=IsActive eq true and IsFeatured eq true

# OR
GET /odata/TrackingActivities?$filter=Type eq 'click' or Type eq 'view'

# Complex (standard endpoints only)
GET /odata/Users?$filter=(IsActive eq true and MemberLevel eq 'Gold') or Status eq 'active'
```

**What this does.** `and` keeps only records that meet both conditions, `or` keeps records that meet either, and brackets control which part is worked out first, as in maths. **Why use it.** To narrow results to exactly what you want. **Watch out.** The `or` example uses TrackingActivities because that is the one place an `or` is allowed on a high-volume endpoint, and only between `Type eq` tests. Bracketed mixes of `and` and `or`, like the Users example, only work on standard endpoints. Anything not supported returns `400` with a message listing what is.

> **high-volume endpoints** (TrackingActivities, TrackingLogins, UsersElastic) accept only a limited `$filter` grammar: predicates joined with `and`; `or` is allowed only between `Type eq` predicates on TrackingActivities (`Type eq 'click' or Type eq 'view'`, or `Type in ('click','view')`). Anything else returns `400 Bad Request` listing the supported predicates.

---

## Tips for Effective Querying

1. **Always use $select** when you don't need all fields - it improves performance
2. **Use $top** to limit results and prevent large data transfers
3. **Add $orderby** for consistent pagination
4. **Use `$count=true&$top=0`** to get totals without retrieving data
5. **Combine filters** to narrow down results efficiently
6. **Use tolower()** for case-insensitive string searches
7. **Test queries in Swagger** before implementing in code
8. **Check $metadata** endpoint for exact field names and types

---

## Getting Field Information

### View All Available Fields
Navigate to the OData metadata endpoint:
```
GET https://reporting.api.myezrewards.com/odata/$metadata
```

This returns the complete schema with all entity types and their properties.

### Use Swagger UI
1. Navigate to `https://reporting.api.myezrewards.com/swagger`
2. Expand any endpoint
3. View the schema section for available fields
4. Try queries interactively

---

## 📚 Related Documentation

- **[← Reporting API Home](reporting-api-home)** - Overview and features
- **[← Quick Start Guide](Reporting-Api-Quick-Start)** - Setup instructions
- **[← API Documentation](Reporting-Api-Documentation-And-Testing-Tools)** - Testing tools
- **[Testing Examples →](Reporting-Api-Testing-Examples)** - PowerShell, curl, and C# code samples
