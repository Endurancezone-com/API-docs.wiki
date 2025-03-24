# Rewards API Documentation

## Overview
The Rewards API enables partners to manage rewards in the Endurance Zone platform, including creation, update, and retrieval of master rewards.

## Endpoints

### Create Reward
Creates a new reward in the system with the provided details.

**URL:** `/v2/rewards/`

**Method:** `POST`

**Authentication:** Required (JWT Bearer Token)

**Request Body:**
```json
{
  "brandId": 123,
  "title": "30% Off Running Shoes",
  "rewardUrl": "https://example.com/promo",
  "offerDescription": "Enjoy 30% off on premium running shoes",
  "isFeatured": true,
  "isHotOffer": false,
  "useOneTimeRewardCodes": false,
  "lowRewardCodeNotificationLimit": 10,
  "rewardUrlInstruction": "Click the link and use the discount code at checkout",
  "rewardTerms": "Terms and conditions apply. Valid until December 31, 2025.",
  "validFrom": "2025-01-01T00:00:00Z",
  "validUntil": "2025-12-31T23:59:59Z",
  "discountAmt": 30.0,
  "discountCode": "RUNNER30",
  "discountString": "30% Off",
  "qrcodePremiumInstruction": "Show this QR code at checkout",
  "qrcodeImageUrl": "https://example.com/qrcode.png",
  "locationAll": false,
  "locationsList": ["New York", "Los Angeles", "Chicago"],
  "categoryList": ["Running", "Shoes", "Discount"],
  "rewardBrandImageUrl": "https://example.com/brand-logo.png",
  "heroImageUrl": "https://example.com/hero-image.png",
  "heroVideoUrl": "https://example.com/hero-video.mp4",
  "notAnAffliateLink": false,
  "heroVideoLengthStickSeconds": 15,
  "moreInfoUrl": "https://example.com/more-info",
  "isTrackingLinks": true,
  "oneTimeCodeBurnDownDays": 7,
  "twilloProductSlug": "run-shoes-30",
  "heroMobileImageUrl": "https://example.com/mobile-hero.png",
  "heroMobileVideoUrl": "https://example.com/mobile-video.mp4",
  "status": "Active"
}
```

**Response:** `200 OK`
```json
{
  "id": 12345,
  "partnerId": 789,
  "sortOrder": 1,
  "title": "30% Off Running Shoes",
  "rewardUrl": "https://example.com/promo",
  "offerDescription": "Enjoy 30% off on premium running shoes",
  "isFeatured": true,
  "isHotOffer": false,
  "notAnAffliateLink": false,
  "useOneTimeRewardCodes": false,
  "lowRewardCodeNotificationLimit": 10,
  "rewardUrlInstruction": "Click the link and use the discount code at checkout",
  "rewardTerms": "Terms and conditions apply. Valid until December 31, 2025.",
  "validFrom": "2025-01-01T00:00:00Z",
  "validUntil": "2025-12-31T23:59:59Z",
  "discountAmt": 30.0,
  "discountCode": "RUNNER30",
  "discountString": "30% Off",
  "qrcodePremiumInstruction": "Show this QR code at checkout",
  "qrcodeImageUrl": "https://example.com/qrcode.png",
  "locationAll": false,
  "locationsList": ["New York", "Los Angeles", "Chicago"],
  "categoryList": ["Running", "Shoes", "Discount"],
  "rewardBrandImageUrl": "https://example.com/brand-logo.png",
  "heroImageUrl": "https://example.com/hero-image.png",
  "heroVideoUrl": "https://example.com/hero-video.mp4",
  "heroVideoLengthStickSeconds": 15,
  "moreInfoUrl": "https://example.com/more-info",
  "isTrackingLinks": true,
  "oneTimeCodeBurnDownDays": 7,
  "blackHawkClientId": null,
  "blackHawkEntityId": null,
  "blackHawkSchemeCode": null,
  "blackHawkProductCode": null,
  "minAvailLevel": null,
  "twilloProductSlug": "run-shoes-30",
  "heroMobileImageUrl": "https://example.com/mobile-hero.png",
  "heroMobileVideoUrl": "https://example.com/mobile-video.mp4",
  "status": "Active",
  "brand": {
    "id": 123,
    "name": "Athletic Shoes Co."
  }
}
```

**Error Response:** `400 Bad Request`
```json
{
  "message": "Invalid reward data",
  "errors": [
    "Title is required",
    "BrandId must be a valid brand"
  ]
}
```

## Data Models

### MasterRewardUpdateDto (Request)

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| brandId | long | Yes | The ID of the brand associated with this reward |
| title | string | Yes | The title of the reward |
| rewardUrl | string | Yes | URL where the reward can be claimed |
| offerDescription | string | Yes | Detailed description of the reward offer |
| isFeatured | boolean | Yes | Whether the reward is featured |
| isHotOffer | boolean | Yes | Whether the reward is marked as a hot offer |
| useOneTimeRewardCodes | boolean | Yes | Whether the reward uses one-time codes |
| lowRewardCodeNotificationLimit | int | Yes | Threshold for low code count notification |
| rewardUrlInstruction | string | Yes | Instructions for using the reward URL |
| rewardTerms | string | Yes | Terms and conditions for the reward |
| validFrom | DateTime? | Yes | Start date of the reward validity period |
| validUntil | DateTime? | Yes | End date of the reward validity period |
| discountAmt | double? | Yes | Amount of the discount |
| discountCode | string | Yes | Code to be used for claiming the discount |
| discountString | string | Yes | Human-readable representation of the discount |
| qrcodePremiumInstruction | string | Yes | Instructions for using the QR code |
| qrcodeImageUrl | string | Yes | URL to the QR code image |
| locationAll | boolean | Yes | Whether the reward is available at all locations |
| locationsList | List<string> | Yes | List of locations where the reward is available |
| categoryList | List<string> | Yes | Categories the reward belongs to |
| rewardBrandImageUrl | string | Yes | URL to the brand image |
| heroImageUrl | string | No | URL to the hero image |
| heroVideoUrl | string | No | URL to the hero video |
| notAnAffliateLink | boolean | No | Whether the reward URL is not an affiliate link |
| heroVideoLengthStickSeconds | int | No | Duration to show the hero video (default: 15) |
| moreInfoUrl | string | Yes | URL with more information about the reward |
| isTrackingLinks | boolean | Yes | Whether links are being tracked |
| blackHawkClientId | string | No | BlackHawk client identifier |
| oneTimeCodeBurnDownDays | int | Yes | Days before one-time codes expire (default: 0) |
| blackHawkEntityId | string | No | BlackHawk entity identifier |
| blackHawkSchemeCode | string | No | BlackHawk scheme code |
| blackHawkProductCode | string | No | BlackHawk product code |
| minAvailLevel | string | No | Minimum availability level |
| twilloProductSlug | string | No | Twillo product slug |
| heroMobileImageUrl | string | No | URL to the mobile hero image |
| heroMobileVideoUrl | string | No | URL to the mobile hero video |
| status | string | No | Status of the reward |

### MasterRewardDto (Response)

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| id | long | Yes | Unique identifier for the reward |
| partnerId | long? | Yes | ID of the partner who owns the reward |
| sortOrder | int | Yes | Display order of the reward |
| title | string | Yes | The title of the reward |
| rewardUrl | string | Yes | URL where the reward can be claimed |
| offerDescription | string | Yes | Detailed description of the reward offer |
| isFeatured | boolean | Yes | Whether the reward is featured |
| isHotOffer | boolean | Yes | Whether the reward is marked as a hot offer |
| notAnAffliateLink | boolean | No | Whether the reward URL is not an affiliate link |
| useOneTimeRewardCodes | boolean | Yes | Whether the reward uses one-time codes |
| lowRewardCodeNotificationLimit | int | Yes | Threshold for low code count notification |
| rewardUrlInstruction | string | Yes | Instructions for using the reward URL |
| rewardTerms | string | Yes | Terms and conditions for the reward |
| validFrom | DateTime? | Yes | Start date of the reward validity period |
| validUntil | DateTime? | Yes | End date of the reward validity period |
| discountAmt | double? | Yes | Amount of the discount |
| discountCode | string | Yes | Code to be used for claiming the discount |
| discountString | string | Yes | Human-readable representation of the discount |
| qrcodePremiumInstruction | string | Yes | Instructions for using the QR code |
| qrcodeImageUrl | string | Yes | URL to the QR code image |
| locationAll | boolean | Yes | Whether the reward is available at all locations |
| locationsList | List<string> | Yes | List of locations where the reward is available |
| categoryList | List<string> | Yes | Categories the reward belongs to |
| rewardBrandImageUrl | string | Yes | URL to the brand image |
| heroImageUrl | string | No | URL to the hero image |
| heroVideoUrl | string | No | URL to the hero video |
| heroVideoLengthStickSeconds | int | Yes | Duration to show the hero video (default: 15) |
| moreInfoUrl | string | Yes | URL with more information about the reward |
| brand | BrandShortDto | Yes | Information about the associated brand |
| isTrackingLinks | boolean | Yes | Whether links are being tracked |
| oneTimeCodeBurnDownDays | int | Yes | Days before one-time codes expire (default: 0) |
| blackHawkClientId | string | No | BlackHawk client identifier |
| blackHawkEntityId | string | No | BlackHawk entity identifier |
| blackHawkSchemeCode | string | No | BlackHawk scheme code |
| blackHawkProductCode | string | No | BlackHawk product code |
| minAvailLevel | string | No | Minimum availability level |
| twilloProductSlug | string | No | Twillo product slug |
| heroMobileImageUrl | string | No | URL to the mobile hero image |
| heroMobileVideoUrl | string | No | URL to the mobile hero video |
| status | string | No | Status of the reward |

### BrandShortDto (Response)

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| id | long | Yes | Unique identifier for the brand |
| name | string | Yes | Name of the brand |

## Implementation Notes

1. The API requires authentication using JWT Bearer tokens
2. When creating a reward, the following image/video fields are uploaded to storage:
   - heroImageUrl
   - rewardBrandImageUrl
   - heroMobileImageUrl
   - heroVideoUrl
   - heroMobileVideoUrl
3. Partner ID is determined from the authenticated user's claims
4. Status is set to "Active" by default for new rewards
