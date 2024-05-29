# Endurance Zone API

## Overview of the API

The Endurance Zone API is intended for developers who want to write applications that interact with Endurance Zone. Below is a description of some of the basic concepts of the API and an overview of the different endpoints that the API supports.

## Accessing the API

The Endurance Zone API is available in both our staging and production environments:

| Environment       | URL                |
| ----------        | -------------              |  
| Test              | <https://api.test.myezrewards.com/{version}/{endpoint}> |
| Production        | <https://api.myezrewards.com/{version}/{endpoint}>         |

### Swagger Documents

| Environment       | URL                |
| ----------        | -------------              |  
| Test              | [https://api.test.myezrewards.com/swagger](https://api.test.myezrewards.com/swagger/index.html?urls.primaryName=v2) |
| Production        | [https://api.myezrewards.com/swagger](https://api.myezrewards.com/swagger/index.html?urls.primaryName=v2)       |

Where ```version``` is the version of the API that you wish to access (currently v2). Access to the API must be made using TLS1.2 (less secure versions of TLS are not supported). Calls made over plain HTTP will fail.
