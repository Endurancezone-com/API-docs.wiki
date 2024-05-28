
# Authorisation

In order to use the Endurance Zone API your application will need a valid API key. For security reasons different keys are required for different environments.

The API key should be used in all calls to the API by providing it in the ```ApiKey``` header.

Endpoints will return a ```401``` status code if the API Key provided is missing, invalid or expired.  

See below for an example of an API key being used

### Curl
````
curl --location 'https://api.test.myezrewards.com/v2/lookupmember?EmailAddress=EMAILADDRESS' \
--header 'apikey: ••••••' \
--data ''
````


### HTTP

````
GET /v2/lookupmember?EmailAddress=EMAILADDRESS HTTP/1.1
Host: api.test.myezrewards.com
apikey: ••••••

````