# Points API Controllers Summary

This page lists every endpoint group (controller) in the EZ Loyalty Points API with its endpoints, so you can find the right call quickly. Click a controller name for full details, parameters and examples.

All routes start with `/api/`. Replace `{partnerId}`, `{userId}` and similar placeholders with real ids.

## Authentication

The [Authentication](Authentication-API-Documentation) controller issues the bearer token that every other call needs.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Authentication/getauthtoken` | Exchange your partner API key (`apikey` header) for a bearer token valid for 5 minutes |

## Controllers Overview

### Badges Controller

The [Badges Controller](BadgesController-API-Documentation) lists a partner's badges, shows a member's badge history, and lets a member start or cancel a badge.

| Method | Path | Description |
|---|---|---|
| GET | `/api/partners/{partnerId}/badges/user/{userId}` | Get the badges available to a member |
| GET | `/api/partners/{partnerId}/badges/{badgeId}` | Get one badge |
| GET | `/api/partners/{partnerId}/badges/user/{userId}/history` | Get a member's badge history |
| POST | `/api/partners/{partnerId}/badges/user/{userId}/start/{badgeId}` | Start a badge for a member |
| DELETE | `/api/partners/{partnerId}/badges/user/{userId}/cancel/{badgeId}` | Cancel a badge for a member |

### Branding Controller

The [Branding Controller](BrandingController-API-Documentation) provides partner branding information such as logos, colours, sidebar and menu items.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Branding/Partner/{partnerId}/points` | Get the points branding for a partner |
| GET | `/api/Branding/Partner/{partnerId}/{userId}` | Get branding information for a partner and member |
| GET | `/api/Branding/Partner/{partnerId}/sidebar/{userId}` | Get sidebar branding for a partner and member |
| GET | `/api/Branding/Partner/{partnerId}/menuitems` | Get the branding menu items for a partner |
| PUT | `/api/Branding/brandrequest` | Send a brand suggestion request |

### Buckets Controller

The [Buckets Controller](BucketsController-API-Documentation) manages point buckets, which group activity types so points can be totalled separately.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Buckets/{partnerId}` | Get the point buckets for a partner |
| PATCH | `/api/Buckets/{partnerId}` | Update a point bucket |
| POST | `/api/Buckets/{partnerId}` | Create a point bucket |

### Competitions Controller

The [Competitions Controller](CompetitionsController-API-Documentation) handles competitions: viewing them, entering members and managing prize codes.

| Method | Route | Description |
|--------|-------|-------------|
| PUT | `/api/Competitions/Partner/{partnerId}/CalculatePoints` | Recalculate competition points for a partner |
| POST | `/api/Competitions/Partner/{partnerId}/user/{userId}` | Enter a member into a competition |
| GET | `/api/Competitions/Partner/{partnerId}/id/{id}/user/{userId}` | Get the details of one competition for a member |
| GET | `/api/Competitions/Partner/{partnerId}` | Get the active competitions for a partner |
| GET | `/api/Competitions/Partner/{partnerId}/wof` | Get the active Wheel of Fortune competitions for a partner |
| GET | `/api/Competitions/Partner/{partnerId}/user/{userId}` | Get a member's competitions |
| POST | `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}/code/{code}` | Record use of a prize code |
| GET | `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}` | Get the one-time-use codes for a prize |
| POST | `/api/Competitions/Partner/{partnerId}/user/{userId}/entry/{id}` | Update the details of a competition entry |
| PATCH | `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}` | Update the number of prizes left |

### Country Controller

The [Country Controller](CountryController-API-Documentation) provides country information.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Country` | Get the list of countries |

### LeaderBoards Controller

The [LeaderBoards Controller](LeaderBoardsController-API-Documentation) manages leaderboards (partner and user-created), streaks, invitations and history.

| Method | Route | Description |
|--------|-------|-------------|
| PUT | `/api/LeaderBoards/partner/{partnerId}/user/{userId}/UserleaderBoard/{boardId}` | Invite email addresses to a user-created leaderboard |
| POST | `/api/LeaderBoards/{partnerId}` | Create or update a leaderboard |
| POST | `/api/LeaderBoards/{partnerId}/board/{boardId}/user/{userId}` | Add a member to a leaderboard |
| POST | `/api/LeaderBoards/{partnerId}/board/{boardId}/users` | Add several members to a leaderboard |
| POST | `/api/LeaderBoards/{partnerId}/streak/{streakId}/user/{userId}` | Add a member to a streak |
| GET | `/api/LeaderBoards/{partnerId}/email/{email}` | Check an email address |
| POST | `/api/LeaderBoards/partner/{partnerId}/user/{userId}/UserleaderBoard` | Create a user-created leaderboard |
| DELETE | `/api/LeaderBoards/{partnerId}/board/{boardId}` | Delete a leaderboard |
| GET | `/api/LeaderBoards/{partnerId}/current/{leaderboardId}` | Get the current standings of a leaderboard |
| GET | `/api/LeaderBoards/{partnerId}/board/{boardId}/count` | Get the member count of a leaderboard |
| GET | `/api/LeaderBoards/{partnerId}/history/{leaderboardId}` | Get the history of a leaderboard |
| GET | `/api/LeaderBoards/{partnerId}/history/{leaderboardId}/run/{run}` | Get one run of a leaderboard's history |
| GET | `/api/LeaderBoards/{partnerId}` | Get all leaderboards for a partner |
| GET | `/api/LeaderBoards/{partnerId}/active/{active}` | Get active or inactive leaderboards for a partner |
| GET | `/api/LeaderBoards/{partnerId}/users/{userId}` | Get a member's leaderboards |
| GET | `/api/LeaderBoards/{partnerId}/users/{userId}/active` | Get a member's active leaderboards |
| GET | `/api/LeaderBoards/{partnerId}/users/{userId}/past` | Get a member's past leaderboards |
| GET | `/api/LeaderBoards/{partnerId}/UserleaderboardDetails` | Get information about user-created leaderboards |
| GET | `/api/LeaderBoards/{partnerId}/live/user/{userId}` | Get a member's live leaderboards |
| GET | `/api/LeaderBoards/{partnerId}/streak/{streakId}` | Get one streak |
| GET | `/api/LeaderBoards/{partnerId}/streak/` | Get all streaks for a partner |
| GET | `/api/LeaderBoards/{partnerId}/Userleaderboards/user/{userId}/board/{boardId}/Invites` | Get the invites for a user-created leaderboard |
| GET | `/api/LeaderBoards/{partnerId}/Userleaderboards/user/{userId}` | Get a member's user-created leaderboards |
| DELETE | `/api/LeaderBoards/{partnerId}/board/{boardId}/user/{userId}` | Remove a member from a leaderboard |
| DELETE | `/api/LeaderBoards/{partnerId}/streak/{streakId}/user/{userId}` | Remove a member from a streak |
| PUT | `/api/LeaderBoards/Userleaderboards/Invite/{id}` | Resend an invitation email |

### Machine Learning Controller

The [Machine Learning Controller](MLController-API-Documentation) provides machine learning prediction results.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/ML/{partnerId}/board/{boardId}` | Get the prediction results for a leaderboard |

### Partner Activities Controller

The [Partner Activities Controller](PartnerActivitiesController-API-Documentation) manages the activities a partner offers.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/PartnerActivities/{partnerId}` | Get all activities for a partner |
| GET | `/api/PartnerActivities/{partnerId}/activity/{activityId}` | Get one activity |
| POST | `/api/PartnerActivities/{partnerId}/activity/` | Create an activity |
| PATCH | `/api/PartnerActivities/{partnerId}/activity/{activityId}` | Update an activity |

### Partner Controller

The [Partner Controller](PartnerController-API-Documentation) handles partner information, notifications and flags.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Partner/{partnerId}/notifications/user/{userId}` | Get a member's active notifications |
| GET | `/api/Partner/{partnerId}/activity` | Get the activities for a partner |
| GET | `/api/Partner/{slug}/slug` | Get partner information by slug (no bearer token needed) |
| GET | `/api/Partner/{partnerId}/flags` | Get the configuration flags for a partner |
| PUT | `/api/Partner/{partnerId}/notifications/user/{userId}` | Update a member's notifications |
| PUT | `/api/Partner/{partnerId}/notifications/{id}/user/{userId}` | Update one notification for a member |

### Partner FAQs Controller

The [Partner FAQs Controller](PartnerFaqsController-API-Documentation) provides a partner's frequently asked questions.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/PartnerFaqs/Partner/{partnerId}` | Get the FAQ sections for a partner |

### Partner Level Points Controller

The [Partner Level Points Controller](PartnerLevelPointsController-API-Documentation) manages the points needed for each level.

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/PartnerLevelPoints/{partnerId}` | Create or update a level-points definition |
| DELETE | `/api/PartnerLevelPoints/{partnerId}/{id}` | Delete a level-points definition |
| GET | `/api/PartnerLevelPoints/{partnerId}` | Get all level-points definitions for a partner |
| GET | `/api/PartnerLevelPoints/{partnerId}/{id}` | Get one level-points definition |
| GET | `/api/PartnerLevelPoints/{partnerId}/level/{levelId}` | Get the level-points definitions for a level |

### Reward Points Controller

The [Reward Points Controller](RewardPointsController-API-Documentation) manages the rewards members can unlock with points.

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/RewardPoints/{partnerId}` | Create or update a reward |
| DELETE | `/api/RewardPoints/{partnerId}/{id}` | Delete a reward |
| GET | `/api/RewardPoints/{partnerId}` | Get all rewards for a partner |
| GET | `/api/RewardPoints/{partnerId}/{id}` | Get one reward |
| GET | `/api/RewardPoints/{partnerId}/reward/{rewardId}` | Get a reward by reward id |
| PUT | `/api/RewardPoints/{partnerId}/user/{userId}/reward/{rewardId}/points/{points}` | Spend points on a reward |

### Subscriptions Controller

The [Subscriptions Controller](SubscriptionsController-API-Documentation) manages your webhook subscriptions. The partner is taken from your token.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Subscriptions` | Get your subscriptions |
| POST | `/api/Subscriptions` | Create a subscription |
| DELETE | `/api/Subscriptions/{subscriptionId}` | Delete a subscription |

### Users Controller

The [Users Controller](UsersController-API-Documentation) looks up members, updates their details and upgrades their level.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/Users` | Get the claims in your bearer token |
| GET | `/api/Users/{userId}` | Get a member |
| GET | `/api/Users/partner/{partnerId}/email/{emailAddress}` | Get a member by email address |
| GET | `/api/Users/{apiKey}/slug/{slug}` | Get a member by member API key and partner slug |
| GET | `/api/Users/partner/{partnerId}/user/{apiKey}/raw` | Get a member by member API key and partner id |
| GET | `/api/Users/{apikey}/{magickey}` | Accept a leaderboard invitation by member API key and invite key |
| PATCH | `/api/Users` | Update a member's details |
| PUT | `/api/Users/{userId}/upgrade/{partnerPointsId}` | Upgrade a member's level using points |

### Users Points Controller

The [Users Points Controller](UsersPointsController-API-Documentation) reads a member's points and adds points to a member.

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/UsersPoints/{userId}` | Get a member's point sets (optional `skip`, `pageSize`) |
| GET | `/api/UsersPoints/{userId}/Paged/` | Get a member's point sets with paging |
| GET | `/api/UsersPoints/{userId}/Total` | Get a member's total points |
| GET | `/api/UsersPoints/{userId}/Total/Buckets` | Get a member's total points per bucket |
| GET | `/api/UsersPoints/{userId}/Bucket/{bucketId}` | Get a member's point sets for a bucket |
| GET | `/api/UsersPoints/{userId}/current` | Get a member with their point sets (when any are active) |
| GET | `/api/UsersPoints/{userId}/current/activity/{activityId}` | Get a member's active point sets for an activity |
| GET | `/api/UsersPoints/{userId}/activity/{activityId}` | Get a member's point sets for an activity |
| GET | `/api/UsersPoints/{userId}/partner/{partnerId}` | Get a member's point sets for a partner |
| GET | `/api/UsersPoints/{userId}/reward/{rewardId}` | Get a member's point sets for a reward |
| GET | `/api/UsersPoints/{userId}/source/{sourceId}` | Get a member's point sets for a points source |
| GET | `/api/UsersPoints/{userId}/history` | Get a member's points spending history |
| GET | `/api/UsersPoints/devicedata/{pointsSetId}` | Get one point set with its device data |
| GET | `/api/UsersPoints/partner/{partnerId}/devicedataandvalues/{userId}` | Get a member's point sets with device values |
| GET | `/api/UsersPoints/partner/{partnerId}/month/{date}/allusers/{ignoreUserId}` | Compare average points per activity across a partner's members |
| GET | `/api/UsersPoints/partner/{partnerId}/month/{date}/allusers/{ignoreUserId}/spread` | Get the spread of points per activity across a partner's members |
| POST | `/api/UsersPoints/{userId}` | Add a point set to a member (optional `clean` query parameter) |

## Authentication Requirements

Every endpoint needs a bearer token in the `Authorization` header, except:

- `GET /api/Authentication/getauthtoken`, which uses your API key in an `apikey` header instead;
- `GET /api/Partner/{slug}/slug`, which can be called without a token.

```
Authorization: Bearer {your_jwt_token}
```

Tokens last 5 minutes. See [Authentication](Authentication-API-Documentation).

## Common Response Formats

The API returns JSON. There is no standard wrapper object: each endpoint returns its resource directly (an object, an array, a number, a boolean or a string), exactly as described on its page. Property names are camelCase and dates are ISO 8601.

Common status codes:

| Code | Meaning |
|------|---------|
| 200 OK | Success. Many lookups return `200` with an empty array or a default object (for example `id` = `0`) when nothing matches, rather than `404`. |
| 400 Bad Request | The request failed validation, or the endpoint rejected it. The body is either a problem-details JSON object (field errors) or a JSON string message; each endpoint page lists its messages. |
| 401 Unauthorized | Missing, malformed or expired bearer token (empty body) |
| 403 Forbidden | The token does not identify a valid partner (empty body) |
| 404 Not Found | Returned by some endpoints when the referenced item does not exist (see each page) |
| 500 Internal Server Error | Unexpected error |

## Base URLs and versioning

See [EZ Loyalty Points API](points-api-home) for the test and production base URLs. The API has a single version: routes are not versioned and there is no version segment in the URL.

## Further Information

For detailed information about each controller and its endpoints, click on the controller links above to view the full documentation.
