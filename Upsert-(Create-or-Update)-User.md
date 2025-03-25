## Upsert (Create or Update) User

A user can be created or updated (upsert operation) by POSTing the following JSON body to the endpoint:

### HTTP Response Values
- 200 - Successful creation or update of a user
- 400 - The payload sent is not correct or valid

[POST] /v2/users/upsert

```json
{
    "EmailAddress": "email@endurancezone.com",
    "PartnerMemberId" : "your-identifier",
    "FirstName" : "FirstName",
    "LastName" : "LastName",
    "Country" :"UK",
    "Level" :"Basic",
    "OrgUnitLevels" : [
       "London Gymn",
       "Bristol Gymn"
    ]
}
```

| Name | Description |
|------|-------------|
| FirstName | User first name |
| LastName | User last name |
| EmailAddress | User's email address |
| PartnerMemberId | (Optional) Your unique identifier for this user |
| Country | (Optional) Acceptable values are: USA, UK, Canada, Europe, Mexico, Australia, New Zealand, Africa, India, Dubai, Austria, Belgium, Bulgaria, Switzerland, Germany, Denmark, Spain, France, Ireland, Italy, Luxembourg, Monaco, Netherlands, Norway, Sweden, Singapore, South Africa, UAE - *additional countries can be enabled as part of the onboarding |
| Level | Acceptable values are: Basic, Basic Plus, Premium, Premium Plus |
| OrgUnitLevels | list of strings, that break the members down into sub groups of your company, only needed if you are sub categorizing your members |

### A successful response looks like:
```
HTTP/1.1 200 OK

{
    "identifier": 15140131,
    "loginUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "level": "Basic",
    "firstName": "FirstName",
    "lastName": "LastName",
    "status": "Active",
    "emailAddress": "test@endurancezone.com",
    "country": "UK",
    "partnerMemberId": "your-identifier",
    "action": "Update"
}
```

The "action" field in the response indicates whether a new user was created ("New") or an existing user was updated ("Update").
