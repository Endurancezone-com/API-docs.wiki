# Lookup user

## Lookup user by id
Use the following endpoint and form fields to retrieve information related to a specific user. Id must be specified to identify the user that is being looked up.

### HTTP Response Values

````json
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - The user with the specified id could not be found
````

`[GET] /v2/users/{{id}}`

| Route Parameter        | Description               |
| ----------        | -------------               |
| id      | User's Id            |

A typical response would be:

```json
{
    "id": 15006401,
    "joinDate": "2023-12-06",
    "loginUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "level": "Basic",
    "lastName": "LastName",
    "status": "Active",
    "firstName": "FirstName",
    "emailAddress": "newone@test.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
}
```

## Lookup by email address or partner member id

Use the following endpoint to retrieve information related to a specific user. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the user that is being looked up.

### HTTP Response Values

````text
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - Either the email address or the PartnerMemberId used could not be found
````

`[GET] /v2/users?EmailAddress={{emailAddress}}&PartnerMemberId={{ID}}`

| Query String Parameter        | Description               |
| ----------        | -------------               |
| EmailAddress      | User's email address            |
| PartnerMemberId   | Your unique identifier for this user                             |

A typical response would be:

```json
{
    "id": 15006401,
    "joinDate": "2023-12-06",
    "loginUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "level": "Basic",
    "lastName": "LastName",
    "status": "Active",
    "firstName": "FirstName",
    "emailAddress": "newone@test.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
}
```


