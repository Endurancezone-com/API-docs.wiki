# Lookup user

Use the following endpoint and form fields to retrieve information related to a specific user. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the user that is being looked up.

## HTTP Response Values

````text
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - Either the email address or the Partner User Id used could not be found
````

```[GET] /v2/users?EmailAddress={{emailAddress}}&PartnerMemberId={{ID}}```

| Query String Parameter        | Description               |
| ----------        | -------------               |
| EmailAddress      | User's email address            |
| PartnerMemberId   | Your unique identifier for this user                             |

A typical response would be:

```json
{
    "identifier": 15006401,
    "joinDate": "2023-12-06",
    "memberURL": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "memberLevel": "Basic",
    "lastName": "LastName",
    "status": "Active",
    "firstName": "FirstName",
    "emailAddress": "newone@test.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
}
```

## Lookup user by Id

Use the following endpoint and form fields to retrieve information related to a specific user. userId  must be specified to identify the user that is being looked up.

## HTTP Response Values (Lookup user by Id)

````json
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - Either the email address or the Partner User Id used could not be found
````

```[GET] /v2/users/{{identifier}}```

| Route Parameter        | Description               |
| ----------        | -------------               |
| identifier      | User's Id            |

A typical response would be:

```json
{
    "identifier": 15006401,
    "joinDate": "2023-12-06",
    "memberURL": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "memberLevel": "Basic",
    "lastName": "LastName",
    "status": "Active",
    "firstName": "FirstName",
    "emailAddress": "newone@test.com",
    "country": "UK",
    "partnerMemberId": "your-identifier"
}
```
