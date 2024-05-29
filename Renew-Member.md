### Renew member

Renewing a subscription will set the renewal date to one year from the current date and will set the member status to ‘Active’. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the member that should be renewed.

#### HTTP Response Values

````
    HTTP - 200 - Succesfull renewal
    HTTP - 404 - Either the email address or the Partner Member Id used could not be found
````

```[PATCH] /v2/renewmember```

A renewal of a membership is created by PATCHing to the following JSON body to the endpoint: 
````

{
    "EmailAddress": "email@emai.com",
    "PartnerMemberId" : ID
}
````


| Field        | Description															|
| ----------        | -------------															|
| EmailAddress      | Member's email address												|
| PartnerMemberId   | Your unique identifier for this member	                            |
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