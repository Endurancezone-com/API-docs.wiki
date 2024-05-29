# Cancel user

To cancel a user use the following endpoint and json fields must be specified to identify the user that should be cancelled.

```[PATCH] /v2/users/{{identifier}}/cancel```

## HTTP Response Values

````text
    HTTP - 200 - Successful cancellation of the user
    HTTP - 400 - The user could not be cancelled
    HTTP - 404 - User identifier supplied could not be found
````

| Route Parameter        | Description               |
| ----------        | -------------               |
| identifier      | User's identifier, can be retrieved from look up Apis - Required          |

