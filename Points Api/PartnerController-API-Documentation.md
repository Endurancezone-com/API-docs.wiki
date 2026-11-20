# Partner API Documentation

This page documents the Partner endpoints of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Active Partner Notifications For User](#get-active-partner-notifications-for-user)
  - [Get Partner Activities](#get-partner-activities)
  - [Get Partner By Slug](#get-partner-by-slug)
  - [Get Partner Flags](#get-partner-flags)
  - [Update User Notifications](#update-user-notifications)
  - [Update Specific User Notification](#update-specific-user-notification)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints on this page need a bearer token, except [Get Partner By Slug](#get-partner-by-slug), which needs no token. Get a token from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

These endpoints give you the partner-level information a points experience needs:

- the partner's on-screen **notifications** (banners) and a way to mark them seen or dismissed for a member,
- the partner's **earn-points activities**,
- the partner's **feature flags** (which screens and widgets to show),
- a public **lookup of a partner by its URL slug**.

Always use your own partner ID. Related pages: [Branding End Points](BrandingController-API-Documentation), [Partner Activities End Points](PartnerActivitiesController-API-Documentation), [Partner FAQs End Points](PartnerFaqsController-API-Documentation).

## Endpoints

### Get Active Partner Notifications For User

Retrieves the notifications that are currently active for a partner and that a member has not dismissed.

**URL**: `/api/Partner/{partnerId}/notifications/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `userId` | integer (int64) | Yes | The member's ID | Whole number, otherwise `400`. |

**What is returned**: notifications of the partner whose `validFrom` is in the past and `validTo` is in the future, and that are either new (nobody has interacted with them yet) or have a not-yet-dismissed record for this member.

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of notification objects (empty array if there are none)

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Notification ID. Use it with [Update Specific User Notification](#update-specific-user-notification). |
| `notificationtext` | string | The text to show (note: all lower case in the response) |
| `validFrom` | string (date-time, UTC) | When the notification starts showing |
| `validTo` | string (date-time, UTC) | When it stops showing |
| `userNotificationsHistory` | array | Seen/dismissed records for this notification, see below. Empty array if nobody has interacted with it yet. |
| `partner` | object | Always `null` |

`userNotificationsHistory` items:

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | History record ID |
| `hasBeenSeen` | boolean | The member has seen it |
| `seenOn` | string (date-time) or `null` | When it was seen |
| `hasBeenDismised` | boolean | The member dismissed it (property name is spelled exactly like this) |
| `hasBeenDismisedOn` | string (date-time) or `null` | When it was dismissed |
| `notification` | object | Always `null` |
| `user` | object | Always `null` |

**Example Request**:
```http
GET /api/Partner/{partnerId}/notifications/user/{userId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "id": 12,
    "notificationtext": "Double points this weekend!",
    "partner": null,
    "userNotificationsHistory": [
      {
        "hasBeenDismised": false,
        "hasBeenDismisedOn": null,
        "hasBeenSeen": true,
        "id": 30,
        "notification": null,
        "seenOn": "2025-03-21T08:00:00Z",
        "user": null
      }
    ],
    "validFrom": "2025-03-20T00:00:00Z",
    "validTo": "2025-03-30T00:00:00Z"
  }
]
```

### Get Partner Activities

Retrieves all earn-points activities configured for a partner. The same list is returned by [Partner Activities: Get Activities](PartnerActivitiesController-API-Documentation#get-activities); see that page for the full field table.

**URL**: `/api/Partner/{partnerId}/activity`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of partner activity objects (empty array if none). Each has `id`, `pointValue`, `displayPointValue`, `titleText`, `earnPointsCmsContent`, `earnPointsImageUrl`, `createdDate`, an `activityType` object and `partner` (always `null`).

**Example Request**:
```http
GET /api/Partner/{partnerId}/activity HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "id": 101,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": "https://example.com/earn/running",
      "earnPointsExtraInfo": "Earn points for every kilometre you run",
      "earnPointsImageUrl": "https://example.com/images/running.jpg",
      "earnPointsCmsContent": "<div>Run to earn points!</div>",
      "expireInDaysOfCollecting": 30,
      "allowToBeUsedForTimeStreak": true,
      "emojiImageForType": null,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "wearableIntegrationId": null,
      "deviceSource": null
    },
    "displayPointValue": 10.0,
    "id": 1,
    "partner": null,
    "pointValue": 10.0,
    "titleText": null,
    "earnPointsCmsContent": "<div>Run to earn points!</div>",
    "earnPointsImageUrl": "https://example.com/images/running.jpg",
    "createdDate": "2025-01-15T09:30:00Z"
  }
]
```

### Get Partner By Slug

Looks up a partner by its URL slug. This is the only endpoint on this page that needs **no token**, so it can be called before sign-in, for example to find the partner for a branded landing page.

**URL**: `/api/Partner/{slug}/slug`

**Method**: `GET`

**Auth required**: No

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `slug` | string | Yes | The partner's URL slug | Matched exactly against the partner's stored slug. |

**Success Response**:
- **Code**: 200 OK
- **Content**: The partner's record as a JSON object. If no partner has that slug the response is `200 OK` with an **empty body** (not `404`, not `{}`), so check for an empty body in your client.

The object contains the partner's configuration. Fields you are most likely to need:

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | The partner ID to use on every other call |
| `partnerName` | string | Name of the partner |
| `slug` | string | The slug you looked up |
| `status` | string | Partner status |
| `logoUrl` | string | Logo URL |
| `faviconUrl` | string | Favicon URL |
| `partnerTheme` | string | Theme name |
| `colorscheme` | string | Colour scheme name |
| `currency` | string | Currency code |
| `countryId` | integer (nullable) | Partner's country; see [Country End Points](CountryController-API-Documentation) |
| `rewardUrl` | string | URL of the partner's rewards site |
| `partnerLandingPageUrl` | string | URL of the partner's landing page |
| `isUsingPointsSystem` | boolean | The partner uses the points system |
| `socialFacebook`, `socialInstagram`, `socialLinkedIn`, `socialTiktok`, `socialTwitter`, `socialYoutube` | string | Social page URLs |

The object contains many further configuration fields (colours, labels, options, switches); all of them are shown in the example below. The properties ending in `s` that are arrays (for example `rewardBrands`) hold related records and are always empty here. `rewardCountry`, `rewardPartnerOAuthClient` and `stackHolderUser` are always `null`. Most of these fields are internal partner configuration that you do not need; ignore them, and ignore any properties you do not recognise. For the look and feel of a partner use [Branding End Points](BrandingController-API-Documentation) rather than this endpoint.

**Example Request**:
```http
GET /api/Partner/example-partner/slug HTTP/1.1
Host: your-api-domain.com
```

**Example Response** (every property is returned; most are `null`, `false`, `0` or `[]` unless the partner has configured them):
```json
{
  "defaultBurnDownTimeForOneTimeCodes": 1,
  "getMorePointsOverrideUrl": null,
  "id": 123,
  "apiKey": "{partner_api_key}",
  "appMode": null,
  "brandingButtonTextColor": null,
  "brandingFooterBack": null,
  "brandingFooterTextColor": null,
  "brandingShowPoweredBy": false,
  "brandingViewAllTextColor": null,
  "brandingVpBackground": null,
  "bubbleDomain": null,
  "pointsBubbleDomain": null,
  "aiSearchResultMinimumScore": 1,
  "categoryBandTextColor": null,
  "contactUsEmail": null,
  "currency": "AUD",
  "faviconUrl": "https://example.com/favicon.ico",
  "footerCopyright": null,
  "loginButtonColor": null,
  "logoUrl": "https://example.com/logo.png",
  "memberBillingType": null,
  "memberFeeBasic": 0.5,
  "memberFeeBasicPlus": 0.5,
  "memberFeePremium": 0.5,
  "memberFeePremiumPlus": 0.5,
  "memberFeeBasicDescription": null,
  "memberFeeBasicPlusDescription": null,
  "memberFeePremiumDescription": null,
  "memberFeePremiumPlusDescription": null,
  "showUserStaticsInSwimLane": false,
  "showGlobalUserStaticsInSwimLane": false,
  "staticsSwimLane": 1,
  "menuFontSize": null,
  "menuTextColor": null,
  "partnerMemberLevelsList": null,
  "partnerName": "Example Partner",
  "rewardPrimaryColor": null,
  "rewardPrimaryTextColor": null,
  "rewardUrl": "https://rewards.example.com",
  "socialFacebook": "https://facebook.com/example",
  "socialInstagram": null,
  "socialLinkedIn": null,
  "socialTiktok": null,
  "socialTwitter": null,
  "socialYoutube": null,
  "status": "active",
  "whiteLabelHeaderColor": null,
  "whiteLabelShowJoinNow": false,
  "onlyCheckEmailAddressOnNew": false,
  "emailAddressFrom": null,
  "footerCopyrightLink": null,
  "slug": "example-partner",
  "brandingCategoriesLabel": null,
  "brandingHotOffersLabel": null,
  "brandingNewOffersLabel": null,
  "brandingLifestyleReawrdsLabel": null,
  "brandingLifestyleRewardsUrl": null,
  "brandingNewRewardOverlayBackground": null,
  "brandingNewRewardOverlayTextColor": null,
  "optionEnableLifestyleRewards": false,
  "optionAnomymousMembersForOAuth": false,
  "optionShowHeaderProfile": false,
  "optionHideLifestyleRewardsCta": false,
  "optionAllowAnonymousMembers": false,
  "optionUseOauthClientForLogin": false,
  "optionHideRequestABrand": false,
  "optionEnableMemberSurveys": false,
  "optionRandomiseFeaturesSwimLane": false,
  "optionTurnOffGtm": false,
  "optionShowNetflixStyleMostPopular": false,
  "optionAllowFilterByOrgUnits": false,
  "optionAllowFilterPartialByOrgUnits": false,
  "optionShowCategoriesInSideBar": false,
  "optionAllowShowProfilePopup": false,
  "aiSearchMode": 1,
  "aiTemperature": 0.5,
  "aiTopP": 0.5,
  "template": null,
  "templateDate": "2025-01-01T00:00:00Z",
  "aiInstructions": null,
  "optionAllowAiSearching": false,
  "optionShouldShowRecomendationsFloat": false,
  "optionHideFavourites": false,
  "optionHideSearch": false,
  "optionHideCategories": false,
  "optionUnlockConfirmation": false,
  "optionShouldShowRecomendationsFloatPosition": null,
  "brandingLockRewardIcon": null,
  "brandingMluButtonBack": null,
  "brandingMluButtonLabel": null,
  "brandingMluButtonText": null,
  "brandingMluCurrentLevelBack": null,
  "brandingMluCurrentLevelText": null,
  "levelUpgradeTextBasicPlus": null,
  "levelUpgradeTextPremium": null,
  "levelUpgradeTextPremiumPlus": null,
  "currentLevelMembershipTextPremiumPlus": null,
  "currentLevelMembershipTextBasicPlus": null,
  "currentLevelMembershipTextPremium": null,
  "currentLevelMembershipTextBasic": null,
  "showCurrentLevelMembershipTextPremiumPlus": false,
  "showCurrentLevelMembershipTextBasicPlus": false,
  "showCurrentLevelMembershipTextPremium": false,
  "showCurrentLevelMembershipTextBasic": false,
  "showInfoUpgradeTextPremiumPlus": false,
  "showInfoUpgradeTextBasicPlus": false,
  "showInfoUpgradeTextPremium": false,
  "showInfoUpgradeTextBasic": false,
  "infoUpgradeTextPremiumPlus": null,
  "infoUpgradeTextBasicPlus": null,
  "infoUpgradeTextPremium": null,
  "infoUpgradeTextBasic": null,
  "memberLevelBasicPlusCtaButtonShow": false,
  "memberLevelBasicPlusCtaButtonUrl": null,
  "memberLevelBasicPlusHeading": null,
  "memberLevelBasicPlusTitle": null,
  "memberLevelBasicTitle": null,
  "memberLevelPremiumCtaButtonShow": false,
  "memberLevelPremiumCtaButtonUrl": null,
  "memberLevelPremiumHeading": null,
  "memberLevelPremiumPlusCtaButtonShow": false,
  "memberLevelPremiumPlusCtaButtonUrl": null,
  "memberLevelPremiumPlusHeading": null,
  "memberLevelPremiumPlusTitle": null,
  "memberLevelPremiumTitle": null,
  "optionEnableMemberLevelUpgrades": false,
  "optionHideNewOffers": false,
  "countryId": 1,
  "partnerMemberLevelsListNoSpace": null,
  "memberFeeBasicPercent": 1,
  "memberFeeBasicPlusPercent": 1,
  "memberFeePremiumPercent": 1,
  "memberFeePremiumPlusPercent": 1,
  "subscriptionType": null,
  "brandingLoginBkgrdImageUrl": null,
  "brandingLoginBkgrdImageUrlM": null,
  "brandingLoginCaptionText": null,
  "brandingLoginCaptionTextColor": null,
  "brandingMobilePrimaryColor": null,
  "brandingMobilePrimaryColorBkgrd": null,
  "brandingMobileSecondaryColor": null,
  "brandingMobileSecondaryColorBkgrd": null,
  "colorscheme": "light",
  "partnerTheme": "blue",
  "brandingLoginBkgrdImageUrlApp": null,
  "optionEnableCompetitions": false,
  "optionCheckMemberLevelPeriodacally": false,
  "optionSetMembershipAsPersistent": false,
  "useCustomCss": false,
  "optionAutoApproveNewRewards": false,
  "optionAutoDenyNewRewards": false,
  "optionPartnerControlsHotOffers": false,
  "optionPartnerControlsFeatured": false,
  "isUsingPointsSystem": true,
  "optionSyncWithSendgrid": false,
  "optionCaptureImpressions": false,
  "aiSearchRecommendationMinScore": 0.5,
  "aiSearchClicksMinScore": 0.5,
  "optionReplaceDomainsForCountry": false,
  "optionAllowContactUsForm": false,
  "optionHideNewOffersLane": false,
  "optionsDelayedImageLoading": false,
  "keepInBrowser": false,
  "optionsUseReCaptcha": false,
  "blackHawkNewWindow": false,
  "blackHawkSendCustomerDetails": false,
  "getMorePointsText": null,
  "unlockText": null,
  "unlockConfirmationText": null,
  "translationApiKey": null,
  "brandingCategoryMenuBackgroundColour": null,
  "brandingCategoryMenuForegroundColour": null,
  "accountsSurveyresults": [],
  "accountsUsers": [],
  "accountsUsersurveys": [],
  "notificationNotifications": [],
  "orgUnits": [],
  "paymentPayments": [],
  "rewardBrands": [],
  "rewardCarltonstorefronts": [],
  "rewardPartnercategories": [],
  "rewardPartnercategoryrewardsstandings": [],
  "rewardPartnerfaqs": [],
  "rewardPartnergiftcardauthications": [],
  "rewardRewards": [],
  "saml2SpIdentityprovider": [],
  "rewardPartnerOAuthClient": null,
  "rewardCountry": null,
  "pointsApiUrl": null,
  "partnerLandingPageUrl": null,
  "useContextSenstiveSearch": false,
  "contactUsHeaderText": null,
  "contactUsInstructions": null,
  "contactUsCta": null,
  "contactUsSuccessMessage": null,
  "requestABrandHeaderText": null,
  "requestABrandInstructions": null,
  "requestABrandCta": null,
  "requestABrandSuccessMessage": null,
  "requestABrandLinkText": null,
  "contactUsLinkText": null,
  "maintenceMode": false,
  "maintenceStartTime": "2025-01-01T00:00:00Z",
  "optionShowMyCompetitionsSwimLane": false,
  "optionShowMyCompetitionsSwimLaneText": null,
  "isAiGroupBrandsAsJumbo": false,
  "optionShowHeroPauseButton": false,
  "optionHeroSlideTimeMs": 1,
  "optionNewBadgeDays": 1,
  "xeroContactId": null,
  "paymentOverdueDate": "2025-01-01T00:00:00Z",
  "paymentOverDueClosureDays": 1,
  "paymentOverDueClosureDate": "2025-01-01T00:00:00Z",
  "verificationEmailText": null,
  "stackHolderUserId": null,
  "stackHolderUser": null,
  "becameInactiveAt": "2025-01-01T00:00:00Z",
  "inactiveReminder1SentAt": "2025-01-01T00:00:00Z",
  "inactiveReminder2SentAt": "2025-01-01T00:00:00Z",
  "inactiveReminder3SentAt": "2025-01-01T00:00:00Z",
  "hubAllowCompetitions": false,
  "hubAllowPoints": false,
  "hubAllowChallenges": false,
  "hubAllowBadges": false,
  "hubAllowRedeemedPoints": false,
  "hubAllowReferAFriend": false,
  "hubAllowWearables": false,
  "hubPanelOrder": null,
  "hubTileBackGroundColor": null,
  "hubTileForeGroundColor": null,
  "hubButtonBackGroundColor": null,
  "hubButtonForeGroundColor": null,
  "showFavouritesText": false,
  "favouritesText": null,
  "favouritesIconUrl": null,
  "consolidatePointSpends": false
}
```

### Get Partner Flags

Retrieves the feature flags switched on for a partner. A flag that is listed is enabled; a flag that is not listed is off. Use them to decide which menus, screens and widgets to show.

**URL**: `/api/Partner/{partnerId}/flags`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of flag objects (empty array if none are enabled)

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Record ID |
| `flag` | integer | The flag, as a number (see the table below) |
| `partner` | object | Always `null` |

**Flag values**:

| Value | Name | Meaning |
|-------|------|---------|
| 0 | EARNPOINTS | Show Earn Points menus and screens |
| 1 | DASHBOARD | Show Dashboard menus and screens |
| 2 | LEADERBOARDS | Show Leader Boards menus and screens |
| 3 | ACTIVITYSTREAKS | Show Activity Streaks menus and screens |
| 4 | CONNECTDEVICES | Show Connected Devices menus and screens |
| 5 | DASHBOARD_POINSTHISTORY | Show Points History on the dashboard |
| 6 | DASHBOARD_POINTSBYACTIVITY | Show Points by Activity graph on the dashboard |
| 7 | DASHBOARD_POINTSBYMONTH | Show Points per month graph on the dashboard |
| 8 | COMPETITIONS | Show Competitions menus and screens |
| 9 | COMPETITIONS_ENTERED | Show Competitions entered tile on the dashboard |
| 10 | COMPETITIONS_AVAILABLE | Show competitions available for the partner on the competitions page |
| 11 | DASHBOARD_MEMBERLEVELUPGRADE | Show member level upgrade on the dashboard |
| 12 | DASHBOARD_REWARDSUNLOCKED | Show rewards unlocked on the dashboard |
| 13 | DASHBOARD_TOTALPOINTS | Show Total Points on the dashboard |
| 14 | YOURPOINTS | Show Your Points menus and screens |
| 15 | YOURPOINTS_REWARDUNLOCKS | Show reward unlocks history on the Your Points page |
| 16 | YOURPOINTS_COMPARETOOTHERS | Show compare stats to others on the Your Points page |
| 17 | YOURPOINTS_POINTSHISTORY | Show points history on the Your Points page |
| 18 | YOURPOINTS_POINTBAR | Show points bar chart on the Your Points page |
| 19 | YOURPOINTS_POINTSLINE | Show points line chart on the Your Points page |
| 20 | YOURPOINTS_EXTRADETAILS | Show extra information in the points history on the Your Points page |
| 21 | FAQS | Show FAQs menus and screens |
| 22 | LEADERBOARD_FRIEND_CHALLENGE | Show Friends leader boards widget |
| 23 | LEADERBOARD_SHOW_SOCIAL_SHARING | Show social sharing links and icons in leader board challenges |
| 24 | DASHBOARD_SHOW_POINTHISTORY_SHOWALL | Show the "see all" link for the points history on the dashboard |
| 25 | DASHBOARD_SHOW_ANALYTICS_SHOWALL | Show the "see all" link for the active challenges on the dashboard |
| 26 | DASHBOARD_SHOW_ACTIVECHALLENGES_SHOWALL | Show the "see all" link for the analytics on the dashboard |
| 27 | YOURPOINTS_ACTIVITY_CHART | Show the detailed activity chart (distance, steps, heart rate and so on) |
| 28 | NONE | Used for the rewards platform |
| 29 | TIME_BASED_STREAKS | Show time based streaks |
| 30 | COMPARISON_CHART | Show a chart comparing your points against others over various time spans |
| 31 | POINTS_BUBBLE_IN_WHITELABEL | Show the points bubble in the top right of the white label header |
| 32 | POINTS_BUBBLE_IN_WHITELABEL_CLICKABLE | The points bubble in the white label header links through to the points system |
| 33 | HIDE_BOTTOM_BAR_IN_MOBILE_MODE | In mobile mode, hide the bottom navigation bar (shown by default) |

**Example Request**:
```http
GET /api/Partner/{partnerId}/flags HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  { "id": 1, "partner": null, "flag": 0 },
  { "id": 2, "partner": null, "flag": 1 },
  { "id": 3, "partner": null, "flag": 21 }
]
```

### Update User Notifications

Records that a member has seen and/or dismissed the partner's notifications. **This applies to every notification the partner has** (not only the currently active ones). Use [Update Specific User Notification](#update-specific-user-notification) to change just one.

**URL**: `/api/Partner/{partnerId}/notifications/user/{userId}`

**Method**: `PUT`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `userId` | integer (int64) | Yes | The member's ID | Whole number. The member must exist. |

**Request Body** (`Content-Type: application/json`):

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `hasBeenSeen` | boolean | Yes | The member has seen the notification | If omitted it is treated as `false`. |
| `seenOn` | string (date-time) | No | When it was seen | ISO 8601, for example `2025-03-20T15:30:00Z`. |
| `hasBeenDismised` | boolean | Yes | The member dismissed the notification | Spelled exactly like this. If omitted it is treated as `false`. |
| `hasBeenDismisedOn` | string (date-time) | No | When it was dismissed | ISO 8601. |

**Behaviour**:
- For each notification of the partner, if the member has no record yet, one is created with the values you sent.
- If the member already has a record that is **not dismissed**, it is overwritten with the values you sent.
- A record that has already been dismissed is never changed again (dismissing is permanent).

**Success Response**:
- **Code**: 200 OK
- **Content**: A single JSON number, the count of records created or changed (`0` if nothing needed changing).

**Example Request**:
```http
PUT /api/Partner/{partnerId}/notifications/user/{userId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "hasBeenSeen": true,
  "seenOn": "2025-03-20T15:30:00Z",
  "hasBeenDismised": true,
  "hasBeenDismisedOn": "2025-03-20T15:31:00Z"
}
```

**Example Response**:
```json
3
```

### Update Specific User Notification

Records that a member has seen and/or dismissed **one** notification.

**URL**: `/api/Partner/{partnerId}/notifications/{id}/user/{userId}`

**Method**: `PUT`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |
| `id` | integer (int64) | Yes | The notification ID (the `id` from [Get Active Partner Notifications For User](#get-active-partner-notifications-for-user)) | Must be a notification of this partner. |
| `userId` | integer (int64) | Yes | The member's ID | Whole number. The member must exist. |

**Request Body**: same fields and rules as [Update User Notifications](#update-user-notifications).

**Behaviour**: the same create / overwrite / never-change-once-dismissed rules, applied to this one notification.

**Success Response**:
- **Code**: 200 OK
- **Content**: A single JSON number, the count of records created or changed.

**Example Request**:
```http
PUT /api/Partner/{partnerId}/notifications/{id}/user/{userId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "hasBeenSeen": true,
  "seenOn": "2025-03-20T15:30:00Z",
  "hasBeenDismised": false
}
```

**Example Response**:
```json
1
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | The call worked. Lookups for an unknown `partnerId` return an empty array (or empty body for Get Partner By Slug with an unknown slug) | See each endpoint |
| 400 Bad Request | A path value is not a whole number, or the request body is missing or not valid JSON | Standard problem-details JSON listing the field at fault |
| 401 Unauthorized | Token missing, malformed or expired (not applicable to Get Partner By Slug) | Empty |
| 500 Internal Server Error | Unexpected error, for example the member or notification in the URL does not exist when you call one of the PUT endpoints | Error response |

## Common mistakes / tips

- **Expecting the flags as an object of true/false values.** The flags endpoint returns an array of the flags that are on, each as a number. Translate with the table above and treat missing flags as off.
- **Expecting a 404 from Get Partner By Slug.** An unknown slug returns `200` with an empty body.
- **Sending the dismiss to the wrong endpoint.** `PUT .../notifications/user/{userId}` affects every notification of the partner. To dismiss one banner, use `PUT .../notifications/{id}/user/{userId}`.
- **Trying to un-dismiss.** Once a member's record is dismissed it cannot be changed through the API.
- **Misspelling `hasBeenDismised`.** The property is spelled `hasBeenDismised` (and `hasBeenDismisedOn`) exactly. A misspelt name is silently ignored and treated as `false`.
- **Calling Get Partner By Slug for branding.** Use [Branding End Points](BrandingController-API-Documentation) for colours, logos and menus.
- **Using PUT bodies from other pages.** Notification updates only accept the four fields above; fields such as `isRead` or `enableEmailNotifications` do not exist.
