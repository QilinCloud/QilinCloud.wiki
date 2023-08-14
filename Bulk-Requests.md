# Table of Contents

- [General](#general)
- [Maximum amount](#maximum-amount)
- [Responses](#responses)
  * [Check the result state](#check-the-result-state)
  * [Best-practice](#best-practice)

***

# General 
We recommend to bulk requests, so your application do not struggle with rate limits or quota limits.
For buld requests, you collect requests to the same endpoint for a given amount in time (for example for 1 minute or even up to 1 hour) and then send it as a bulk request to Qilin.Cloud API endpoint.

Please check out the [limitations-wiki-page](https://github.com/QilinCloud/QilinCloud/wiki/Limitations) when we are talking about bulk requests.

# Maximum amount

The maximum amount of entities within 1 bulk request is 1000.

# Responses

In most cases the responses for bulk requests will be send synchronously to you. But in some cases, this is not possible, because Qilin.Cloud needs to process your bulk request asynchronously. In this cases you will receive an result object with an URL to check the processing state.

Here is an example how this result object look like:

```json
HTTP STATUS 202 (Accepted)
{
   "task": {
      "href": "/interface/foo/123",
      "id": "123"
   }
}
```

## Check the result state

The client should follow the `href` to check the state of processing.
The field is named "state" and it can have the values:

* pending
* finished

## Best-practice
As long as the `state = pending` the attribute `checkAgainAfter` dictates when to send a new request.

An example entity would be:

```json
{
   "state": "pending",
   "message": "is running boy",   
   "total": "100",
   "progress": "35",
   "succeeded": "29",
   "failed": "6",
   "checkAgainAfter": "2022-08-14T19:24:18+0200",
   "links": [
      {
         "rel": "self",
         "href": "/interface/foo/123"
      },
      {
         "rel": "result",
         "href": "/interface/foo/123/result"
      }
   ]
}
```

## Check the result page

From the response page you will find the link to the specific result page.
After checking, that `state = finished` the client should follow the result link and process on the result.
There the client can find the detailed results of the bulk request and each entity in the bulk.

💡 _The container "detail" for each entity in the result page is the same, as the results of the single requests.
To learn more about the error message style, check this out: [error-message-style-wiki-page](https://github.com/QilinCloud/QilinCloud/wiki/Error-Message-Style)_

An example of a result page with 2 entities can look like this:

```json
[
   {
      "state": "failed",
      "message": "The GTIN that you provided is invalid. It's checksum does not match",
      "detail": 
         {
             "id": "456789-abcdefghijklmnop-987654",
             "errors": [
                 {
                     "errorCode": "11059",
                     "shortDescription": "GTIN not valid",
                     "description": "The GTIN that you provided is invalid. It's checksum does not match",
                     "moreInformationUrl": "https://documentation.api.qilin.cloud",
                     "referenceTo": "{ 'gtin[2]' = '1234567890123'} ",
                     "errorType": 4,
                     "additionalInformation": "This GTIN '1234567890123' is GTIN13. Its checksum should be: 7, it actually is: 13, therefore this GTIN is invalid.",
                     "options": null
                 }
             ],
             "creationTime": "2022-08-14T19:19:43+0200",
             "correlationId": "1894cwe-48612ad156awd2asd-asdas564",
             "requestAPI": "/interface/foo/",
             "requestHttpVerb": "PATCH",
             "requestParameters": { "id": "123" },
             "requestBody": {}
         }
   },
   {
      "state": "succeed",
      "message": "",
      "detail": {}
   }
]

```