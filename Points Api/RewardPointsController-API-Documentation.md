# Reward Points API Documentation

## What this does / when to use it

Partners can offer rewards that a user "unlocks" by spending points. The Reward Points API lets you:

- list the rewards a partner has priced in points, together with how many points a given user has available and whether the user has already unlocked each reward;
- read one reward in detail; and
- **spend a user's points** to unlock a reward.

Use [Get Rewards](#get-rewards) to build a rewards catalogue for a user, and [Spend Points on Reward](#spend-points-on-reward) when the user confirms they want to unlock one. Spending points creates a "spent" event that is sent to your [webhook subscriptions](SubscriptionsController-API-Documentation).

Two endpoints in this controller, [Add or Edit Reward](#add-or-edit-reward) and [Delete Reward](#delete-reward), are placeholders that do nothing. Rewards themselves are managed outside this API.

## Table of Contents

- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Add or Edit Reward](#add-or-edit-reward)
  - [Delete Reward](#delete-reward)
  - [Get Rewards](#get-rewards)
  - [Get Reward by ID](#get-reward-by-id)
  - [Get Reward by Reward ID](#get-reward-by-reward-id)
  - [Spend Points on Reward](#spend-points-on-reward)
- [Response objects](#response-objects)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the Reward Points API require a JWT Bearer token. Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens last 5 minutes; get a new one when you receive `401 Unauthorized` (empty body).

```
Authorization: Bearer {your_jwt_token}
```

JSON property names are camelCase. Dates are ISO 8601.

### Identifying the user

Wherever a `userId` is accepted it can be either the user's numeric id or the user's long unique id (an id of more than 17 digits is treated as the unique id). If no matching user exists the id is treated as `0`, which has no points: reads show `userPointsAvailable` of `0`, and a spend returns `allowedToUnlock: false`.

## Endpoints

### Add or Edit Reward

**This endpoint is a placeholder. It does nothing and always returns `200 OK` with an empty body.** It does not create or change a reward and it does not read the request body. Do not use it.

**URL**: `/api/RewardPoints/{partnerId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer token)

**Success Response**:
- **Code**: 200 OK
- **Content**: Empty

**Example Request**:
```http
POST /api/RewardPoints/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{}
```

### Delete Reward

**This endpoint is a placeholder. It does nothing and always returns `200 OK` with an empty body.** It does not delete anything.

**URL**: `/api/RewardPoints/{partnerId}/{id}`

**Method**: `DELETE`

**Auth required**: Yes (JWT Bearer token)

**Success Response**:
- **Code**: 200 OK
- **Content**: Empty

**Example Request**:
```http
DELETE /api/RewardPoints/123/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

### Get Rewards

Retrieves the rewards that are currently priced in points for a partner, with the given user's points and unlock status for each.

**URL**: `/api/RewardPoints/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of your partner | Use your own partner ID |

**Query Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| userId | long | Yes (in practice) | ID of the user to calculate points and unlock status for | If omitted it is treated as `0`, so every `userPointsAvailable` is `0` and nothing is unlocked |

**Which rewards are returned**: rewards the partner has priced in points whose start date has passed (or has none) and whose end date has not passed (or has none). If there are none, an empty array `[]` is returned.

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [Reward details](#reward-details-object) objects

**Example Request**:
```http
GET /api/RewardPoints/123?userId=789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "isOneUse": false,
    "isUnlocked": true,
    "oneUseUnlockLength": 0,
    "pointsToUnlock": 500,
    "reward": {
      "affiliateName": null,
      "affiliateOtherDetails": null,
      "isCompetition": false,
      "notesForAutoApproval": null,
      "id": 456,
      "statusNotificationSent": true,
      "brandLogoUrl": "https://example.com/logo.png",
      "imagesOverriden": false,
      "subTitleText": null,
      "categoryList": null,
      "discountAmt": null,
      "discountCode": "EXAMPLE20",
      "discountString": "20% off",
      "heroFontColor": null,
      "heroImageText": null,
      "heroImageUrl": null,
      "heroVideoUrl": null,
      "heroVideoLengthStickSeconds": 15,
      "howToClaim": "Show the code at checkout",
      "isFeatured": null,
      "isHotOffer": null,
      "browseUrl": null,
      "isTrackingLinks": null,
      "showInSection3": null,
      "showInSection5": null,
      "showInSection9": null,
      "locationAll": null,
      "locationsList": null,
      "masterId": null,
      "memberLevelList": null,
      "offerDescription": "A free branded t-shirt",
      "partnerHighlighted": null,
      "partnerOnly": null,
      "qrcodePremiumInstruction": null,
      "qrcodeImageUrl": null,
      "rewardBrandImageUrl": "https://example.com/brand.png",
      "rewardImageUrl": "https://example.com/reward.jpg",
      "rewardTerms": "Offer valid while supplies last.",
      "rewardUrl": null,
      "rewardUrlInstruction": null,
      "sortOrder": 1,
      "notAnAffliateLink": null,
      "status": "Live",
      "previousStatus": null,
      "subCategoryList": null,
      "title": "Free T-Shirt",
      "rewardType": "discount",
      "useOneTimeRewardCodes": null,
      "useOneTimeQrRewardCodes": null,
      "viewCount": null,
      "partnerId": 123,
      "brandName": "Example Brand",
      "dateAdded": "2026-01-15T09:30:00Z",
      "minAvailLevel": null,
      "brandId": 10,
      "moreInfoUrl": null,
      "validFrom": null,
      "validUntil": "2026-12-31T23:59:59Z",
      "lowRewardCodeNotificationLimit": null,
      "blackHawkClientId": null,
      "blackHawkEntityId": null,
      "blackHawkSchemeCode": null,
      "blackHawkProductCode": null,
      "twilloProductSlug": null,
      "heroMobileImageUrl": null,
      "heroMobileVideUrl": null,
      "featureBannerImageUrl": null,
      "featureBannerMobileImageUrl": null,
      "featureBannerVideoUrl": null,
      "featureBannerMobileVideoUrl": null,
      "redirectSlug": null,
      "autoApproveDate": null,
      "approvalStatus": "Approved",
      "rewardLocations": [],
      "rewardMemberlevels": [],
      "rewardPartnercategoryrewardsstandings": [],
      "rewardRewardOrgUnit": [],
      "tileDirectToLink": false,
      "buttonCtaOverride": null,
      "rewardRewardDiscountCountrys": [],
      "rewardBrand": null,
      "rewardPartner": null,
      "oneTimeCodeBurnDownDays": 0,
      "allowToBeShownInNewOffers": true
    },
    "userPointsAvailable": 600
  },
  {
    "isOneUse": false,
    "isUnlocked": false,
    "oneUseUnlockLength": 0,
    "pointsToUnlock": 1000,
    "reward": {
      "affiliateName": null,
      "affiliateOtherDetails": null,
      "isCompetition": false,
      "notesForAutoApproval": null,
      "id": 457,
      "statusNotificationSent": true,
      "brandLogoUrl": "https://example.com/logo.png",
      "imagesOverriden": false,
      "subTitleText": null,
      "categoryList": null,
      "discountAmt": null,
      "discountCode": "EXAMPLE20",
      "discountString": "20% off",
      "heroFontColor": null,
      "heroImageText": null,
      "heroImageUrl": null,
      "heroVideoUrl": null,
      "heroVideoLengthStickSeconds": 15,
      "howToClaim": "Show the code at checkout",
      "isFeatured": null,
      "isHotOffer": null,
      "browseUrl": null,
      "isTrackingLinks": null,
      "showInSection3": null,
      "showInSection5": null,
      "showInSection9": null,
      "locationAll": null,
      "locationsList": null,
      "masterId": null,
      "memberLevelList": null,
      "offerDescription": "A 25 gift card",
      "partnerHighlighted": null,
      "partnerOnly": null,
      "qrcodePremiumInstruction": null,
      "qrcodeImageUrl": null,
      "rewardBrandImageUrl": "https://example.com/brand.png",
      "rewardImageUrl": "https://example.com/reward.jpg",
      "rewardTerms": "Offer valid while supplies last.",
      "rewardUrl": null,
      "rewardUrlInstruction": null,
      "sortOrder": 1,
      "notAnAffliateLink": null,
      "status": "Live",
      "previousStatus": null,
      "subCategoryList": null,
      "title": "Gift Card",
      "rewardType": "discount",
      "useOneTimeRewardCodes": null,
      "useOneTimeQrRewardCodes": null,
      "viewCount": null,
      "partnerId": 123,
      "brandName": "Example Brand",
      "dateAdded": "2026-01-15T09:30:00Z",
      "minAvailLevel": null,
      "brandId": 10,
      "moreInfoUrl": null,
      "validFrom": null,
      "validUntil": "2026-12-31T23:59:59Z",
      "lowRewardCodeNotificationLimit": null,
      "blackHawkClientId": null,
      "blackHawkEntityId": null,
      "blackHawkSchemeCode": null,
      "blackHawkProductCode": null,
      "twilloProductSlug": null,
      "heroMobileImageUrl": null,
      "heroMobileVideUrl": null,
      "featureBannerImageUrl": null,
      "featureBannerMobileImageUrl": null,
      "featureBannerVideoUrl": null,
      "featureBannerMobileVideoUrl": null,
      "redirectSlug": null,
      "autoApproveDate": null,
      "approvalStatus": "Approved",
      "rewardLocations": [],
      "rewardMemberlevels": [],
      "rewardPartnercategoryrewardsstandings": [],
      "rewardRewardOrgUnit": [],
      "tileDirectToLink": false,
      "buttonCtaOverride": null,
      "rewardRewardDiscountCountrys": [],
      "rewardBrand": null,
      "rewardPartner": null,
      "oneTimeCodeBurnDownDays": 0,
      "allowToBeShownInNewOffers": true
    },
    "userPointsAvailable": 600
  }
]
```

The `reward` object is shown in full. See [Reward object](#reward-object) for what the main fields mean.

### Get Reward by ID

Retrieves one reward priced in points for the partner, with the user's available points.

**URL**: `/api/RewardPoints/{partnerId}/{id}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of your partner | |
| id | long | Yes | ID of the **reward** (the `reward.id` returned by [Get Rewards](#get-rewards)) | |

**Query Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| userId | long | Yes (in practice) | ID of the user | If omitted, treated as `0` |

**Success Response**:
- **Code**: 200 OK
- **Content**: a [Reward details](#reward-details-object) object. `isOneUse`, `isUnlocked` and `oneUseUnlockLength` are **not calculated** by this endpoint and are always `false`, `false` and `0`. Use [Get Rewards](#get-rewards) when you need unlock status.

If the reward is not priced in points for this partner, or is outside its start/end dates, the response is still `200 OK` with `reward: null`, `pointsToUnlock: 0` and `userPointsAvailable: 0`.

**Example Request**:
```http
GET /api/RewardPoints/123/456?userId=789 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "isOneUse": false,
  "isUnlocked": false,
  "oneUseUnlockLength": 0,
  "pointsToUnlock": 500,
  "reward": {
    "affiliateName": null,
    "affiliateOtherDetails": null,
    "isCompetition": false,
    "notesForAutoApproval": null,
    "id": 456,
    "statusNotificationSent": true,
    "brandLogoUrl": "https://example.com/logo.png",
    "imagesOverriden": false,
    "subTitleText": null,
    "categoryList": null,
    "discountAmt": null,
    "discountCode": "EXAMPLE20",
    "discountString": "20% off",
    "heroFontColor": null,
    "heroImageText": null,
    "heroImageUrl": null,
    "heroVideoUrl": null,
    "heroVideoLengthStickSeconds": 15,
    "howToClaim": "Show the code at checkout",
    "isFeatured": null,
    "isHotOffer": null,
    "browseUrl": null,
    "isTrackingLinks": null,
    "showInSection3": null,
    "showInSection5": null,
    "showInSection9": null,
    "locationAll": null,
    "locationsList": null,
    "masterId": null,
    "memberLevelList": null,
    "offerDescription": "A free branded t-shirt",
    "partnerHighlighted": null,
    "partnerOnly": null,
    "qrcodePremiumInstruction": null,
    "qrcodeImageUrl": null,
    "rewardBrandImageUrl": "https://example.com/brand.png",
    "rewardImageUrl": "https://example.com/reward.jpg",
    "rewardTerms": "Offer valid while supplies last.",
    "rewardUrl": null,
    "rewardUrlInstruction": null,
    "sortOrder": 1,
    "notAnAffliateLink": null,
    "status": "Live",
    "previousStatus": null,
    "subCategoryList": null,
    "title": "Free T-Shirt",
    "rewardType": "discount",
    "useOneTimeRewardCodes": null,
    "useOneTimeQrRewardCodes": null,
    "viewCount": null,
    "partnerId": 123,
    "brandName": "Example Brand",
    "dateAdded": "2026-01-15T09:30:00Z",
    "minAvailLevel": null,
    "brandId": 10,
    "moreInfoUrl": null,
    "validFrom": null,
    "validUntil": "2026-12-31T23:59:59Z",
    "lowRewardCodeNotificationLimit": null,
    "blackHawkClientId": null,
    "blackHawkEntityId": null,
    "blackHawkSchemeCode": null,
    "blackHawkProductCode": null,
    "twilloProductSlug": null,
    "heroMobileImageUrl": null,
    "heroMobileVideUrl": null,
    "featureBannerImageUrl": null,
    "featureBannerMobileImageUrl": null,
    "featureBannerVideoUrl": null,
    "featureBannerMobileVideoUrl": null,
    "redirectSlug": null,
    "autoApproveDate": null,
    "approvalStatus": "Approved",
    "rewardLocations": [],
    "rewardMemberlevels": [],
    "rewardPartnercategoryrewardsstandings": [],
    "rewardRewardOrgUnit": [],
    "tileDirectToLink": false,
    "buttonCtaOverride": null,
    "rewardRewardDiscountCountrys": [],
    "rewardBrand": null,
    "rewardPartner": null,
    "oneTimeCodeBurnDownDays": 0,
    "allowToBeShownInNewOffers": true
  },
  "userPointsAvailable": 600
}
```

### Get Reward by Reward ID

Retrieves a reward's details without any user or points information.

**URL**: `/api/RewardPoints/{partnerId}/reward/{rewardId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | ID of your partner | Not used to filter the result |
| rewardId | long | Yes | ID of the reward | If no reward has this id, `reward` is `null` |

**Success Response**:
- **Code**: 200 OK
- **Content**: a [Reward details](#reward-details-object) object where `pointsToUnlock` and `userPointsAvailable` are always `-1` (meaning "not calculated"), and `isOneUse`, `isUnlocked`, `oneUseUnlockLength` are `false`, `false`, `0`.

**Example Request**:
```http
GET /api/RewardPoints/123/reward/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "isOneUse": false,
  "isUnlocked": false,
  "oneUseUnlockLength": 0,
  "pointsToUnlock": -1,
  "reward": {
    "affiliateName": null,
    "affiliateOtherDetails": null,
    "isCompetition": false,
    "notesForAutoApproval": null,
    "id": 456,
    "statusNotificationSent": true,
    "brandLogoUrl": "https://example.com/logo.png",
    "imagesOverriden": false,
    "subTitleText": null,
    "categoryList": null,
    "discountAmt": null,
    "discountCode": "EXAMPLE20",
    "discountString": "20% off",
    "heroFontColor": null,
    "heroImageText": null,
    "heroImageUrl": null,
    "heroVideoUrl": null,
    "heroVideoLengthStickSeconds": 15,
    "howToClaim": "Show the code at checkout",
    "isFeatured": null,
    "isHotOffer": null,
    "browseUrl": null,
    "isTrackingLinks": null,
    "showInSection3": null,
    "showInSection5": null,
    "showInSection9": null,
    "locationAll": null,
    "locationsList": null,
    "masterId": null,
    "memberLevelList": null,
    "offerDescription": "A free branded t-shirt",
    "partnerHighlighted": null,
    "partnerOnly": null,
    "qrcodePremiumInstruction": null,
    "qrcodeImageUrl": null,
    "rewardBrandImageUrl": "https://example.com/brand.png",
    "rewardImageUrl": "https://example.com/reward.jpg",
    "rewardTerms": "Offer valid while supplies last.",
    "rewardUrl": null,
    "rewardUrlInstruction": null,
    "sortOrder": 1,
    "notAnAffliateLink": null,
    "status": "Live",
    "previousStatus": null,
    "subCategoryList": null,
    "title": "Free T-Shirt",
    "rewardType": "discount",
    "useOneTimeRewardCodes": null,
    "useOneTimeQrRewardCodes": null,
    "viewCount": null,
    "partnerId": 123,
    "brandName": "Example Brand",
    "dateAdded": "2026-01-15T09:30:00Z",
    "minAvailLevel": null,
    "brandId": 10,
    "moreInfoUrl": null,
    "validFrom": null,
    "validUntil": "2026-12-31T23:59:59Z",
    "lowRewardCodeNotificationLimit": null,
    "blackHawkClientId": null,
    "blackHawkEntityId": null,
    "blackHawkSchemeCode": null,
    "blackHawkProductCode": null,
    "twilloProductSlug": null,
    "heroMobileImageUrl": null,
    "heroMobileVideUrl": null,
    "featureBannerImageUrl": null,
    "featureBannerMobileImageUrl": null,
    "featureBannerVideoUrl": null,
    "featureBannerMobileVideoUrl": null,
    "redirectSlug": null,
    "autoApproveDate": null,
    "approvalStatus": "Approved",
    "rewardLocations": [],
    "rewardMemberlevels": [],
    "rewardPartnercategoryrewardsstandings": [],
    "rewardRewardOrgUnit": [],
    "tileDirectToLink": false,
    "buttonCtaOverride": null,
    "rewardRewardDiscountCountrys": [],
    "rewardBrand": null,
    "rewardPartner": null,
    "oneTimeCodeBurnDownDays": 0,
    "allowToBeShownInNewOffers": true
  },
  "userPointsAvailable": -1
}
```

### Spend Points on Reward

Spends a user's points to unlock a reward.

**URL**: `/api/RewardPoints/{partnerId}/user/{userId}/reward/{rewardId}/points/{points}`

**Method**: `PUT`

**Auth required**: Yes (JWT Bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| partnerId | long | Yes | ID of your partner | |
| userId | long | Yes | ID of the user | See [Identifying the user](#identifying-the-user) |
| rewardId | long | Yes | ID of the reward to unlock | |
| points | int | Yes | Number of points the user is spending | Whole number. See the rules below |

There is no request body.

**How the spend works**

1. If the partner has priced the reward in points (and it is within its start and end dates):
   - if `points` is **less than** the price, nothing is spent and the response is `{"allowedToUnlock": false}`;
   - if `points` is **equal to or more than** the price, exactly the price is spent (rounded up to a whole point). Any extra is ignored.
2. If the reward has no point price for this partner, the `points` value you send is spent as given. Always send the price returned by [Get Rewards](#get-rewards).
3. Points are taken from the user's available points, most recently earned first, until the amount is covered.
4. The spend is recorded against the reward and a `spent` webhook notification is queued for your [subscriptions](SubscriptionsController-API-Documentation). Depending on how your partner account is configured, a spend that draws on several earnings is recorded as one transaction or as one per earning.
5. The response reports whether the full amount could be covered.

**Success Response**:
- **Code**: 200 OK
- **Content**: `{ "allowedToUnlock": true | false }`

| `allowedToUnlock` | Meaning |
|-------------------|---------|
| `true` | The full amount was spent. The reward is unlocked |
| `false` | `points` was below the reward's price, or the user did not have enough points |

**Important:** if the user has some points but fewer than the amount needed, the points they do have are still spent and recorded, and the response is `allowedToUnlock: false`. Check `userPointsAvailable` against `pointsToUnlock` (from [Get Rewards](#get-rewards)) **before** calling this endpoint.

**Example Request**:
```http
PUT /api/RewardPoints/123/user/789/reward/456/points/500 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "allowedToUnlock": true
}
```

## Response objects

### Reward details object

Returned by the three read endpoints (as one object, or as an array for [Get Rewards](#get-rewards)).

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| reward | object or null | Always present | The [reward](#reward-object) itself | `null` if the reward was not found or is not currently available to the partner |
| pointsToUnlock | number | Always present | Points needed to unlock the reward | `-1` from [Get Reward by Reward ID](#get-reward-by-reward-id) (not calculated) |
| userPointsAvailable | integer | Always present | Points the user can spend on this reward | Counts the user's unspent points. If the reward is tied to an activity type, only points earned for that activity type are counted. `-1` from [Get Reward by Reward ID](#get-reward-by-reward-id) |
| isOneUse | boolean | Always present | The reward can only be unlocked once per unlock period | Only calculated by [Get Rewards](#get-rewards) |
| isUnlocked | boolean | Always present | Whether the user currently has the reward unlocked | Only calculated by [Get Rewards](#get-rewards). See below |
| oneUseUnlockLength | integer | Always present | Number of days an unlock lasts | `0` = no time limit set. `-1` = special value (see below). Only calculated by [Get Rewards](#get-rewards) |

How `isUnlocked` is worked out by [Get Rewards](#get-rewards):

| Reward setting | `isUnlocked` is `true` when |
|----------------|-----------------------------|
| Not one-use, `oneUseUnlockLength` 0 or less | The user has spent at least `pointsToUnlock` points in total on this reward |
| Not one-use, `oneUseUnlockLength` greater than 0 | The user spent points on this reward within the last `oneUseUnlockLength` days |
| One-use, `oneUseUnlockLength` greater than 0 | The user spent points on this reward within the last `oneUseUnlockLength` days |
| One-use, `oneUseUnlockLength` 0 | The user spent points on this reward within the last day |
| One-use, `oneUseUnlockLength` -1 | Never: `isUnlocked` is always `false` |

### Reward object

The `reward` object describes the reward itself. Every property is shown in the examples above. The most useful fields are described below; the rest are display and configuration fields you can ignore. Any field can be `null` (the collection fields `rewardLocations`, `rewardMemberlevels`, `rewardPartnercategoryrewardsstandings`, `rewardRewardOrgUnit` and `rewardRewardDiscountCountrys` are returned as empty arrays, and `rewardBrand` and `rewardPartner` as `null`).

| Name | Type | Description |
|------|------|-------------|
| id | long | Reward ID. Use it as `rewardId` / `id` in other calls |
| title | string | Reward title |
| brandName | string | Brand offering the reward |
| offerDescription | string | Description of the offer |
| subTitleText | string | Sub-title text |
| rewardImageUrl | string | Reward image URL |
| rewardBrandImageUrl | string | Brand image URL |
| brandLogoUrl | string | Brand logo URL |
| heroImageUrl | string | Hero image URL |
| rewardTerms | string | Terms and conditions |
| howToClaim | string | How the user claims the reward |
| rewardUrl | string | Reward link |
| discountCode | string | Discount code, if the reward has one |
| discountString | string | Discount text, for example "20% off" |
| validFrom | string (date-time) | Start of validity, `null` if none |
| validUntil | string (date-time) | End of validity, `null` if none |
| status | string | Reward status |

## Validation rules and errors

| Condition | Status | Body |
|-----------|--------|------|
| Missing, invalid or expired token | 401 | Empty |
| A numeric parameter is not a number (for example `userId=abc`, `points=ten`) or `points` does not fit in a 32-bit integer | 400 | Standard validation problem response (`title`: "One or more validation errors occurred.", with an `errors` object) |
| Unknown user | 200 | Reads show `userPointsAvailable: 0`; a spend returns `allowedToUnlock: false` |
| Reward not found or not currently available to the partner | 200 | `reward: null` (see each endpoint above) |
| Unexpected failure (for example the reward is priced more than once for the same partner) | 500 | No useful body |

This controller does not return `403` or `404` for these cases.

## Common mistakes / tips

- **Add or Edit Reward** and **Delete Reward** do nothing. Do not build on them.
- Use [Get Rewards](#get-rewards) (not [Get Reward by ID](#get-reward-by-id)) for unlock status. Get Reward by ID does not calculate `isUnlocked`.
- `id` in `/api/RewardPoints/{partnerId}/{id}` is the **reward id**, not a pricing record id.
- Always send `userId` on the user-specific reads. Without it you will see `0` points.
- Read `pointsToUnlock` first and send that value as `points` when spending. Sending less is refused; sending more only costs the price.
- Check the user has enough points before spending. A spend that falls short still deducts the points the user had.
- After a spend, wait for your webhook (up to about a minute) or call [User Points End Points](UsersPointsController-API-Documentation) to refresh the user's balance.
- Use your own `partnerId` in every URL.

Related pages: [Subscriptions End Points](SubscriptionsController-API-Documentation) (webhook for spend events), [User Points End Points](UsersPointsController-API-Documentation), [Competition End Points](CompetitionsController-API-Documentation) (spend points on a competition), [Authorization](Authentication-API-Documentation).
