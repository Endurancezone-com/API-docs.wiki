# EZ Loyalty API - Frequently Asked Questions

## General Questions

### What is the EZ Loyalty API?
The EZ Loyalty API allows developers to interact with the EZ Loyalty platform. It provides endpoints for managing users, handling rewards, and accessing various features of the platform.

### Which environments are available for the API?
The API is available in both test and production environments:
- Test: https://api.test.myezrewards.com/{version}/{endpoint}
- Production: https://api.myezrewards.com/{version}/{endpoint}

Test and production are completely separate: API keys, members and org units created in one do not exist in the other.

### What versions of the API are currently available?
The current version of the API is Version 2 (v2), which uses JSON-based requests and RESTful endpoints. Version 1 (v1) is legacy and is not part of the public API. See [Version 2 endpoints](Version-2) for the full list.

### Is there API documentation available?
Yes, Swagger documentation is available at:
- Test: https://api.test.myezrewards.com/swagger/index.html?urls.primaryName=v2
- Production: https://api.myezrewards.com/swagger/index.html?urls.primaryName=v2

### Are there rate limits?
No rate limits are documented for this API. Please still be considerate: reuse a token until it expires rather than requesting a new one for every call, and use the largest allowed page size when paging.

## Authentication Questions

### How do I authenticate with the API?
Authentication is a three-step process:
1. Obtain an API key from EZ Loyalty
2. Exchange this API key for a Bearer token by calling `GET /v2/GetAuthToken` with the API key in the `apikey` header (the header name is not case sensitive)
3. Include the Bearer token in the `Authorization` header (`Authorization: Bearer <token>`) for all subsequent requests

The token call returns `{"token": "<the token>"}`. See [Authorization](Authorisation-v2).

### How long are Bearer tokens valid?
Bearer tokens have a lifespan of 5 minutes before they expire. You'll need to generate a new token after expiration. Do not depend on any extra grace period after the 5 minutes.

### What happens if I use an invalid or expired token?
Endpoints will return a `401` status code if the API key or Bearer token provided is missing, invalid, or expired. The response has no body.

### How do I handle token expiration in my application?
You should implement token refresh logic in your application. When you receive a 401 error, your application should generate a new token using the API key and retry the request once. If the retry also returns `401`, check your API key and that you are using the right environment.

## User Management Questions

### How do I create a new user?
In v2, you can create a new user by sending a POST request to `/v2/users` with the required JSON payload containing user details like email address, name, country and level. See [Create New User](Create-New-User).

### What user levels are available?
The available user levels are:
- Basic
- Basic Plus
- Premium
- Premium Plus

When you create or update a user, send the level exactly as above (capital letters, and with a space in `Basic Plus` and `Premium Plus`). EZ Loyalty stores and returns the level without spaces: `Basic`, `BasicPlus`, `Premium`, `PremiumPlus`. Use the no-space form in the lookup-by-level URL ([Lookup users by level](Lookup-User-Levels)). Any other value when creating or updating is rejected with `400` and the message `MemberLevel must be set to Basic, Basic Plus, Premium or Premium Plus`.

### How do I update a user's information?
In v2, you can update a user's information by sending a PATCH request to `/v2/users/{identifier}` (or to `/v2/users`, identifying the user by email address or partner member ID) with the updated user details in JSON format. See [Manage User](Manage-User).

### How do I cancel a user's subscription?
To cancel a user's subscription, send a PATCH request to `/v2/users/{identifier}/cancel` where `identifier` is the user's unique ID. The endpoint will return a 200 status code on successful cancellation. The user's status becomes `Cancelled` and `_cancelled` is added to the end of their stored email address. See [Cancel User](Cancel-User).

### What's the difference between renewing and extending a user subscription?
- **Renewing**: Send a PATCH request to `/v2/users/renew` with either the user's email address or partner member ID to renew a subscription. You can optionally include a `RenewDate`; otherwise the renewal date is set to one year (less a day) from today.
- **Extending**: Send a PATCH request to `/v2/users/{identifier}/renew` to extend a subscription to a specific date. You can optionally include a `RenewDate`, or it will default to one year (less a day) from today.

Both set the status back to `Active` and remove `_cancelled` from the email address, so renewing is also how you reactivate a cancelled user. See [Renew User](Renew-User) and [Extend User](Extend-User).

### How do I look up a user?
In v2, there are multiple ways to look up a user:
1. By email or partner member ID: GET `/v2/users?emailAddress={email}&memberId={id}`
2. By user identifier: GET `/v2/users/{identifier}`
3. By level: GET `/v2/users/{level}/level`
4. Everyone who joined on or after a date: GET `/v2/users/all/{dateFrom}`

See [Lookup User](Lookup-User) and [Lookup Users by Level](Lookup-User-Levels).

### What is a user identifier and how do I get it?
A user identifier is a unique numeric ID assigned to each user by the EZ Loyalty system. You can obtain it by:
1. Looking up a user by email or partner member ID
2. Checking the response when creating a new user
3. It's included in most API responses that return user information (as `Identifier`)

It is different from your own `PartnerMemberId` (returned as `ExternalMemberId`). Store the `Identifier` when you create a user.

### What are the rules for identifiers?
- `Identifier` (EZ Loyalty's id) is a whole number greater than zero. Zero or negative values return `400`.
- `PartnerMemberId` (your id) is a text value you choose. It is compared without regard to upper or lower case, so `ABC1` and `abc1` are the same id. It must be unique within your organisation.
- Email addresses are stored in lower case and are compared without regard to case.

### What are Org Unit Levels and how do I use them?
Org Unit Levels allow you to categorize users into subgroups of your organization. They're specified as an array of strings (org unit names or ids) when creating or managing users and are only needed if you want to subcategorize your members. You maintain the units themselves with the [Org units](Org-Units) endpoints.

### What user statuses might I encounter?
User statuses typically include:
- Active: User has a valid subscription
- Cancelled: User's subscription has been cancelled

Some integrations can also produce other values (for example `InActive`), so write your code to cope with an unexpected status.

## Response Handling

### What format are API responses in?
API responses in v2 are in JSON format. Successful responses include data about the operation performed, while error responses include details about what went wrong. Field names are capitalised (for example `EmailAddress`, `Identifier`), and dates are `yyyy-MM-dd`.

### What does an error response look like?
Most errors that carry a message look like this:

```json
{
    "Result": "400- NOT OK",
    "ResultDetails": "No matching AccountsUser found"
}
```

The `Result` text always says `400- NOT OK`, even when the HTTP status is `404` or `409`. Use the HTTP status code, and read `ResultDetails` for the reason. Some `400` and `401` responses have no body at all (for example a missing or badly formatted query string value, or an expired token).

### What information is included in user lookup responses?
User lookup responses include:
- Identifier: The user's unique ID
- JoinDate: When the user joined
- RenewalDate: When the user's subscription renews
- LoginUrl: URL for the user to access their account
- HubLoginUrl: URL for the user to access their account via the hub
- Level: The user's subscription level
- Status: Current status of the account
- FirstName/LastName: User's name
- EmailAddress: User's email address
- ExternalMemberId: your own identifier for the user (not returned by lookup by identifier)
- OrgUnits: The user's org units (if any)

Responses to creating a user also include `ExternalMemberId`, your identifier for this user.

### What is the loginUrl in the API responses?
The LoginUrl is a personalized URL that allows the user to log into the EZ Loyalty rewards platform directly. This URL contains the user's own access key (the iframe parameter), so only give it to that user and do not log it or publish it.

### How do I page through large lists?
- [Lookup users by level](Lookup-User-Levels): use `pageSize` (default 100, maximum 1000) and `page`. At present `page` is used as the number of members to skip, so advance it by `pageSize` each time. A `404` means there is nothing more to return.
- [Reporting](Reporting): use `page` (a normal zero based page number) and `size` (default 10000). Stop when `Data` is `null`. `RecordCount` and `PageTotal` are currently always `0`.
- [Lookup users who joined since a date](Lookup-User#lookup-users-who-joined-since-a-date) and the [Analytics](Analytics) summary are not paged.

### What date format should I use?
Send dates and times in ISO 8601: `2026-01-31` or `2026-01-31T23:59:59Z`. Add the `Z` to date-times so the time zone is clear. A date with no time means midnight at the start of that day, so a date-only end date (for example `toDate=2026-01-31` in [Analytics](Analytics) or [Reporting](Reporting)) leaves out that whole day. Dates in member responses are returned as `yyyy-MM-dd`.

## Technical Questions

### What protocol is used for API communication?
The API requires TLS 1.2 or higher. Less secure versions of TLS are not supported, and you should always call the API over HTTPS: plain HTTP requests are redirected to HTTPS, which many clients do not follow correctly for requests with a body.

### What HTTP status codes might I encounter?
Common status codes include:
- 200: Successful operation
- 400: Invalid request or payload
- 401: Unauthorized (invalid or missing authentication)
- 404: Resource not found
- 409: The user already exists (create and upsert)
- 500: Server error

Each endpoint documentation specifies which status codes to expect for that particular operation.

### What countries are supported?
The API supports most countries worldwide. You can specify a country using its name, two-letter code or three-letter ISO code (case insensitive). Examples include: USA, GBR, CAN, DEU, FRA, JPN, AUS and IND. The United Kingdom is `UK` or `GBR` (`GB` is not accepted). A country that is not recognised is rejected with `400` and `Invalid Country` on create and upsert. For a complete list of supported countries and their codes, please refer to our [Country List](Country-List) documentation.

### Can I test the API before using it in production?
Yes, use the test environment (https://api.test.myezrewards.com) to test your integration before moving to production. You need a separate API key for each environment.

## Troubleshooting

### My API requests are failing with a 401 error. What should I do?
Check that:
1. You're using a valid API key (and the key for the right environment)
2. Your Bearer token hasn't expired (they only last 5 minutes)
3. You're including the Authorization header correctly with the format `Bearer {token}`

### I'm getting a 404 error when looking up a user. What could be wrong?
This typically means the user doesn't exist in the system. Double-check:
1. You're using the correct identifier, email address, or partner member ID
2. The user has not been cancelled: cancelling adds `_cancelled` to their stored email address, so look them up by partner member ID or identifier instead
3. You're using the correct environment (test vs. production)

For [lookup by level](Lookup-User-Levels), a `404` also means you have reached the end of the list or the level was misspelled (use `BasicPlus`, not `Basic Plus`).

### I'm getting a 400 error on a date range endpoint. What could be wrong?
`fromDate` and `toDate` are both required on [Analytics](Analytics) and [Reporting](Reporting), and must be valid ISO 8601 dates. A missing or unreadable date returns `400` with no body.

### How do I report issues with the API?
Contact EZ Loyalty support with details about the issue you're experiencing, including request details and any error responses received.

## Related pages

[Version 2 endpoints](Version-2) | [Lookup User](Lookup-User) | [Org units](Org-Units) | [Analytics](Analytics) | [Reporting](Reporting) | [Country List](Country-List) | [Authorization](Authorisation-v2)
