# Reporting

Statistics on page and reward usage.

## HTTP Response Values

````text
    200 - Successful call of the api
    400 - Invalid query string parameters
````

`[GET] /v2/meta?fromDate=2020-01-01&toDate=2020-01-01`


| Name        | Description                                 |
| ----------        | -------------                                 |
| fromDate| (required) The start date to base the statistics on                                |
| toDate| (required) The end date to base the statistics on                                                                         |

A successful response looks like:

`HTTP/1.1 200 Ok`

`Location: https://api.myezrewards.com/v2/meta/`

```json
{
  "totalLogins": 0,
  "activities": [
    {
      "title": "string",
      "total": 0,
      "type": "string",
      "uniqueUsers": 0,
      "brand": "string"
    }
  ],
  "impressions": [
    {
      "title": "string",
      "total": 0,
      "type": "string",
      "brand": "string"
    }
  ]
}
```
