# Endurance Zone API - Version 2


## Endpoints

### Create new member - [POST /v2/newmember](Create-New-Member)
### Renew member - [PATCH /v2/renewmember](Renew-Member)
### Manage member - [PATCH /v2/managemember](Manage-Member)
### Cancel member - [POST /v2/CancelMember](Cancel-Member)


### Lookup member

Use the following endpoint and form fields to retrieve information related to a specific member. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the member that is being looked up.


#### HTTP Response Values

````
    HTTP - 200 - Succesfull lookup and find of members details
    HTTP - 404 - Either the email address or the Partner Member Id used could not be found
````

```[GET] /lookupmember/EmailAddress={{emailAddress}}&PartnerMemberId={{ID}}```

| Query String Paremeter        | Description															|
| ----------        | -------------															|
| EmailAddress      | Member's email address												|
| PartnerMemberId   | Your unique identifier for this member	                            |


A typical response would be:
```
{
    "RenewalDate": "2024-12-05",
    "API": "Members",
    "JoinDate": "2023-12-06",
    "ResultDetails": "Lookup Results",
    "Result": "200-OK",
    "Identifier": 8791480,
    "MemberURL": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
    "MemberLevel": "Basic",
    "LastName": "LastName",
    "Status": "Active",
    "FirstName": "FirstName",
    "EmailAddress": "newone@test.com",
    "Id": 15006401
}
```