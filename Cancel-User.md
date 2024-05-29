# Cancel user

To cancel a user use the following endpoint specify the identifier of the user that should be cancelled.

`[PATCH] /v2/users/{{identifier}}/cancel`

## HTTP Response Values

````text
    200 - Successful cancellation of the user
    400 - The user could not be cancelled
    404 - User identifier supplied could not be found
````

| Route Parameter        | Description               |
| ----------        | -------------               |
| identifier      | User's identifier, can be retrieved from look up Apis - Required          |

