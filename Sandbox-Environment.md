# General

Today’s applications architecture relies on [technology platforms](https://github.com/QilinCloud/QilinCloud/wiki/Technology-Platform) like Qilin.Cloud. The way how they communicate with the platform is through APIs. That reliance on APIs means that application testers have to test the application’s reaction to a variety of API responses. But, how can you fully test against them? This is where an API sandbox comes in. Fundamentally, an API sandbox is an environment that testers can use to mimic the characteristics of the production environment and create simulated responses from all APIs the application relies on.

The API sandbox makes it possible to:

- reduce the cost and risk associated with calling an APIs during testing.
- allow for concurrent testing and development to fast-track app development cycles and reduce time-to-market.
- simulate error scenarios with your API, like latency in the API’s response time, error conditions or simulating a non-responsive API completely.

Following what has been mentioned above, an API sandbox is a feature that allows developers to imitate the characteristics of a production environment in a dedicated testing environment. Within the sandbox, developers create simulated responses from all APIs the application relies on. 

# Why API aandboxes are a game-changer for enterprises? 

API Sandboxes offers various benefits to enterprises in both the technical and business aspects.

## From a technical perspective, sandboxes offers the following advantages

- **Improved testing**: Sandboxes allows developers to test applications in a controlled environment. This helps to identify and fix issues before deploying them to production. Testing in a Sandbox environment ensures that the application works as intended and is compatible with other applications.
- **Faster time-to-market**: With Sandboxes, developers can test new applications or features quickly, without having to set up new infrastructure. This leads to a faster time-to-market for new products or services.
- **Enhanced security**: Sandbox environments are isolated from the production environment and are designed to prevent data breaches. Sandboxes provides a secure testing environment, which reduces the risk of data loss or theft.

## From a business perspective, Sandboxes offers the following benefits

- **Cost-effective**: Sandboxes reduces infrastructure costs by eliminating the need for dedicated testing environments. This makes it easier for businesses to test new applications and features without incurring additional costs.
- **Scalability**: Sandboxes allows businesses to scale up or down their testing environments quickly and easily. This is particularly important for businesses that experience seasonal fluctuations in demand.

# Classic API sandbox approach

Most APIs provides some sandboxing methods through an separate API, often combined with separate URL and completly separated API managements in the backoffice. While this is a clear approach, it has a major weak point:

🗣️ _The value of a sandbox is defined by the exact mirroring of the productive environment._

And as we all know, there are millions of sandboxes that hang behind the productive environment and therefore are not useable (or in best case, only partial usable for testing). In a worst case scenario a developer team is testing with a sandbox environment, that is already outdated - but giving the developers the wrong belief, the product is now ready for deployment... and when it comes to real usage with customers, the whole product fails.

But the reverse is also often the case:

A new functionality is released on an API that is forgotten to be integrated into the sandbox. Developers who now want to adapt their application have no possibility to test the new function in a protected environment and are forced to do this in productive, which is realy bad and can lead into major costs & problems.

# How Qilin.Cloud has included sandboxes

Well, Qilin.Cloud rethinks the way how to use an API sandbox.
Instead of mirroring a produtive API and offering for each API and each version of its endpoints a secondary virtual sandbox environment, Qilin.Cloud sandboxes are includet into the productive APIs.

With this approach, Qilin.Cloud can guarantee that testing with our sandbox is a 100% exactly mirroring of the productive mode of its APIs.

# How to choose sandbox mode in Qiiln.Cloud

The difference of using a sandboxed mode of Qilin.Cloud API or the productive mode is made by the [API authentication](https://github.com/QilinCloud/QilinCloud/wiki/API-Authentication). Qilin.Cloud enables you to separate between `sandbox usage` and `productive usage` when generating new sub accounts in the [user management](https://github.com/QilinCloud/QilinCloud/wiki/API-Authentication#user-management).
This let's you create not only as much sub acconts for testing as you need, but it also enables you to create different sub accounts for different testing approaches, products or whatever you want! It's completly up to you 😎 

# Generate testing data in sandbox mode

Imagine the following scenario:

You are creating a new connector based on the Qilin.Cloud [technology platform](https://github.com/QilinCloud/QilinCloud/wiki/Technology-Platform) which connects the platform to an marketplace like amazon. You've tested the import of orders from the marketplace into Qilin.Cloud and everything worked well. The next part, that you like to test is the "shippment" transmission. So what you need is getting some of the imported orders marked as "shipped" with some sample data (like logistican, tracking id, warehouse, and so on).

So, instead of now connecting your Qilin.Cloud account to an OMS or ERP to import the orders and mark them as shipped (which would generate a lot of overhead work for your testing case, but also would create some new possible points of failure), Qilin.Cloud APIs offers you `testing endpoints`.

For the upper imagined scenarios this means you can request the Qilin.Cloud API to mark selected orders as sent. You can either pass no further body in your request and Qilin.Cloud will generate some sample shipping data, or you can specify how the shipping information should look like (by passing the body you like to have as shipping information in the request).
This must be done the sub account that has imported the orders, but is also in `sandbox mode`.

You can find the testing endpoints in our API [endpoint documentation](https://github.com/QilinCloud/QilinCloud/wiki/Endpoint-Documentation).

⚠️ These testing endpoints can only requested by sub accounts that are in `sandbox mode`. When you try to request a testing endpoint from an sub account that is in productive mode, you will receive an `403 - Forbidden`.