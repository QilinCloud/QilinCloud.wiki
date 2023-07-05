# Table of Contents

- [General](#general)
- [Usage](#usage)
  * [Example](#example)
- [Object History](#object-history)

***

# General

When it comes to creating a conector for Qilin.Cloud, it is often important to know, if a object the connector got from Qilin.Cloud has changed since it's last occurence. Since not every connector provides this functionality (because of the lack of hashing mechanismes, filtering out to delta updates or even because of security mechanisms to upload all objects periodically), Qilin.Cloud is working with a versioning on each object.

# Usage

You will find this object `version` field in every object result that is readable by _[GET]_ HTTP verb on any Qilin.Cloud API.
This field is an simple integer which increases by any:

- create
- update
- delete _(delete also, because Qilin.Cloud is working with soft delete mechanisms)_

access.

## Example
```json
{   
   "version": 42,
   "orderId": "123456789",
   "orderLineItems": [
      {
```


💡 Although we recommend working with [endpoint subscriptions](https://github.com/QilinCloud/QilinCloud/wiki/Endpoint-Subscriptions) (where no changes are overlooked and processing can be done as quickly as possible and with maximum resource efficiency), applications that retrieve objects periodically can check as quickly as possible whether anything has changed in the object since the last retrieval.

To do this, the application only needs to compare the current version number of the object with the one from last occurence (this should be stored -for example- by a connector in an internal mapping table for the object).


- The minimum version is: 0
- The maximum version is: 2.147.483.647 _(Int32.MaxValue)_

# Object History

The object `version` field is perfectly usable together with the `history` of an object.
First do a quick check if version has changed. If so, check `history` field and after that, retrieve the precise diff without any unnecessary overhead.
Read more object the `history` field here: [Object History](https://github.com/QilinCloud/QilinCloud/wiki/Object-History)