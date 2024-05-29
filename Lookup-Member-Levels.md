### Lookup member

Use the following endpoint and form fields to retrieve information related to a specific member. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the member that is being looked up.


#### HTTP Response Values

````
    HTTP - 200 - Succesfull lookup and find of members details
    HTTP - 404 - No members found with the search criteria
    HTTP - 400 - Page size too large
````

```[GET] /lookupmember/level/{{level}}```

| Route Paremeter        | Description															|
| ----------        | -------------															|
| level      | Acceptable values are: ````Basic````, ````Basic Plus````, ````Premium````, ````Premium Plus	````										|

| Query String Paremeter        | Description															|
| ----------        | -------------															|
| page      | Optional - defaults to 0|
| pageSize     | Optional - defaults to 100, maximum page size 1000	|
| Status     | Optional - ````Active````, ````Inactive````, ````Cancelled````, defaults all statuses	|

A typical response would be:
```
[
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
},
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
]

```