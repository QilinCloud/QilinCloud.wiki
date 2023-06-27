# Table of Contents

- [General](#general)
- [Subscribing to Notifications for an Event](#subscribing-to-notifications-for-an-event)
- [Callback URL Verification](#callback-url-verification)
- [Notification requests](#notification-requests)
- [Callback URL unreachable](#callback-url-unreachable)

***

# General 

Most consumers of Qilin.Cloud API used a mixture of active and passive API usage.
What does that mean?

_**active**_ = consumer application requests activly the Qilin.Cloud API. Triggered by an UI event, some time-event like a cronjob, or some other external trigger.

_**passive**_ = consumer application got triggered by Qilin.Cloud API. This kind of push notification can be individually subscribed to a variety of events on each endpoint of Qilin.Cloud API.


This feature allows you to be notified immediately whenever certain events happen on Qilin.Cloud, e.g. when a product got updated. When an event occurs in Qilin.Cloud, an HTTP POST request is sent to a callback URL that you define when you subscribe to the event. This makes your integration with the APIs more immediate and more efficient, since you are notified right away when an event occurs, instead of having to periodically poll the API endpoints. 

💡 _Note that the notification does not contain the changed data, instead it just tells you that the data at a specific endpoint has changed. You will still need to do an API request to the specified endpoint to retrieve the new data._

# Subscribing to Notifications for an Event

To subscribe to an event, you need to register in Qilin.Cloud [Platform-API](https://github.com/QilinCloud/API-Platform) in the _[event subscriptions](https://documentation.api.qilin.cloud/openapi/platform/tag/Event-Subscription/)_ endpoint.

# Callback URL Verification

When you subscribe to a new event, or modify an existing subscription, the Qilin.Cloud API will immediately make an HTTP GET request to your callback URL, in order to verify that the callback server is configured correctly. A query string with the following parameters will be sent with the request:

- mode - The string "subscribe"
- challenge - A random string

When your server receives this request, it must respond with a response body that contains only the challenge value. This confirms that this server is configured to accept callbacks and is working correctly.

Example request:

`GET https://your-example-application.com/event-subscriber.php?mode=subscribe&challenge=6b9gytcpz9vc7z4odm9vigs9td0g9vfi`

Correct response body:

`6b9gytcpz9vc7z4odm9vigs9td0g9vfi`

Here is the source code for a PHP script that will correctly answer the verification request:

```php
<?php

if ('GET' == $_SERVER['REQUEST_METHOD']) {
   if (isset($_GET['mode']) && 'subscribe' == $_GET['mode']) {
      echo $_GET['challenge'];
      exit;
   }
}
```

⚠️  _Note: All push notification requests, including the verification request, have a 15 second timeout, so your server must always respond within this time frame._

# Notification requests

Once you have subscribed to an event, the Qilin.Cloud API will do an HTTP POST request to your callback URL whenever that event occurs.
The notification request will contain a JSON object in the body, with the following fields:

| Key | Description|
| --- | --- |
| eventName | The name of the event. This is the same event_name you specified, when you subscribed to the event. |
| messageId | A unique ID for the event occurrence. If the request is a retry because of a problem with the callback server, this ID will be the same as one in a previous request, otherwise it will be globally unique. See the [Callback URL unreachable](https://github.com/QilinCloud/QilinCloud/wiki/Endpoint-subscriptions#callback-url-unreachable) section for more information about notification retries. |
| resource | The URL of the resource that changed. |

Here is an example notification request:

`POST https://your-example-application.com/event-subscriber.php`

Request body:
```json
{
   "eventName": "productUpdated",   
   "messageId": "adfxjdz2zdjga39t3dcjavbb1snb2y61",
   "resource": "/products/123456789/"
}
```

💡 Your callback server must return a 200 HTTP status code within 15 seconds. The body of the response can be empty and no response headers are required. If the notification request times out, or the response’s status code is anything other than 200, the system will assume that the notification was not processed, and will queue it to be retried later. See the [Callback URL unreachable](https://github.com/QilinCloud/QilinCloud/wiki/Endpoint-subscriptions#callback-url-unreachable) section for details about notification retries.

In order to stay under the timeout limit, we recommend using a message broker or job queue like [RabbitMQ](http://www.rabbitmq.com/), [NSQ](http://nsq.io/), [Gearman](http://gearman.org/), [IronMQ](http://www.iron.io/mq) or many others. This allows you to queue the event and respond to the notification request immediately. Then, a background worker can do the API request to get the current resource data and do whatever actions are needed to handle the event in your system.

# Callback URL unreachable

Your callback URL should always be available to receive notifications, 24/7. However, we understand that no one has perfect uptime, so if your server is down or a notification request times out, we will retry the notification at increasing intervals for about 12 hours. Each notification always includes an messageIdin the body, which contains a unique ID for the event occurrence. Each retry of the notification will always contain the same messageId, so you can tell if two notifications are repeats of the same event, or if they are for two separate occurrences.

If your server comes back online within 12 hours, you will receive all notifications for all events that occurred while the server was down, but not immediately, and not necessarily in the order they occurred. Each time a notification request is unsuccessful, we queue it to be retried, but with an increasing interval between retries. For example, if the first notification attempt fails, we will retry the request after one minute. However, after several failures, we wait 15, 30 or 60 minutes between retries. This means that a notification that failed its first request one minute before your server comes back online will be delivered again right away, but other notifications could take up to one hour to arrive.

If your server is offline for more than 12 hours, we will disable your push notification subscription and send an email to the address specified as the fallbackEmail when you subscribed to the event. Once your server is ready to receive notifications again, you can re-enable the subscription with a PATCH  request to the endpoint-subscriptions API endpoint. However, events that occurred while your subscription was disabled are lost. You must query the corresponding API endpoint to get all resources that changed during the downtime.