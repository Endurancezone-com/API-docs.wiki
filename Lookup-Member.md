### Lookup member

Use the following endpoint and form fields to retrieve information related to a specific member. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the member that is being looked up.


#### HTTP Response Values

````
    HTTP - 200 - Successful lookup of members details
    HTTP - 404 - Either the email address or the Partner Member Id used could not be found
````

```[GET] /v2/members?EmailAddress={{emailAddress}}&PartnerMemberId={{ID}}```

| Query String Parameter        | Description															|
| ----------        | -------------															|
| EmailAddress      | Member's email address												|
| PartnerMemberId   | Your unique identifier for this member	                            |


A typical response would be:
```
{
    "id": 15006401,
    "joinDate": "2023-12-06",
    "memberURL": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "memberLevel": "Basic",
    "lastName": "LastName",
    "status": "Active",
    "firstName": "FirstName",
    "emailAddress": "newone@test.com"
}
```