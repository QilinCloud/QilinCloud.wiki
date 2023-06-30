# Overview

Qilin.Cloud has an failsafe design. This is guaranteed through its modern middleware-pipeline approach. Whatever unexpected exception occurs, it will not be able to crash the core or even have an impact on other subscriptions.

Our Exception classes will forward the information about the malfunction as detailed as possible. To make live as easy as possible of devs like you and also support agencies, Qilin.Cloud have choosen to use a user-friendly (Developer Experience) clear and concise error message scheme regarding the encountered problem.

# Model definition

## JSON response for bad requests (4xx)

```json
{
    "id": "",
    "errors": [
        {
            "errorCode": "",
            "shortDescription": "",
            "description": "",
            "moreInformationUrl": "",
            "referenceTo": "",
            "errorType": 0,
            "additionalInformation": "",
            "options": null
        }
    ],
    "creationTime": "",
    "correlationId": "",
    "requestAPI": "",
    "requestHttpVerb": "",
    "requestParameters": {},
    "requestBody": ""
}
```