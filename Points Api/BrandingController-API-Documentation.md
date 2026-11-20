# Branding API Documentation

This page documents the Branding endpoints of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Branding Points](#get-branding-points)
  - [Get Partner Branding](#get-partner-branding)
  - [Get Partner Side Branding](#get-partner-side-branding)
  - [Get Partner Branding Menu Items](#get-partner-branding-menu-items)
  - [Send Brand Suggestion](#send-brand-suggestion)
- [Models](#models)
  - [Branding](#branding)
  - [BrandingSideBar](#brandingsidebar)
  - [PartnerMenuItems](#partnermenuitems)
  - [BrandRequestRequest](#brandrequestmodel)
  - [PartnerLinks](#partnerlinks)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in this API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header of every request. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

Use these endpoints to build a branded points experience (colours, logos, labels, menus, social links and feature switches) that matches the look and feel configured for your partner account. Typical use:

1. Call [Get Partner Branding](#get-partner-branding) once when your app or page loads and cache the result for the session.
2. Call [Get Partner Side Branding](#get-partner-side-branding) when you only need the side menu (it also returns the live "new item" notification bubble counts for the user).
3. Call [Get Partner Branding Menu Items](#get-partner-branding-menu-items) if you only need the top-level menu links.
4. Call [Send Brand Suggestion](#send-brand-suggestion) when a member asks for a brand that is not yet available.

Always use your own partner ID. Related pages: [Partner End Points](PartnerController-API-Documentation), [Partner FAQs End Points](PartnerFaqsController-API-Documentation), [Users End Points](UsersController-API-Documentation).

## Endpoints

### Get Branding Points

Retrieves the branding settings for the "earn points" page of a partner. Use it when you only need the points-page look and feel.

**URL**: `/api/Branding/Partner/{partnerId}/points`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Must be a whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: A [Branding](#branding) object. Only the points-page settings are filled in (the example below shows every property): `brandingEarnPointsBasePage` (see [Page colour sets](#page-colour-sets)), `id`, `pointsName`, `pointsImageUrl`, `pointsPartnerLogo`, `theme`, `defaultBucketDescription`, `friendsEmailTemplateId`, `showSideMenu`, `splitPointsByBucket`. All other fields are `null` (or their default: the `hubAllow...` switches are `true`, `brandingHubPages` is an empty array).
- If the partner has no points-page branding configured, or the partner does not exist, you still get `200 OK` with a [Branding](#branding) object whose text fields are `null` and whose `hubAllow...` switches are `true`. There is no `404`.

**Example Request**:
```http
GET /api/Branding/Partner/{partnerId}/points HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response** (every property is returned; those not set for the points page are `null`):
```json
{
  "brandingButtonTextColor": null,
  "brandingCategoriesLabel": null,
  "brandingFooterBack": null,
  "brandingFooterTextColor": null,
  "brandingHotOffersLabel": null,
  "brandingLifestyleReawrdsLabel": null,
  "brandingLifestyleRewardsUrl": null,
  "brandingLockRewardIcon": null,
  "brandingLoginBkgrdImageUrl": null,
  "brandingLoginBkgrdImageUrlApp": null,
  "brandingLoginBkgrdImageUrlM": null,
  "brandingLoginCaptionText": null,
  "brandingMluButtonBack": null,
  "brandingMluButtonLabel": null,
  "brandingMluButtonText": null,
  "brandingMluCurrentLevelBack": null,
  "brandingMluCurrentLevelText": null,
  "brandingMobilePrimaryColor": null,
  "brandingMobilePrimaryColorBkgrd": null,
  "brandingMobileSecondaryColor": null,
  "brandingMobileSecondaryColorBkgrd": null,
  "brandingNewRewardOverlayBackground": null,
  "brandingNewRewardOverlayTextColor": null,
  "brandingShowPoweredBy": null,
  "brandingViewAllTextColor": null,
  "brandingVpBackground": null,
  "categoryBandTextColor": null,
  "colorscheme": null,
  "emailAddressFrom": null,
  "faviconUrl": null,
  "footerCopyright": null,
  "footerCopyrightLink": null,
  "localizeApiKey": null,
  "logoUrl": null,
  "menuFontSize": null,
  "menuItems": null,
  "menuTextColor": null,
  "partnerLinks": null,
  "partnerName": null,
  "partnerTheme": null,
  "socialFacebook": null,
  "socialInstagram": null,
  "socialLinkedIn": null,
  "socialTiktok": null,
  "socialTwitter": null,
  "socialYoutube": null,
  "whiteLabelHeaderColor": null,
  "whiteLabelShowJoinNow": null,
  "hubAllowCompetitions": true,
  "hubAllowPoints": true,
  "hubAllowChallenges": true,
  "hubAllowBadges": true,
  "hubAllowRedeemedPoints": true,
  "hubAllowReferAFriend": true,
  "hubAllowWearables": true,
  "hubPanelOrder": null,
  "hubTileBackGroundColor": null,
  "hubTileForeGroundColor": null,
  "hubButtonBackGroundColor": null,
  "hubButtonForeGroundColor": null,
  "brandingCompetitionsBasePage": null,
  "brandingDevicesBasePage": null,
  "brandingEarnPointsBasePage": {
    "id": 1,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "Earn points by being active",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingFaqsBasePage": null,
  "brandingFaqsMenu": null,
  "brandingFaqsSections": null,
  "brandingHubPages": [],
  "brandingLeaderBoardsBasePage": null,
  "brandingMembershipBasePage": null,
  "brandingMyPointsBasePage": null,
  "brandingSideBar": null,
  "defaultBucketDescription": "Score",
  "deviceStatus": null,
  "friendsEmailTemplateId": "{email_template_id}",
  "id": 10,
  "partner": null,
  "pointsHistory": null,
  "pointsImageUrl": null,
  "pointsName": "Points",
  "pointsPartnerLogo": null,
  "pointsPerMonth": null,
  "pointsSummary": null,
  "showSideMenu": true,
  "splitPointsByBucket": false,
  "theme": null
}
```

### Get Partner Branding

Retrieves the complete branding for a partner, including the menu, side bar, social links and the colour sets for every points-portal page. The values come from the partner's main configuration combined with its points-portal branding settings.

**URL**: `/api/Branding/Partner/{partnerId}/{userId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `userId` | integer (int64) | Yes | The member the notification bubbles in the side bar are calculated for | Whole number, otherwise `400`. Either the member's ID or the member's unique ID is accepted (a value longer than 17 digits is treated as the unique ID). If the member is not found the call still succeeds, but no per-member bubbles are shown. |

> The words `points`, `menuitems` and `sidebar` are reserved path segments, so you cannot use them as a `userId`.

**Success Response**:
- **Code**: 200 OK
- **Content**: A [Branding](#branding) object.
- If the partner does not exist you still get `200 OK`, with a mostly empty object. There is no `404`.

**Example Request**:
```http
GET /api/Branding/Partner/{partnerId}/{userId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response** (every property is returned; lists show one representative item):
```json
{
  "brandingButtonTextColor": "#FFFFFF",
  "brandingCategoriesLabel": "Categories",
  "brandingFooterBack": "#000000",
  "brandingFooterTextColor": "#FFFFFF",
  "brandingHotOffersLabel": "Hot Offers",
  "brandingLifestyleReawrdsLabel": "Lifestyle Rewards",
  "brandingLifestyleRewardsUrl": "https://example.com/rewards",
  "brandingLockRewardIcon": "#FF0000",
  "brandingLoginBkgrdImageUrl": "https://example.com/images/login-bg.jpg",
  "brandingLoginBkgrdImageUrlApp": "https://example.com/images/login-bg-app.jpg",
  "brandingLoginBkgrdImageUrlM": "https://example.com/images/login-bg-m.jpg",
  "brandingLoginCaptionText": "Welcome to our rewards program",
  "brandingMluButtonBack": "#0000FF",
  "brandingMluButtonLabel": "Learn More",
  "brandingMluButtonText": "#FFFFFF",
  "brandingMluCurrentLevelBack": "#00FF00",
  "brandingMluCurrentLevelText": "#000000",
  "brandingMobilePrimaryColor": "#FF5500",
  "brandingMobilePrimaryColorBkgrd": "#FFAA00",
  "brandingMobileSecondaryColor": "#00AAFF",
  "brandingMobileSecondaryColorBkgrd": "#0055AA",
  "brandingNewRewardOverlayBackground": "#FFFF00",
  "brandingNewRewardOverlayTextColor": "#000000",
  "brandingShowPoweredBy": true,
  "brandingViewAllTextColor": "#0000FF",
  "brandingVpBackground": "#CCCCCC",
  "categoryBandTextColor": "#000000",
  "colorscheme": "light",
  "emailAddressFrom": "rewards@example.com",
  "faviconUrl": "https://example.com/favicon.ico",
  "footerCopyright": "Example Company",
  "footerCopyrightLink": "https://example.com/copyright",
  "localizeApiKey": "{translation_key}",
  "logoUrl": "https://example.com/logo.png",
  "menuFontSize": "16px",
  "menuItems": [
    {
      "id": 1,
      "menuItemText": "Dashboard",
      "menuItemType": 2,
      "partner": null,
      "url": "/dashboard"
    }
  ],
  "menuTextColor": "#333333",
  "partnerLinks": [
    {
      "socialSoftwareName": "Facebook",
      "socialSoftwareUrl": "https://facebook.com/example"
    }
  ],
  "partnerName": "Example Partner",
  "partnerTheme": "blue",
  "socialFacebook": "https://facebook.com/example",
  "socialInstagram": "https://instagram.com/example",
  "socialLinkedIn": "https://linkedin.com/company/example",
  "socialTiktok": "https://tiktok.com/@example",
  "socialTwitter": "https://twitter.com/example",
  "socialYoutube": "https://youtube.com/example",
  "whiteLabelHeaderColor": "#FFFFFF",
  "whiteLabelShowJoinNow": true,
  "hubAllowCompetitions": true,
  "hubAllowPoints": true,
  "hubAllowChallenges": true,
  "hubAllowBadges": true,
  "hubAllowRedeemedPoints": true,
  "hubAllowReferAFriend": true,
  "hubAllowWearables": true,
  "hubPanelOrder": "points,competitions,badges",
  "hubTileBackGroundColor": "#FFFFFF",
  "hubTileForeGroundColor": "#FFFFFF",
  "hubButtonBackGroundColor": "#FFFFFF",
  "hubButtonForeGroundColor": "#FFFFFF",
  "brandingCompetitionsBasePage": {
    "id": 2,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingDevicesBasePage": {
    "id": 4,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingEarnPointsBasePage": {
    "id": 1,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "Earn points by being active",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingFaqsBasePage": {
    "id": 5,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingFaqsMenu": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 1,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%"
  },
  "brandingFaqsSections": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 2,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%",
    "titleTextColour": "#000000"
  },
  "brandingHubPages": [
    {
      "id": 9,
      "backGroundColour": "#FFFFFF",
      "backGroundImageUrl": "",
      "bubbleBackGroundColour": "#EEEEEE",
      "bubbleRoundingSize": 5,
      "bubbleTextColour": "#000000",
      "buttonBackGroundColour": "#4d4d4d",
      "buttonTextColur": "#ffffff",
      "cardRoundingSize": 5,
      "graphColour": "#00AAFF",
      "graphColour2": "#FF5500",
      "headerTextColour": "#000000",
      "height": "100%",
      "menuTextColour": "#333333",
      "pageBlurb": "",
      "partnerBranding": null,
      "textColour": "#000000",
      "tileBackGroundColour": "#FFFFFF",
      "tileBorderColour": "#CCCCCC",
      "tileTextColour": "#000000",
      "width": "100%",
      "cardBackGroundColour": "#FFFFFF",
      "cardBorderColour": "#000000",
      "cardTextColour": "#000000",
      "pageKey": "home"
    }
  ],
  "brandingLeaderBoardsBasePage": {
    "id": 6,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000"
  },
  "brandingMembershipBasePage": {
    "id": 3,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000",
    "challengesTileBackGroundColour": "#FFFFFF",
    "challengesTileTextColour": "#000000",
    "competitionTileBackGroundColour": "#FFFFFF",
    "competitionTileTextColour": "#000000",
    "graphColourRanges": [
      {
        "brandingMembershipBasePage": null,
        "colour": "#00AAFF",
        "id": 1
      }
    ],
    "rewardUnlockTileBackGroundColour": "#FFFFFF",
    "rewardUnlockTileTextColour": "#000000",
    "thumbNailIconsColour": "#000000",
    "upgradessTileTextColour": "#000000",
    "upgradesTileBackGroundColour": "#FFFFFF"
  },
  "brandingMyPointsBasePage": {
    "id": 8,
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "bubbleBackGroundColour": "#EEEEEE",
    "bubbleRoundingSize": 5,
    "bubbleTextColour": "#000000",
    "buttonBackGroundColour": "#4d4d4d",
    "buttonTextColur": "#ffffff",
    "cardRoundingSize": 5,
    "graphColour": "#00AAFF",
    "graphColour2": "#FF5500",
    "headerTextColour": "#000000",
    "height": "100%",
    "menuTextColour": "#333333",
    "pageBlurb": "",
    "partnerBranding": null,
    "textColour": "#000000",
    "tileBackGroundColour": "#FFFFFF",
    "tileBorderColour": "#CCCCCC",
    "tileTextColour": "#000000",
    "width": "100%",
    "cardBackGroundColour": "#FFFFFF",
    "cardBorderColour": "#000000",
    "cardTextColour": "#000000",
    "graphColourRanges": [
      {
        "brandingMyPointsBasePage": null,
        "colour": "#00AAFF",
        "id": 1
      }
    ]
  },
  "brandingSideBar": {
    "expandedBackGroundColour": "#FFFFFF",
    "expandedHeaderBackGroundColour": "#EEEEEE",
    "expandedHeaderTextColour": "#000000",
    "expandedTextColour": "#333333",
    "id": 1,
    "minimisedBackGroundColour": "#FFFFFF",
    "minimisedHeaderBackGroundColour": "#EEEEEE",
    "minimisedHeaderTextColour": "#000000",
    "minimiseExpandedTextColour": "#333333",
    "partnerBranding": null,
    "rememberLastPosition": false,
    "showMiniBarInDesktopMode": true,
    "showNotificationBubblesCounter": true,
    "sideMenuItems": [
      {
        "brandingSideBar": null,
        "featureFlag": 8,
        "group": null,
        "id": 5,
        "image": null,
        "loadInIFrame": false,
        "location": 0,
        "notificationBubbleTimeRange": 1440,
        "notifications": 2,
        "order": 1,
        "showNotificationBubble": true,
        "sideBarTarget": 0,
        "text": "Competitions",
        "url": "/competitions"
      }
    ],
    "turnOffIconsOnSubLevels": false
  },
  "defaultBucketDescription": "Score",
  "deviceStatus": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 3,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%"
  },
  "friendsEmailTemplateId": "{email_template_id}",
  "id": 10,
  "partner": null,
  "pointsHistory": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 4,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%"
  },
  "pointsImageUrl": "https://example.com/points.png",
  "pointsName": "Points",
  "pointsPartnerLogo": "https://example.com/points-logo.png",
  "pointsPerMonth": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 5,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%"
  },
  "pointsSummary": {
    "backGroundColour": "#FFFFFF",
    "backGroundImageUrl": "",
    "height": "100%",
    "id": 6,
    "partnerBranding": null,
    "textColour": "#000000",
    "thumbNailIconUrl": null,
    "width": "100%"
  },
  "showSideMenu": true,
  "splitPointsByBucket": false,
  "theme": "default"
}
```

### Get Partner Side Branding

Retrieves only the side bar branding for a partner, with the notification bubbles worked out for the given member.

**URL**: `/api/Branding/Partner/{partnerId}/sidebar/{userId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `userId` | integer (int64) | Yes | The member the notification bubbles are calculated for | Same rules as in [Get Partner Branding](#get-partner-branding). |

**Success Response**:
- **Code**: 200 OK
- **Content**: A [BrandingSideBar](#brandingsidebar) object.
- If the partner has no side bar configured (or does not exist) you get `200 OK` with default values: empty strings for the colours, `id` `0`, `showMiniBarInDesktopMode`, `showNotificationBubblesCounter` and `showSideMenu` `true`, other switches `false` and `sideMenuItems` `null`.

**How the notification bubbles work**: a side menu item only gets a bubble if its `notificationBubbleTimeRange` is greater than `0`. That value is a number of minutes. For the items whose `url` is one of the values below, the API counts matching records created or started in the last `notificationBubbleTimeRange` minutes. If the count is above zero, `showNotificationBubble` is `true` and `notifications` holds the count. Any other `url` never gets a bubble.

| Menu item `url` | What is counted |
|-----------------|-----------------|
| `/my-leaderboards` | The partner's leader boards that have started in the period |
| `/competitions` | The partner's competitions that have started in the period |
| `/earnpoints` | Earn-points activities the partner created in the period |
| `/points` | Points sets awarded to this member for this partner in the period |

**Example Request**:
```http
GET /api/Branding/Partner/{partnerId}/sidebar/{userId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "expandedBackGroundColour": "#FFFFFF",
  "expandedHeaderBackGroundColour": "#EEEEEE",
  "expandedHeaderTextColour": "#000000",
  "expandedTextColour": "#333333",
  "id": 1,
  "minimisedBackGroundColour": "#FFFFFF",
  "minimisedHeaderBackGroundColour": "#EEEEEE",
  "minimisedHeaderTextColour": "#000000",
  "minimiseExpandedTextColour": "#333333",
  "partnerBranding": null,
  "rememberLastPosition": false,
  "showMiniBarInDesktopMode": true,
  "showNotificationBubblesCounter": true,
  "showSideMenu": true,
  "sideMenuItems": [
    {
      "id": 1,
      "featureFlag": 1,
      "group": null,
      "image": "https://example.com/icons/dashboard.png",
      "loadInIFrame": false,
      "location": 0,
      "notificationBubbleTimeRange": 0,
      "notifications": 0,
      "order": 1,
      "showNotificationBubble": false,
      "sideBarTarget": 0,
      "text": "Dashboard",
      "url": "/dashboard",
      "brandingSideBar": null
    },
    {
      "id": 2,
      "featureFlag": 8,
      "group": null,
      "image": null,
      "loadInIFrame": false,
      "location": 0,
      "notificationBubbleTimeRange": 1440,
      "notifications": 2,
      "order": 2,
      "showNotificationBubble": true,
      "sideBarTarget": 0,
      "text": "Competitions",
      "url": "/competitions",
      "brandingSideBar": null
    }
  ],
  "turnOffIconsOnSubLevels": false
}
```

### Get Partner Branding Menu Items

Retrieves the top-level menu items configured for a partner.

**URL**: `/api/Branding/Partner/{partnerId}/menuitems`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of [PartnerMenuItems](#partnermenuitems) objects. An empty array `[]` if the partner has none (or does not exist). The order of the array is not guaranteed; there is no `order` field.

**Example Request**:
```http
GET /api/Branding/Partner/{partnerId}/menuitems HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  { "id": 1, "menuItemText": "Dashboard", "menuItemType": 2, "partner": null, "url": "/dashboard" },
  { "id": 2, "menuItemText": "Rewards", "menuItemType": 0, "partner": null, "url": "/rewards" },
  { "id": 3, "menuItemText": "Help", "menuItemType": 1, "partner": null, "url": "/faqs" }
]
```

### Send Brand Suggestion

Passes a member's request for a new reward brand on to the EZ Loyalty rewards team.

**URL**: `/api/Branding/brandrequest`

**Method**: `PUT`

**Auth required**: Yes (bearer token)

**Request Body**: a [BrandRequestRequest](#brandrequestmodel) JSON object (`Content-Type: application/json`).

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `brand` | string | No (but send it) | The name of the brand being suggested | No length limit or content check is applied by this API. |
| `mid` | integer (int64) | No (but send it) | The member (user) making the suggestion | Not checked against your members. |
| `pid` | integer (int64) | No (but send it) | Your partner ID | Not checked against your token. Send your own partner ID. |

All three fields are optional as far as this API is concerned, but a suggestion without them is of no use to the rewards team.

**Success Response**:
- **Code**: 200 OK
- **Content**: Empty body.

The `200` only tells you the request was accepted by this API. The API does not report whether the rewards team received it, so do not rely on the status code to confirm delivery.

**Example Request**:
```http
PUT /api/Branding/brandrequest HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "brand": "Example Brand",
  "mid": 456,
  "pid": 123
}
```

**Example Response**:
```http
HTTP/1.1 200 OK
Content-Length: 0
```

## Models

### Branding

The Branding model contains the branding information for a partner. All text fields can be `null` when the partner has not set a value. JSON property names are camelCase. Enumerations (for example `menuItemType`) are returned as numbers.

| Property | Type | Description |
|----------|------|-------------|
| brandingButtonTextColor | string | Colour for button text |
| brandingCategoriesLabel | string | Label for the categories section |
| brandingFooterBack | string | Background colour for the footer |
| brandingFooterTextColor | string | Text colour for the footer |
| brandingHotOffersLabel | string | Label for the hot offers section |
| brandingLifestyleReawrdsLabel | string | Label for the lifestyle rewards section (the property name is spelled exactly like this) |
| brandingLifestyleRewardsUrl | string | URL for lifestyle rewards |
| brandingLockRewardIcon | string | Colour for the locked reward icon |
| brandingLoginBkgrdImageUrl | string | Background image URL for the login page |
| brandingLoginBkgrdImageUrlApp | string | Background image URL for the login page in the app |
| brandingLoginBkgrdImageUrlM | string | Background image URL for the login page on mobile |
| brandingLoginCaptionText | string | Caption text for the login page (max 40 characters) |
| brandingMluButtonBack | string | Background colour for the member level upgrade button |
| brandingMluButtonLabel | string | Label for the member level upgrade button |
| brandingMluButtonText | string | Text colour for the member level upgrade button |
| brandingMluCurrentLevelBack | string | Background colour for the current member level |
| brandingMluCurrentLevelText | string | Text colour for the current member level |
| brandingMobilePrimaryColor | string | Primary colour for mobile |
| brandingMobilePrimaryColorBkgrd | string | Primary background colour for mobile |
| brandingMobileSecondaryColor | string | Secondary colour for mobile |
| brandingMobileSecondaryColorBkgrd | string | Secondary background colour for mobile |
| brandingNewRewardOverlayBackground | string | Background colour for the new reward overlay |
| brandingNewRewardOverlayTextColor | string | Text colour for the new reward overlay |
| brandingShowPoweredBy | boolean (nullable) | Whether to show the "Powered By" text |
| brandingViewAllTextColor | string | Text colour for "View All" links |
| brandingVpBackground | string | Background colour for the points view |
| categoryBandTextColor | string | Text colour for the category band |
| colorscheme | string | Colour scheme name |
| emailAddressFrom | string | Email address used as the "From" address |
| faviconUrl | string | URL of the favicon |
| footerCopyright | string | Copyright text for the footer |
| footerCopyrightLink | string | Link for the copyright text |
| localizeApiKey | string | Key for the translation service used by the partner's pages |
| logoUrl | string | URL of the logo |
| menuFontSize | string | Font size for the menu |
| menuItems | array of [PartnerMenuItems](#partnermenuitems) | The partner's menu items |
| menuTextColor | string | Text colour for the menu |
| partnerLinks | array of [PartnerLinks](#partnerlinks) | Social links that have a value. Built from the `social...` fields below in this order: Facebook, Instagram, LinkedIn, TikTok, Twitter, Youtube. Empty array if the partner record was not found. |
| partnerName | string | Name of the partner |
| partnerTheme | string | Theme name for the partner |
| socialFacebook | string | Facebook URL |
| socialInstagram | string | Instagram URL |
| socialLinkedIn | string | LinkedIn URL |
| socialTiktok | string | TikTok URL |
| socialTwitter | string | Twitter URL |
| socialYoutube | string | YouTube URL |
| whiteLabelHeaderColor | string | Header colour for the white label site |
| whiteLabelShowJoinNow | boolean (nullable) | Whether to show the "Join Now" button |
| hubAllowCompetitions | boolean | Hub landing page: show the competitions panel (default `true`) |
| hubAllowPoints | boolean | Hub landing page: show the points panel (default `true`) |
| hubAllowChallenges | boolean | Hub landing page: show the challenges panel (default `true`) |
| hubAllowBadges | boolean | Hub landing page: show the badges panel (default `true`) |
| hubAllowRedeemedPoints | boolean | Hub landing page: show the redeemed points panel (default `true`) |
| hubAllowReferAFriend | boolean | Hub landing page: show the refer a friend panel (default `true`) |
| hubAllowWearables | boolean | Hub landing page: show the wearables panel (default `true`) |
| hubPanelOrder | string | Comma separated hub panel keys in display order. `null` or empty means use the landing page's built-in order. |
| hubTileBackGroundColor | string | Hub tile background colour |
| hubTileForeGroundColor | string | Hub tile text colour |
| hubButtonBackGroundColor | string | Hub button background colour |
| hubButtonForeGroundColor | string | Hub button text colour |
| id | integer | ID of the partner's points-portal branding record |
| pointsName | string | What points are called, for example `Points` (default `Points`) |
| pointsImageUrl | string | Image used for points |
| pointsPartnerLogo | string | Partner logo shown on the points pages |
| theme | string | Points-portal theme name |
| defaultBucketDescription | string | Default label for a points bucket (default `Score`) |
| friendsEmailTemplateId | string | Identifier of the "invite a friend" email template |
| showSideMenu | boolean | Whether to show the side menu |
| splitPointsByBucket | boolean | Whether points are shown split by bucket |
| partner | object | Always `null` |
| brandingSideBar | [BrandingSideBar](#brandingsidebar) | Side bar settings |
| pointsHistory, pointsPerMonth, pointsSummary, deviceStatus, brandingFaqsMenu, brandingFaqsSections | object | Component colour sets, see [Component colour sets](#component-colour-sets) |
| brandingEarnPointsBasePage, brandingDevicesBasePage, brandingLeaderBoardsBasePage, brandingCompetitionsBasePage, brandingFaqsBasePage, brandingMembershipBasePage, brandingMyPointsBasePage | object | Page colour sets, see [Page colour sets](#page-colour-sets) |
| brandingHubPages | array | One page colour set per hub page, each with a `pageKey` (for example `home`) |

#### Page colour sets

Each page object (`brandingEarnPointsBasePage` and the other `...BasePage` objects, and each entry in `brandingHubPages`) has these fields:

| Property | Type | Description |
|----------|------|-------------|
| id | integer | Record ID |
| backGroundColour | string | Page background colour |
| backGroundImageUrl | string | Page background image URL |
| bubbleBackGroundColour | string | Bubble background colour |
| bubbleRoundingSize | integer | Bubble corner rounding (default 5) |
| bubbleTextColour | string | Bubble text colour |
| buttonBackGroundColour | string | Button background colour (default `#4d4d4d`) |
| buttonTextColur | string | Button text colour (default `#ffffff`; the property name is spelled exactly like this) |
| cardRoundingSize | integer | Card corner rounding (default 5) |
| cardBackGroundColour | string | Card background colour (default `#FFFFFF`) |
| cardBorderColour | string | Card border colour (default `#000000`) |
| cardTextColour | string | Card text colour (default `#000000`) |
| graphColour | string | Primary graph colour |
| graphColour2 | string | Secondary graph colour |
| headerTextColour | string | Header text colour |
| menuTextColour | string | Menu text colour |
| pageBlurb | string | Intro text for the page |
| textColour | string | Page text colour |
| tileBackGroundColour | string | Tile background colour |
| tileBorderColour | string | Tile border colour |
| tileTextColour | string | Tile text colour |
| height | string | Page height (default `100%`) |
| width | string | Page width (default `100%`) |
| partnerBranding | object | Always `null` |

Some pages add extra fields: `brandingMembershipBasePage` adds `challengesTileBackGroundColour`, `challengesTileTextColour`, `competitionTileBackGroundColour`, `competitionTileTextColour`, `rewardUnlockTileBackGroundColour`, `rewardUnlockTileTextColour`, `thumbNailIconsColour`, `upgradessTileTextColour`, `upgradesTileBackGroundColour` and `graphColourRanges` (array of `{ "id", "colour" }`). `brandingMyPointsBasePage` adds `graphColourRanges` (array of `{ "id", "colour" }`). Each hub page adds `pageKey`.

#### Component colour sets

`pointsHistory`, `pointsPerMonth`, `pointsSummary`, `deviceStatus` and `brandingFaqsMenu` have: `id`, `backGroundColour`, `backGroundImageUrl`, `height`, `width`, `textColour`, `thumbNailIconUrl`, `partnerBranding` (always `null`). `brandingFaqsSections` has the same fields plus `titleTextColour`.

### BrandingSideBar

The side bar settings. Returned inside [Branding](#branding) as `brandingSideBar` and, as the whole body, by [Get Partner Side Branding](#get-partner-side-branding).

| Property | Type | Description |
|----------|------|-------------|
| id | integer | ID of the side bar record |
| expandedBackGroundColour | string | Background colour when expanded |
| expandedHeaderBackGroundColour | string | Header background colour when expanded |
| expandedHeaderTextColour | string | Header text colour when expanded |
| expandedTextColour | string | Text colour when expanded |
| minimisedBackGroundColour | string | Background colour when minimised |
| minimisedHeaderBackGroundColour | string | Header background colour when minimised |
| minimisedHeaderTextColour | string | Header text colour when minimised |
| minimiseExpandedTextColour | string | Text colour of the expanded item while minimised |
| partnerBranding | object | Always `null` |
| rememberLastPosition | boolean | Remember whether the member left the bar open or closed |
| showMiniBarInDesktopMode | boolean | Show the minimised bar on desktop (default `true`) |
| showNotificationBubblesCounter | boolean | Show the count inside notification bubbles (default `true`) |
| showSideMenu | boolean | Whether the side menu is shown at all (only in the response of Get Partner Side Branding; in [Branding](#branding) it is the top-level `showSideMenu`) |
| sideMenuItems | array | List of side menu items (below) |
| turnOffIconsOnSubLevels | boolean | Hide icons on sub-level items |

Side menu item:

| Property | Type | Description |
|----------|------|-------------|
| id | integer | Item ID |
| text | string | Display text |
| url | string | Where the item links to |
| image | string | Icon image URL |
| group | string | Group name used to group items |
| order | integer | Display order (lowest first) |
| featureFlag | integer (nullable) | The feature the item belongs to, as a number. See the feature flag list in [Partner End Points](PartnerController-API-Documentation#get-partner-flags). |
| location | integer | Where the item appears: `0` All, `1` Points, `2` Rewards |
| sideBarTarget | integer | How the link opens: `0` None, `1` Iframe, `2` Current window, `3` New window |
| loadInIFrame | boolean | Open the target in an iframe |
| notificationBubbleTimeRange | integer | Minutes to look back when working out the bubble; `0` means no bubble |
| showNotificationBubble | boolean | `true` when the bubble should be shown |
| notifications | integer | The number to show in the bubble |
| brandingSideBar | object | Always `null` |

### PartnerMenuItems

A menu item.

| Property | Type | Description |
|----------|------|-------------|
| id | integer | Unique identifier of the menu item |
| menuItemText | string | Display text |
| menuItemType | integer (nullable) | The kind of item as a number: `0` Rewards, `1` Faqs, `2` Dashboard, `3` Leaderboards, `4` MyPoints, `5` Devices, `6` Competitions, `7` EarnPoints, `8` RequestABrand, `9` MyFavourites, `10` MyDetails, `11` Upgrades, `12` Analytics, `13` PointHistory, `14` TimeBasedStreaks |
| url | string | URL the item links to |
| partner | object | Always `null` |

### BrandRequestModel

The BrandRequestRequest model is used to send brand suggestions.

| Property | Type | Description |
|----------|------|-------------|
| brand | string | Name of the brand being suggested |
| mid | integer (int64) | Member (user) ID |
| pid | integer (int64) | Partner ID |

### PartnerLinks

A social link the partner has set.

| Property | Type | Description |
|----------|------|-------------|
| socialSoftwareName | string | One of `Facebook`, `Instagram`, `LinkedIn`, `TikTok`, `Twitter`, `Youtube` |
| socialSoftwareUrl | string | URL of the partner's page on that network |

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | The call worked. Also returned for an unknown `partnerId` (an empty or default object/array) | See each endpoint |
| 400 Bad Request | A path value is not a whole number (for example `/Partner/abc/points`), or the request body for Send Brand Suggestion is not valid JSON or is missing | Standard problem-details JSON listing the field at fault |
| 401 Unauthorized | Token missing, malformed or expired | Empty |
| 500 Internal Server Error | Unexpected error (for example the rewards service cannot be reached when sending a brand suggestion) | Error response |

## Common mistakes / tips

- **Expecting a 404 for a wrong partner ID.** The branding endpoints return `200` with empty or default values. Check that you are using the right `partnerId` if the result looks blank.
- **Using the wrong property name.** The lifestyle rewards label is `brandingLifestyleReawrdsLabel` and the page button text colour is `buttonTextColur`. These spellings are what the API returns.
- **Reading numbers as text.** `menuItemType`, `featureFlag`, `location` and `sideBarTarget` are numbers, not names. Use the tables above to translate them.
- **Treating `200` from Send Brand Suggestion as delivery confirmation.** It only means the API accepted the request.
- **Calling the full branding endpoint just for bubbles.** Use [Get Partner Side Branding](#get-partner-side-branding) when you only need the side menu counts, and cache the full branding for the session.
- **Ignoring unknown fields.** The branding object can gain new fields over time; make your client tolerate extra properties.
