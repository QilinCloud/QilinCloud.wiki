# Table of Contents
- [Authentication types](#authentication-types)
  * [bearer](#bearer)
  * [API key](#api-key)
- [User management](#user-management)

***

# Authentication types
There are 2 ways for authentication among the Qilin.Cloud API:

## bearer
An open protocol to allow secure authorization in a simple and standard method from web, mobile and desktop applications.

- Security Scheme Type: HTTP
- HTTP Authorization Scheme: bearer
- Bearer format: JWT

## API key

- Security Scheme Type: API Key
- Header parameter name: x-api-key


# User management
Each account will get 1 initial SA API key after registration.
Having this, sub accounts must be created by using the [Platform API](https://github.com/QilinCloud/API-Platform).
While choosing roles, scopes and some additional information when creating sub accounts, this is also the place to choose between `sandbox mode` and `productive mode`. 

_(You can read more about our sandbox environment [here](https://github.com/QilinCloud/QilinCloud/wiki/Sandbox-Environment))_

⚠️ We highly recommend to not use the initial SA API key under any circumstances in productive environments.
There you should generate fine granulated sub accounts at least for:
- each member in you team working with Qilin.Cloud
- each external application or service working with Qilin.Cloud