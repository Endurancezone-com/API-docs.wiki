# EZ Loyalty Points API

## Overview of the API

The EZ Loyalty Points API is for developers who want to build applications that work with members' points in the EZ Loyalty rewards platform. It lets your system read and award points, show leaderboards, competitions and rewards, and read partner branding and configuration.

The Points API enables developers to:
- Read a member's points, balances and spending history, and add points to a member
- Look up members and update their profile details
- Access leaderboards, streaks and competitions
- Manage partner activities, point buckets, level points and rewards
- Read partner branding and configuration
- Manage webhook subscriptions

## Accessing the API

The EZ Loyalty Points API is available in both our test and production environments:

| Environment | URL |
|-------------|-----|
| Test        | https://api.points.test.myezrewards.com |
| Production  | https://api.myezrewards.com/points/ |

All routes in the documentation (for example `/api/Country`) are appended to the base URL. For example, in production: `https://api.myezrewards.com/points/api/Country`.

## Authentication

Almost every endpoint requires a bearer token (JWT). To obtain one, call the Authentication endpoint with the API key EZ Loyalty issued to your partner account; it returns a token valid for 5 minutes. See the [Authentication documentation](Authentication-API-Documentation) for details.

```
Authorization: Bearer {your_jwt_token}
```

The only calls that do not need a bearer token are the Authentication call itself (which uses your API key in an `apikey` header) and `GET /api/Partner/{slug}/slug`.

## API Structure

The Points API is organised into controllers, each handling one area of functionality:

- **[Authentication](Authentication-API-Documentation)** - Token generation
- **[Users](UsersController-API-Documentation)** - Member lookup, profile updates and level upgrades
- **[User Points](UsersPointsController-API-Documentation)** - Reading a member's points and history, and adding points
- **[Rewards](RewardPointsController-API-Documentation)** - Available rewards and spending points on them
- **[Partners](PartnerController-API-Documentation)** - Partner information, notifications and flags
- **[Leaderboards](LeaderBoardsController-API-Documentation)** - Leaderboards, streaks and invitations
- **[Competitions](CompetitionsController-API-Documentation)** - Competitions and prizes
- **[Buckets](BucketsController-API-Documentation)** - Point buckets for totalling different types of points
- **[Branding](BrandingController-API-Documentation)**, **[Partner Activities](PartnerActivitiesController-API-Documentation)**, **[Partner Level Points](PartnerLevelPointsController-API-Documentation)**, **[Partner FAQs](PartnerFaqsController-API-Documentation)**, **[Country](CountryController-API-Documentation)**, **[Machine Learning](MLController-API-Documentation)** and **[Subscriptions](SubscriptionsController-API-Documentation)**

For a complete list of available endpoints, see the [API Controllers Summary](API-Controllers-Summary).

## Request and Response Format

The API accepts and returns JSON (`Content-Type: application/json`). Property names are camelCase and dates are ISO 8601, for example `2025-03-21T10:30:00Z`.

There is **no standard wrapper** around responses. Each endpoint returns its resource directly: an object, an array, a number, a boolean or a string, as shown on its page. For example, Get User Total Points returns just a number:

```json
1250
```

Success is indicated by the HTTP status code (`200 OK`). Many lookups return `200` with an empty array or a default object (for example `id` of `0`) when nothing matches, rather than `404`.

Errors use the HTTP status code:

| Code | Meaning |
|------|---------|
| 400 Bad Request | The request failed validation. The body is a problem-details JSON object listing the fields at fault, or (on some endpoints) a JSON string message such as `"User not found"`. |
| 401 Unauthorized | Missing, malformed or expired bearer token (empty body). Get a new token and retry once. |
| 403 Forbidden | The token does not identify a valid partner (empty body) |
| 404 Not Found | Some endpoints return this when the referenced item does not exist (see each page) |
| 500 Internal Server Error | Unexpected error |

Example validation error (here, a non-numeric `userId` in the URL):

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "userId": ["The value 'abc' is not valid."]
  },
  "traceId": "00-0123456789abcdef0123456789abcdef-0123456789abcdef-00"
}
```

| Property | Type | Nullable | Description | Allowed values |
|----------|------|----------|-------------|----------------|
| type | string | No | Link to the description of the error status | URL |
| title | string | No | Short summary of the problem | `One or more validation errors occurred.` |
| status | int | No | The HTTP status code | `400` |
| errors | object | No | One entry per field at fault: the field name maps to an array of messages | Field name and array of text |
| traceId | string | No | An identifier for the request. Quote it if you contact EZ Loyalty about the error. | Text |

## API Versioning

The Points API has a single version. Routes are not versioned: they all begin `/api/` with no version segment, so there is nothing to add to the URL.

## Swagger Documentation

Interactive API documentation is available through Swagger:

| Environment | URL |
|-------------|-----|
| Test        | https://api.points.test.myezrewards.com/swagger |
| Production  | https://api.myezrewards.com/points/swagger |

## Security Requirements

Access to the API must be made using TLS 1.2 or higher (less secure versions of TLS are not supported). Always use HTTPS; plain HTTP requests are redirected to HTTPS and should not be used.

## Getting Started

To get started with the Points API:

1. Obtain an API key from the EZ Loyalty team
2. Call `GET /api/Authentication/getauthtoken` with the key in the `apikey` header to get a token
3. Send the token as `Authorization: Bearer {token}` on your API requests, and request a new token before the 5 minutes are up
4. Explore the endpoints in the [API Controllers Summary](API-Controllers-Summary)

A first working call:

```http
GET /api/Country HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

For detailed information about specific endpoints, refer to the documentation for each controller listed in the sidebar.
