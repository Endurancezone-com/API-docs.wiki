### Cancel member

To cancel a member use the following endpoint and json fields. Either an ```EmailAddress``` or ```PartnerMemberId``` must be specified to identify the member that should be cancelled.

```[POST] /v2/CancelMember```
#### HTTP Response Values

````
    HTTP - 200 - Succesfull creation of a new member
    HTTP - 400 - The payload sent is not correct or valid
    HTTP - 404 - Either the email address or the Partner Member Id used could not be found
````
Canceling a membership  by POSTINGing to the following JSON body to the endpoint: 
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


A successful response looks like: 

```
{
    "ResultDetails": "Member subscription cancelled successfully",
    "MemberUrl": "200-OK",
    "Member": {
        "RenewalDate": "2025-05-27",
        "API": "Members",
        "JoinDate": "2024-05-28",
        "ResultDetails": "Lookup Results",
        "Result": "200-OK",
        "MemberURL": "",
        "MemberLevel": "Basic",
        "LastName": "YtKxlpbKzjkqHy38VoO4",
        "Status": "Cancelled",
        "FirstName": "YtKxlpbKzjkqHy38VoO4",
        "EmailAddress": "ytkxlpbkzjkqhy38voo4@endurancezone.com_cancelled",
        "Id": 15140134
    }
}
```


### Cancel member By Member Id

```[PATCH] /v2/CancelMember/member/{{memberId}}```
#### HTTP Response Values

````
    HTTP - 200 - Succesfull creation of a new member
    HTTP - 400 - The payload sent is not correct or valid
    HTTP - 404 - Either the email address or the Partner Member Id used could not be found
````

| Route Parameter        | Description															|
| ----------        | -------------															|
| memberId      | Member's Id, can be retrieved from look up Apis - Required										|



A successful response looks like: 

```
{
    "ResultDetails": "Member subscription cancelled successfully",
    "MemberUrl": "200-OK",
    "Member": {
        "RenewalDate": "2025-05-27",
        "API": "Members",
        "JoinDate": "2024-05-28",
        "ResultDetails": "Lookup Results",
        "Result": "200-OK",
        "MemberURL": "",
        "MemberLevel": "Basic",
        "LastName": "YtKxlpbKzjkqHy38VoO4",
        "Status": "Cancelled",
        "FirstName": "YtKxlpbKzjkqHy38VoO4",
        "EmailAddress": "ytkxlpbkzjkqhy38voo4@endurancezone.com_cancelled",
        "Id": 15140134
    }
}
```