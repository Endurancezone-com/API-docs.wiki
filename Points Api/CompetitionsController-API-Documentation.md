# Competitions API Documentation

## What this does / when to use it

A **competition** is a prize draw or game that a partner runs for its users: a Wheel of Fortune, scratch card, form-based entry and similar. The Competitions API lets your app:

- list the competitions that are running and show their branding, prizes and entry fields;
- enter a user into a competition and record the prize they won;
- collect extra details (for example delivery details) from a winner and hand out one-time prize codes;
- let users spend points to play, and show a user their entries and statistics.

The competitions themselves (prizes, odds, artwork, dates) are configured for you by EZ Loyalty. Your integration reads them, records entries and results, and collects the winner's details.

**Important:** the API records the prize you tell it the user won (`prizeId` on the entry call). It does not draw the winner. Your game or screen decides the outcome.

## Table of Contents

- [Authentication](#authentication)
- [Identifying users and common behaviour](#identifying-users-and-common-behaviour)
- [Endpoints](#endpoints)
  - [Calculate Points](#calculate-points)
  - [Enter Competitions](#enter-competitions)
  - [Enter Competitions with Details (Preload)](#enter-competitions-with-details-preload)
  - [Get Competition Details](#get-competition-details)
  - [Get Active Competitions](#get-active-competitions)
  - [Get Active Wheel of Fortune Competitions](#get-active-wheel-of-fortune-competitions)
  - [Get Active Game Competitions for a User](#get-active-game-competitions-for-a-user)
  - [Get User's Competitions](#get-users-competitions)
  - [Update Code Usage](#update-code-usage)
  - [Get One-Time Use Codes](#get-one-time-use-codes)
  - [Update Entry Details](#update-entry-details)
  - [Update Prizes Left](#update-prizes-left)
  - [Get Competition Opt-Ins](#get-competition-opt-ins)
  - [Spend Points on Competition](#spend-points-on-competition)
  - [Get Competition Statistics](#get-competition-statistics)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)
- [Models](#models)
  - [CompetitionEnterRequest](#competitionenterrequest)
  - [EnterCompetitionResponse](#entercompetitionresponse)
  - [PartnerCompetitions](#partnercompetitions)
  - [PartnerCompetitionsEntryList](#partnercompetitionsentrylist)
  - [PartnerCompetitionsDataEntryFieldValues](#partnercompetitionsdataentryfieldvalues)
  - [Enumerations](#enumerations)

## Authentication

All endpoints require a JWT Bearer token **except** [Get Competition Details](#get-competition-details), which does not require one. Exchange your API key for a token as described in [Authorization](Authentication-API-Documentation). Tokens last 5 minutes; request a new one when you receive `401 Unauthorized` (empty body).

```
Authorization: Bearer {your_jwt_token}
```

## Identifying users and common behaviour

- JSON property names are camelCase. Dates are ISO 8601 UTC. Enumerations are returned as numbers (see [Enumerations](#enumerations)).
- A `userId` can be the user's numeric id or the user's long unique id (an id of more than 17 digits is treated as the unique id). If no user matches, the id is treated as `0`. [Get One-Time Use Codes](#get-one-time-use-codes) uses `userId` exactly as supplied, so send the numeric user id there.
- Always use your own `partnerId`.
- Properties that are not loaded for a call, or have no value, are returned as `null`. Empty results are returned as `[]`. Every property is shown in the examples below.
- Several endpoints return a bare number or string rather than an object. These are noted per endpoint.

## Endpoints

### Calculate Points

Awards points to the winners of competitions that have finished, according to each competition's win levels (points for 1st place, 2nd place and so on).

**URL**: `/api/Competitions/Partner/{partnerId}/CalculatePoints`

**Method**: `PUT`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | |

**Behaviour**: for every entry in a finished competition (end date in the past) that is marked as a winner, and whose competition has win levels, one points award is created for the user. The points are the `pointsForPlace` of the win level whose `place` equals the entry's `placed`; if there is no matching level the award is `0`. **The entries are not flagged as paid**, so calling this endpoint again awards the same points again. Call it once per finished competition.

**Success Response**:
- **Code**: 200 OK
- **Content**: empty body

**Example Request**:
```http
PUT /api/Competitions/Partner/123/CalculatePoints HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**: empty body (`200 OK`, `Content-Length: 0`).

### Enter Competitions

Enters a user into a competition and records the prize they won, if any.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | |
| userId | long | Yes | The ID of the user | |

**Query Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| ids | boolean | No | Choose the response shape | `false` (default): the response is a bare number. `true`: the response is an [EnterCompetitionResponse](#entercompetitionresponse) object |

**Request Body**: [CompetitionEnterRequest](#competitionenterrequest).

**Behaviour**:

- The competition is found by `competitionId`.
- A user's first entry to a competition is always accepted. Further entries are accepted while the user has fewer entries than the competition's `numberOfEntriesAllowed`, or when the competition's `hoursBeforeUserCanWinAgain` rule allows another go.
- If `prizeId` is sent and that prize is a winning prize, the entry is recorded as a win. For prizes of the generic type, `numberOfPrizeLeft` is reduced by one. If the prize is set up to send an email, the winner is emailed.
- If the competition has `pointsForEntering` above `0`, that many points are awarded to the user. `pointCostForEntering` is **not** charged here; use [Spend Points on Competition](#spend-points-on-competition) for that.

**Result codes** (the number returned with `ids=false`, or `numberOfEntries` with `ids=true`):

| Value | Meaning |
|-------|---------|
| `0` or more | The entry was accepted. The number is the competition's entry count |
| `-1` | The competition was not found |
| `-2` | The user has already used more entries than allowed |
| `-3` | The user has used all the entries allowed (no further entry accepted) |

These are returned with HTTP `200`. Always check the value.

**Example Request**:
```http
POST /api/Competitions/Partner/123/user/456?ids=true HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "competitionId": 789,
  "prizeId": 101
}
```

**Example Response** (`ids=true`):
```json
{
  "entryId": 12345,
  "numberOfEntries": 1,
  "userId": null
}
```

**Example Response** (`ids=false`):
```json
1
```

With `ids=true` the `userId` field is `null` on this endpoint; it is only filled by [Enter Competitions with Details (Preload)](#enter-competitions-with-details-preload).

### Enter Competitions with Details (Preload)

As [Enter Competitions](#enter-competitions), but the entry can also carry the entrant's form details and opt-in answers, and can create the user from their email address for competitions that allow anonymous entry.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/preload`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL and Query Parameters**: as [Enter Competitions](#enter-competitions) (`partnerId`, `userId`, optional `ids`).

**Request Body**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| competitionId | long | Yes | The competition to enter | |
| prizeId | long | No | The prize won | As for [Enter Competitions](#enter-competitions) |
| dataEntry | array | No | Answers to the competition's form fields | Each item: `dataEntryFields` (object with the field `id`, and `fieldType` and `fieldSlug` for email/first name/last name handling) and `value` (string). See [PartnerCompetitionsDataEntryFieldValues](#partnercompetitionsdataentryfieldvalues). Items without `dataEntryFields`, or with a field id that does not exist, cause an error |
| extraOptIns | array | No | The user's answers to the competition's opt-in questions | Each item: `id` (the opt-in id from [Get Competition Opt-Ins](#get-competition-opt-ins)) and `defaultOptIn` (`true` if the user ticked it) |

**Behaviour** (in addition to the above):

- Mandatory opt-ins are checked against what is stored for the competition, not against what you send. An opt-in of type "must be ticked" that is not ticked (or "must be unticked" that is ticked, or not sent) refuses the entry with result `-4`. An opt-in you do not send counts as unticked.
- If the competition allows anonymous users, collects data before the spin or on a form, and `dataEntry` contains an email-type field, the user is created from that email address (first and last name come from fields whose slug is `firstname` and `lastname`, otherwise from the part of the email before the `@`), and the entry is made for that user. The user's key is returned in `userId`.
- For form-based competitions, `userId` in the response is the key of the user who entered.
- The submitted form values and opt-in answers are stored against the entry. Submitting again replaces them.

Result codes are those of [Enter Competitions](#enter-competitions) plus:

| Value | Meaning |
|-------|---------|
| `-4` | A mandatory opt-in was not answered as required |

**Example Request**:
```http
POST /api/Competitions/Partner/123/user/456/preload?ids=true HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

{
  "competitionId": 789,
  "prizeId": 101,
  "dataEntry": [
    { "dataEntryFields": { "id": 201, "fieldType": 3, "fieldSlug": "email" }, "value": "user@example.com" }
  ],
  "extraOptIns": [
    { "id": 1, "defaultOptIn": true }
  ]
}
```

**Example Response** (`ids=true`):
```json
{
  "entryId": 12345,
  "numberOfEntries": 1,
  "userId": "{userKey}"
}
```

With `ids=false` the response is a bare number (the result code).

### Get Competition Details

Gets one competition with its branding, prizes, form fields and the given user's entries and codes. **No authentication is required for this endpoint.**

**URL**: `/api/Competitions/Partner/{partnerId}/id/{id}/user/{userId}`

**Method**: `GET`

**Auth required**: No

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | The competition must belong to this partner |
| id | long | Yes | The ID of the competition | |
| userId | long | Yes | The ID of the user | Only this user's entries and one-time codes are included |

**Behaviour**: `prizes` are sorted by `order`. For winning prizes that cannot currently be won (see `timeAfterWinUnitWinAgain`), `numberOfPrizeLeft` is shown as `0`. `branding` is always present (defaults if none is stored). If the competition is not found, an empty competition object is returned (`id` `0`, defaults everywhere) with `200 OK`.

**Success Response**:
- **Code**: 200 OK
- **Content**: [PartnerCompetitions](#partnercompetitions) object

**Example Request**:
```http
GET /api/Competitions/Partner/123/id/789/user/456 HTTP/1.1
Host: your-api-domain.com
```

**Example Response**:
```json
{
  "activityType": null,
  "anonymousUsers": false,
  "collectDataEntryData": true,
  "collectDataEntryLocation": 0,
  "demoMode": false,
  "description": "Spin the wheel for a chance to win",
  "endDate": "2026-08-31T23:59:59Z",
  "heroBannerImageUrl": null,
  "heroBannerImageUrlFileName": null,
  "heroBannerImageUrlImageId": null,
  "id": 789,
  "imageToUseInsteadOfRewardImageUrl": null,
  "imageToUseInsteadOfRewardImageUrlFileName": null,
  "imageToUseInsteadOfRewardImageUrlImageId": null,
  "loseDescription": "Better luck next time",
  "name": "Summer Spin",
  "numberOfEntriesAllowed": 1,
  "onlyCollectDataEntryWhereAnonoymous": false,
  "pointCostForEntering": 0,
  "pointsForEntering": 5,
  "reward": {
    "id": 456,
    "rewardLevelPoint": null,
    "title": "Free T-Shirt",
    "brandImage": null,
    "imageUrl": null,
    "rewardImageUrl": "https://example.com/reward.jpg",
    "brandName": "Example Brand"
  },
  "rulesDescription": "Rules text",
  "rulesName": "Rules",
  "showImages": false,
  "showInCompetitionSwimLane": false,
  "showInHeroBanner": false,
  "startDate": "2026-06-01T00:00:00Z",
  "termsDescription": "Terms text",
  "termsName": "Terms",
  "termsOfUseDescription": null,
  "termsOfUseName": null,
  "type": 2,
  "useWinLevels": false,
  "winDescription": "You won!",
  "hoursBeforeUserCanWinAgain": 0,
  "playSounds": false,
  "miniumMemberLevel": "Basic",
  "memberLevelRules": 0,
  "formBasedComfirmationType": 0,
  "autoRedirectTimMs": 0,
  "formsRedirectUrl": null,
  "isAnonymousPartner": false,
  "showAsOnePanel": false,
  "hideFormIcons": false,
  "formBasedCtaImageUrl": null,
  "formBasedCtaImageUrlFileName": null,
  "formBasedCtaImageUrlImageId": null,
  "status": 1,
  "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
  "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
  "branding": {
    "backGroundColour": "#333333",
    "pointerImageUrl": null,
    "pointerImageUrlFileName": null,
    "pointerImageUrlImageId": null,
    "backGroundFileName": null,
    "backGroundImageId": null,
    "backGroundImageUrl": null,
    "brandFontFamily": "Bilo",
    "brandFontSize": 20,
    "brandFontStyle": "normal",
    "brandFontWeight": "bold",
    "brandTextColour": "#FFFFFF",
    "centreImageUrl": null,
    "prizeToBrandGap": 50,
    "centreImageUrlFileName": null,
    "centreImageUrlImageId": null,
    "claimPrizeBackGroundColour": null,
    "claimPrizeTextColour": null,
    "claimPrizeTextStyle": 0,
    "claimYourPrizeScreenBackgroundColour": "#000000",
    "claimYourPrizeScreenColour": "#FFFFFF",
    "claimYourPrizeScreenTextStyle": 0,
    "fontFamily": "Bilo",
    "fontSize": 20,
    "fontStyle": "normal",
    "fontWeight": "bold",
    "id": 1,
    "innerBorderColor": "#30261a",
    "innerBorderWidth": 2,
    "innerRadius": 10,
    "outerBorderColor": "#eeeeee",
    "outerBorderWidth": 10,
    "pointerColour": "#FFFFFF",
    "pointerHeight": 67,
    "pointerPosition": 0,
    "pointerWidth": 50,
    "radiusLineColor": "#eeeeee",
    "radiusLineWidth": 3,
    "rulesBackGroundColour": "#FFFFFF",
    "rulesBackGroundColourTransparent": false,
    "rulesHeaderBackGroundColour": "#FFFFFF",
    "rulesHeaderBackGroundColourTransparent": false,
    "rulesHeaderTextColour": "#000000",
    "rulesHeaderTextStyle": 0,
    "rulesTextColour": "#000000",
    "rulesTextStyle": 0,
    "scatchCardBackgroundColour": "#000000",
    "scatchCardBackGroundColourTransparent": false,
    "scatchCardHeaderBackgroundColour": "#000000",
    "scatchCardHeaderBackGroundColourTransparent": false,
    "scatchCardHeaderTextColour": "#FFFFFF",
    "scatchCardHeaderTextStyle": 0,
    "scatchCardTextColour": "#FFFFFF",
    "scatchCardTextStyle": 0,
    "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
    "scratchCardLayout": "Grid",
    "scratchSurfaceColour": "#C0C0C0",
    "scratchSurfacePatternColour": "#BBBBBB",
    "scratchSurfaceShowPattern": true,
    "scratchBrushSize": 40,
    "scratchRevealThreshold": 40,
    "scratchCardMaxWidth": 600,
    "scratchTileGap": 12,
    "scratchTileCornerRadius": 8,
    "scratchSingleCardAspectRatio": 1.5,
    "scratchKickerText": "Scratch and win",
    "scratchFootnoteText": "",
    "scratchRevealLinkText": "Tap to reveal instead",
    "scratchCoverTextColour": "#FFFFFF",
    "scratchCoverImageUrl": null,
    "scratchShowDefaultImage": true,
    "scratchShowTitle": true,
    "ballDropBoardImageUrl": null,
    "ballDropBoardGradientColour": null,
    "clawBackgroundImageUrl": null,
    "clawBackgroundGradientColour": null,
    "clawLossBallColour": null,
    "giftBoxStyle": "Gift",
    "giftBoxBackgroundColour": null,
    "giftBoxBackgroundGradientColour": null,
    "giftBoxBackgroundImageUrl": null,
    "giftBoxWinColour": null,
    "giftBoxLoseColour": null,
    "scratchHandColour": "#FFFFFF",
    "scratchBackgroundGradientColour": null,
    "scratchCoverImageSize": 100,
    "scratchCoverImageX": 50,
    "scratchCoverImageY": 50,
    "scratchCoverImageSizeDesktop": 100,
    "scratchCoverImageXDesktop": 50,
    "scratchCoverImageYDesktop": 50,
    "scratchKickerXDesktop": 50,
    "scratchKickerYDesktop": 20,
    "scratchTitleXDesktop": 50,
    "scratchTitleYDesktop": 38,
    "scratchInstructionsXDesktop": 50,
    "scratchInstructionsYDesktop": 62,
    "scratchFootnoteXDesktop": 50,
    "scratchFootnoteYDesktop": 84,
    "scratchKickerX": 50,
    "scratchKickerY": 20,
    "scratchTitleX": 50,
    "scratchTitleY": 38,
    "scratchInstructionsX": 50,
    "scratchInstructionsY": 62,
    "scratchFootnoteX": 50,
    "scratchFootnoteY": 84,
    "scratchCoverImageUrlFileName": null,
    "scratchCoverImageUrlImageId": null,
    "spinButtonBackGroundColour": "#000000",
    "spinButtonCta": "SPIN",
    "spinButtonTextColour": "#FFFFFF",
    "spinButtonTextStyle": 0,
    "spinDuration": 0.5,
    "spinningText": "GOOD LUCK",
    "termsBackGroundColour": "#FFFFFF",
    "termsBackGroundColourTransparent": false,
    "termsHeaderBackGroundColour": "#FFFFFF",
    "termsHeaderBackGroundColourTransparent": false,
    "termsHeaderTextColour": "#000000",
    "termsHeaderTextStyle": 0,
    "termsOfUsageBackGroundColour": "#FFFFFF",
    "termsOfUsageBackGroundColourTransparent": false,
    "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
    "termsOfUsageHeaderBackGroundColourTransparent": false,
    "termsOfUsageHeaderTextColour": "#000000",
    "termsOfUsageHeaderTextStyle": 0,
    "termsOfUsageTextColour": "#000000",
    "termsOfUsageTextStyle": 0,
    "termsTextColour": "#000000",
    "termsTextStyle": 0,
    "textColour": "#FFFFFF",
    "textDistance": 55,
    "tooManyEntriesBackGroundColour": "#FFFFFF",
    "tooManyEntriesTextColour": "#000000",
    "tooManyEntriesTextStyle": 0,
    "whiteLabelTileBackGroundColour": "#333333",
    "whiteLabelTileTextColour": "#FFFFFF",
    "whileLabelTileHeight": null,
    "whileLabelTileWidth": null,
    "whileLabelTileBorderRounding": 0,
    "whileLabelTileTextPositionLeft": null,
    "whileLabelTileTextPositionTop": null,
    "whileLabelTileTextPositionBottom": null,
    "whileLabelTileTextPositionRight": null,
    "whileLabelTileShowText": true,
    "mobileBackGroundImageUrl": null,
    "showPegs": false,
    "pegsUseSegmentColours": true,
    "pegSize": 0,
    "clawReadyText": "READY?",
    "clawReadyColour": "",
    "clawReadySize": 0,
    "clawCountdownColour": "",
    "clawCountdownSize": 0,
    "clawCountdownText": "Get ready, the claw is about to drop!",
    "clawCountdownTextColour": "",
    "clawCountdownTextSize": 0,
    "clawGetReadyText": "Get ready\u2026",
    "clawSteerText": "Dropping\u2026",
    "clawGotOneText": "Got one!",
    "clawSlipText": "Oh no!",
    "clawStatusColour": "",
    "clawStatusSize": 0,
    "clawInstructions": "",
    "clawInstructionsColour": "",
    "clawInstructionsSize": 0,
    "clawSoCloseText": "SO CLOSE!",
    "clawSoCloseColour": "",
    "clawSoCloseSize": 0,
    "clawWinLabel": "WIN",
    "clawWinLabelColour": "",
    "clawLossLabel": "LOSS",
    "clawLossLabelColour": "",
    "clawBallLabelSize": 0,
    "clawPrizeLabel": "PRIZE",
    "clawPrizeLabelColour": "",
    "clawPrizeLabelSize": 0,
    "clawSlipChance": 50,
    "giftBoxCount": 6,
    "giftBoxColours": "",
    "giftBoxRibbonColour": "",
    "giftBoxInstructions": "",
    "giftBoxInstructionsColour": "",
    "giftBoxInstructionsSize": 0,
    "giftBoxOpeningText": "Opening\u2026",
    "giftBoxOpenedText": "Here it is!",
    "whackCharacter": "Mole",
    "whackTargetCount": 5,
    "whackTimeSeconds": 10,
    "skyCatchTargetPoints": 15,
    "skyCatchTimeSeconds": 30,
    "skyCatchSpeed": 3,
    "skyCatchItems": "",
    "skyCatchTheme": "",
    "froggerTargetCrossings": 3,
    "froggerTimeSeconds": 45,
    "froggerSpeed": 3,
    "hideCupCups": 3,
    "hideCupShuffles": 7,
    "hideCupSpeed": 3,
    "usePegGradient": false,
    "leftPanelBackGroundColourTransparent": true,
    "leftPanelBackGroundColourOpacity": 0.5,
    "leftPanelBackGroundColour": "#000000",
    "leftPanelTextColour": "#FFFFFF",
    "rightPanelBackGroundColourTransparent": true,
    "rightPanelBackGroundColourOpacity": 0.8,
    "rightPanelBackGroundColour": "#000000",
    "rightPanelTextColour": "#FFFFFF",
    "mobileBackGroundImageUrlFileName": null,
    "mobileBackGroundImageUrlImageId": null,
    "partnerCompetitions": null
  },
  "countries": [
    {
      "id": 1,
      "partnerCompetitions": null,
      "countryCode": "GB",
      "countryName": "United Kingdom"
    }
  ],
  "dataEntryFields": [
    {
      "fieldLabel": "Email",
      "fieldSlug": "email",
      "fieldType": 3,
      "id": 201,
      "information": null,
      "isMandatory": true,
      "order": 1,
      "toolTip": null,
      "width": 12,
      "partnerCompetitions": null,
      "dropDownItems": [
        {
          "id": 1,
          "competitionsDataEntryFields": null,
          "itemValue": "Option 1",
          "order": 1
        }
      ]
    }
  ],
  "linkedCompetitions": null,
  "masterPartnerCompetitions": null,
  "entries": [
    {
      "dataEntryValues": null,
      "extraOptInValues": null,
      "dateEntered": "2026-03-10T15:30:45Z",
      "emailNotificationToAdminSent": false,
      "emailNotificationToWinnerSent": false,
      "entryDetailsJson": null,
      "elasticIndexed": false,
      "id": 12345,
      "isWinner": true,
      "partnerCompetitions": null,
      "placed": 0,
      "pointsCalculatedForEntry": false,
      "pointsCalculatedForWin": false,
      "prizes": {
        "about": "Premium fitness watch",
        "pegColours": null,
        "backGroundColour": "#FFFFFF",
        "brandImage": "https://example.com/brand.png",
        "brandImageFileName": null,
        "brandImageImageId": null,
        "brandName": "Example Brand",
        "sendEmail": false,
        "emailSubject": null,
        "emailText": null,
        "emailFromAddress": null,
        "emailFromName": null,
        "claimPrizeExtraText": null,
        "claimPrizeButtonCta": "Claim Your Prize",
        "clickThroughLink": null,
        "clickThroughLinkOpenInNewWindow": true,
        "goStraightToWinnersPage": false,
        "discountCode": null,
        "discountText": null,
        "qrCode": null,
        "qrCodeFileName": null,
        "qrCodeImageId": null,
        "foreGroundColour": "#000000",
        "id": 101,
        "infoText": "Congratulations!",
        "isWinner": true,
        "lastWinDateStamp": null,
        "numberOfPrizeLeft": 4,
        "numberOfPrizesAvailable": 5,
        "order": 1,
        "prizeName": "First Prize",
        "terms": "Prize terms apply",
        "timeAfterWinUnitWinAgain": 0,
        "type": 2,
        "winChance": 0.1,
        "contiuneToSiteCTA": null,
        "oneTimeCodes": null,
        "partnerCompetitions": null,
        "currentlyCanWin": true
      },
      "user": null,
      "hasClaimedCode": false
    }
  ],
  "partner": null,
  "prizes": [
    {
      "about": "Premium fitness watch",
      "pegColours": null,
      "backGroundColour": "#FFFFFF",
      "brandImage": "https://example.com/brand.png",
      "brandImageFileName": null,
      "brandImageImageId": null,
      "brandName": "Example Brand",
      "sendEmail": false,
      "emailSubject": null,
      "emailText": null,
      "emailFromAddress": null,
      "emailFromName": null,
      "claimPrizeExtraText": null,
      "claimPrizeButtonCta": "Claim Your Prize",
      "clickThroughLink": null,
      "clickThroughLinkOpenInNewWindow": true,
      "goStraightToWinnersPage": false,
      "discountCode": null,
      "discountText": null,
      "qrCode": null,
      "qrCodeFileName": null,
      "qrCodeImageId": null,
      "foreGroundColour": "#000000",
      "id": 101,
      "infoText": "Congratulations!",
      "isWinner": true,
      "lastWinDateStamp": null,
      "numberOfPrizeLeft": 4,
      "numberOfPrizesAvailable": 5,
      "order": 1,
      "prizeName": "First Prize",
      "terms": "Prize terms apply",
      "timeAfterWinUnitWinAgain": 0,
      "type": 2,
      "winChance": 0.1,
      "contiuneToSiteCTA": null,
      "oneTimeCodes": [
        {
          "code": "ABC123XYZ",
          "creationDate": "2026-01-15T09:30:00Z",
          "dateUsed": null,
          "id": 1,
          "prize": null,
          "status": "Available",
          "user": null
        }
      ],
      "partnerCompetitions": null,
      "currentlyCanWin": true
    }
  ],
  "swimLaneInnerLocations": null,
  "swimLaneLocations": null,
  "winLevels": [
    {
      "id": 1,
      "place": 1,
      "pointsForPlace": 500,
      "partnerCompetitions": null
    }
  ],
  "sounds": {
    "id": 1,
    "partnerCompetitions": null,
    "clickSoundUrl": null,
    "clickSoundUrlFileName": null,
    "clickSoundUrlFileId": null,
    "winnerSoundUrl": null,
    "winnerSoundUrlFileName": null,
    "winnerSoundUrlFileId": null
  },
  "extraOptIns": null,
  "orgUnits": null
}
```

### Get Active Competitions

Gets the competitions that are running now for a partner.

**URL**: `/api/Competitions/Partner/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long).

**Behaviour**: competitions whose start date has passed (or is empty) and whose end date has not passed (or is empty). Both draft and live competitions are returned. `entries` lists the entries of all users.

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [PartnerCompetitions](#partnercompetitions) objects (`[]` if none)

**Example Request**:
```http
GET /api/Competitions/Partner/123 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "anonymousUsers": false,
    "collectDataEntryData": true,
    "collectDataEntryLocation": 0,
    "demoMode": false,
    "description": "Spin the wheel for a chance to win",
    "endDate": "2026-08-31T23:59:59Z",
    "heroBannerImageUrl": null,
    "heroBannerImageUrlFileName": null,
    "heroBannerImageUrlImageId": null,
    "id": 789,
    "imageToUseInsteadOfRewardImageUrl": null,
    "imageToUseInsteadOfRewardImageUrlFileName": null,
    "imageToUseInsteadOfRewardImageUrlImageId": null,
    "loseDescription": "Better luck next time",
    "name": "Summer Spin",
    "numberOfEntriesAllowed": 1,
    "onlyCollectDataEntryWhereAnonoymous": false,
    "pointCostForEntering": 0,
    "pointsForEntering": 5,
    "reward": {
      "id": 456,
      "rewardLevelPoint": null,
      "title": "Free T-Shirt",
      "brandImage": null,
      "imageUrl": null,
      "rewardImageUrl": "https://example.com/reward.jpg",
      "brandName": "Example Brand"
    },
    "rulesDescription": "Rules text",
    "rulesName": "Rules",
    "showImages": false,
    "showInCompetitionSwimLane": false,
    "showInHeroBanner": false,
    "startDate": "2026-06-01T00:00:00Z",
    "termsDescription": "Terms text",
    "termsName": "Terms",
    "termsOfUseDescription": null,
    "termsOfUseName": null,
    "type": 2,
    "useWinLevels": false,
    "winDescription": "You won!",
    "hoursBeforeUserCanWinAgain": 0,
    "playSounds": false,
    "miniumMemberLevel": "Basic",
    "memberLevelRules": 0,
    "formBasedComfirmationType": 0,
    "autoRedirectTimMs": 0,
    "formsRedirectUrl": null,
    "isAnonymousPartner": false,
    "showAsOnePanel": false,
    "hideFormIcons": false,
    "formBasedCtaImageUrl": null,
    "formBasedCtaImageUrlFileName": null,
    "formBasedCtaImageUrlImageId": null,
    "status": 1,
    "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "branding": {
      "backGroundColour": "#333333",
      "pointerImageUrl": null,
      "pointerImageUrlFileName": null,
      "pointerImageUrlImageId": null,
      "backGroundFileName": null,
      "backGroundImageId": null,
      "backGroundImageUrl": null,
      "brandFontFamily": "Bilo",
      "brandFontSize": 20,
      "brandFontStyle": "normal",
      "brandFontWeight": "bold",
      "brandTextColour": "#FFFFFF",
      "centreImageUrl": null,
      "prizeToBrandGap": 50,
      "centreImageUrlFileName": null,
      "centreImageUrlImageId": null,
      "claimPrizeBackGroundColour": null,
      "claimPrizeTextColour": null,
      "claimPrizeTextStyle": 0,
      "claimYourPrizeScreenBackgroundColour": "#000000",
      "claimYourPrizeScreenColour": "#FFFFFF",
      "claimYourPrizeScreenTextStyle": 0,
      "fontFamily": "Bilo",
      "fontSize": 20,
      "fontStyle": "normal",
      "fontWeight": "bold",
      "id": 1,
      "innerBorderColor": "#30261a",
      "innerBorderWidth": 2,
      "innerRadius": 10,
      "outerBorderColor": "#eeeeee",
      "outerBorderWidth": 10,
      "pointerColour": "#FFFFFF",
      "pointerHeight": 67,
      "pointerPosition": 0,
      "pointerWidth": 50,
      "radiusLineColor": "#eeeeee",
      "radiusLineWidth": 3,
      "rulesBackGroundColour": "#FFFFFF",
      "rulesBackGroundColourTransparent": false,
      "rulesHeaderBackGroundColour": "#FFFFFF",
      "rulesHeaderBackGroundColourTransparent": false,
      "rulesHeaderTextColour": "#000000",
      "rulesHeaderTextStyle": 0,
      "rulesTextColour": "#000000",
      "rulesTextStyle": 0,
      "scatchCardBackgroundColour": "#000000",
      "scatchCardBackGroundColourTransparent": false,
      "scatchCardHeaderBackgroundColour": "#000000",
      "scatchCardHeaderBackGroundColourTransparent": false,
      "scatchCardHeaderTextColour": "#FFFFFF",
      "scatchCardHeaderTextStyle": 0,
      "scatchCardTextColour": "#FFFFFF",
      "scatchCardTextStyle": 0,
      "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
      "scratchCardLayout": "Grid",
      "scratchSurfaceColour": "#C0C0C0",
      "scratchSurfacePatternColour": "#BBBBBB",
      "scratchSurfaceShowPattern": true,
      "scratchBrushSize": 40,
      "scratchRevealThreshold": 40,
      "scratchCardMaxWidth": 600,
      "scratchTileGap": 12,
      "scratchTileCornerRadius": 8,
      "scratchSingleCardAspectRatio": 1.5,
      "scratchKickerText": "Scratch and win",
      "scratchFootnoteText": "",
      "scratchRevealLinkText": "Tap to reveal instead",
      "scratchCoverTextColour": "#FFFFFF",
      "scratchCoverImageUrl": null,
      "scratchShowDefaultImage": true,
      "scratchShowTitle": true,
      "ballDropBoardImageUrl": null,
      "ballDropBoardGradientColour": null,
      "clawBackgroundImageUrl": null,
      "clawBackgroundGradientColour": null,
      "clawLossBallColour": null,
      "giftBoxStyle": "Gift",
      "giftBoxBackgroundColour": null,
      "giftBoxBackgroundGradientColour": null,
      "giftBoxBackgroundImageUrl": null,
      "giftBoxWinColour": null,
      "giftBoxLoseColour": null,
      "scratchHandColour": "#FFFFFF",
      "scratchBackgroundGradientColour": null,
      "scratchCoverImageSize": 100,
      "scratchCoverImageX": 50,
      "scratchCoverImageY": 50,
      "scratchCoverImageSizeDesktop": 100,
      "scratchCoverImageXDesktop": 50,
      "scratchCoverImageYDesktop": 50,
      "scratchKickerXDesktop": 50,
      "scratchKickerYDesktop": 20,
      "scratchTitleXDesktop": 50,
      "scratchTitleYDesktop": 38,
      "scratchInstructionsXDesktop": 50,
      "scratchInstructionsYDesktop": 62,
      "scratchFootnoteXDesktop": 50,
      "scratchFootnoteYDesktop": 84,
      "scratchKickerX": 50,
      "scratchKickerY": 20,
      "scratchTitleX": 50,
      "scratchTitleY": 38,
      "scratchInstructionsX": 50,
      "scratchInstructionsY": 62,
      "scratchFootnoteX": 50,
      "scratchFootnoteY": 84,
      "scratchCoverImageUrlFileName": null,
      "scratchCoverImageUrlImageId": null,
      "spinButtonBackGroundColour": "#000000",
      "spinButtonCta": "SPIN",
      "spinButtonTextColour": "#FFFFFF",
      "spinButtonTextStyle": 0,
      "spinDuration": 0.5,
      "spinningText": "GOOD LUCK",
      "termsBackGroundColour": "#FFFFFF",
      "termsBackGroundColourTransparent": false,
      "termsHeaderBackGroundColour": "#FFFFFF",
      "termsHeaderBackGroundColourTransparent": false,
      "termsHeaderTextColour": "#000000",
      "termsHeaderTextStyle": 0,
      "termsOfUsageBackGroundColour": "#FFFFFF",
      "termsOfUsageBackGroundColourTransparent": false,
      "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
      "termsOfUsageHeaderBackGroundColourTransparent": false,
      "termsOfUsageHeaderTextColour": "#000000",
      "termsOfUsageHeaderTextStyle": 0,
      "termsOfUsageTextColour": "#000000",
      "termsOfUsageTextStyle": 0,
      "termsTextColour": "#000000",
      "termsTextStyle": 0,
      "textColour": "#FFFFFF",
      "textDistance": 55,
      "tooManyEntriesBackGroundColour": "#FFFFFF",
      "tooManyEntriesTextColour": "#000000",
      "tooManyEntriesTextStyle": 0,
      "whiteLabelTileBackGroundColour": "#333333",
      "whiteLabelTileTextColour": "#FFFFFF",
      "whileLabelTileHeight": null,
      "whileLabelTileWidth": null,
      "whileLabelTileBorderRounding": 0,
      "whileLabelTileTextPositionLeft": null,
      "whileLabelTileTextPositionTop": null,
      "whileLabelTileTextPositionBottom": null,
      "whileLabelTileTextPositionRight": null,
      "whileLabelTileShowText": true,
      "mobileBackGroundImageUrl": null,
      "showPegs": false,
      "pegsUseSegmentColours": true,
      "pegSize": 0,
      "clawReadyText": "READY?",
      "clawReadyColour": "",
      "clawReadySize": 0,
      "clawCountdownColour": "",
      "clawCountdownSize": 0,
      "clawCountdownText": "Get ready, the claw is about to drop!",
      "clawCountdownTextColour": "",
      "clawCountdownTextSize": 0,
      "clawGetReadyText": "Get ready\u2026",
      "clawSteerText": "Dropping\u2026",
      "clawGotOneText": "Got one!",
      "clawSlipText": "Oh no!",
      "clawStatusColour": "",
      "clawStatusSize": 0,
      "clawInstructions": "",
      "clawInstructionsColour": "",
      "clawInstructionsSize": 0,
      "clawSoCloseText": "SO CLOSE!",
      "clawSoCloseColour": "",
      "clawSoCloseSize": 0,
      "clawWinLabel": "WIN",
      "clawWinLabelColour": "",
      "clawLossLabel": "LOSS",
      "clawLossLabelColour": "",
      "clawBallLabelSize": 0,
      "clawPrizeLabel": "PRIZE",
      "clawPrizeLabelColour": "",
      "clawPrizeLabelSize": 0,
      "clawSlipChance": 50,
      "giftBoxCount": 6,
      "giftBoxColours": "",
      "giftBoxRibbonColour": "",
      "giftBoxInstructions": "",
      "giftBoxInstructionsColour": "",
      "giftBoxInstructionsSize": 0,
      "giftBoxOpeningText": "Opening\u2026",
      "giftBoxOpenedText": "Here it is!",
      "whackCharacter": "Mole",
      "whackTargetCount": 5,
      "whackTimeSeconds": 10,
      "skyCatchTargetPoints": 15,
      "skyCatchTimeSeconds": 30,
      "skyCatchSpeed": 3,
      "skyCatchItems": "",
      "skyCatchTheme": "",
      "froggerTargetCrossings": 3,
      "froggerTimeSeconds": 45,
      "froggerSpeed": 3,
      "hideCupCups": 3,
      "hideCupShuffles": 7,
      "hideCupSpeed": 3,
      "usePegGradient": false,
      "leftPanelBackGroundColourTransparent": true,
      "leftPanelBackGroundColourOpacity": 0.5,
      "leftPanelBackGroundColour": "#000000",
      "leftPanelTextColour": "#FFFFFF",
      "rightPanelBackGroundColourTransparent": true,
      "rightPanelBackGroundColourOpacity": 0.8,
      "rightPanelBackGroundColour": "#000000",
      "rightPanelTextColour": "#FFFFFF",
      "mobileBackGroundImageUrlFileName": null,
      "mobileBackGroundImageUrlImageId": null,
      "partnerCompetitions": null
    },
    "countries": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "countryCode": "GB",
        "countryName": "United Kingdom"
      }
    ],
    "dataEntryFields": null,
    "linkedCompetitions": null,
    "masterPartnerCompetitions": null,
    "entries": [
      {
        "dataEntryValues": null,
        "extraOptInValues": null,
        "dateEntered": "2026-03-10T15:30:45Z",
        "emailNotificationToAdminSent": false,
        "emailNotificationToWinnerSent": false,
        "entryDetailsJson": null,
        "elasticIndexed": false,
        "id": 12345,
        "isWinner": true,
        "partnerCompetitions": null,
        "placed": 0,
        "pointsCalculatedForEntry": false,
        "pointsCalculatedForWin": false,
        "prizes": {
          "about": "Premium fitness watch",
          "pegColours": null,
          "backGroundColour": "#FFFFFF",
          "brandImage": "https://example.com/brand.png",
          "brandImageFileName": null,
          "brandImageImageId": null,
          "brandName": "Example Brand",
          "sendEmail": false,
          "emailSubject": null,
          "emailText": null,
          "emailFromAddress": null,
          "emailFromName": null,
          "claimPrizeExtraText": null,
          "claimPrizeButtonCta": "Claim Your Prize",
          "clickThroughLink": null,
          "clickThroughLinkOpenInNewWindow": true,
          "goStraightToWinnersPage": false,
          "discountCode": null,
          "discountText": null,
          "qrCode": null,
          "qrCodeFileName": null,
          "qrCodeImageId": null,
          "foreGroundColour": "#000000",
          "id": 101,
          "infoText": "Congratulations!",
          "isWinner": true,
          "lastWinDateStamp": null,
          "numberOfPrizeLeft": 4,
          "numberOfPrizesAvailable": 5,
          "order": 1,
          "prizeName": "First Prize",
          "terms": "Prize terms apply",
          "timeAfterWinUnitWinAgain": 0,
          "type": 2,
          "winChance": 0.1,
          "contiuneToSiteCTA": null,
          "oneTimeCodes": null,
          "partnerCompetitions": null,
          "currentlyCanWin": true
        },
        "user": null,
        "hasClaimedCode": false
      }
    ],
    "partner": {
      "id": 123,
      "name": "Example Partner",
      "partnerActivities": null,
      "partnerLevelPoints": null,
      "branding": null,
      "partnerReferrals": null
    },
    "prizes": [
      {
        "about": "Premium fitness watch",
        "pegColours": null,
        "backGroundColour": "#FFFFFF",
        "brandImage": "https://example.com/brand.png",
        "brandImageFileName": null,
        "brandImageImageId": null,
        "brandName": "Example Brand",
        "sendEmail": false,
        "emailSubject": null,
        "emailText": null,
        "emailFromAddress": null,
        "emailFromName": null,
        "claimPrizeExtraText": null,
        "claimPrizeButtonCta": "Claim Your Prize",
        "clickThroughLink": null,
        "clickThroughLinkOpenInNewWindow": true,
        "goStraightToWinnersPage": false,
        "discountCode": null,
        "discountText": null,
        "qrCode": null,
        "qrCodeFileName": null,
        "qrCodeImageId": null,
        "foreGroundColour": "#000000",
        "id": 101,
        "infoText": "Congratulations!",
        "isWinner": true,
        "lastWinDateStamp": null,
        "numberOfPrizeLeft": 4,
        "numberOfPrizesAvailable": 5,
        "order": 1,
        "prizeName": "First Prize",
        "terms": "Prize terms apply",
        "timeAfterWinUnitWinAgain": 0,
        "type": 2,
        "winChance": 0.1,
        "contiuneToSiteCTA": null,
        "oneTimeCodes": null,
        "partnerCompetitions": null,
        "currentlyCanWin": true
      }
    ],
    "swimLaneInnerLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "position": 1,
        "swimLane": 2
      }
    ],
    "swimLaneLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "swimLane": 2
      }
    ],
    "winLevels": [
      {
        "id": 1,
        "place": 1,
        "pointsForPlace": 500,
        "partnerCompetitions": null
      }
    ],
    "sounds": null,
    "extraOptIns": null,
    "orgUnits": null
  }
]
```

### Get Active Wheel of Fortune Competitions

Gets the running game-style competitions for a partner.

**URL**: `/api/Competitions/Partner/{partnerId}/wof`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long).

**Behaviour**: running competitions (same date rule as [Get Active Competitions](#get-active-competitions)) whose `type` is one of: form based, wheel of fortune, scratch card, fruit machine, whack-a-mole, ball drop, claw machine, gift box, sky catch, capsule machine, frogger or hide the cup. Activity and standalone competitions are excluded. Despite the name, all of these game types are returned.

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [PartnerCompetitions](#partnercompetitions) objects (`[]` if none)

**Example Request**:
```http
GET /api/Competitions/Partner/123/wof HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "anonymousUsers": false,
    "collectDataEntryData": true,
    "collectDataEntryLocation": 0,
    "demoMode": false,
    "description": "Spin the wheel for a chance to win",
    "endDate": "2026-08-31T23:59:59Z",
    "heroBannerImageUrl": null,
    "heroBannerImageUrlFileName": null,
    "heroBannerImageUrlImageId": null,
    "id": 789,
    "imageToUseInsteadOfRewardImageUrl": null,
    "imageToUseInsteadOfRewardImageUrlFileName": null,
    "imageToUseInsteadOfRewardImageUrlImageId": null,
    "loseDescription": "Better luck next time",
    "name": "Summer Spin",
    "numberOfEntriesAllowed": 1,
    "onlyCollectDataEntryWhereAnonoymous": false,
    "pointCostForEntering": 0,
    "pointsForEntering": 5,
    "reward": {
      "id": 456,
      "rewardLevelPoint": null,
      "title": "Free T-Shirt",
      "brandImage": null,
      "imageUrl": null,
      "rewardImageUrl": "https://example.com/reward.jpg",
      "brandName": "Example Brand"
    },
    "rulesDescription": "Rules text",
    "rulesName": "Rules",
    "showImages": false,
    "showInCompetitionSwimLane": false,
    "showInHeroBanner": false,
    "startDate": "2026-06-01T00:00:00Z",
    "termsDescription": "Terms text",
    "termsName": "Terms",
    "termsOfUseDescription": null,
    "termsOfUseName": null,
    "type": 2,
    "useWinLevels": false,
    "winDescription": "You won!",
    "hoursBeforeUserCanWinAgain": 0,
    "playSounds": false,
    "miniumMemberLevel": "Basic",
    "memberLevelRules": 0,
    "formBasedComfirmationType": 0,
    "autoRedirectTimMs": 0,
    "formsRedirectUrl": null,
    "isAnonymousPartner": false,
    "showAsOnePanel": false,
    "hideFormIcons": false,
    "formBasedCtaImageUrl": null,
    "formBasedCtaImageUrlFileName": null,
    "formBasedCtaImageUrlImageId": null,
    "status": 1,
    "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "branding": {
      "backGroundColour": "#333333",
      "pointerImageUrl": null,
      "pointerImageUrlFileName": null,
      "pointerImageUrlImageId": null,
      "backGroundFileName": null,
      "backGroundImageId": null,
      "backGroundImageUrl": null,
      "brandFontFamily": "Bilo",
      "brandFontSize": 20,
      "brandFontStyle": "normal",
      "brandFontWeight": "bold",
      "brandTextColour": "#FFFFFF",
      "centreImageUrl": null,
      "prizeToBrandGap": 50,
      "centreImageUrlFileName": null,
      "centreImageUrlImageId": null,
      "claimPrizeBackGroundColour": null,
      "claimPrizeTextColour": null,
      "claimPrizeTextStyle": 0,
      "claimYourPrizeScreenBackgroundColour": "#000000",
      "claimYourPrizeScreenColour": "#FFFFFF",
      "claimYourPrizeScreenTextStyle": 0,
      "fontFamily": "Bilo",
      "fontSize": 20,
      "fontStyle": "normal",
      "fontWeight": "bold",
      "id": 1,
      "innerBorderColor": "#30261a",
      "innerBorderWidth": 2,
      "innerRadius": 10,
      "outerBorderColor": "#eeeeee",
      "outerBorderWidth": 10,
      "pointerColour": "#FFFFFF",
      "pointerHeight": 67,
      "pointerPosition": 0,
      "pointerWidth": 50,
      "radiusLineColor": "#eeeeee",
      "radiusLineWidth": 3,
      "rulesBackGroundColour": "#FFFFFF",
      "rulesBackGroundColourTransparent": false,
      "rulesHeaderBackGroundColour": "#FFFFFF",
      "rulesHeaderBackGroundColourTransparent": false,
      "rulesHeaderTextColour": "#000000",
      "rulesHeaderTextStyle": 0,
      "rulesTextColour": "#000000",
      "rulesTextStyle": 0,
      "scatchCardBackgroundColour": "#000000",
      "scatchCardBackGroundColourTransparent": false,
      "scatchCardHeaderBackgroundColour": "#000000",
      "scatchCardHeaderBackGroundColourTransparent": false,
      "scatchCardHeaderTextColour": "#FFFFFF",
      "scatchCardHeaderTextStyle": 0,
      "scatchCardTextColour": "#FFFFFF",
      "scatchCardTextStyle": 0,
      "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
      "scratchCardLayout": "Grid",
      "scratchSurfaceColour": "#C0C0C0",
      "scratchSurfacePatternColour": "#BBBBBB",
      "scratchSurfaceShowPattern": true,
      "scratchBrushSize": 40,
      "scratchRevealThreshold": 40,
      "scratchCardMaxWidth": 600,
      "scratchTileGap": 12,
      "scratchTileCornerRadius": 8,
      "scratchSingleCardAspectRatio": 1.5,
      "scratchKickerText": "Scratch and win",
      "scratchFootnoteText": "",
      "scratchRevealLinkText": "Tap to reveal instead",
      "scratchCoverTextColour": "#FFFFFF",
      "scratchCoverImageUrl": null,
      "scratchShowDefaultImage": true,
      "scratchShowTitle": true,
      "ballDropBoardImageUrl": null,
      "ballDropBoardGradientColour": null,
      "clawBackgroundImageUrl": null,
      "clawBackgroundGradientColour": null,
      "clawLossBallColour": null,
      "giftBoxStyle": "Gift",
      "giftBoxBackgroundColour": null,
      "giftBoxBackgroundGradientColour": null,
      "giftBoxBackgroundImageUrl": null,
      "giftBoxWinColour": null,
      "giftBoxLoseColour": null,
      "scratchHandColour": "#FFFFFF",
      "scratchBackgroundGradientColour": null,
      "scratchCoverImageSize": 100,
      "scratchCoverImageX": 50,
      "scratchCoverImageY": 50,
      "scratchCoverImageSizeDesktop": 100,
      "scratchCoverImageXDesktop": 50,
      "scratchCoverImageYDesktop": 50,
      "scratchKickerXDesktop": 50,
      "scratchKickerYDesktop": 20,
      "scratchTitleXDesktop": 50,
      "scratchTitleYDesktop": 38,
      "scratchInstructionsXDesktop": 50,
      "scratchInstructionsYDesktop": 62,
      "scratchFootnoteXDesktop": 50,
      "scratchFootnoteYDesktop": 84,
      "scratchKickerX": 50,
      "scratchKickerY": 20,
      "scratchTitleX": 50,
      "scratchTitleY": 38,
      "scratchInstructionsX": 50,
      "scratchInstructionsY": 62,
      "scratchFootnoteX": 50,
      "scratchFootnoteY": 84,
      "scratchCoverImageUrlFileName": null,
      "scratchCoverImageUrlImageId": null,
      "spinButtonBackGroundColour": "#000000",
      "spinButtonCta": "SPIN",
      "spinButtonTextColour": "#FFFFFF",
      "spinButtonTextStyle": 0,
      "spinDuration": 0.5,
      "spinningText": "GOOD LUCK",
      "termsBackGroundColour": "#FFFFFF",
      "termsBackGroundColourTransparent": false,
      "termsHeaderBackGroundColour": "#FFFFFF",
      "termsHeaderBackGroundColourTransparent": false,
      "termsHeaderTextColour": "#000000",
      "termsHeaderTextStyle": 0,
      "termsOfUsageBackGroundColour": "#FFFFFF",
      "termsOfUsageBackGroundColourTransparent": false,
      "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
      "termsOfUsageHeaderBackGroundColourTransparent": false,
      "termsOfUsageHeaderTextColour": "#000000",
      "termsOfUsageHeaderTextStyle": 0,
      "termsOfUsageTextColour": "#000000",
      "termsOfUsageTextStyle": 0,
      "termsTextColour": "#000000",
      "termsTextStyle": 0,
      "textColour": "#FFFFFF",
      "textDistance": 55,
      "tooManyEntriesBackGroundColour": "#FFFFFF",
      "tooManyEntriesTextColour": "#000000",
      "tooManyEntriesTextStyle": 0,
      "whiteLabelTileBackGroundColour": "#333333",
      "whiteLabelTileTextColour": "#FFFFFF",
      "whileLabelTileHeight": null,
      "whileLabelTileWidth": null,
      "whileLabelTileBorderRounding": 0,
      "whileLabelTileTextPositionLeft": null,
      "whileLabelTileTextPositionTop": null,
      "whileLabelTileTextPositionBottom": null,
      "whileLabelTileTextPositionRight": null,
      "whileLabelTileShowText": true,
      "mobileBackGroundImageUrl": null,
      "showPegs": false,
      "pegsUseSegmentColours": true,
      "pegSize": 0,
      "clawReadyText": "READY?",
      "clawReadyColour": "",
      "clawReadySize": 0,
      "clawCountdownColour": "",
      "clawCountdownSize": 0,
      "clawCountdownText": "Get ready, the claw is about to drop!",
      "clawCountdownTextColour": "",
      "clawCountdownTextSize": 0,
      "clawGetReadyText": "Get ready\u2026",
      "clawSteerText": "Dropping\u2026",
      "clawGotOneText": "Got one!",
      "clawSlipText": "Oh no!",
      "clawStatusColour": "",
      "clawStatusSize": 0,
      "clawInstructions": "",
      "clawInstructionsColour": "",
      "clawInstructionsSize": 0,
      "clawSoCloseText": "SO CLOSE!",
      "clawSoCloseColour": "",
      "clawSoCloseSize": 0,
      "clawWinLabel": "WIN",
      "clawWinLabelColour": "",
      "clawLossLabel": "LOSS",
      "clawLossLabelColour": "",
      "clawBallLabelSize": 0,
      "clawPrizeLabel": "PRIZE",
      "clawPrizeLabelColour": "",
      "clawPrizeLabelSize": 0,
      "clawSlipChance": 50,
      "giftBoxCount": 6,
      "giftBoxColours": "",
      "giftBoxRibbonColour": "",
      "giftBoxInstructions": "",
      "giftBoxInstructionsColour": "",
      "giftBoxInstructionsSize": 0,
      "giftBoxOpeningText": "Opening\u2026",
      "giftBoxOpenedText": "Here it is!",
      "whackCharacter": "Mole",
      "whackTargetCount": 5,
      "whackTimeSeconds": 10,
      "skyCatchTargetPoints": 15,
      "skyCatchTimeSeconds": 30,
      "skyCatchSpeed": 3,
      "skyCatchItems": "",
      "skyCatchTheme": "",
      "froggerTargetCrossings": 3,
      "froggerTimeSeconds": 45,
      "froggerSpeed": 3,
      "hideCupCups": 3,
      "hideCupShuffles": 7,
      "hideCupSpeed": 3,
      "usePegGradient": false,
      "leftPanelBackGroundColourTransparent": true,
      "leftPanelBackGroundColourOpacity": 0.5,
      "leftPanelBackGroundColour": "#000000",
      "leftPanelTextColour": "#FFFFFF",
      "rightPanelBackGroundColourTransparent": true,
      "rightPanelBackGroundColourOpacity": 0.8,
      "rightPanelBackGroundColour": "#000000",
      "rightPanelTextColour": "#FFFFFF",
      "mobileBackGroundImageUrlFileName": null,
      "mobileBackGroundImageUrlImageId": null,
      "partnerCompetitions": null
    },
    "countries": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "countryCode": "GB",
        "countryName": "United Kingdom"
      }
    ],
    "dataEntryFields": null,
    "linkedCompetitions": null,
    "masterPartnerCompetitions": null,
    "entries": [
      {
        "dataEntryValues": null,
        "extraOptInValues": null,
        "dateEntered": "2026-03-10T15:30:45Z",
        "emailNotificationToAdminSent": false,
        "emailNotificationToWinnerSent": false,
        "entryDetailsJson": null,
        "elasticIndexed": false,
        "id": 12345,
        "isWinner": true,
        "partnerCompetitions": null,
        "placed": 0,
        "pointsCalculatedForEntry": false,
        "pointsCalculatedForWin": false,
        "prizes": {
          "about": "Premium fitness watch",
          "pegColours": null,
          "backGroundColour": "#FFFFFF",
          "brandImage": "https://example.com/brand.png",
          "brandImageFileName": null,
          "brandImageImageId": null,
          "brandName": "Example Brand",
          "sendEmail": false,
          "emailSubject": null,
          "emailText": null,
          "emailFromAddress": null,
          "emailFromName": null,
          "claimPrizeExtraText": null,
          "claimPrizeButtonCta": "Claim Your Prize",
          "clickThroughLink": null,
          "clickThroughLinkOpenInNewWindow": true,
          "goStraightToWinnersPage": false,
          "discountCode": null,
          "discountText": null,
          "qrCode": null,
          "qrCodeFileName": null,
          "qrCodeImageId": null,
          "foreGroundColour": "#000000",
          "id": 101,
          "infoText": "Congratulations!",
          "isWinner": true,
          "lastWinDateStamp": null,
          "numberOfPrizeLeft": 4,
          "numberOfPrizesAvailable": 5,
          "order": 1,
          "prizeName": "First Prize",
          "terms": "Prize terms apply",
          "timeAfterWinUnitWinAgain": 0,
          "type": 2,
          "winChance": 0.1,
          "contiuneToSiteCTA": null,
          "oneTimeCodes": null,
          "partnerCompetitions": null,
          "currentlyCanWin": true
        },
        "user": null,
        "hasClaimedCode": false
      }
    ],
    "partner": null,
    "prizes": [
      {
        "about": "Premium fitness watch",
        "pegColours": null,
        "backGroundColour": "#FFFFFF",
        "brandImage": "https://example.com/brand.png",
        "brandImageFileName": null,
        "brandImageImageId": null,
        "brandName": "Example Brand",
        "sendEmail": false,
        "emailSubject": null,
        "emailText": null,
        "emailFromAddress": null,
        "emailFromName": null,
        "claimPrizeExtraText": null,
        "claimPrizeButtonCta": "Claim Your Prize",
        "clickThroughLink": null,
        "clickThroughLinkOpenInNewWindow": true,
        "goStraightToWinnersPage": false,
        "discountCode": null,
        "discountText": null,
        "qrCode": null,
        "qrCodeFileName": null,
        "qrCodeImageId": null,
        "foreGroundColour": "#000000",
        "id": 101,
        "infoText": "Congratulations!",
        "isWinner": true,
        "lastWinDateStamp": null,
        "numberOfPrizeLeft": 4,
        "numberOfPrizesAvailable": 5,
        "order": 1,
        "prizeName": "First Prize",
        "terms": "Prize terms apply",
        "timeAfterWinUnitWinAgain": 0,
        "type": 2,
        "winChance": 0.1,
        "contiuneToSiteCTA": null,
        "oneTimeCodes": null,
        "partnerCompetitions": null,
        "currentlyCanWin": true
      }
    ],
    "swimLaneInnerLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "position": 1,
        "swimLane": 2
      }
    ],
    "swimLaneLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "swimLane": 2
      }
    ],
    "winLevels": [
      {
        "id": 1,
        "place": 1,
        "pointsForPlace": 500,
        "partnerCompetitions": null
      }
    ],
    "sounds": {
      "id": 1,
      "partnerCompetitions": null,
      "clickSoundUrl": null,
      "clickSoundUrlFileName": null,
      "clickSoundUrlFileId": null,
      "winnerSoundUrl": null,
      "winnerSoundUrlFileName": null,
      "winnerSoundUrlFileId": null
    },
    "extraOptIns": null,
    "orgUnits": null
  }
]
```

### Get Active Game Competitions for a User

Gets the running game-style competitions that a specific user is allowed to play, with the user's points balance.

**URL**: `/api/Competitions/Partner/{partnerId}/wof/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Query Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| preview | boolean | No | Include draft competitions | `false` (default): only live competitions. `true`: draft and live |

**Behaviour**: the same game types and date rule as [Get Active Wheel of Fortune Competitions](#get-active-wheel-of-fortune-competitions), then filtered for the user:

- **Org units**: a competition limited to certain org units is returned only to users in one of them. Competitions with no org units are returned to everyone.
- **Member level**: levels rank `Basic` (1), `BasicPlus` (2), `Premium` (3), `PremiumPlus` (4). With `memberLevelRules` of `0` (minimum level and above) the user's level must be at or above `miniumMemberLevel`; with `1` (exact level only) it must equal it. A competition with no minimum is open to all. A user with no recognised level ranks `0`, so is below every minimum.
- **Cost**: `pointCostForEntering` is shown as `0` if the user has already paid points for that competition with [Spend Points on Competition](#spend-points-on-competition).

Each item is a competition object with an added `pointsAvailable` (the user's total unspent points, only calculated if at least one returned competition has a point cost, otherwise `0`). In this response, `prizes`, `sounds`, `orgUnits`, `entries`, `dataEntryFields` and `extraOptIns` are `null`, and the form-confirmation, member-level and status properties show default values.

**Success Response**:
- **Code**: 200 OK
- **Content**: array of competition objects with `pointsAvailable` (`[]` if none)

**Example Request**:
```http
GET /api/Competitions/Partner/123/wof/user/456?preview=false HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "activityType": {
      "active": true,
      "activityTypeUnits": null,
      "deviceActivityFieldToMapToo": null,
      "deviceActivityValueToMapToo": null,
      "deviceFieldSelectionForDetails": null,
      "deviceSource": null,
      "earnPointsCmsContent": null,
      "expireInDaysOfCollecting": null,
      "id": 1,
      "name": "Running",
      "showOnEarnPointsPage": true,
      "earnPointsRedirectUrl": null,
      "earnPointsExtraInfo": null,
      "earnPointsImageUrl": null,
      "wearableIntegrationId": null,
      "allowToBeUsedForTimeStreak": false,
      "emojiImageForType": null
    },
    "anonymousUsers": false,
    "collectDataEntryData": true,
    "collectDataEntryLocation": 0,
    "demoMode": false,
    "description": "Spin the wheel for a chance to win",
    "endDate": "2026-08-31T23:59:59Z",
    "heroBannerImageUrl": null,
    "heroBannerImageUrlFileName": null,
    "heroBannerImageUrlImageId": null,
    "id": 789,
    "imageToUseInsteadOfRewardImageUrl": null,
    "imageToUseInsteadOfRewardImageUrlFileName": null,
    "imageToUseInsteadOfRewardImageUrlImageId": null,
    "loseDescription": "Better luck next time",
    "name": "Summer Spin",
    "numberOfEntriesAllowed": 1,
    "onlyCollectDataEntryWhereAnonoymous": false,
    "pointCostForEntering": 0,
    "pointsForEntering": 5,
    "reward": {
      "id": 456,
      "rewardLevelPoint": null,
      "title": "Free T-Shirt",
      "brandImage": null,
      "imageUrl": null,
      "rewardImageUrl": "https://example.com/reward.jpg",
      "brandName": "Example Brand"
    },
    "rulesDescription": "Rules text",
    "rulesName": "Rules",
    "showImages": false,
    "showInCompetitionSwimLane": false,
    "showInHeroBanner": false,
    "startDate": "2026-06-01T00:00:00Z",
    "termsDescription": "Terms text",
    "termsName": "Terms",
    "termsOfUseDescription": null,
    "termsOfUseName": null,
    "type": 2,
    "useWinLevels": false,
    "winDescription": "You won!",
    "hoursBeforeUserCanWinAgain": 0,
    "playSounds": false,
    "miniumMemberLevel": "Basic",
    "memberLevelRules": 0,
    "formBasedComfirmationType": 0,
    "autoRedirectTimMs": 0,
    "formsRedirectUrl": null,
    "isAnonymousPartner": false,
    "showAsOnePanel": false,
    "hideFormIcons": false,
    "formBasedCtaImageUrl": null,
    "formBasedCtaImageUrlFileName": null,
    "formBasedCtaImageUrlImageId": null,
    "status": 1,
    "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
    "branding": {
      "backGroundColour": "#333333",
      "pointerImageUrl": null,
      "pointerImageUrlFileName": null,
      "pointerImageUrlImageId": null,
      "backGroundFileName": null,
      "backGroundImageId": null,
      "backGroundImageUrl": null,
      "brandFontFamily": "Bilo",
      "brandFontSize": 20,
      "brandFontStyle": "normal",
      "brandFontWeight": "bold",
      "brandTextColour": "#FFFFFF",
      "centreImageUrl": null,
      "prizeToBrandGap": 50,
      "centreImageUrlFileName": null,
      "centreImageUrlImageId": null,
      "claimPrizeBackGroundColour": null,
      "claimPrizeTextColour": null,
      "claimPrizeTextStyle": 0,
      "claimYourPrizeScreenBackgroundColour": "#000000",
      "claimYourPrizeScreenColour": "#FFFFFF",
      "claimYourPrizeScreenTextStyle": 0,
      "fontFamily": "Bilo",
      "fontSize": 20,
      "fontStyle": "normal",
      "fontWeight": "bold",
      "id": 1,
      "innerBorderColor": "#30261a",
      "innerBorderWidth": 2,
      "innerRadius": 10,
      "outerBorderColor": "#eeeeee",
      "outerBorderWidth": 10,
      "pointerColour": "#FFFFFF",
      "pointerHeight": 67,
      "pointerPosition": 0,
      "pointerWidth": 50,
      "radiusLineColor": "#eeeeee",
      "radiusLineWidth": 3,
      "rulesBackGroundColour": "#FFFFFF",
      "rulesBackGroundColourTransparent": false,
      "rulesHeaderBackGroundColour": "#FFFFFF",
      "rulesHeaderBackGroundColourTransparent": false,
      "rulesHeaderTextColour": "#000000",
      "rulesHeaderTextStyle": 0,
      "rulesTextColour": "#000000",
      "rulesTextStyle": 0,
      "scatchCardBackgroundColour": "#000000",
      "scatchCardBackGroundColourTransparent": false,
      "scatchCardHeaderBackgroundColour": "#000000",
      "scatchCardHeaderBackGroundColourTransparent": false,
      "scatchCardHeaderTextColour": "#FFFFFF",
      "scatchCardHeaderTextStyle": 0,
      "scatchCardTextColour": "#FFFFFF",
      "scatchCardTextStyle": 0,
      "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
      "scratchCardLayout": "Grid",
      "scratchSurfaceColour": "#C0C0C0",
      "scratchSurfacePatternColour": "#BBBBBB",
      "scratchSurfaceShowPattern": true,
      "scratchBrushSize": 40,
      "scratchRevealThreshold": 40,
      "scratchCardMaxWidth": 600,
      "scratchTileGap": 12,
      "scratchTileCornerRadius": 8,
      "scratchSingleCardAspectRatio": 1.5,
      "scratchKickerText": "Scratch and win",
      "scratchFootnoteText": "",
      "scratchRevealLinkText": "Tap to reveal instead",
      "scratchCoverTextColour": "#FFFFFF",
      "scratchCoverImageUrl": null,
      "scratchShowDefaultImage": true,
      "scratchShowTitle": true,
      "ballDropBoardImageUrl": null,
      "ballDropBoardGradientColour": null,
      "clawBackgroundImageUrl": null,
      "clawBackgroundGradientColour": null,
      "clawLossBallColour": null,
      "giftBoxStyle": "Gift",
      "giftBoxBackgroundColour": null,
      "giftBoxBackgroundGradientColour": null,
      "giftBoxBackgroundImageUrl": null,
      "giftBoxWinColour": null,
      "giftBoxLoseColour": null,
      "scratchHandColour": "#FFFFFF",
      "scratchBackgroundGradientColour": null,
      "scratchCoverImageSize": 100,
      "scratchCoverImageX": 50,
      "scratchCoverImageY": 50,
      "scratchCoverImageSizeDesktop": 100,
      "scratchCoverImageXDesktop": 50,
      "scratchCoverImageYDesktop": 50,
      "scratchKickerXDesktop": 50,
      "scratchKickerYDesktop": 20,
      "scratchTitleXDesktop": 50,
      "scratchTitleYDesktop": 38,
      "scratchInstructionsXDesktop": 50,
      "scratchInstructionsYDesktop": 62,
      "scratchFootnoteXDesktop": 50,
      "scratchFootnoteYDesktop": 84,
      "scratchKickerX": 50,
      "scratchKickerY": 20,
      "scratchTitleX": 50,
      "scratchTitleY": 38,
      "scratchInstructionsX": 50,
      "scratchInstructionsY": 62,
      "scratchFootnoteX": 50,
      "scratchFootnoteY": 84,
      "scratchCoverImageUrlFileName": null,
      "scratchCoverImageUrlImageId": null,
      "spinButtonBackGroundColour": "#000000",
      "spinButtonCta": "SPIN",
      "spinButtonTextColour": "#FFFFFF",
      "spinButtonTextStyle": 0,
      "spinDuration": 0.5,
      "spinningText": "GOOD LUCK",
      "termsBackGroundColour": "#FFFFFF",
      "termsBackGroundColourTransparent": false,
      "termsHeaderBackGroundColour": "#FFFFFF",
      "termsHeaderBackGroundColourTransparent": false,
      "termsHeaderTextColour": "#000000",
      "termsHeaderTextStyle": 0,
      "termsOfUsageBackGroundColour": "#FFFFFF",
      "termsOfUsageBackGroundColourTransparent": false,
      "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
      "termsOfUsageHeaderBackGroundColourTransparent": false,
      "termsOfUsageHeaderTextColour": "#000000",
      "termsOfUsageHeaderTextStyle": 0,
      "termsOfUsageTextColour": "#000000",
      "termsOfUsageTextStyle": 0,
      "termsTextColour": "#000000",
      "termsTextStyle": 0,
      "textColour": "#FFFFFF",
      "textDistance": 55,
      "tooManyEntriesBackGroundColour": "#FFFFFF",
      "tooManyEntriesTextColour": "#000000",
      "tooManyEntriesTextStyle": 0,
      "whiteLabelTileBackGroundColour": "#333333",
      "whiteLabelTileTextColour": "#FFFFFF",
      "whileLabelTileHeight": null,
      "whileLabelTileWidth": null,
      "whileLabelTileBorderRounding": 0,
      "whileLabelTileTextPositionLeft": null,
      "whileLabelTileTextPositionTop": null,
      "whileLabelTileTextPositionBottom": null,
      "whileLabelTileTextPositionRight": null,
      "whileLabelTileShowText": true,
      "mobileBackGroundImageUrl": null,
      "showPegs": false,
      "pegsUseSegmentColours": true,
      "pegSize": 0,
      "clawReadyText": "READY?",
      "clawReadyColour": "",
      "clawReadySize": 0,
      "clawCountdownColour": "",
      "clawCountdownSize": 0,
      "clawCountdownText": "Get ready, the claw is about to drop!",
      "clawCountdownTextColour": "",
      "clawCountdownTextSize": 0,
      "clawGetReadyText": "Get ready\u2026",
      "clawSteerText": "Dropping\u2026",
      "clawGotOneText": "Got one!",
      "clawSlipText": "Oh no!",
      "clawStatusColour": "",
      "clawStatusSize": 0,
      "clawInstructions": "",
      "clawInstructionsColour": "",
      "clawInstructionsSize": 0,
      "clawSoCloseText": "SO CLOSE!",
      "clawSoCloseColour": "",
      "clawSoCloseSize": 0,
      "clawWinLabel": "WIN",
      "clawWinLabelColour": "",
      "clawLossLabel": "LOSS",
      "clawLossLabelColour": "",
      "clawBallLabelSize": 0,
      "clawPrizeLabel": "PRIZE",
      "clawPrizeLabelColour": "",
      "clawPrizeLabelSize": 0,
      "clawSlipChance": 50,
      "giftBoxCount": 6,
      "giftBoxColours": "",
      "giftBoxRibbonColour": "",
      "giftBoxInstructions": "",
      "giftBoxInstructionsColour": "",
      "giftBoxInstructionsSize": 0,
      "giftBoxOpeningText": "Opening\u2026",
      "giftBoxOpenedText": "Here it is!",
      "whackCharacter": "Mole",
      "whackTargetCount": 5,
      "whackTimeSeconds": 10,
      "skyCatchTargetPoints": 15,
      "skyCatchTimeSeconds": 30,
      "skyCatchSpeed": 3,
      "skyCatchItems": "",
      "skyCatchTheme": "",
      "froggerTargetCrossings": 3,
      "froggerTimeSeconds": 45,
      "froggerSpeed": 3,
      "hideCupCups": 3,
      "hideCupShuffles": 7,
      "hideCupSpeed": 3,
      "usePegGradient": false,
      "leftPanelBackGroundColourTransparent": true,
      "leftPanelBackGroundColourOpacity": 0.5,
      "leftPanelBackGroundColour": "#000000",
      "leftPanelTextColour": "#FFFFFF",
      "rightPanelBackGroundColourTransparent": true,
      "rightPanelBackGroundColourOpacity": 0.8,
      "rightPanelBackGroundColour": "#000000",
      "rightPanelTextColour": "#FFFFFF",
      "mobileBackGroundImageUrlFileName": null,
      "mobileBackGroundImageUrlImageId": null,
      "partnerCompetitions": null
    },
    "countries": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "countryCode": "GB",
        "countryName": "United Kingdom"
      }
    ],
    "dataEntryFields": null,
    "linkedCompetitions": null,
    "masterPartnerCompetitions": null,
    "entries": null,
    "partner": null,
    "prizes": null,
    "swimLaneInnerLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "position": 1,
        "swimLane": 2
      }
    ],
    "swimLaneLocations": [
      {
        "id": 1,
        "partnerCompetitions": null,
        "swimLane": 2
      }
    ],
    "winLevels": [
      {
        "id": 1,
        "place": 1,
        "pointsForPlace": 500,
        "partnerCompetitions": null
      }
    ],
    "sounds": null,
    "extraOptIns": null,
    "orgUnits": null,
    "pointsAvailable": 600
  }
]
```

### Get User's Competitions

Gets the competitions a user has entered for a partner.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of [PartnerCompetitionsEntryList](#partnercompetitionsentrylist) objects, one per entry, each with its `partnerCompetitions` (with `reward`, `branding` and `prizes`, including the user's one-time codes). `[]` if none.

**Example Request**:
```http
GET /api/Competitions/Partner/123/user/456 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "dataEntryValues": null,
    "extraOptInValues": null,
    "dateEntered": "2026-03-10T15:30:45Z",
    "emailNotificationToAdminSent": false,
    "emailNotificationToWinnerSent": false,
    "entryDetailsJson": null,
    "elasticIndexed": false,
    "id": 12345,
    "isWinner": true,
    "partnerCompetitions": {
      "activityType": null,
      "anonymousUsers": false,
      "collectDataEntryData": true,
      "collectDataEntryLocation": 0,
      "demoMode": false,
      "description": "Spin the wheel for a chance to win",
      "endDate": "2026-08-31T23:59:59Z",
      "heroBannerImageUrl": null,
      "heroBannerImageUrlFileName": null,
      "heroBannerImageUrlImageId": null,
      "id": 789,
      "imageToUseInsteadOfRewardImageUrl": null,
      "imageToUseInsteadOfRewardImageUrlFileName": null,
      "imageToUseInsteadOfRewardImageUrlImageId": null,
      "loseDescription": "Better luck next time",
      "name": "Summer Spin",
      "numberOfEntriesAllowed": 1,
      "onlyCollectDataEntryWhereAnonoymous": false,
      "pointCostForEntering": 0,
      "pointsForEntering": 5,
      "reward": {
        "id": 456,
        "rewardLevelPoint": null,
        "title": "Free T-Shirt",
        "brandImage": null,
        "imageUrl": null,
        "rewardImageUrl": "https://example.com/reward.jpg",
        "brandName": "Example Brand"
      },
      "rulesDescription": "Rules text",
      "rulesName": "Rules",
      "showImages": false,
      "showInCompetitionSwimLane": false,
      "showInHeroBanner": false,
      "startDate": "2026-06-01T00:00:00Z",
      "termsDescription": "Terms text",
      "termsName": "Terms",
      "termsOfUseDescription": null,
      "termsOfUseName": null,
      "type": 2,
      "useWinLevels": false,
      "winDescription": "You won!",
      "hoursBeforeUserCanWinAgain": 0,
      "playSounds": false,
      "miniumMemberLevel": "Basic",
      "memberLevelRules": 0,
      "formBasedComfirmationType": 0,
      "autoRedirectTimMs": 0,
      "formsRedirectUrl": null,
      "isAnonymousPartner": false,
      "showAsOnePanel": false,
      "hideFormIcons": false,
      "formBasedCtaImageUrl": null,
      "formBasedCtaImageUrlFileName": null,
      "formBasedCtaImageUrlImageId": null,
      "status": 1,
      "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
      "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
      "branding": {
        "backGroundColour": "#333333",
        "pointerImageUrl": null,
        "pointerImageUrlFileName": null,
        "pointerImageUrlImageId": null,
        "backGroundFileName": null,
        "backGroundImageId": null,
        "backGroundImageUrl": null,
        "brandFontFamily": "Bilo",
        "brandFontSize": 20,
        "brandFontStyle": "normal",
        "brandFontWeight": "bold",
        "brandTextColour": "#FFFFFF",
        "centreImageUrl": null,
        "prizeToBrandGap": 50,
        "centreImageUrlFileName": null,
        "centreImageUrlImageId": null,
        "claimPrizeBackGroundColour": null,
        "claimPrizeTextColour": null,
        "claimPrizeTextStyle": 0,
        "claimYourPrizeScreenBackgroundColour": "#000000",
        "claimYourPrizeScreenColour": "#FFFFFF",
        "claimYourPrizeScreenTextStyle": 0,
        "fontFamily": "Bilo",
        "fontSize": 20,
        "fontStyle": "normal",
        "fontWeight": "bold",
        "id": 1,
        "innerBorderColor": "#30261a",
        "innerBorderWidth": 2,
        "innerRadius": 10,
        "outerBorderColor": "#eeeeee",
        "outerBorderWidth": 10,
        "pointerColour": "#FFFFFF",
        "pointerHeight": 67,
        "pointerPosition": 0,
        "pointerWidth": 50,
        "radiusLineColor": "#eeeeee",
        "radiusLineWidth": 3,
        "rulesBackGroundColour": "#FFFFFF",
        "rulesBackGroundColourTransparent": false,
        "rulesHeaderBackGroundColour": "#FFFFFF",
        "rulesHeaderBackGroundColourTransparent": false,
        "rulesHeaderTextColour": "#000000",
        "rulesHeaderTextStyle": 0,
        "rulesTextColour": "#000000",
        "rulesTextStyle": 0,
        "scatchCardBackgroundColour": "#000000",
        "scatchCardBackGroundColourTransparent": false,
        "scatchCardHeaderBackgroundColour": "#000000",
        "scatchCardHeaderBackGroundColourTransparent": false,
        "scatchCardHeaderTextColour": "#FFFFFF",
        "scatchCardHeaderTextStyle": 0,
        "scatchCardTextColour": "#FFFFFF",
        "scatchCardTextStyle": 0,
        "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
        "scratchCardLayout": "Grid",
        "scratchSurfaceColour": "#C0C0C0",
        "scratchSurfacePatternColour": "#BBBBBB",
        "scratchSurfaceShowPattern": true,
        "scratchBrushSize": 40,
        "scratchRevealThreshold": 40,
        "scratchCardMaxWidth": 600,
        "scratchTileGap": 12,
        "scratchTileCornerRadius": 8,
        "scratchSingleCardAspectRatio": 1.5,
        "scratchKickerText": "Scratch and win",
        "scratchFootnoteText": "",
        "scratchRevealLinkText": "Tap to reveal instead",
        "scratchCoverTextColour": "#FFFFFF",
        "scratchCoverImageUrl": null,
        "scratchShowDefaultImage": true,
        "scratchShowTitle": true,
        "ballDropBoardImageUrl": null,
        "ballDropBoardGradientColour": null,
        "clawBackgroundImageUrl": null,
        "clawBackgroundGradientColour": null,
        "clawLossBallColour": null,
        "giftBoxStyle": "Gift",
        "giftBoxBackgroundColour": null,
        "giftBoxBackgroundGradientColour": null,
        "giftBoxBackgroundImageUrl": null,
        "giftBoxWinColour": null,
        "giftBoxLoseColour": null,
        "scratchHandColour": "#FFFFFF",
        "scratchBackgroundGradientColour": null,
        "scratchCoverImageSize": 100,
        "scratchCoverImageX": 50,
        "scratchCoverImageY": 50,
        "scratchCoverImageSizeDesktop": 100,
        "scratchCoverImageXDesktop": 50,
        "scratchCoverImageYDesktop": 50,
        "scratchKickerXDesktop": 50,
        "scratchKickerYDesktop": 20,
        "scratchTitleXDesktop": 50,
        "scratchTitleYDesktop": 38,
        "scratchInstructionsXDesktop": 50,
        "scratchInstructionsYDesktop": 62,
        "scratchFootnoteXDesktop": 50,
        "scratchFootnoteYDesktop": 84,
        "scratchKickerX": 50,
        "scratchKickerY": 20,
        "scratchTitleX": 50,
        "scratchTitleY": 38,
        "scratchInstructionsX": 50,
        "scratchInstructionsY": 62,
        "scratchFootnoteX": 50,
        "scratchFootnoteY": 84,
        "scratchCoverImageUrlFileName": null,
        "scratchCoverImageUrlImageId": null,
        "spinButtonBackGroundColour": "#000000",
        "spinButtonCta": "SPIN",
        "spinButtonTextColour": "#FFFFFF",
        "spinButtonTextStyle": 0,
        "spinDuration": 0.5,
        "spinningText": "GOOD LUCK",
        "termsBackGroundColour": "#FFFFFF",
        "termsBackGroundColourTransparent": false,
        "termsHeaderBackGroundColour": "#FFFFFF",
        "termsHeaderBackGroundColourTransparent": false,
        "termsHeaderTextColour": "#000000",
        "termsHeaderTextStyle": 0,
        "termsOfUsageBackGroundColour": "#FFFFFF",
        "termsOfUsageBackGroundColourTransparent": false,
        "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
        "termsOfUsageHeaderBackGroundColourTransparent": false,
        "termsOfUsageHeaderTextColour": "#000000",
        "termsOfUsageHeaderTextStyle": 0,
        "termsOfUsageTextColour": "#000000",
        "termsOfUsageTextStyle": 0,
        "termsTextColour": "#000000",
        "termsTextStyle": 0,
        "textColour": "#FFFFFF",
        "textDistance": 55,
        "tooManyEntriesBackGroundColour": "#FFFFFF",
        "tooManyEntriesTextColour": "#000000",
        "tooManyEntriesTextStyle": 0,
        "whiteLabelTileBackGroundColour": "#333333",
        "whiteLabelTileTextColour": "#FFFFFF",
        "whileLabelTileHeight": null,
        "whileLabelTileWidth": null,
        "whileLabelTileBorderRounding": 0,
        "whileLabelTileTextPositionLeft": null,
        "whileLabelTileTextPositionTop": null,
        "whileLabelTileTextPositionBottom": null,
        "whileLabelTileTextPositionRight": null,
        "whileLabelTileShowText": true,
        "mobileBackGroundImageUrl": null,
        "showPegs": false,
        "pegsUseSegmentColours": true,
        "pegSize": 0,
        "clawReadyText": "READY?",
        "clawReadyColour": "",
        "clawReadySize": 0,
        "clawCountdownColour": "",
        "clawCountdownSize": 0,
        "clawCountdownText": "Get ready, the claw is about to drop!",
        "clawCountdownTextColour": "",
        "clawCountdownTextSize": 0,
        "clawGetReadyText": "Get ready\u2026",
        "clawSteerText": "Dropping\u2026",
        "clawGotOneText": "Got one!",
        "clawSlipText": "Oh no!",
        "clawStatusColour": "",
        "clawStatusSize": 0,
        "clawInstructions": "",
        "clawInstructionsColour": "",
        "clawInstructionsSize": 0,
        "clawSoCloseText": "SO CLOSE!",
        "clawSoCloseColour": "",
        "clawSoCloseSize": 0,
        "clawWinLabel": "WIN",
        "clawWinLabelColour": "",
        "clawLossLabel": "LOSS",
        "clawLossLabelColour": "",
        "clawBallLabelSize": 0,
        "clawPrizeLabel": "PRIZE",
        "clawPrizeLabelColour": "",
        "clawPrizeLabelSize": 0,
        "clawSlipChance": 50,
        "giftBoxCount": 6,
        "giftBoxColours": "",
        "giftBoxRibbonColour": "",
        "giftBoxInstructions": "",
        "giftBoxInstructionsColour": "",
        "giftBoxInstructionsSize": 0,
        "giftBoxOpeningText": "Opening\u2026",
        "giftBoxOpenedText": "Here it is!",
        "whackCharacter": "Mole",
        "whackTargetCount": 5,
        "whackTimeSeconds": 10,
        "skyCatchTargetPoints": 15,
        "skyCatchTimeSeconds": 30,
        "skyCatchSpeed": 3,
        "skyCatchItems": "",
        "skyCatchTheme": "",
        "froggerTargetCrossings": 3,
        "froggerTimeSeconds": 45,
        "froggerSpeed": 3,
        "hideCupCups": 3,
        "hideCupShuffles": 7,
        "hideCupSpeed": 3,
        "usePegGradient": false,
        "leftPanelBackGroundColourTransparent": true,
        "leftPanelBackGroundColourOpacity": 0.5,
        "leftPanelBackGroundColour": "#000000",
        "leftPanelTextColour": "#FFFFFF",
        "rightPanelBackGroundColourTransparent": true,
        "rightPanelBackGroundColourOpacity": 0.8,
        "rightPanelBackGroundColour": "#000000",
        "rightPanelTextColour": "#FFFFFF",
        "mobileBackGroundImageUrlFileName": null,
        "mobileBackGroundImageUrlImageId": null,
        "partnerCompetitions": null
      },
      "countries": null,
      "dataEntryFields": null,
      "linkedCompetitions": null,
      "masterPartnerCompetitions": null,
      "entries": null,
      "partner": null,
      "prizes": [
        {
          "about": "Premium fitness watch",
          "pegColours": null,
          "backGroundColour": "#FFFFFF",
          "brandImage": "https://example.com/brand.png",
          "brandImageFileName": null,
          "brandImageImageId": null,
          "brandName": "Example Brand",
          "sendEmail": false,
          "emailSubject": null,
          "emailText": null,
          "emailFromAddress": null,
          "emailFromName": null,
          "claimPrizeExtraText": null,
          "claimPrizeButtonCta": "Claim Your Prize",
          "clickThroughLink": null,
          "clickThroughLinkOpenInNewWindow": true,
          "goStraightToWinnersPage": false,
          "discountCode": null,
          "discountText": null,
          "qrCode": null,
          "qrCodeFileName": null,
          "qrCodeImageId": null,
          "foreGroundColour": "#000000",
          "id": 101,
          "infoText": "Congratulations!",
          "isWinner": true,
          "lastWinDateStamp": null,
          "numberOfPrizeLeft": 4,
          "numberOfPrizesAvailable": 5,
          "order": 1,
          "prizeName": "First Prize",
          "terms": "Prize terms apply",
          "timeAfterWinUnitWinAgain": 0,
          "type": 2,
          "winChance": 0.1,
          "contiuneToSiteCTA": null,
          "oneTimeCodes": [
            {
              "code": "ABC123XYZ",
              "creationDate": "2026-01-15T09:30:00Z",
              "dateUsed": null,
              "id": 1,
              "prize": null,
              "status": "Available",
              "user": null
            }
          ],
          "partnerCompetitions": null,
          "currentlyCanWin": true
        }
      ],
      "swimLaneInnerLocations": null,
      "swimLaneLocations": null,
      "winLevels": null,
      "sounds": null,
      "extraOptIns": null,
      "orgUnits": null
    },
    "placed": 0,
    "pointsCalculatedForEntry": false,
    "pointsCalculatedForWin": false,
    "prizes": {
      "about": "Premium fitness watch",
      "pegColours": null,
      "backGroundColour": "#FFFFFF",
      "brandImage": "https://example.com/brand.png",
      "brandImageFileName": null,
      "brandImageImageId": null,
      "brandName": "Example Brand",
      "sendEmail": false,
      "emailSubject": null,
      "emailText": null,
      "emailFromAddress": null,
      "emailFromName": null,
      "claimPrizeExtraText": null,
      "claimPrizeButtonCta": "Claim Your Prize",
      "clickThroughLink": null,
      "clickThroughLinkOpenInNewWindow": true,
      "goStraightToWinnersPage": false,
      "discountCode": null,
      "discountText": null,
      "qrCode": null,
      "qrCodeFileName": null,
      "qrCodeImageId": null,
      "foreGroundColour": "#000000",
      "id": 101,
      "infoText": "Congratulations!",
      "isWinner": true,
      "lastWinDateStamp": null,
      "numberOfPrizeLeft": 4,
      "numberOfPrizesAvailable": 5,
      "order": 1,
      "prizeName": "First Prize",
      "terms": "Prize terms apply",
      "timeAfterWinUnitWinAgain": 0,
      "type": 2,
      "winChance": 0.1,
      "contiuneToSiteCTA": null,
      "oneTimeCodes": null,
      "partnerCompetitions": null,
      "currentlyCanWin": true
    },
    "user": {
      "dateJoined": "2025-11-02T10:15:00Z",
      "email": "user@example.com",
      "firstName": "Alex",
      "wearables": null,
      "id": 456,
      "isActive": true,
      "lastName": "Example",
      "pointSets": null,
      "username": "alex.example",
      "partner": null
    },
    "hasClaimedCode": false
  }
]
```

### Update Code Usage

Marks a prize's one-time code as used by a user, and flags the user's entry for that prize as claimed.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}/code/{code}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | |
| userId | long | Yes | The ID of the user | |
| prizeId | long | Yes | The ID of the prize | |
| code | string | Yes | The one-time code | URL-encode it. If no code matches, nothing is changed |

**Behaviour**: if a code with that value exists for the prize, it is marked used (status `Used`, with the date and the user). The user's entry for that prize is then flagged as having claimed its code.

**Success Response**:
- **Code**: 200 OK
- **Content**: the number `1` in every case, even when no code matched

**Example Request**:
```http
POST /api/Competitions/Partner/123/user/456/prize/101/code/ABC123XYZ HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
1
```

### Get One-Time Use Codes

Returns a one-time code for a prize and marks it as used by the user.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | |
| userId | long | Yes | The ID of the user | Used exactly as supplied, send the numeric user id |
| prizeId | long | Yes | The ID of the prize | |

**Behaviour**: the first code stored for the prize is returned and marked used by the user (as in [Update Code Usage](#update-code-usage)). The code is not chosen by whether it has been used before, so calling the endpoint again returns the same code. Call it once for a winner and keep the result. This is a `GET` that changes data.

**Success Response**:
- **Code**: 200 OK
- **Content**: the code as a JSON string, or `""` if the prize has no codes

**Example Request**:
```http
GET /api/Competitions/Partner/123/user/456/prize/101 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
"ABC123XYZ"
```

### Update Entry Details

Stores the form details a winner supplies (for example delivery details) against their entry.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/entry/{id}`

**Method**: `POST`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| partnerId | long | Yes | The ID of the partner | |
| userId | long | Yes | The ID of the user | The entry must belong to this user |
| id | long | Yes | The ID of the entry | The `entryId` returned when entering |

**Request Body**: array of [PartnerCompetitionsDataEntryFieldValues](#partnercompetitionsdataentryfieldvalues). Each item needs `dataEntryFields.id` (the competition's form field id) and `value`.

**Behaviour**: the entry's previous values are **replaced** by the ones sent. The entry is flagged as claimed. If the entry's prize is of the "automatically applied" type, the prize's remaining count is reduced by one. Items without `dataEntryFields` are skipped; a field id that does not exist causes an error. If the entry is not found for the user nothing is changed.

**Success Response**:
- **Code**: 200 OK
- **Content**: the number `1` in every case

**Example Request**:
```http
POST /api/Competitions/Partner/123/user/456/entry/12345 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
Content-Type: application/json

[
  { "dataEntryFields": { "id": 201 }, "value": "updated.email@example.com" },
  { "dataEntryFields": { "id": 202 }, "value": "555-0100" }
]
```

**Example Response**:
```json
1
```

### Update Prizes Left

Reduces the remaining quantity of a prize by one.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/prize/{prizeId}`

**Method**: `PATCH`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long), `userId` (long), `prizeId` (long). There is no request body.

**Behaviour**: if the prize exists, belongs to a competition that is not in demo mode, and `numberOfPrizeLeft` is above `0`, it is reduced by one and the same prize in any linked competition is updated to match. Otherwise nothing changes.

**Success Response**:
- **Code**: 200 OK
- **Content**: the number `1` in every case

**Example Request**:
```http
PATCH /api/Competitions/Partner/123/user/456/prize/101 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
1
```

### Get Competition Opt-Ins

Gets the extra opt-in questions (for example marketing consent) for a competition, in display order.

**URL**: `/api/Competitions/Partner/{partnerId}/wof/{id}/optins`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long), `id` (long, the competition id; it must belong to the partner).

**Success Response**:
- **Code**: 200 OK
- **Content**: array of opt-in objects (`[]` if none)

| Field | Type | Description |
|-------|------|-------------|
| id | long | Opt-in id. Send it back in `extraOptIns` when entering |
| name | string or null | Short name |
| text | string or null | Text to show the user |
| order | integer | Display order |
| defaultOptIn | boolean | Whether the box starts ticked |
| extraOptInsType | integer | `0` optional, `1` must be ticked, `2` must be unticked |
| partnerCompetitions | object or null | Always `null` here |

**Example Request**:
```http
GET /api/Competitions/Partner/123/wof/789/optins HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
[
  {
    "id": 1,
    "defaultOptIn": false,
    "name": "Marketing",
    "text": "Send me offers",
    "order": 1,
    "extraOptInsType": 1,
    "partnerCompetitions": null
  }
]
```

### Spend Points on Competition

Spends a user's points to play a competition that has a point cost.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/compo/{compoId}/points/{points}`

**Method**: `PUT`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**:

| Name | Type | Required | Description | Rules/Allowed values |
|------|------|----------|-------------|----------------------|
| partnerId | long | Yes | The ID of the partner | |
| userId | long | Yes | The ID of the user | |
| compoId | long | Yes | The ID of the competition | |
| points | int | Yes | Points to spend | Whole number. The amount is spent exactly as sent; it is not checked against `pointCostForEntering`, so send the competition's cost |

**Behaviour**: points are taken from the user's unspent points, most recently earned first, until the amount is covered. The spend is recorded against the competition (so `pointCostForEntering` then shows `0` for this user in [Get Active Game Competitions for a User](#get-active-game-competitions-for-a-user)) and a spent event is queued for your [webhook subscriptions](SubscriptionsController-API-Documentation). If the user does not have enough, the points they do have are still spent and `allowedToUnlock` is `false`. Check `pointsAvailable` first.

**Success Response**:
- **Code**: 200 OK
- **Content**: `{ "allowedToUnlock": true | false }` (`true` if the full amount was covered)

**Example Request**:
```http
PUT /api/Competitions/Partner/123/user/456/compo/789/points/25 HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "allowedToUnlock": true
}
```

### Get Competition Statistics

Gets counts of competitions, entries and winners for a partner, and the user's own entries.

**URL**: `/api/Competitions/Partner/{partnerId}/user/{userId}/compostats`

**Method**: `GET`

**Auth required**: Yes (JWT Bearer)

**URL Parameters**: `partnerId` (long), `userId` (long).

**Success Response**:
- **Code**: 200 OK
- **Content**: object

| Field | Type | Description |
|-------|------|-------------|
| totalCompetitions | integer | Number of competitions the partner has |
| totalEntries | integer | Entries by all users across those competitions |
| totalWinners | integer | Winning entries in the **last** competition counted (it is not a sum across competitions) |
| totalMyCompetitions | integer | Number of the user's entries (same value as `totalMyEntries`) |
| totalMyEntries | integer | The user's entries |
| totalMyWinners | integer | The user's winning entries in the last competition counted |
| myEntries | array | The user's entries ([PartnerCompetitionsEntryList](#partnercompetitionsentrylist)) |

**Example Request**:
```http
GET /api/Competitions/Partner/123/user/456/compostats HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "totalCompetitions": 3,
  "totalEntries": 250,
  "totalWinners": 20,
  "totalMyCompetitions": 1,
  "totalMyEntries": 1,
  "totalMyWinners": 1,
  "myEntries": [
    {
      "dataEntryValues": null,
      "extraOptInValues": null,
      "dateEntered": "2026-03-10T15:30:45Z",
      "emailNotificationToAdminSent": false,
      "emailNotificationToWinnerSent": false,
      "entryDetailsJson": null,
      "elasticIndexed": false,
      "id": 12345,
      "isWinner": true,
      "partnerCompetitions": {
        "activityType": null,
        "anonymousUsers": false,
        "collectDataEntryData": true,
        "collectDataEntryLocation": 0,
        "demoMode": false,
        "description": "Spin the wheel for a chance to win",
        "endDate": "2026-08-31T23:59:59Z",
        "heroBannerImageUrl": null,
        "heroBannerImageUrlFileName": null,
        "heroBannerImageUrlImageId": null,
        "id": 789,
        "imageToUseInsteadOfRewardImageUrl": null,
        "imageToUseInsteadOfRewardImageUrlFileName": null,
        "imageToUseInsteadOfRewardImageUrlImageId": null,
        "loseDescription": "Better luck next time",
        "name": "Summer Spin",
        "numberOfEntriesAllowed": 1,
        "onlyCollectDataEntryWhereAnonoymous": false,
        "pointCostForEntering": 0,
        "pointsForEntering": 5,
        "reward": null,
        "rulesDescription": "Rules text",
        "rulesName": "Rules",
        "showImages": false,
        "showInCompetitionSwimLane": false,
        "showInHeroBanner": false,
        "startDate": "2026-06-01T00:00:00Z",
        "termsDescription": "Terms text",
        "termsName": "Terms",
        "termsOfUseDescription": null,
        "termsOfUseName": null,
        "type": 2,
        "useWinLevels": false,
        "winDescription": "You won!",
        "hoursBeforeUserCanWinAgain": 0,
        "playSounds": false,
        "miniumMemberLevel": "Basic",
        "memberLevelRules": 0,
        "formBasedComfirmationType": 0,
        "autoRedirectTimMs": 0,
        "formsRedirectUrl": null,
        "isAnonymousPartner": false,
        "showAsOnePanel": false,
        "hideFormIcons": false,
        "formBasedCtaImageUrl": null,
        "formBasedCtaImageUrlFileName": null,
        "formBasedCtaImageUrlImageId": null,
        "status": 1,
        "tooManyEntriesMessage": " <p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition.</p>\r\n\r\n                                <p>We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
        "tooManyEntriesForTimeBasedMessage": "<p>You are limited to a maximum of {compo.numberOfEntriesAllowed} entries for the {compo.name} competition in every {compo.hoursBeforeUserCanWinAgain} hours.</p>\r\n                                <p>You can enter again at {nextEntryTimeString}</p>\r\n                                <p> We appreciate your understanding and encourage you to return for future competitions and opportunities. Thank you for your participation.</p>",
        "branding": {
          "backGroundColour": "#333333",
          "pointerImageUrl": null,
          "pointerImageUrlFileName": null,
          "pointerImageUrlImageId": null,
          "backGroundFileName": null,
          "backGroundImageId": null,
          "backGroundImageUrl": null,
          "brandFontFamily": "Bilo",
          "brandFontSize": 20,
          "brandFontStyle": "normal",
          "brandFontWeight": "bold",
          "brandTextColour": "#FFFFFF",
          "centreImageUrl": null,
          "prizeToBrandGap": 50,
          "centreImageUrlFileName": null,
          "centreImageUrlImageId": null,
          "claimPrizeBackGroundColour": null,
          "claimPrizeTextColour": null,
          "claimPrizeTextStyle": 0,
          "claimYourPrizeScreenBackgroundColour": "#000000",
          "claimYourPrizeScreenColour": "#FFFFFF",
          "claimYourPrizeScreenTextStyle": 0,
          "fontFamily": "Bilo",
          "fontSize": 20,
          "fontStyle": "normal",
          "fontWeight": "bold",
          "id": 1,
          "innerBorderColor": "#30261a",
          "innerBorderWidth": 2,
          "innerRadius": 10,
          "outerBorderColor": "#eeeeee",
          "outerBorderWidth": 10,
          "pointerColour": "#FFFFFF",
          "pointerHeight": 67,
          "pointerPosition": 0,
          "pointerWidth": 50,
          "radiusLineColor": "#eeeeee",
          "radiusLineWidth": 3,
          "rulesBackGroundColour": "#FFFFFF",
          "rulesBackGroundColourTransparent": false,
          "rulesHeaderBackGroundColour": "#FFFFFF",
          "rulesHeaderBackGroundColourTransparent": false,
          "rulesHeaderTextColour": "#000000",
          "rulesHeaderTextStyle": 0,
          "rulesTextColour": "#000000",
          "rulesTextStyle": 0,
          "scatchCardBackgroundColour": "#000000",
          "scatchCardBackGroundColourTransparent": false,
          "scatchCardHeaderBackgroundColour": "#000000",
          "scatchCardHeaderBackGroundColourTransparent": false,
          "scatchCardHeaderTextColour": "#FFFFFF",
          "scatchCardHeaderTextStyle": 0,
          "scatchCardTextColour": "#FFFFFF",
          "scatchCardTextStyle": 0,
          "scratchInstructions": "Choose a tile and scratch to reveal your prize!",
          "scratchCardLayout": "Grid",
          "scratchSurfaceColour": "#C0C0C0",
          "scratchSurfacePatternColour": "#BBBBBB",
          "scratchSurfaceShowPattern": true,
          "scratchBrushSize": 40,
          "scratchRevealThreshold": 40,
          "scratchCardMaxWidth": 600,
          "scratchTileGap": 12,
          "scratchTileCornerRadius": 8,
          "scratchSingleCardAspectRatio": 1.5,
          "scratchKickerText": "Scratch and win",
          "scratchFootnoteText": "",
          "scratchRevealLinkText": "Tap to reveal instead",
          "scratchCoverTextColour": "#FFFFFF",
          "scratchCoverImageUrl": null,
          "scratchShowDefaultImage": true,
          "scratchShowTitle": true,
          "ballDropBoardImageUrl": null,
          "ballDropBoardGradientColour": null,
          "clawBackgroundImageUrl": null,
          "clawBackgroundGradientColour": null,
          "clawLossBallColour": null,
          "giftBoxStyle": "Gift",
          "giftBoxBackgroundColour": null,
          "giftBoxBackgroundGradientColour": null,
          "giftBoxBackgroundImageUrl": null,
          "giftBoxWinColour": null,
          "giftBoxLoseColour": null,
          "scratchHandColour": "#FFFFFF",
          "scratchBackgroundGradientColour": null,
          "scratchCoverImageSize": 100,
          "scratchCoverImageX": 50,
          "scratchCoverImageY": 50,
          "scratchCoverImageSizeDesktop": 100,
          "scratchCoverImageXDesktop": 50,
          "scratchCoverImageYDesktop": 50,
          "scratchKickerXDesktop": 50,
          "scratchKickerYDesktop": 20,
          "scratchTitleXDesktop": 50,
          "scratchTitleYDesktop": 38,
          "scratchInstructionsXDesktop": 50,
          "scratchInstructionsYDesktop": 62,
          "scratchFootnoteXDesktop": 50,
          "scratchFootnoteYDesktop": 84,
          "scratchKickerX": 50,
          "scratchKickerY": 20,
          "scratchTitleX": 50,
          "scratchTitleY": 38,
          "scratchInstructionsX": 50,
          "scratchInstructionsY": 62,
          "scratchFootnoteX": 50,
          "scratchFootnoteY": 84,
          "scratchCoverImageUrlFileName": null,
          "scratchCoverImageUrlImageId": null,
          "spinButtonBackGroundColour": "#000000",
          "spinButtonCta": "SPIN",
          "spinButtonTextColour": "#FFFFFF",
          "spinButtonTextStyle": 0,
          "spinDuration": 0.5,
          "spinningText": "GOOD LUCK",
          "termsBackGroundColour": "#FFFFFF",
          "termsBackGroundColourTransparent": false,
          "termsHeaderBackGroundColour": "#FFFFFF",
          "termsHeaderBackGroundColourTransparent": false,
          "termsHeaderTextColour": "#000000",
          "termsHeaderTextStyle": 0,
          "termsOfUsageBackGroundColour": "#FFFFFF",
          "termsOfUsageBackGroundColourTransparent": false,
          "termsOfUsageHeaderBackGroundColour": "#FFFFFF",
          "termsOfUsageHeaderBackGroundColourTransparent": false,
          "termsOfUsageHeaderTextColour": "#000000",
          "termsOfUsageHeaderTextStyle": 0,
          "termsOfUsageTextColour": "#000000",
          "termsOfUsageTextStyle": 0,
          "termsTextColour": "#000000",
          "termsTextStyle": 0,
          "textColour": "#FFFFFF",
          "textDistance": 55,
          "tooManyEntriesBackGroundColour": "#FFFFFF",
          "tooManyEntriesTextColour": "#000000",
          "tooManyEntriesTextStyle": 0,
          "whiteLabelTileBackGroundColour": "#333333",
          "whiteLabelTileTextColour": "#FFFFFF",
          "whileLabelTileHeight": null,
          "whileLabelTileWidth": null,
          "whileLabelTileBorderRounding": 0,
          "whileLabelTileTextPositionLeft": null,
          "whileLabelTileTextPositionTop": null,
          "whileLabelTileTextPositionBottom": null,
          "whileLabelTileTextPositionRight": null,
          "whileLabelTileShowText": true,
          "mobileBackGroundImageUrl": null,
          "showPegs": false,
          "pegsUseSegmentColours": true,
          "pegSize": 0,
          "clawReadyText": "READY?",
          "clawReadyColour": "",
          "clawReadySize": 0,
          "clawCountdownColour": "",
          "clawCountdownSize": 0,
          "clawCountdownText": "Get ready, the claw is about to drop!",
          "clawCountdownTextColour": "",
          "clawCountdownTextSize": 0,
          "clawGetReadyText": "Get ready\u2026",
          "clawSteerText": "Dropping\u2026",
          "clawGotOneText": "Got one!",
          "clawSlipText": "Oh no!",
          "clawStatusColour": "",
          "clawStatusSize": 0,
          "clawInstructions": "",
          "clawInstructionsColour": "",
          "clawInstructionsSize": 0,
          "clawSoCloseText": "SO CLOSE!",
          "clawSoCloseColour": "",
          "clawSoCloseSize": 0,
          "clawWinLabel": "WIN",
          "clawWinLabelColour": "",
          "clawLossLabel": "LOSS",
          "clawLossLabelColour": "",
          "clawBallLabelSize": 0,
          "clawPrizeLabel": "PRIZE",
          "clawPrizeLabelColour": "",
          "clawPrizeLabelSize": 0,
          "clawSlipChance": 50,
          "giftBoxCount": 6,
          "giftBoxColours": "",
          "giftBoxRibbonColour": "",
          "giftBoxInstructions": "",
          "giftBoxInstructionsColour": "",
          "giftBoxInstructionsSize": 0,
          "giftBoxOpeningText": "Opening\u2026",
          "giftBoxOpenedText": "Here it is!",
          "whackCharacter": "Mole",
          "whackTargetCount": 5,
          "whackTimeSeconds": 10,
          "skyCatchTargetPoints": 15,
          "skyCatchTimeSeconds": 30,
          "skyCatchSpeed": 3,
          "skyCatchItems": "",
          "skyCatchTheme": "",
          "froggerTargetCrossings": 3,
          "froggerTimeSeconds": 45,
          "froggerSpeed": 3,
          "hideCupCups": 3,
          "hideCupShuffles": 7,
          "hideCupSpeed": 3,
          "usePegGradient": false,
          "leftPanelBackGroundColourTransparent": true,
          "leftPanelBackGroundColourOpacity": 0.5,
          "leftPanelBackGroundColour": "#000000",
          "leftPanelTextColour": "#FFFFFF",
          "rightPanelBackGroundColourTransparent": true,
          "rightPanelBackGroundColourOpacity": 0.8,
          "rightPanelBackGroundColour": "#000000",
          "rightPanelTextColour": "#FFFFFF",
          "mobileBackGroundImageUrlFileName": null,
          "mobileBackGroundImageUrlImageId": null,
          "partnerCompetitions": null
        },
        "countries": null,
        "dataEntryFields": null,
        "linkedCompetitions": null,
        "masterPartnerCompetitions": null,
        "entries": null,
        "partner": null,
        "prizes": null,
        "swimLaneInnerLocations": null,
        "swimLaneLocations": null,
        "winLevels": null,
        "sounds": null,
        "extraOptIns": null,
        "orgUnits": null
      },
      "placed": 0,
      "pointsCalculatedForEntry": false,
      "pointsCalculatedForWin": false,
      "prizes": {
        "about": "Premium fitness watch",
        "pegColours": null,
        "backGroundColour": "#FFFFFF",
        "brandImage": "https://example.com/brand.png",
        "brandImageFileName": null,
        "brandImageImageId": null,
        "brandName": "Example Brand",
        "sendEmail": false,
        "emailSubject": null,
        "emailText": null,
        "emailFromAddress": null,
        "emailFromName": null,
        "claimPrizeExtraText": null,
        "claimPrizeButtonCta": "Claim Your Prize",
        "clickThroughLink": null,
        "clickThroughLinkOpenInNewWindow": true,
        "goStraightToWinnersPage": false,
        "discountCode": null,
        "discountText": null,
        "qrCode": null,
        "qrCodeFileName": null,
        "qrCodeImageId": null,
        "foreGroundColour": "#000000",
        "id": 101,
        "infoText": "Congratulations!",
        "isWinner": true,
        "lastWinDateStamp": null,
        "numberOfPrizeLeft": 4,
        "numberOfPrizesAvailable": 5,
        "order": 1,
        "prizeName": "First Prize",
        "terms": "Prize terms apply",
        "timeAfterWinUnitWinAgain": 0,
        "type": 2,
        "winChance": 0.1,
        "contiuneToSiteCTA": null,
        "oneTimeCodes": null,
        "partnerCompetitions": null
      },
      "user": {
        "dateJoined": "2025-11-02T10:15:00Z",
        "email": "user@example.com",
        "firstName": "Alex",
        "wearables": null,
        "id": 456,
        "isActive": true,
        "lastName": "Example",
        "pointSets": null,
        "username": "alex.example",
        "partner": null
      },
      "hasClaimedCode": false
    }
  ]
}
```

## Validation rules and errors

| Condition | Status | Body |
|-----------|--------|------|
| Missing, invalid or expired token (all endpoints except Get Competition Details) | 401 | Empty |
| A path or query value is not the right type (for example `userId=abc`, `ids=maybe`, `points=ten`) | 400 | Standard validation problem response (`title`: "One or more validation errors occurred.", with an `errors` object) |
| Malformed JSON body | 400 | Standard validation problem response |
| Competition not found when entering | 200 | Result code `-1` |
| Entry limit reached | 200 | Result code `-2` or `-3` |
| Mandatory opt-in not met | 200 | Result code `-4` (preload endpoint only) |
| Competition, prize, code or entry not found on the other endpoints | 200 | Not an error: an empty object, `""` or the number `1` depending on the endpoint |
| Form field id in `dataEntry` or the entry details body does not exist | 500 | No useful body |

## Common mistakes / tips

- Check the number returned by an entry call. `-1` to `-4` come back with HTTP `200`.
- Use `?ids=true` when you need the `entryId` (for [Update Entry Details](#update-entry-details)); without it you only get a number.
- You decide the prize: send the id of the prize your game produced. Send `prizeId` only when the user won, or omit it for a loss.
- [Get Competition Details](#get-competition-details) is not authenticated and returns the user's one-time codes. Do not call it from places that expose the response to other people.
- [Get Active Competitions](#get-active-competitions) includes draft competitions and all users' entries; prefer [Get Active Game Competitions for a User](#get-active-game-competitions-for-a-user) to show a user their options.
- Spend points first, then enter. [Spend Points on Competition](#spend-points-on-competition) does not enter the user; [Enter Competitions](#enter-competitions) does not charge the cost.
- Call [Calculate Points](#calculate-points) once per finished competition, because it does not mark winners as paid.
- Treat `GET .../prize/{prizeId}` as a write operation and store the code it returns.

Related pages: [Reward Points End Points](RewardPointsController-API-Documentation), [Leader Boards End Points](LeaderBoardsController-API-Documentation), [Subscriptions End Points](SubscriptionsController-API-Documentation), [Authorization](Authentication-API-Documentation).

## Models

### CompetitionEnterRequest

Request body for [Enter Competitions](#enter-competitions).

| Property | Type | Required | Description | Rules/Allowed values |
|----------|------|----------|-------------|----------------------|
| competitionId | long | Yes | The ID of the competition to enter | An unknown id returns result `-1` |
| prizeId | long | No | The prize the user won | Omit or `null` for no prize |

### EnterCompetitionResponse

Returned by the entry endpoints when `ids=true`.

| Property | Type | Description |
|----------|------|-------------|
| entryId | long | The ID of the new entry (`0` when no entry was created) |
| numberOfEntries | int | Result code (see [Enter Competitions](#enter-competitions)); `0` or more means success |
| userId | string or null | The entering user's key. Only filled by the preload endpoint (anonymous and form-based entries); `null` otherwise |

### PartnerCompetitions

A competition. Every property is shown in the examples. Main properties:

| Property | Type | Description |
|----------|------|-------------|
| id | integer | Competition id |
| name, description | string or null | Display text |
| type | integer | Competition type, see [Enumerations](#enumerations) |
| startDate, endDate | date-time or null | When the competition runs (null = no limit) |
| status | integer | `0` draft, `1` live |
| numberOfEntriesAllowed | integer | Entries allowed per user |
| hoursBeforeUserCanWinAgain | number | Hours before a user may play again (`0` = not used) |
| pointCostForEntering | integer | Points a user spends to play |
| pointsForEntering | integer | Points a user earns for entering |
| useWinLevels, winLevels | boolean, array | Points for finishing places (`place`, `pointsForPlace`) |
| prizes | array | The prizes (see below) |
| dataEntryFields | array | Form fields to collect (`id`, `fieldLabel`, `fieldSlug`, `fieldType`, `isMandatory`, `order`, `width`, `toolTip`, `information`, `dropDownItems`) |
| extraOptIns | array | Opt-in questions |
| branding | object | Colours, fonts, images and texts used to draw the competition |
| countries | array | Countries the competition is limited to |
| reward | object or null | The linked reward (`id`, `title`, `brandName`, `rewardImageUrl`, ...) |
| activityType | object or null | The linked activity type |
| entries | array or null | Entries (only the user's own on [Get Competition Details](#get-competition-details); all users' on the list endpoints) |
| miniumMemberLevel, memberLevelRules | string, integer | Member level restriction (spelling as returned) |
| demoMode, anonymousUsers, collectDataEntryData, collectDataEntryLocation | | Behaviour flags, see below |
| termsName/Description, rulesName/Description, termsOfUseName/Description, winDescription, loseDescription | string or null | Texts to show the user |
| heroBannerImageUrl, imageToUseInsteadOfRewardImageUrl and their `...FileName` / `...ImageId` | string or null | Images |
| tooManyEntriesMessage, tooManyEntriesForTimeBasedMessage | string | Messages to show when the entry limit is reached. They contain placeholders such as `{compo.name}` |

Prize properties: `id`, `prizeName`, `about`, `brandName`, `brandImage`, `type` (see [Enumerations](#enumerations)), `isWinner` (`false` for a "no win" segment), `winChance`, `numberOfPrizesAvailable`, `numberOfPrizeLeft`, `currentlyCanWin`, `order`, `terms`, `infoText`, `discountCode`, `discountText`, `qrCode`, `claimPrizeButtonCta`, `clickThroughLink`, `oneTimeCodes` (the requesting user's codes: `code`, `status`, `dateUsed`, `creationDate`) and the display and email settings shown in the example.

`collectDataEntryLocation`: `0` none, `1` before the spin, `2` after the spin, `3` form based. `memberLevelRules`: `0` minimum level and above, `1` exact level only. `formBasedComfirmationType`: `0` success message, `1` success message and redirect, `2` redirect, `3` success message and automatic redirect.

### PartnerCompetitionsEntryList

One entry by one user.

| Property | Type | Description |
|----------|------|-------------|
| id | integer | Entry id |
| dateEntered | date-time | When the entry was made |
| isWinner | boolean | Whether the entry won a prize |
| placed | integer | Final place (for competitions with win levels), `0` if not set |
| hasClaimedCode | boolean | Whether the user has claimed their prize code or supplied their details |
| prizes | object or null | The prize won |
| partnerCompetitions | object or null | The competition |
| user | object or null | The entrant |
| dataEntryValues | array or null | The form values (see below) |
| extraOptInValues | array or null | Opt-in answers |
| pointsCalculatedForEntry, pointsCalculatedForWin | boolean | Points processing flags |
| emailNotificationToAdminSent, emailNotificationToWinnerSent, elasticIndexed | boolean | Notification flags |
| entryDetailsJson | string or null | Additional entry details if stored |

### PartnerCompetitionsDataEntryFieldValues

A value for a competition form field. Used in the request bodies of [Enter Competitions with Details (Preload)](#enter-competitions-with-details-preload) and [Update Entry Details](#update-entry-details).

| Property | Type | Required | Description | Rules/Allowed values |
|----------|------|----------|-------------|----------------------|
| id | integer | No | Id of the stored value | Ignored on requests |
| dataEntryFields | object | Yes | The form field. Send at least `id` | The field must exist. For the preload endpoint also send `fieldType` (`3` = email) and `fieldSlug` so the email and names can be recognised |
| value | string | Yes | The value entered | For checkbox fields use `"true"` / `"false"`; for dropdown fields use one of the field's `dropDownItems` values |
| partnerCompetitionsEntryList | object or null | No | Back reference | `null` |

### Enumerations

| Name | Values |
|------|--------|
| Competition `type` | `0` Activity, `1` Standalone, `2` WheelOfFortune, `3` FruitMachine, `4` ScratchCard, `5` WackAMole, `6` FormBased, `7` BallDrop, `8` ClawMachine, `9` GiftBox, `10` SkyCatch, `11` CapsuleMachine, `12` Frogger, `13` HideTheCup |
| Prize `type` | `0` Generic, `1` DiscountCode, `2` OneTimeUseCodes, `3` AutomaticallyApplied, `4` QRCode, `5` OneTimeUseQrCodes |
| Form field `fieldType` | `0` Text, `1` Number, `2` Date, `3` Email, `4` Checkbox, `5` Dropdown |
| Competition `status` | `0` Draft, `1` Live |
| Opt-in `extraOptInsType` | `0` None, `1` MandatoryNeedsToBeChecked, `2` MandatoryNeedsToBeUnchecked |
