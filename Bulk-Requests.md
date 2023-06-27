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

## Best-practice
As long as the `state = pending` the attribute `checkAgainAfter` dictates when to send a new request.

An example entity would be:

```json
{
   "state": "pending",
   "message": "is running boy",
   "progress": "35",
   "total": "100",
   "checkAgainAfter": "2019-05-01T13:25:12+0200",
   "links": [
      {
         "rel": "self",
         "href": "/foo/bar/123"
      },
      {
         "rel": "failed",
         "href": "/foo/bar/123/failed"
      },
      {
         "rel": "succeeded",
         "href": "/foo/bar/123/succeeded"
      }
   ]
}
```
