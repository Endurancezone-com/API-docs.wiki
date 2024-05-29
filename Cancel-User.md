### Cancel user

To cancel a user use the following endpoint and json fields must be specified to identify the user that should be cancelled.

### Cancel user By User Id

```[PATCH] /v2/users/{{id}}/cancel```

#### HTTP Response Values

````text
    HTTP - 200 - Successful cancellation of the user
    HTTP - 400 - The user could not be cancelled
    HTTP - 404 - User Id supplied could not be found
````

| Route Parameter        | Description               |
| ----------        | -------------               |
| id      | User's Id, can be retrieved from look up Apis - Required          |

