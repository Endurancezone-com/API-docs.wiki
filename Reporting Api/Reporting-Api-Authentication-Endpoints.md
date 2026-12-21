# Authentication End Points

These two endpoints are how you sign in. You send your **API key**, and the API gives you a **Bearer token** to use on every other call. For the full story of how tokens work and how to handle expiry, read the [Authentication](Reporting-Api-Authentication) guide.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/authentication/getauthtoken` | Exchange your API key for a Bearer token (valid 24 hours) |
| `GET` | `/api/authentication/partners` | Check your API key; returns your own partner record |

## Authentication

Unlike every other endpoint, these two use the **API key**, not a Bearer token. Send it in the `apikey` header:

```text
apikey: <your-api-key>
```

A Bearer token is **not** accepted here, and an API key is not accepted anywhere else. Keep your API key secret.

---

## Get a token: `GET /api/authentication/getauthtoken`

### Example

```text
curl "https://reporting.api.myezrewards.com/api/authentication/getauthtoken" \
  -H "apikey: <your-api-key>"
```

### Response

```json
{
  "token": "<long-token-string>",
  "partnerId": "123",
  "partnerName": "Your Organisation",
  "expiresIn": "24 hours",
  "usage": "Add to request header: Authorization: Bearer {token}"
}
```

| Field | Meaning |
|---|---|
| `token` | The Bearer token. Send it as `Authorization: Bearer <token>` on every other call. |
| `partnerId` | Your partner id (as text) |
| `partnerName` | Your organisation name |
| `expiresIn` | How long the token lasts: 24 hours |
| `usage` | A reminder of how to send the token |

Request a new token when it expires (you will get `401`), or at the start of each scheduled job.

---

## Check your key: `GET /api/authentication/partners`

A quick way to confirm your API key is valid before you build anything. It returns **only your own partner record**.

### Example

```text
curl "https://reporting.api.myezrewards.com/api/authentication/partners" \
  -H "apikey: <your-api-key>"
```

```json
{
  "partners": [ { "id": 123, "partnerName": "Your Organisation", "apiKeyHint": "f3a9" } ],
  "message": "Use your API key in the 'apikey' header to call /api/authentication/getauthtoken"
}
```

| Field | Meaning |
|---|---|
| `partners` | A list with one item, your own partner |
| `partners[].id` | Your partner id (number) |
| `partners[].partnerName` | Your organisation name |
| `partners[].apiKeyHint` | The last four characters of your API key, so you can tell which key you used. The full key is never returned |
| `message` | A reminder of how to use your key |

## Errors

| Status | When |
|---|---|
| `401` | API key missing, wrong, or sent to the wrong endpoint (for example a Bearer token) |

## Notes and gotchas

- The header is named `apikey`. Upper or lower case in the key itself does not matter.
- The response never contains your API key, only the last four characters.
- A key you have just had changed or removed can keep working for a few hours because partner details are remembered briefly by the API.

## See also

- [Summary of End Points](Reporting-Api-Summary)
- [Authentication guide](Reporting-Api-Authentication) | [Quick Start](Reporting-Api-Quick-Start)
