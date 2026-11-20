# Partner FAQs API Documentation

This page documents the Partner FAQs endpoint of the EZ Loyalty Points API.

## Table of Contents

- [Authentication](#authentication)
- [What this does / when to use it](#what-this-does--when-to-use-it)
- [Endpoints](#endpoints)
  - [Get Partner Sections](#get-partner-sections)
- [Validation rules and errors](#validation-rules-and-errors)
- [Common mistakes / tips](#common-mistakes--tips)

## Authentication

All endpoints in the Partner FAQs API require a bearer token. Get one from [Authentication](Authentication-API-Documentation) and send it in the `Authorization` header. Tokens are valid for 5 minutes.

```
Authorization: Bearer {your_jwt_token}
```

## What this does / when to use it

Each partner can publish a help page made of titled **sections** of content (HTML). Call this endpoint to fetch that content, together with the display settings (index menu, accordion) needed to render it. Whether the FAQ screen should be shown at all is controlled by the `FAQS` feature flag, see [Get Partner Flags](PartnerController-API-Documentation#get-partner-flags). Colours for the FAQ page are in the branding (`brandingFaqsBasePage`, `brandingFaqsMenu`, `brandingFaqsSections`), see [Branding End Points](BrandingController-API-Documentation).

Always use your own partner ID.

## Endpoints

### Get Partner Sections

Retrieves the FAQ content for a partner: the display settings and the sections in display order.

**URL**: `/api/PartnerFaqs/Partner/{partnerId}`

**Method**: `GET`

**Auth required**: Yes (bearer token)

**URL Parameters**:

| Name | Type | Required | Description | Rules |
|------|------|----------|-------------|-------|
| `partnerId` | integer (int64) | Yes | The ID of the partner | Whole number, otherwise `400`. |

**Success Response**:
- **Code**: 200 OK
- **Content**: a single JSON **object** (not an array)

| Field | Type | Description | Rules / Allowed values |
|-------|------|-------------|------------------------|
| `id` | integer | ID of the FAQ content record | `0` if the partner has no FAQ content |
| `indexMenuPosition` | integer | Where to put the index menu relative to the content | `0` Top, `1` Bottom, `2` Left, `3` Right |
| `showIndexMenu` | boolean | Whether to show an index menu listing the sections | |
| `useAccordian` | boolean | Whether sections should be shown as an expandable accordion (property name is spelled exactly like this) | |
| `sections` | array | The sections, sorted by `order` ascending (empty if none) | See below |

Each item in `sections`:

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Section ID |
| `sectionName` | string | Section title (max 500 characters) |
| `htmlContent` | string | The section body as HTML. Render it as HTML and sanitise it according to your own security policy. |
| `author` | string | Who wrote the section (max 255 characters) |
| `order` | integer | Display order, lowest first |
| `dateCreated` | string (date-time, UTC) | When the section was created |

If the partner has no FAQ content (or does not exist) the response is still `200 OK` with `id` `0`, `showIndexMenu` `false`, `useAccordian` `false`, an empty `sections` array and `indexMenuPosition` `2` (Left).

**Example Request**:
```http
GET /api/PartnerFaqs/Partner/{partnerId} HTTP/1.1
Host: your-api-domain.com
Authorization: Bearer {your_jwt_token}
```

**Example Response**:
```json
{
  "id": 4,
  "indexMenuPosition": 2,
  "sections": [
    {
      "author": "Example Author",
      "dateCreated": "2025-01-15T09:30:00Z",
      "htmlContent": "<p>You earn points by completing activities such as running and cycling.</p>",
      "id": 101,
      "order": 1,
      "sectionName": "How do I earn points?"
    },
    {
      "author": "Example Author",
      "dateCreated": "2025-01-15T09:35:00Z",
      "htmlContent": "<p>Use the Rewards section to spend your points.</p>",
      "id": 102,
      "order": 2,
      "sectionName": "How do I redeem my points?"
    }
  ],
  "showIndexMenu": true,
  "useAccordian": true
}
```

## Validation rules and errors

| Code | When | Body |
|------|------|------|
| 200 OK | Success, including an unknown `partnerId` (empty content) | See above |
| 400 Bad Request | `partnerId` is not a whole number | Standard problem-details JSON |
| 401 Unauthorized | Token missing, malformed or expired | Empty |
| 500 Internal Server Error | Unexpected error | Error response |

## Common mistakes / tips

- **Expecting an array of sections with questions and answers.** The response is one object; each section has a title (`sectionName`) and an HTML body (`htmlContent`). There is no separate question/answer structure.
- **Expecting a 404 for a partner without FAQs.** You get `200` with an empty `sections` array.
- **Showing the FAQ page when the flag is off.** Check the `FAQS` flag with [Get Partner Flags](PartnerController-API-Documentation#get-partner-flags).
- **Reading `indexMenuPosition` as text.** It is a number; use the table above.
- **Sorting yourself.** Sections already arrive in display order.
