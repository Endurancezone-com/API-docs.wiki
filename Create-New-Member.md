### Create new member

A new member is created by POSTing the following JSON body to the endpoint: 

#### HTTP Response Values

````
    HTTP - 201 - Successful creation of a new member
    HTTP - 400 - The payload sent is not correct or valid
````
```[POST] /v2/members```

````
{
    "emailAddress": "email@endurancezone.com",
    "partnerMemberId" : "id",
    "firstName" : "FirstName",
    "lastName" : "LastName",
    "country" :"UK",
    "memberLevel" :"Basic"
}
````

| Name        | Description															                  |
| ----------        | -------------															                  |
| FirstName         | Member first name														                  |
| LastName          | Member last name                                                                        |
| EmailAddress      | Member's email address												                  |
| PartnerMemberId   | (Optional) Your unique identifier for this member	                                      |
| Country           | Acceptable values are: ```USA```, ```UK```, ```Canada```, ```Europe``` , ```Mexico```, ```Australia```, ```New Zealand```, ```Africa```, ```India```, ```Dubai```, ```Austria```, ```Belgium```, ```Bulgaria```, ```Switzerland```, ```Germany```, ```Denmark```, ```Spain```, ```France```, ```Ireland```, ```Italy```, ```Luxembourg```, ```Monaco```, ```Netherlands```, ```Norway```, ```Sweden```, ```Singapore```, ```South Africa```, ```UAE```    -      *additional countries can be enabled as part of the onboarding	  |
| MemberLevel       | Acceptable values are: ```Basic```, ```Basic Plus```, ```Premium```, ```Premium Plus``` |

All fields are required.

A successful response looks like:
```
{
    "ResultDetails": "Member created successfully",
    "MemberUrl": "https://rewards.client.com/preload/client?iframe=ffe2SLrm4qrvyulsci",
       "Member": {
        "MemberURL": "https:///preload/sport80?iframe=4a73bchuqo5k5qh",
        "MemberLevel": "Basic",
        "LastName": "wZYCtDggWbIIaWFpbeeU",
        "Status": "Active",
        "FirstName": "wZYCtDggWbIIaWFpbeeU",
        "EmailAddress": "wzyctdggwbiiawfpbeeu@endurancezone.com",
        "Id": 15140131
    }
}
```