# Country API Documentation

This page documents the Country endpoint of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Countries](#get-countries)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the Country API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

Returns the list of countries the platform knows about. Use it to fill a country drop-down or to translate a country ID (for example the `countryId` on a partner, see [Partner End Points](PartnerController-API-Documentation#get-partner-by-slug)) into a name. The list changes rarely, so cache it in your application rather than calling it for every page view.

## Endpoints

### Get Countries

Retrieves every country.

**URL**: `/api/Country`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**Parameters**: none. There is no paging, filtering or sorting; the whole list is returned in one response, in no guaranteed order (sort on `order` or `name` yourself).

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of country objects (empty array if none)

| Field | Type | Description | Rules |
|-------|------|-------------|-------|
| `id` | integer (int64) | Country ID | |
| `name` | string | Country name | Up to 250 characters |
| `code` | string | The platform's short code for the country | Up to 20 characters |
| `isoCode` | string | ISO country code | Up to 3 characters |
| `status` | string | Status of the country record | Up to 20 characters |
| `order` | integer (nullable) | Suggested display order | `null` if not set |
| `favouritesLabel` | string | Label used for "favourites" in that country | Can be `null` |
| `domainReplaceFind` | string | Internal text-replacement setting | Can be `null`; you can ignore it |
| `domainReplaceText` | string | Internal text-replacement setting | Can be `null`; you can ignore it |

Each object also contains the related-record arrays `accountsUsers`, `paymentPayments`, `rewardPartners`, `rewardOnetimecodes`, `rewardRewardQrCodes` and `rewardRewardDiscountCountrys`. They are always empty arrays (`[]`) in this response and can be ignored.

**Example Request**:
```http
GET /api/Country HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response** (one country shown; the array holds one object per country):
```json
[
  {
    "id": 1,
    "name": "Example Country",
    "favouritesLabel": null,
    "code": "EX",
    "isoCode": "EXC",
    "status": "active",
    "order": 1,
    "domainReplaceFind": null,
    "domainReplaceText": null,
    "accountsUsers": [],
    "paymentPayments": [],
    "rewardPartners": [],
    "rewardOnetimecodes": [],
    "rewardRewardQrCodes": [],
    "rewardRewardDiscountCountrys": []
  }
]
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | Success | Array of countries |
| 401 Unauthorized | Token missing, malformed or expired | Empty |
| 500 Internal Server Error | Unexpected error | Error response |

## Common mistakes / tips

- **Calling it on every page load.** Cache the list; it rarely changes.
- **Assuming a sort order.** Sort the result yourself using `order` (when present) or `name`.
- **Assuming `code` is a two-letter ISO code.** `code` is the platform's own code; use `isoCode` where you need an ISO value, and check the values you receive before relying on their format.
- **Using a token that has expired.** Tokens last 5 minutes. On a `401`, request a new token and retry once.
