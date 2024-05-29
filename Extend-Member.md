### Extend member

Extend a membership will set the renewal date to one year from the current date and will set the member status to ‘Active’.

#### HTTP Response Values

````
    HTTP - 200 - Succesfull renewal
    HTTP - 404 - Member Id supplied could not be found
````

```[PATCH] /v2/renewmember/{{memberId}}}```

| Route Paremeter        | Description															|
| ----------        | -------------															|
| memberId      | The Id of the member - use lookup Apis, to get Member Id|

Extending a membership is done by PATCHing to the following JSON body to the endpoint: 
````

{
    "RenewDate" : {{UTC Date Time}}}
}
````


| Field        | Description															|
| ----------        | -------------															|
| RenewDate         | ```UTC Date Time```	(optional - defaults to a year from now)										|

A successful response looks like: 

```
{
    "ResultDetails": "Member subscription renewed successfully",
    "MemberUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
     "Member": {
        "RenewalDate": "2025-05-27",
        "API": "Members",
        "JoinDate": "2024-04-25",
        "ResultDetails": "Lookup Results",
        "Result": "200-OK",
        "MemberURL": "https:///preload/sport80?iframe=vgnppl6vhJpUq1q2EaPV",
        "MemberLevel": "Basic",
        "LastName": "LASTNAME",
        "Status": "Active",
        "FirstName": "FIRSTNAME",
        "EmailAddress": "EMAIL@endurancezone.com",
        "Id": 15006401
    }
}
```