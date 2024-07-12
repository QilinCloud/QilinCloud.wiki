# Table of Contents

- [General](#general)
  * [Examples](#examples)
- [Different processing speeds](#different-processing-speeds)
  * [Example](#example)
- [Enable processing speed](#enable-processing-speed)
- [Choose processing speed](#choose-processing-speed)
- [Error handling](#error-handling)

***

# General

Different business-use-cases have different priorities. It is up to the connector or even the users to decide, whats the business priority of a request.

While most reconciliation scenarios are often fast enough at normal speed, different scenarios -depending on the business value- require accelerated processing by Qilin.Cloud.

## Examples

- Creating new products: normal processing speed
- Updating inventory close to zero: increased processing speed
- Updating critical legal information: very high processing speed

# Different processing speeds

For this reason, Qilin.Cloud has implemented several different MessageQueues that allow different processing speeds.

| Name | Processing speed | IO per day* | Cost factor |
| --- | --- | --- | --- |
| _normal_ | 1x | 0.12M | 1x |
| _fast_ | 10x | 1.2M | 10x |
| _hyper_ | 100x | 12M | 100x |

_* IO per day = input/output operations per day. You can read more about the IO per day here: [Limitations](https://github.com/QilinCloud/QilinCloud/wiki/Limitations#io-per-day)._

⚠️  Both _fast_ and _hyper_ speeds can only be selected after the Subscription ID has requested (and allowed) them.
There is a separate endpoint within the [Platform-API](https://github.com/QilinCloud/API-Platform) for this, including budgeting to avoid unwanted costs.

💡  _As the increased speeds are achieved through parallelisation on the MessageQueue, these can **only work for [bulk requests](https://github.com/QilinCloud/QilinCloud/wiki/Bulk-requests)**. Therefore you should never run a single request (a request with only one object) at an increased processing speed._
_The increased processing speed would be billed without generating any advantage for you._
_Only use the fast or hyper speed if you send sufficiently large bulk requests to the Qilin.Cloud APIs._

## Example

If a collection of 500 bulk requests where each containing 1000 entities is sent to Qilin.Cloud and its triggering updates on 20 destination channels (= 10,000,000 destination updates) and would have 89 days (1.3/s) processing time under _normal_ speed, the same task is processed in < 20h (139/s) when choosing _hyper_ speed.

# Enable processing speed

Before you can work with different processing speeds, you have to enable the speed-level.
This must be done by the Qilin-Cloud [Platform-API](https://github.com/QilinCloud/API-Platform) at the [processing speed](https://documentation.api.qilin.cloud/openapi/platform/tag/Processing-Speed/) endpoint.

You also have to choose a maximum amount of parallel workers for each speed-level. This helps you on cost controll.
We recommend to choose a small budget (by the amount of parallel workers) for the first tests and after you have successfully tested each of your business scenarios, we recommend that you update the budget to a value that is sufficiently high enough for your business needs but does not represent an unnecessarily high cost risk.

💡  _The different subscription plans allow a different maximum number of workers per speed-level. Please speak to your Qilin.Cloud Success Manager for the optimum number and the appropriate subscription plan. They will advise you and, if necessary, arrange a change to the appropriate plan._


# Choose processing speed

You can set the processing speed for each Qilin.Cloud API request individually.
To do this, send an HTTP header `x-processing-speed`. The possible values are:
- _normal_
- _fast_ 
- _hyper_

If you do not send an `x-processing-speed`, Qilin.Cloud will process the request with _normal_ speed.

# Error handling

If you have specified the processing speed _fast_ or _hyper_ as header in a request before these speeds have been allowed by the [Platform-API](https://github.com/QilinCloud/API-Platform), you will receive an HTTP status code `405 - Method Not Allowed` and the request will not be processed.