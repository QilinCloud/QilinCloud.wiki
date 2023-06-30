# Table of Contents
- [Version](#version)
  * [Currently](#currently)
  * [HTTP/3](#http3)
  * [gRPC](#grpc)
    + [Official supported languages](#official-supported-languages)
- [Status codes](#status-codes)
- [Methods](#methods)

***

# Version

## Currently
Right now Qilin.Cloud API is supporting:

- HTTP/2
- TLS 1.2
- SSL 3.0

⚠️ older versions of TLS/SSL are NOT supported!


***

## HTTP/3
We are constantly monitoring the development of the [HTTP/3](https://en.wikipedia.org/wiki/HTTP/3) protocol and plan to integrate it into Qilin.Cloud API as soon as possible. As a protocol, its already finished, but as a [standard (RFC 9114)](https://www.rfc-editor.org/rfc/rfc9114.html), it is in its last stages of the publication process (state: `proposed standard` on Thursday 22nd of June 2023). Some browsers and servers are already supporting HTTP/3, Qilin.Cloud is currently awaiting Microsoft Azure API Management to also officially support HTTP/3.

HTTP/3 is an even more radical re-thinking of HTTP than HTTP/2 was. It replaces the TCP protocol (which is the transport protocol underlying most Internet protocols) and uses the User Datagram Protocol (UDP) as a foundation instead.

On top of this, it places a new connection-oriented transport protocol called [QUIC](https://en.wikipedia.org/wiki/QUIC). With this approach, shortcomings of HTTP/2 could be addressed, and as a result, HTTP/3 provides substantial improvements over HTTP/2 and of course HTTP/1.1.

[Robin Marx of KU Leuven](https://www.linkedin.com/in/rmarx/) ([@programmingart on Twitter](https://twitter.com/programmingart)) explains how HTTP/3 changes things from the perspective of API designers and consumers. There are two main areas where HTTP/3 changes the way how HTTP APIs are behaving:

- _Head-of-line-blocking_. HTTP/2 improved the pipelining of requests in HTTP/1.1 by multiplexing parallel transfers over one connection. However, because the underlying TCP still treats these parallel streams as one logical connection, one missing packet can block all multiplexed streams. HTTP/3 changes this because QUIC is aware of the fact that there are parallel transfers going on, meaning that one missing packet does not block all streams. This means that HTTP APIs can more confidently rely on multiple resource transfers being efficiently managed by the underlying protocol stack.

- _Slow handshake_. Because of the separation of protocols in pre-HTTP/3 protocols, initiating a connection and getting the first response takes several round trips. For APIs that are used in applications that directly affect User Experience (UX), this delay can mean that an application’s reaction can be perceived as slow. HTTP/3 adds Zero-Round-Trip-Time (0-RTT) which allows an API to send a response as part of initially establishing the connection. This means that responses can be sent quicker and therefore an application’s reaction to a user request can be quicker than with previous versions of HTTP.

If you’re interested in more details and explanations, check out this video in which Robin Marx explains the issues, how they affect HTTP API, and how HTTP/3 addresses those issues:

[![What is HTTP/3 and how does it make HTTP faster?](https://img.youtube.com/vi/FlnXJQ_TgXE/maxresdefault.jpg)](https://www.youtube.com/watch?v=FlnXJQ_TgXE)

## gRPC

As Qilin.Cloud uses [gRPC](https://grpc.io/) for some internal microservices, we are currently thinking of also releasing this in parallel for some of Qilin.Cloud public APIs. A lot of common languages are already supporting gRPC, so we are planning to wait first of HTTP/3 support, than gRPC on HTTP/3 and after that starting to implement gRPC for some of Qilin.Cloud public APIs.

### Official supported languages

| Language | OS | Compilers / SDK |
| --- | --- | --- |
| C/C++ | Linux, Mac | GCC 7.3.1+, Clang 6+ |
| C/C++ | Windows 10+ | Visual Studio 2019+ |
| C# | Linux, Mac | .Net Core, Mono 4+ |
| C# | Windows 10+ | .Net Core, NET 4.5+ |
| Dart | Windows, Linux, Mac | Dart 2.12+ |
| Go | Windows, Linux, Mac | Go 1.13+ |
| Java | Windows, Linux, Mac | Java 8+ (KitKat+ for Android)|
| Kotlin.js | Windows, Linux, Mac | Kotlin 1.3+ |
| Node.js | Windows, Linux, Mac | Node v8+ |
| Objective-C |macOS 10.10+, iOS 9.0+ | Xcode 12+ |
| PHP | Linux, Mac | PHP 7.0+ |
| Python | Windows, Linux, Mac | Python 3.7+ |
| Ruby | Windows, Linux, Mac | Ruby 2.3+ |

_Source: https://grpc.io/docs/#official-support_
_(on Thursday 22nd of June 2023)_

# Status codes

Qilin.Cloud API is using [standardized HTTP status codes](https://www.restapitutorial.com/httpstatuscodes.html) with a body only if needet (it also can be empty). 

There may be custom HTTP status codes like 230-299, 310-399, 460-490, 520-590. Details about that you can find at the concrete interface implementation and [endpoint documentation](https://documentation.api.qilin.cloud/).

# Methods

Each endpoint implements different HTTP methods. The information aboout which are allowed and how to use them can be found in the [endpoint documentation](https://documentation.api.qilin.cloud/).

Our basic concern is that basically all HTTP Methods are allowed in the [standardized way](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).

💡 _Note that these methods should behave as specified by their [standardized meaning (idempotency)](https://restcookbook.com/HTTP%20Methods/idempotency/)._