# Cancel user

To cancel a user use the following endpoint and json fields must be specified to identify the user that should be cancelled.

## Cancel user By User Id

```[PATCH] /v2/users/{{identifier}}/cancel```

## HTTP Response Values

````text
    HTTP - 200 - Successful cancellation of a new user
    HTTP - 400 - The user could not be cancelled
    HTTP - 404 - User identifier supplied could not be found
````

| Route Parameter        | Description               |
| ----------        | -------------               |
| memberId      | User's identifier, can be retrieved from look up Apis - Required          |

A successful response looks like:

```json
{
    "ResultDetails": "User subscription cancelled successfully",
    "MemberUrl": "200-OK",
    "User": {
        "RenewalDate": "2025-05-27",
        "API": "Members",
        "JoinDate": "2024-05-28",
        "loginUrl": "",
        "level": "Basic",
        "LastName": "lastName",
        "Status": "Cancelled",
        "FirstName": "FirstName",
        "EmailAddress": "ytkxlpbkzjkqhy38voo4@endurancezone.com_cancelled",
        "identifier": 15140134
    }
}
```
