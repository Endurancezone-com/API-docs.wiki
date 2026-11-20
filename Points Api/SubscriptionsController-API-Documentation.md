# Subscriptions API Documentation

## What this does / when to use it

The Subscriptions API lets a partner register **webhook endpoints** (callback URLs). Once registered, EZ Loyalty sends an HTTP `POST` with a JSON body to your URL whenever points are added for, or spent by, one of your users. Use it when you want to keep your own system in step with points activity without polling.

A partner can have **at most 5** subscriptions. The partner is identified by your bearer token, so you do not send a partner ID to any of these endpoints. All endpoints require JWT Bearer authentication.

## Table of Contents

- [Authorization](#authorization)
- [Endpoints](#endpoints)
  - [Create Subscription](#create-subscription)
  - [Delete Subscription](#delete-subscription)
  - [Get Subscriptions](#get-subscriptions)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)
- [Models](#models)
  - [SubscriptionRequest](#subscriptionrequest)
  - [SubscriptionResponse](#subscriptionresponse)
  - [SubscriptionDetailsResponse](#subscriptiondetailsresponse)
- [Notes](#notes)
- [Webhook Notifications](#webhook-notifications)
  - [Payload Structure](#payload-structure)
  - [Payload Fields](#payload-fields)
  - [Delivery Behavior](#delivery-behavior)

## Authorization

Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens are valid for 5 minutes. The token carries your partner identity, which is how the API knows whose subscriptions to create or list.

```
Authorization: Bearer {jwt_token}
```

A missing, invalid or expired token returns `401 Unauthorized` with an empty body. JSON property names are camelCase.

## Endpoints

### Create Subscription

Creates a new webhook subscription for the authenticated partner.

**Endpoint:** `POST /api/Subscriptions`

**Authentication:** JWT Bearer token required

**Request Body:**

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| callbackUrl | string (URL) | Yes | The URL that will receive webhook notifications | Must be a valid URL. Use an absolute `https://` URL. Requests without it are rejected with `400` |
| id | long | No | Not used when creating | Ignored. Omit it. The new subscription's id is generated |

**Example Request:**
```http
POST /api/Subscriptions HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "callbackUrl": "https://example.com/webhook"
}
```

**Example Response (HTTP 200):**
```json
{
  "statusCode": 202,
  "message": null,
  "subscriptions": [
    {
      "callbackUrl": "https://example.com/webhook",
      "id": 123
    }
  ]
}
```

**Response Details:**

| Field | Type | Description |
|-------|------|-------------|
| statusCode | integer | Result code of the operation, repeated in the body. `202` means the subscription was created. It is a number, not text |
| message | string or null | A human readable reason when the request fails. `null` on success |
| subscriptions | array or null | On success, a list containing the newly created subscription (`callbackUrl` and `id`). `null` on failure |

**Status Codes:**

| HTTP status | Body `statusCode` | Meaning |
|-------------|-------------------|---------|
| 200 OK | 202 | Subscription created. Keep the returned `id` so you can delete it later |
| 400 Bad Request | 400 | You already have 5 subscriptions (`message`: `Only 5 webhooks are allowed`), the subscription could not be saved, or an unexpected error occurred |
| 400 Bad Request | 404 | The partner in your token could not be found |
| 400 Bad Request | (validation problem) | `callbackUrl` missing or not a valid URL. The body is a standard validation problem response |
| 404 Not Found | n/a | Your token has no partner identity. Body is the text `Partner does not exist` |

Note that a successful create returns HTTP `200`, and the `202` appears only inside the body.

---

### Delete Subscription

Deletes one of your webhook subscriptions.

**Endpoint:** `DELETE /api/Subscriptions/{subscriptionId}`

**Authentication:** JWT Bearer token required

**URL Parameters:**

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| subscriptionId | long | Yes | ID of the subscription to delete | Use an `id` returned by [Get Subscriptions](#get-subscriptions) or [Create Subscription](#create-subscription) |

**Example Request:**
```http
DELETE /api/Subscriptions/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {jwt_token}
```

**Example Response (HTTP 200):**
```json
2
```

**Response:** the body is a bare JSON number, not an object.

| Value | Meaning |
|-------|---------|
| Greater than 0 | The subscription was deleted. The number is the count of records removed, which can be more than 1 because the subscription's delivery history is removed with it |
| -1 | No subscription with that id exists |

**Status Codes:**
- 200 OK: always returned when the request is processed. Read the number in the body to tell whether anything was deleted
- 401 Unauthorized: invalid or expired token

---

### Get Subscriptions

Retrieves all webhook subscriptions for the authenticated partner.

**Endpoint:** `GET /api/Subscriptions`

**Authentication:** JWT Bearer token required

**Example Request:**
```http
GET /api/Subscriptions HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {jwt_token}
```

**Example Response:**
```json
{
  "statusCode": 200,
  "message": null,
  "subscriptions": [
    {
      "callbackUrl": "https://example.com/webhook1",
      "id": 123
    },
    {
      "callbackUrl": "https://example.com/webhook2",
      "id": 124
    }
  ]
}
```

**Response Details:**

| Field | Type | Description |
|-------|------|-------------|
| statusCode | integer | `200` on success. `406` is reported in the body if an unexpected error occurred while reading |
| message | string or null | Always `null` for this endpoint |
| subscriptions | array | Your subscriptions (`callbackUrl`, `id`). An empty array if you have none |

**Status Codes:**
- 200 OK: the request was processed (check `statusCode` in the body, and note the list may be empty)
- 404 Not Found: your token has no partner identity (text body `Partner does not exist`)
- 401 Unauthorized: invalid or expired token

## Validation rules and errors

| Endpoint | Condition | HTTP status | Body |
|----------|-----------|-------------|------|
| All | Missing, invalid or expired token | 401 | Empty |
| POST | `callbackUrl` missing or not a valid URL | 400 | Standard validation problem response with an `errors` object |
| POST | 5 subscriptions already exist | 400 | `{ "statusCode": 400, "message": "Only 5 webhooks are allowed", "subscriptions": null }` |
| POST | Partner not found | 400 | `{ "statusCode": 404, "message": null, "subscriptions": null }` |
| POST | Unexpected error | 400 | `{ "statusCode": 400, "message": null, "subscriptions": null }` |
| DELETE | `subscriptionId` is not a number | 400 | Standard validation problem response |
| DELETE | Subscription not found | 200 | `-1` |
| GET / POST | Token has no partner identity | 404 | `Partner does not exist` |

## Common mistakes / tips

- Your webhook must answer with a `2xx` status code. Any other response counts as a failed delivery and is retried (see [Delivery Behavior](#delivery-behavior)).
- Delete returns HTTP 200 even when nothing was deleted. Check for `-1`.
- Only delete ids you got from your own `GET /api/Subscriptions` call.
- Webhooks are for points activity that happens inside EZ Loyalty. Points you add yourself through the API are not sent back to your webhook.
- Each of your subscriptions receives its own copy of every notification. If you register the same URL twice you will get each event twice.
- You cannot edit a subscription. To change a URL, delete the subscription and create a new one. You are limited to 5 at a time.
- Use `https` and treat webhook calls as untrusted input: validate the payload and check that `user_id` is one of your users before acting on it.

Related pages: [Authorization](Authentication-API-Documentation), [Reward Points End Points](RewardPointsController-API-Documentation) (spending points triggers a `spent` notification), [User Points End Points](UsersPointsController-API-Documentation).

## Models

### SubscriptionRequest

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| callbackUrl | string (URL) | Yes | The URL that will receive webhook notifications | Valid URL |
| id | long | No | Not used on create | Defaults to `0` |

### SubscriptionResponse

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| statusCode | integer | Always present | Result code (`200`, `202`, `400`, `404`, `406`) | Numeric HTTP status values |
| message | string | Optional | Reason for a failure | `null` when there is no message |
| subscriptions | array of [SubscriptionDetailsResponse](#subscriptiondetailsresponse) | Optional | The subscriptions returned | `null` on failed creates |

### SubscriptionDetailsResponse

| Field | Type | Required | Description | Rules/Allowed values |
|-------|------|----------|-------------|----------------------|
| callbackUrl | string (URL) | Yes | The webhook URL | |
| id | long | Yes | Subscription id, used to delete it | |

## Notes

- The partner is identified from your bearer token. There is no partner id parameter on these endpoints.
- The property is spelled `callbackUrl` in every request and response.
- Every response body includes a `statusCode` field. For create and list the HTTP status can differ from it, as described above, so read both.

## Webhook Notifications

Once subscribed, your webhook endpoint receives `POST` requests with a JSON body whenever points are added for, or spent by, users of your partner account. Notifications are sent by a background process that runs about once a minute, so expect a short delay rather than instant delivery.

The request is sent to your `callbackUrl` exactly as registered, with `Content-Type: application/json`.

### Payload Structure

```json
{
  "user_id": 123,
  "pointValue": 100,
  "pointsLeft": 80,
  "pointsUsed": 20,
  "pointsUsedOnTransaction": 20,
  "type": "spent",
  "activityType": "Running",
  "reward": "Brand - Reward",
  "rewardImage": "https://image.example.com/reward.png",
  "rewardId": 456,
  "eventDate": "2026-03-10T15:30:45Z",
  "uniqueId": 98765
}
```

### Payload Fields

| Field | Type | Description |
|-------|------|-------------|
| user_id | long | ID of the user whose points changed |
| pointValue | int | Total points awarded in the points record (or, if your account is set up to consolidate spends, across all of the user's points) |
| pointsLeft | int | Points not yet spent |
| pointsUsed | int | Points already spent |
| pointsUsedOnTransaction | int | Points spent in the latest spend, for example 2000 spent unlocking a reward |
| type | string | `"new"` when none of the points have been spent, otherwise `"spent"` |
| activityType | string | Name of the activity type the points were earned for. Empty string if none |
| reward | string | The reward the points were spent on, in the form `Brand - Title`. Empty string if none |
| rewardImage | string | The reward's brand image URL. Empty or null if none |
| rewardId | long or null | ID of the reward the points were spent on, `null` if none |
| eventDate | string (date-time) | When the points were earned (or, for a consolidated spend, when they were spent) |
| uniqueId | long | Identifier of this delivery record. It is created for each delivery attempt, so a retry of the same event arrives with a different value. Do not rely on it to remove duplicates |

### Delivery Behavior

- Delivery is attempted by a process that runs about once every minute.
- A delivery succeeds only when your endpoint returns a `2xx` status code. Any other status, or no response, is a failed attempt.
- Failed deliveries are retried on later runs. After about four failed attempts for the same event, the system stops retrying it.
- Each subscription of your partner receives its own request for each event.
- Delivery attempts are logged by EZ Loyalty for audit purposes.
- Respond quickly with a `2xx` and do your processing afterwards, so that a slow endpoint is not treated as a failure.
