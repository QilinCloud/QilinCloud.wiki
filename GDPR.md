# Table of Contents

- [General](#general)
- [Qilin.Cloud is a processor, API consumer is a controller](#qilincloud-is-a-processor-api-consumer-is-a-controller)
- [Delete personal data](#delete-personal-data)

***

# General

Introduced in 2016, and implemented in 2018, GDPR ([General Data Protection Regulation](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)) was introduced to give individuals more control over their personal data. It's important to understand the roles of Qilin.Cloud and the API consumers in GDPR compliance.

# Qilin.Cloud is a processor, API consumer is a controller

All of the activity is structured in a way, where Qilin.Cloud acts as a data processor and the API consumers acts as a data controller. For example, customer information like First Name, Last Name, and Email Address is passed over to Qilin.Cloud through the API to create an appointment, then the same data is sent to the API consumers CRM through Qilin.Cloud API. During the whole process the API consumer remains in control of this data - meaning, creating, enriching, modifying, or removing the data are all API consumers privileges, but the Qilin.Cloud and the CRM act as data processors.

As a Data Processor, Qilin.Cloud is responsible for safeguarding the data of our partners' and partners' users as it flows through Qilin.Cloud.

As a Data Controller, you (the API consumer) are responsible for safeguarding the data of your customers as they interact directly with services integrated with Qilin.Cloud.

# Delete personal data

GDPR law requires from your customers to delete personal data after they got requested within 1 month.

In Qilin.Cloud there are 2 regions where personal data of your customer can exist:

- Databases for processing requests
- Log

You, as the API consumer, have the full power to delete every object from the databases thats belong to your subscription. Therefore it's your responsibility to implement the necessary functionality to empower your users comply with the GDPR law.
_(Although Qilin.Cloud is working with soft deletion mechanisms, the requirements of GDPR are met, because soft deleted objects are not stored more than 1 month, before they get hard deleted automatically.)_

In case of logs, Qilin.Cloud is GDPR compliant by design. Qilin.Cloud does not store any log longer than 1 month before they get hard deleted automatically.

In both ways, 1 month is the deadline required by GDPR law for deletion the personal data.