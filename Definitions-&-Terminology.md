# Table of Contents

- [Channel](#channel)
- [Connector](#connector)
- [Log & Analytics Engine](#log---analytics-engine)
- [Process Engine](#process-engine)
- [Ingression Engine](#ingression-engine)
- [Process](#process)
- [Procedure Engine](#procedure-engine)
- [Procedure](#procedure)
- [External data / service provider](#external-data---service-provider)

***

![This image shows an example of a simple product to marketplace implementation.](https://github.com/QilinCloud/QilinCloud/assets/130165257/d6e80b8d-4b78-43dd-a926-69f44532e149)

# Channel

to be done.

# Connector

_(the green region in the picture)_

- A connector is Destination System-specific.
- A connector is never hosted in Qilin.Cloud (that means a connector must be hosted for example on premise of the connector user, on infrastructure from the developer of the connector, on professional hosting infrastructure of a third party hoster, and so on ...)

Whether the channels have some API the connector can connect to, or only a database the connector must make [CRUD](https://github.com/QilinCloud/QilinCloud/wiki/Abbreviations#crud) operations on, or even another type of communication - it is up to the connector to establish and maintain the communication with its channel.

It resolves the channel-specific needs into requests for the Qilin.Cloud API and resolves the results from Qilin.Cloud API into channel-specific information and pushes these information into the channel.

A connector establish the connection between the channel and the Qilin.Cloud API.

A connector should be bi-directional and supporting every API, endpoints and methods that Qilin.Cloud offers. When developing a connector we strongly recommend to not only implement the functionality that currently is used, but implement all the functionality that is possible to integrate (that means in most cases, if there is any overlap between functionality of the channel and of Qilin.Cloud -> implement it. If a channel offers functionality that is important to your connector, that Qilin.Cloud does not have right now, please create some suggestion for it in the discussions area of the repository of the API).

Please make sure, that every request among the Qilin.Cloud API normally entail a "state response", that the connector should send to Qilin.Cloud API. One of the essential features of Qilin.Cloud is, that the backchannel for these responses are analyzed and can trigger automatically needet follow-up actions. But also if they do not trigger any action, it will help the user to analyze his processes and find inefficiencies and bottlenecks.

# Log & Analytics Engine

to be done.

# Process Engine

to be done.

# Ingression engine

to be done.

# Process

to be done.

# Procedure Engine

to be done.

# Procedure

to be done.

# External data / service provider

to be done.