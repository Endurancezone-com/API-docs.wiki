# Orginisation Units

Gets the Org Units and their levels that are configured

## HTTP Response Values

````text
    200 - Successful call of the api
    400 - Invalid query string parameters
````

`[GET] /v2/meta/orgunitlevels`


A successful response looks like:

`HTTP/1.1 200 Ok`

`Location: https://api.myezrewards.com/v2/meta/orgunitlevels`

```json
[
    {
        "Name": "Locations",
        "Children": [
            {
                "Name": "Leamington",
                "Children": []
            },
            {
                "Name": "Leicester",
                "Children": []
            }
        ]
    }
]
```


