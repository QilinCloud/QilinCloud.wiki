# Table of Contents

- [General](#general)
- [Explanation and differences](#explanation-and-differences)
  * [Rate limit vs quota management](#rate-limit-vs-quota-management)
  * [Rate limits](#rate-limits)
    + [Use cases for Qilin.Cloud API rate limits:](#use-cases-for-qilincloud-api-rate-limits) 
    + [Identifier](#identifier)
  * [Quota management](#quota-management)
    + [Use cases for Qilin.Cloud API quota limits:](#use-cases-for-qilincloud-api-quota-limits)
    + [Identifier](#identifier-1)
  * [Conclusion](#conclusion)
- [Qilin.Cloud API limitations](#qilincloud-api-limitations)
  * [Rate limits](#rate-limits-1)
  * [Quota management](#quota-management-1)
  * [IO per day](#io-per-day)
  * [Best practice](#best-practice)

***

# General
A high volume of calls on any API service at any given time would increase server resource consumption and can lead into processing for whole community. If the load is due to an unauthorized intrusion it would be a chaos. Thus, limiting becomes extremely important for any API service to stay healthy.

Qilin.Cloud ensures this by relying on 3 processes:

- [Rate limits](#rate-limits)
- [Quota management](#quota-management)
- [IO per day](#io-per-day)

# Explanation and differences

## Rate limit vs quota management

Short term rate limits are focused on protecting Qilin.Cloud infrastructure from being overwhelmed. Whereas, long term quotas are focused on managing the operational costs for consumery by APIs resources.

## Rate limits

Short term rate limits look at the number of requests per second and are used to protect against short and intense volume bursts.

⚠️ _Due to the distributed nature of our throttling architecture, rate limiting is never completely accurate. The difference between the configured and the actual number of allowed requests varies based on request volume and rate, backend latency, and other factors._

### Use cases for Qilin.Cloud API rate limits:

- Protect downstream services from being overloaded by traffic spikes
- Increase availability and prevent certain against DDoS attacks from bringing down Qilin.Cloud API
- Provide a time buffer to handle capacity scaling operations
- Ensure consistent performance for consumers and even out load on databases and other dependent services

### Identifier

Due to their time sensitivity, short term rate limits need a mechanism to identify different consumers without relying heavily on external context. Due to the nature, that Qilin.Cloud consumer may call the APIs from many different servers, we've choosen to use the subscription as a robust way to identify different consumers.

## Quota management

Unlike short term rate limits, long term quotas measure consumers utilization of Qilin.Cloud API over longer durations such as per day. Quotas are not designed to prevent a spike from overwhelming the API services. Rather, quotas regulate Qilin.Cloud APIs resources by ensuring each consumer stays within their agreed contract terms. Besides quota obligations, historical trends in consumers behaviors can be used for spam detection and automatically blocking users who may be violating Qilin.Cloud APIs terms of services (TOS).

### Use cases for Qilin.Cloud API quota limits:

- Block intentional abuse such as sending spam or scraping
- Reduce unintentional abuse while allowing a consumers usage to burst if needed
- Ensuring a customer infrastructure bill does not rake up by consuming too many resources
- Enforce contract terms of service

### Identifier

Due to the nature, that Qilin.Cloud consumer may call the APIs from many different servers, we've choosen to use the subscription as a robust way to identify different consumers.

## Conclusion

Quotas and rate limits are two tools that enable Qilin.Cloud to better manage and protect the API resources. Yet, rate limits are different from quotas in terms of business use case. It's critical to understand the differences and limitations of each. 

# Qilin.Cloud API limitations

## Rate limits

API requests are limited to **20 requests per second** for each subscription.

Exceeding the rate limit results in a `429 Too Many Requests` response status code.

For some endpoints the rate limit is lower to ensure the best quality for all API users. Please see below:

| Endpoint | HTTP method | max request per time unit |
| --- | --- | --- |
| all | all | 20/s |

_(Right now all endpoints have the same rate limit, but Qilin.Cloud may change this in the future. Please have a look on this wiki page every now and then.)_

## Quota management

API calls are have a quota of **5000 requests per day** for each subscription.

Exceeding the quota limit results in a `403 Forbidden` response status code and the response includes a `Retry-After` header whose value is the recommended retry interval in seconds.

If you are experiencing repeated difficulties with the quota limit, please [contact us](mailto:development@marcossoftware.com) for an individual discussion and optional adjustment of this subscriptions quota limit.

## IO per day

IO per day stands for _"input/output operations per day"_.
An input or output operation is any entity of a request sent to or from the Qilin.Cloud API.

Depending on the [speed of processing](https://github.com/QilinCloud/QilinCloud/wiki/Processing-Speed), the number of possible input and output operations per day is calculated.You can independently select the processing speed (for example: _normal, fast, hyper_) with each request. A higher processing speed allows more input and output operations per day.

Please note that in bulk requests each entity is counted separately to the input and output operations.

### Example

Imagine an request from a ERP system with an updated stock for 1 offer (= 1 input operation). This stockupdate should be spread by Qilin.Cloud to 5 different channels (= 5 output operations). In total this transaction costs 6 input/output operations. If data get enriched, changed (or anything else thats causes input or output traffic) in between by some plugin or processor, these incoming and outgoing entities in requests are also addet to the total transaction costs of input/output operations.

## Best practice

We strongly recommend to split your requests over the day and avoid sending all of them at once.
Make use of the [bulk functionality](https://github.com/QilinCloud/QilinCloud/wiki/Bulk-requests) of the most endpoints and collect individual requests for some minutes before sending them to the API as a big batch (if possible within the business limitations of the process).