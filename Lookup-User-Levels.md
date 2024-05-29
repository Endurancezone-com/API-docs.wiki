### Lookup user

Use the following endpoint and form fields to fetch all users at the specified level.

#### HTTP Response Values

````text
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - Level specified was not found
    HTTP - 400 - Page size too large
````

`[GET] /v2/users/levels/{{level}}`

| Route Paremeter        | Description               |
| ----------        | -------------               |
| level      | Acceptable values are: ````Basic````, ````Basic Plus````, ````Premium````, ````Premium Plus ````          |

| Query String Paremeter        | Description               |
| ----------        | -------------               |
| page      | Optional - defaults to 0|
| pageSize     | Optional - defaults to 100, maximum page size 1000 |
| Status     | Optional - ````Active````, ````Cancelled````, defaults to all statuses |

A typical response would be:

```json
[{
    "id": 15140131,
    "loginUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "level": "Basic",
    "firstName": "FirstName",
    "lastName": "LastName",
    "status": "Active",
    "emailAddress": "test@endurancezone.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
},
{
    "id": 15140132,
    "loginUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "level": "Basic",
    "firstName": "FirstName",
    "lastName": "LastName",
    "status": "Cancelled",
    "emailAddress": "test2@endurancezone.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
}]
```
