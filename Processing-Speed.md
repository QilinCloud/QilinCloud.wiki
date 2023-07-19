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

| Name | Processing speed | Cost factor | IO per day* |
| --- | --- | --- | --- |
| _normal_ | 1x | 1x | 0.12M |
| _fast_ | 10x | 10x | 1.2M |
| _hyper_ | 100x | 100x | 12M |

_* IO per day = input/output operations per day. Each entity in a request to or from the Qilin.Cloud API is an input or output operation. Imagine an request from a ERP system with an updated stock for 1 offer (= 1 input operation). This stockupdate should be spread by Qilin.Cloud to 5 different channels (= 5 output operations). In total this transaction costs 6 input/output operations. If data get enriched, changed (or anything else thats causes input or output traffic) in between by some plugin or processor, these incoming and outgoing entities in requests are also addet to the total transaction costs of input/output operations. When using [bulk requests](https://github.com/QilinCloud/QilinCloud/wiki/Bulk-requests), each entity in the bulk is calculated separately. You can read more about the IO per day here: [Limitations](https://github.com/QilinCloud/QilinCloud/wiki/Limitations#io-per-day)._

⚠️  Both _fast_ and _hyper_ speeds can only be selected after the Subscription ID has requested (and allowed) them.
There is a separate endpoint within the [Platform-API](https://github.com/QilinCloud/API-Platform) for this, including budgeting to avoid unwanted costs.

💡  _As the increased speeds are achieved through parallelisation on the MessageQueue, these can **only work for [bulk requests](https://github.com/QilinCloud/QilinCloud/wiki/Bulk-requests)**. Terefore you should never run a single request (a request with only one object) at an increased processing speed._
_The increased processing speed would be billed without generating any advantage for you._
_Only use the fast or hyper speed if you send sufficiently large bulk requests to the Qilin.Cloud APIs._

## Example

If a collection of 1000 bulk requests where each containing 500 objects is sent to Qilin.Cloud and its triggering updates on 30 destination channels (= 15,000,000 destination updates) and would have 30 days processing time under _normal_ speed, the same task is processed in < 8h when choosing _hyper_ speed.

# Enable processing speed

Before you can work with different processing speeds, you have to enable the speed-level.
This must be done by the Qilin-Cloud [Platform-API](https://github.com/QilinCloud/API-Platform) at the [processing speed](https://documentation.api.qilin.cloud/openapi/platform/tag/Processing-Speed/) endpoint.

You also have to choose a budget for each speed-level, which is on a monthly base.
We recommend to choose a small budget for the first tests and after you have successfully tested each of your business scenarios, we recommend that you update the budget to a value that is sufficiently high but does not represent an unnecessarily high cost risk.


# Choose processing speed

You can set the processing speed for each Qilin.Cloud API request individually.
To do this, send an HTTP header `x-processing-speed`. The possible values are:
- _normal_
- _fast_ 
- _hyper_

If you do not send an `x-processing-speed`, Qilin.Cloud will process the request with _normal_ speed.

# Error handling

If you have specified the processing speed _fast_ or _hyper_ as header in a request before these speeds have been allowed by the [Platform-API](https://github.com/QilinCloud/API-Platform), you will receive an HTTP status code `405 - Method Not Allowed` and the request will not be processed.

If you have already reached the budget for the processing speed level _fast_ or _hyper_, you will receive the HTTP status code `403 - Forbidden` and the request will not be processed.