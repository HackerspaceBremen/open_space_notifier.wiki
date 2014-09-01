# Introduction

This part of the wiki describes how you can access the webinterface with a client.

## Webinterface Access

The webinterface can be accessed with the url hackerspacehb.appspot.com

| **URL** | **Parameters** | **GET/POST** | **HTTP/HTTPS** | **Description** |
--- | --- | --- | --- | --- 
| /v2/status | - | GET | HTTP/HTTPS | Returns the status of the space |
| /v2/cmd/open | name, pass, message | POST | HTTPS | Opens the space, success -> returns 200 else returns 400; The parameter message is optional |
| /v2/cmd/close | name, pass, message | POST | HTTPS | Closes the space, success -> returns 200 else returns 400; The parameter message is optional |
| /v2/cmd/message | name, pass, message, format, time | POST | HTTPS | Changes the message of the current space status. Only authorized users can change the message. The format and time is needed to check if the status is still the same |
| /v2/gcm/register | deviceId, registrationId | POST | HTTPS | This registers your android device with the registration id (must be fetched from gcm google server) and the unique device id of your phone with the application server |
| /v2/gcm/unregister | deviceId | POST | HTTPS | This unregisters your android device with the unique device id of your phone |
| /v2/apns/register | deviceId, deviceToken | POST | HTTPS | This registers your ios device to enable ios push notifications. The deviceId needs to be unique |
| /v2/apns/unregister | deviceId | POST | HTTPS | This unregisters your ios device with the unique device id of your phone |

## Response

All responses will be json values. This json objects can have different keys

| **JSON-Key** | **Description** |
| SUCCESS | The value behind this key is typically that the request was successful |
| RESULT | The value behind this key describes the result of the request. This could be a json how the status of the space is now (calling /status) |
| ERROR | The value behind this key gives a short explanation, what went wrong |
| CODE | The value behind this key is a unique number what error was detected. Ask the admin for further explanation |

SUCCESS is always returned in case it was successful. RESULT can be returned in addition to SUCCESS in case some data must be returned. ERROR and CODE are returned in case an error occured.