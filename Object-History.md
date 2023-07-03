# General

Each object in Qilin.Cloud API that as readable by [GET] HTTP verb has an internal track record.
With this track record you are able to get a precise diff between two [versions](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning) of an object.

With this diff your application is empowered to only process the changes, that really occurred, without without any unnecessary overhead, helping you to keep traffic and ressources as small as possible to reduce time and costs and rise efficieness.

# Usage

You can retrieve a diff between 2 specific [versions](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning) by using the `.../{id}/history` - endpoints of each Qilin.Cloud API. For the endpoints, you will find more information in out [endpoint documentation](https://documentation.api.qilin.cloud/).
With 2 query parameters you can control the diff creation:

| name | example value | remark |
| --- | --- | --- |
| startversion | 39 | optional |
| endversion | 42 | required |

⚠️ The query parameter `startversion` is optional. You can leave it null. If it is not provided, Qilin.Cloud API will return the diff from the creation of the object, till the endversion.

You will find the version field within each readable object. For more information read this: [Object Versioning](https://github.com/QilinCloud/QilinCloud/wiki/Object-Versioning).

# Example

`[GET] https://api.qilin.cloud/products/v1.0.1/brand/12345/history?startversion=39&endversion=42` 
