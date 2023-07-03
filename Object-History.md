# Table of Contents:

- [General](#general)
- [Usage](#usage)
- [Example](#example)

****

# General

Each object in Qilin.Cloud API that is readable by _[GET]_ HTTP verb has an internal track record.
With this track record you are able to get a precise diff between two [versions](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning) of an object.

With this diff your application is empowered to only process the changes, that really occurred, without without any unnecessary overhead, helping you to keep traffic and ressources as small as possible to reduce time and costs and rise efficieness.

# Usage

You can retrieve a diff between 2 specific [versions](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning) by using the `.../{id}/history` - endpoints of each Qilin.Cloud API. For the endpoints, you will find more information in out [endpoint documentation](https://documentation.api.qilin.cloud/).

You can control the diff creation with the following two query parameters:

| name | example value | remark |
| --- | --- | --- |
| startversion | 39 | optional |
| endversion | 42 | required |

⚠️ The query parameter `startversion` is optional. You can leave it null. If it is not provided, Qilin.Cloud API will return the diff from the creation of the object, till the endversion.

You will find the version field within each readable object. For more information read this: [Object Versioning](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning).

# Example

Request:

`[GET] https://api.qilin.cloud/offers/v1.0.2/warehouses/12345/history?startversion=39&endversion=42` 

Result:
```json
[
   {
      "version": 39,
      "applied": "2019-08-24T14:15:22Z",
      "API-User": "1123agf-1298fa3-14f2",
      "HTTP Method": "Add",
      "HTTP Path": "/name",
      "data": {
         "name": "FMCG, Europe West, Main, A"
      } 
   }
],
[
   {
      "version": 40,
      "applied": "2019-08-27T09:27:31Z",
      "API-User": "9a36agf-1298fa3-15g1",
      "HTTP Method": "Update",
      "HTTP Path": "/name",
      "data": {
         "name": "FMCG, D-A-CH, Main"
      }  
   }
],
[
   {
      "version": 41,
      "applied": "2021-01-06T07:58:41Z",
      "API-User": "9a36agf-1298fa3-15g1",
      "HTTP Method": "Update",
      "HTTP Path": "/address",
      "data": {
         "entryCode": "9135572",
         "additionalAddressInformation": "Please use entry system on left side of security area"
      }
   }
],
[
   {
      "version": 42,
      "applied": "2023-07-03T15:07:26Z",
      "API-User": "1123agf-1298fa3-14f2",
      "HTTP Method": "Update",
      "HTTP Path": "/name",
      "data": {
         "name": "FMCG, Germany, Main"
      } 
   }
]
``` 