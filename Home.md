# EZ Loyalty API

## Overview of the API

The EZ Loyalty API is intended for developers who want to write applications that interact with EZ Loyalty. Below is a description of some of the basic concepts of the API and an overview of the different endpoints that the API supports.

## Accessing the API

The EZ Loyalty API is available in both our staging and production environments:

| Environment       | URL													   |
| ----------        | -------------											   |  
| Test              | https://api.test.myezrewards.com/{version}/{endpoint} |
| Production        | https://api.myezrewards.com/{version}/{endpoint}         |

### Swagger Documents

| Environment       | URL													   |
| ----------        | -------------											   |  
| Test              | [https://api.test.myezrewards.com/swagger](https://api.test.myezrewards.com/swagger/index.html?urls.primaryName=v2) |
| Production        | [https://api.myezrewards.com/swagger](https://api.myezrewards.com/swagger/index.html?urls.primaryName=v2)       |

Where ```version``` is the version of the API that you wish to access (currently v2). Access to the API must be made using TLS1.2 (less secure versions of TLS are not supported). Calls made over plain HTTP will fail.

## Getting started

* [Authorization](Authorisation-v2) - exchange your API key for a Bearer token
* [Version 2 endpoints](Version-2)
* [Frequently Asked Questions](FAQ)

Other APIs: [EZ Loyalty Points API](points-api-home) | [EZ Loyalty Reporting API](reporting-api-home)
