<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Overview](#overview)
- [Qilin Pipelines](#qilin-pipelines)
   * [From the above diagram, we have these important components:](#from-the-above-diagram-we-have-these-important-components)
      + [Input/Output Connector](#inputoutput-connector)
      + [Ingression Module](#ingression-module)
      + [Egression Module](#egression-module)
      + [Data Routing](#data-routing)
      + [Data Filtering](#data-filtering)
      + [Data Enrichment](#data-enrichment)
- [Example & Setup Guideline](#example--setup-guideline)
   * [Use case](#use-case)
   * [Diagram](#diagram)
   * [Config Instruction](#config-instruction)
      + [Create channels](#create-channels)
      + [Create two basic data pipelines](#create-two-basic-data-pipelines)
      + [Config Data Filtering for each pipeline](#config-data-filtering-for-each-pipeline)
      + [Config Data Enrichment for each pipeline](#config-data-enrichment-for-each-pipeline)
   * [Testing Our Config](#testing-our-config)
      + [Create Product with is not "book" or "phone"](#create-product-with-is-not-book-or-phone)
      + [Create "book" Product](#create-book-product)
      + [Create "phone" product with ConditionName "AsNew" with no German title](#create-phone-product-with-conditionname-asnew-with-no-german-title)
      + [Create "phone" with ConditionName "Demo" product with defined German title](#create-phone-with-conditionname-demo-product-with-defined-german-title)
- [Data models & API specification](#data-models--api-specification)
   * [FilterPredicate](#filterpredicate)
      + [Idea](#idea)
      + [Allowed operators](#allowed-operators)
      + [Model](#model)
      + [Unsupported field for each Operator ](#unsupported-field-for-each-operator)
   * [EnrichmentBlock](#enrichmentblock)
      + [EnrichmentPredicateBranch](#enrichmentpredicatebranch)
      + [EnrichmentBranch](#enrichmentbranch)
   * [EnrichmentAction](#enrichmentaction)
      + [Main Model](#main-model)
      + [Numeric actions](#numeric-actions)
         - [EnrichmentAddAction (Action == "add")](#enrichmentaddaction-action--add)
         - [EnrichmentSubstractAction (Action == "substract")](#enrichmentsubstractaction-action--substract)
         - [EnrichmentMultiplyAction (Action == "multiply")](#enrichmentmultiplyaction-action--multiply)
         - [EnrichmentDivideAction (Action == "divide")](#enrichmentdivideaction-action--divide)
         - [EnrichmentRoundUpAction (Action == "roundUp") & EnrichmentRoundDownAction (Action == "roundDown")](#enrichmentroundupaction-action--roundup--enrichmentrounddownaction-action--rounddown)
      + [String actions](#string-actions)
         - [EnrichmentAddPrefixAction (Action == "addPrefix")](#enrichmentaddprefixaction-action--addprefix)
         - [EnrichmentAddPostfixAction (Action == "addPostfix")](#enrichmentaddpostfixaction-action--addpostfix)
         - [EnrichmentReplaceAction (Action == "Replace")](#enrichmentreplaceaction-action--replace)
         - [EnrichmentChangeCaseAction (Action == "changeCase")](#enrichmentchangecaseaction-action--changecase)
      + [Array actions](#array-actions)
         - [EnrichmentAddFirstAction (Action == "addFirst")](#enrichmentaddfirstaction-action--addfirst)
         - [EnrichmentAddLastAction (Action == "addLast")](#enrichmentaddlastaction-action--addlast)
         - [EnrichmentRemoveAtAction (Action == "removeAt")](#enrichmentremoveataction-action--removeat)
      + [External action](#external-action)
         - [EnrichmentDeepLTranslateAction (Action == "deepLTranslate")](#enrichmentdeepltranslateaction-action--deepltranslate)

<!-- TOC end -->

# Overview
Qilin.Cloud is a composable cloud platform that supports the transfer of data from multiple sources to multiple targets. For example, it could transfer product information data from an ERP to Marketplaces and vice versa.

# Qilin Pipelines
Qilin pipeline is a set of processes designed to systematically move and transform data from one system to another. Typically, data is pushed in from various sources, which can include ERP, PIM, WMS... Once gathered, the data might be cleaned, aggregated, or enriched the data. The transformed data is then loaded into different destination systems such as a marketplace, storefront, or other sale channels for further selling. Data pipelines are crucial for automating the flow of data and are essential for data-driven decision-making processes in businesses.

From a simple Qilin pipeline, we will have an overall diagram like this:
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/c81750fe-1d7f-4067-92d2-e8aa9d9d47be)

## From the above diagram, we have these important components:

### Input/Output Connector
[https://github.com/QilinCloud/QilinCloud/wiki/Definitions-&-Terminology#connector](https://github.com/QilinCloud/QilinCloud/wiki/Definitions-&-Terminology#connector)

### Ingression Module
The ingression module is an important part of Qilin.Cloud, responsible for receiving and processing downstream data for Qilin. This module includes tasks such as: receiving data, comparing differences, processing, business validation, and storing data asynchronously into Qilin.Cloud

### Egression Module
The Egression module is a component of Qilin.Cloud plays the role of controlling upstream data for Qilin before data is sent out. This module includes tasks such as scheduling data transfering, validation, and storing the status of data after it is sent to the Connector.

### Data Routing
Data routing is a mechanism for knowing where data comes from into Qilin and then where it is transported by Qilin. After going through the Data Routing component, data will be duplicated and triggered in different pipelines parallel & independence. That means if data in one pipeline fails, it won't affect other pipelines.

### Data Filtering
Data Filtering provides the ability to filter out unnecessary data before sending it to a target system. This feature is very useful when you have a large amount of data in the source system but you only want to push only data that meets certain conditions to the destination. It's an optional component, we could apply it for each object type (Product, Order, Offer, …) with different filter conditions defined by [FilterPredicate](https://dev.azure.com/marcossoftware/Qilin/_wiki/wikis/Qilin.wiki/764/FilterPredicate).

### Data Enrichment
- Data Enrichment is part of the Data Pipeline and could be located optionally before & after Data Filtering.
- Data Enrichment allows for modification of data payload before sending it to a target system. This includes features like currency conversion, text translating, address validator, filtering out violating words, etc. This feature helps us flexibly customize and change data based on the business requirements of each specific target channel.
- Data Enrichment is a list of Enrichment Blocks, data should be enriched by every single Enrichment Block sequentially, the output of the 1st Enrichment Block will be the input of the 2nd Enrichment Block, and so on. Enrichment flow also could be early completed in every single EnrichmentBlock by setting up a special flag call IsCompleted (It means, data is not needed to run all EnrichmentBlocks in the list)
- The smallest operator of Data Enrichment called EnrichmentAction. An EnrichmentAction is able to modify data such as mathematical changes, cut of text, and so on. Data Enrichment is a plugin system, so the EnrichmentAction not only developed by Qilin, but also able made by external developers. For example, someone provided a plugins that receive current product information (title, description, ...) then send to a custom trained generative AI model to optimize these texts.

- Within a single EnrichmentBlock:
    - It has a list of PredicateEnrichmentBranch & one default PredicateBranch.
    - If PredicateEnrichmentBranches is not empty, we need to select the first branch that has Predicate True result to execute.
    - If no PredicateBranch is executed, DefaultBranch will be executed.
    - Each Branch has a flag called IsCompleted to early complete the list of EnrichmentBlock
    - When executing an EnrichmentBranch, objects will be enriched step by step by EnrichmentActions.

Note: To learn more about EnrichmentBlock, EnrichmentAction please read in [Data models & API specification](#data-models--api-specification).

<!-- Example & Setup Guideline START -->
# Example & Setup Guideline
## Use case
A customer wants to use Qilin Cloud to solve their problem, here are their requirements:
- They already have one ERP to manage all product information and have 2 marketplaces (X & Y).
- They need to sell only "book" products at Marketplace X, "phone" products at Marketplace Y.
- When someone Create/Update products at ERP, product details will be synced directly to the correct Marketplace.
- Before syncing data to Marketplace Y to sell "phone", they want to modify something based on some specific conditions:
  - Add postfix to English product title:
    - If ConditionName is AsNew => (As New)
    - If ConditionName is Demo => (Demo)
    - Otherwise do nothing
  - Translate the title to German from English if German title is empty

## Config Instruction
### Create channels
The first step is create our channels. After created successfully, we need to save 3 channel ids returned by Qilin for using later. 
- The ERP where to manage products
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/280b21c4-2957-46f4-bfd2-7edcdb69814e)

- Marketplace X
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/bcb2de48-6735-4d15-8d1e-9b9ada048c8a)

- Marketplace Y
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/9551eec3-5c14-493b-9005-ce085fc081db)


### Create two basic data pipelines
The next, we use channel ids from  previous step to create pipelines. Then save pipeline id returned by Qilin for using later. 
- Pipeline From ERP to MP X
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/883a4334-a7c8-4572-aaa3-7c8169631fea)
- Pipeline From ERP to MP Y
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/00d7e554-81db-4565-8a58-276bd9486539)

### Config Data Filtering for each pipeline
- Marketplace X only sells "book" Products
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/f3649e50-20e5-401a-b5ab-29b8dca9e0d4)
- Marketplace Y only sells "phone" Products
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/2e76c236-485f-4424-ac78-deb7625c37a6)

### Config Data Enrichment for each pipeline
- Marketplace X: Not set up
- Marketplace Y
  - Enrichment before Filtering: Update title postfix
  - Enrichment after Filtering: Using DeepL API to translate German title, we put after Filtering to reduce call to external API
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/370cf816-b985-487f-ad3a-28c487f0130f)


## Testing Our Config

For testing our config, we will use our logs provided by Data Flow Tracking (DFT).
We should need to look details on "blocks" field return by DFT API, this is a list of items showing how data pass to every single Qilin Component. Each block with has it Id and ParentId which refer to the previous block.


### Create Product with is not "book" or "phone"
Because the tags is empty => Product not sync to any MarketPlace
We could see two Filtering blocks in DFT has status Stopped

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/f2579778-e72b-4f30-a9a1-403580a945f9)

<details>
  <summary>View Full Product Payload</summary>

```JSON
{
    "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
    "productId": "prod_demo0205_001",
    "title": {
        "en-GB": "Super product"
    },
    "brandId": "brand_hh_nike",
    "description": {
        "en-GB": "Product description"
    },
    "GTINs": [
        "12341234"
    ],
    "SKUs": [
        "sku_hh_{{$randomPassword}}"
    ],
    "MPNs": [
        "mnp_1",
        "mpn_2"
    ],
    "shortDescription": {
        "en-GB": "this is short desc for product1"
    },
    "tags": [],
    "deepLinks": [
        "https://example.com/",
        "https://example2.com/"
    ],
    "seoTitle": {
        "en-GB": "this is seo title for product1"
    },
    "seoKeywords": {
        "en-GB": [
            "product1",
            "seo-product1",
            "ontop"
        ]
    },
    "seoDescription": {
        "en-GB": "this is seo desc for product1"
    },
    "length": 10,
    "width": 10,
    "height": 10,
    "weightNet": 10,
    "weightGross": 10,
    "variations": [],
    "variationGroupId": "",
    "categoryIds": [],
    "shippingClassificationId": "ship-1",
    "productGroup": {
        "en-GB": "shoe"
    },
    "crossSellingIds": null,
    "ISBNs": [
        "978-3-16-148410-0"
    ],
    "ASINs": [
        "B017VXKVXE"
    ],
    "hazardCodes": [
        "hazardCode-1"
    ],
    "TARICs": [
        "taric-1",
        "taric-2"
    ],
    "countryOfOrigin": "VNM",
    "MSRP": {
        "amountInFractionalUnit": 10,
        "currency": "USD",
        "divisor": 100
    },
    "unit": 1,
    "container": "container-1",
    "basePriceReferenceVolume": 10,
    "basePriceReferenceUnit": 1,
    "minimumPurchaseQuantity": 10,
    "purchaseQuantity": 12,
    "condition": 1,
    "flexibleAttributes": null,
    "productStatus": "open",
    "updatedDateExternal": null
}
```
</details>

<details>
  <summary>View Full DFT</summary>

```JSON
{
    "message": null,
    "resultTime": "2024-05-02T10:10:26.5167557Z",
    "body": {
        "transaction": {
            "id": "01HWWCGC6ND7798AS6H6B3AF8G",
            "subscriptionId": "bfc12c9e-821d-4351-93db-4092508f5a6e",
            "createdAt": "2024-05-02T10:09:55.021+00:00",
            "fields": {
                "objectType": "Product",
                "action": "create",
                "internalId": "54d8f50e-92e4-4ddd-8c91-1de8514ec6b3",
                "externalId": "prod_demo0205_001",
                "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
                "requestId": null,
                "correlationId": null,
                "targetIds": [
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                ]
            },
            "progress": {
                "prePipelines": null,
                "pipelines": {
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3": {
                        "step": "Filtering",
                        "status": "Stopped"
                    },
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2": {
                        "step": "Filtering",
                        "status": "Stopped"
                    }
                }
            },
            "status": "Passed",
            "additionalInformation": {}
        },
        "blocks": [
            {
                "id": "01HWWCGERN4Z8GC3F3C81K3B10",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGC6SCKW03TSM4T4M1PAY",
                "createdAt": "2024-05-02T10:09:58.915+00:00",
                "step": "Routing",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGERTR4Y6YSECKE024RHH",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGERN4Z8GC3F3C81K3B10",
                "createdAt": "2024-05-02T10:09:58.917+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGERZGRPZ2HCB0C1JNMMS",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGERTR4Y6YSECKE024RHH",
                "createdAt": "2024-05-02T10:09:58.917+00:00",
                "step": "Filtering",
                "status": "Stopped",
                "additionalInformation": {
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "book",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGES0NYMH0WAFD0TYWQ0F",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGERN4Z8GC3F3C81K3B10",
                "createdAt": "2024-05-02T10:09:58.917+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGES8XG15DQ02V49BKH8W",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGES0NYMH0WAFD0TYWQ0F",
                "createdAt": "2024-05-02T10:09:58.917+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Add Postfix base on ConditionName",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "AsNew",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                },
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "Demo",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": [
                        {
                            "Op": "replace",
                            "Path": "$.title.en-GB",
                            "Value": "Super product (As New)",
                            "From": null
                        }
                    ]
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGES85Q0RDHY35QSD63KD",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": "01HWWCGES8XG15DQ02V49BKH8W",
                "createdAt": "2024-05-02T10:09:58.917+00:00",
                "step": "Filtering",
                "status": "Stopped",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "phone",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWCGC6SCKW03TSM4T4M1PAY",
                "transactionId": "01HWWCGC6ND7798AS6H6B3AF8G",
                "parentId": null,
                "createdAt": "2024-05-02T10:09:59.965+00:00",
                "step": "Ingression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            }
        ]
    },
    "pagination": null
}
```
</details>


### Create "book" Product
Product now sync to Marketplace X only. Marketplace Y filtered out.

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/3e320e4e-3a11-4759-8537-d960638fdeec)

<details>
  <summary>View Full Product Payload</summary>

```JSON
{
    "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
    "productId": "prod_demo0205_003",
    "title": {
        "en-GB": "Super product"
    },
    "brandId": "brand_hh_nike",
    "description": {
        "en-GB": "Product description"
    },
    "GTINs": [
        "12341234"
    ],
    "SKUs": [
        "sku_hh_{{$randomPassword}}"
    ],
    "MPNs": [
        "mnp_1",
        "mpn_2"
    ],
    "shortDescription": {
        "en-GB": "this is short desc for product1"
    },
    "tags": ["book"],
    "deepLinks": [
        "https://example.com/",
        "https://example2.com/"
    ],
    "seoTitle": {
        "en-GB": "this is seo title for product1"
    },
    "seoKeywords": {
        "en-GB": [
            "product1",
            "seo-product1",
            "ontop"
        ]
    },
    "seoDescription": {
        "en-GB": "this is seo desc for product1"
    },
    "length": 10,
    "width": 10,
    "height": 10,
    "weightNet": 10,
    "weightGross": 10,
    "variations": [],
    "variationGroupId": "",
    "categoryIds": [],
    "shippingClassificationId": "ship-1",
    "productGroup": {
    },
    "crossSellingIds": null,
    "ISBNs": [
        "978-3-16-148410-0"
    ],
    "ASINs": [
        "B017VXKVXE"
    ],
    "hazardCodes": [
        "hazardCode-1"
    ],
    "TARICs": [
        "taric-1",
        "taric-2"
    ],
    "countryOfOrigin": "VNM",
    "MSRP": {
        "amountInFractionalUnit": 10,
        "currency": "USD",
        "divisor": 100
    },
    "unit": 1,
    "container": "container-1",
    "basePriceReferenceVolume": 10,
    "basePriceReferenceUnit": 1,
    "minimumPurchaseQuantity": 10,
    "purchaseQuantity": 12,
    "condition": 1,
    "flexibleAttributes": null,
    "productStatus": "open",
    "updatedDateExternal": null
}
```
</details>

<details>
  <summary>View Full DFT</summary>

```JSON
{
    "message": null,
    "resultTime": "2024-05-02T10:35:50.2001768Z",
    "body": {
        "transaction": {
            "id": "01HWWDY6Q3B0X56RXC06X6RT36",
            "subscriptionId": "bfc12c9e-821d-4351-93db-4092508f5a6e",
            "createdAt": "2024-05-02T10:34:56.712+00:00",
            "fields": {
                "objectType": "Product",
                "action": "create",
                "internalId": "0ace4844-2e00-4831-8c25-877195e08852",
                "externalId": "prod_demo0205_003",
                "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
                "requestId": null,
                "correlationId": null,
                "targetIds": [
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                ]
            },
            "progress": {
                "prePipelines": null,
                "pipelines": {
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3": {
                        "step": "OutputConnector",
                        "status": "Passed"
                    },
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2": {
                        "step": "Filtering",
                        "status": "Stopped"
                    }
                }
            },
            "status": "Passed",
            "additionalInformation": {}
        },
        "blocks": [
            {
                "id": "01HWWDY6Q76R23KSACMA0B7K39",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": null,
                "createdAt": "2024-05-02T10:34:57.133+00:00",
                "step": "Ingression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZVGGAAZW029BZ2WVZ3",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY6Q76R23KSACMA0B7K39",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Routing",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZVFGD6X39PV553DPHX",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZVGGAAZW029BZ2WVZ3",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZVEC1EXMVCB8ATRMM4",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZVFGD6X39PV553DPHX",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Filtering",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "book",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZVFGK71J1MJ1DQ2GG4",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZVGGAAZW029BZ2WVZ3",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZV13CECR3XGX9K644H",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZVFGK71J1MJ1DQ2GG4",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Add Postfix base on ConditionName",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "AsNew",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                },
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "Demo",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": [
                        {
                            "Op": "replace",
                            "Path": "$.title.en-GB",
                            "Value": "Super product (As New)",
                            "From": null
                        }
                    ]
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY7ZWDZTMXNZ7XFYZBHWV",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZV13CECR3XGX9K644H",
                "createdAt": "2024-05-02T10:34:59.173+00:00",
                "step": "Filtering",
                "status": "Stopped",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "phone",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY9GGESVD0M7N7PN9DDVR",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY7ZVEC1EXMVCB8ATRMM4",
                "createdAt": "2024-05-02T10:35:02.256+00:00",
                "step": "Egression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWDY9GG9JB992NM5Y87X6CN",
                "transactionId": "01HWWDY6Q3B0X56RXC06X6RT36",
                "parentId": "01HWWDY9GGESVD0M7N7PN9DDVR",
                "createdAt": "2024-05-02T10:35:02.256+00:00",
                "step": "OutputConnector",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            }
        ]
    },
    "pagination": null
}
```
</details>

### Create "phone" product with ConditionName "AsNew" with no German title
Product is synced to Marketplace Y with:
- English title has Postfix (As New)
- German title translated from English

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/43100bac-fb2b-471e-a687-e30b6c6b0b97)

<details>
  <summary>View Full Product Payload</summary>

```JSON
{
    "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
    "productId": "prod_demo0205_005",
    "title": {
        "en-GB": "Super phone",
        "de-DE": ""
    },
    "brandId": "brand_hh_nike",
    "description": {
        "en-GB": "Product description"
    },
    "GTINs": [
        "12341234"
    ],
    "SKUs": [
        "sku_hh_{{$randomPassword}}"
    ],
    "MPNs": [
        "mnp_1",
        "mpn_2"
    ],
    "shortDescription": {
        "en-GB": "this is short desc for product1"
    },
    "tags": ["phone"],
    "deepLinks": [
        "https://example.com/",
        "https://example2.com/"
    ],
    "seoTitle": {
        "en-GB": "this is seo title for product1"
    },
    "seoKeywords": {
        "en-GB": [
            "product1",
            "seo-product1",
            "ontop"
        ]
    },
    "seoDescription": {
        "en-GB": "this is seo desc for product1"
    },
    "length": 10,
    "width": 10,
    "height": 10,
    "weightNet": 10,
    "weightGross": 10,
    "variations": [],
    "variationGroupId": "",
    "categoryIds": [],
    "shippingClassificationId": "ship-1",
    "productGroup": {
    },
    "crossSellingIds": null,
    "ISBNs": [
        "978-3-16-148410-0"
    ],
    "ASINs": [
        "B017VXKVXE"
    ],
    "hazardCodes": [
        "hazardCode-1"
    ],
    "TARICs": [
        "taric-1",
        "taric-2"
    ],
    "countryOfOrigin": "VNM",
    "MSRP": {
        "amountInFractionalUnit": 10,
        "currency": "USD",
        "divisor": 100
    },
    "unit": 1,
    "container": "container-1",
    "basePriceReferenceVolume": 10,
    "basePriceReferenceUnit": 1,
    "minimumPurchaseQuantity": 10,
    "purchaseQuantity": 12,
    "condition": "AsNew",
    "flexibleAttributes": null,
    "productStatus": "open",
    "updatedDateExternal": null
}
```
</details>

<details>
  <summary>View Full DFT</summary>

```JSON
{
    "message": null,
    "resultTime": "2024-05-02T10:56:02.893357Z",
    "body": {
        "transaction": {
            "id": "01HWWF3GSCRK7X49XEMZVBAVM4",
            "subscriptionId": "bfc12c9e-821d-4351-93db-4092508f5a6e",
            "createdAt": "2024-05-02T10:55:19.361+00:00",
            "fields": {
                "objectType": "Product",
                "action": "create",
                "internalId": "945209b5-ef59-4642-8a42-84a5216d1dc9",
                "externalId": "prod_demo0205_005",
                "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
                "requestId": null,
                "correlationId": null,
                "targetIds": [
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                ]
            },
            "progress": {
                "prePipelines": null,
                "pipelines": {
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3": {
                        "step": "Filtering",
                        "status": "Stopped"
                    },
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2": {
                        "step": "OutputConnector",
                        "status": "Passed"
                    }
                }
            },
            "status": "Passed",
            "additionalInformation": {}
        },
        "blocks": [
            {
                "id": "01HWWF3GSC6P871V2XX5CND185",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": null,
                "createdAt": "2024-05-02T10:55:23.297+00:00",
                "step": "Ingression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0MJQXCV6YA3WY6MZ79",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3GSC6P871V2XX5CND185",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Routing",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0MYCZD0XAAC8S92YF6",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0MJQXCV6YA3WY6MZ79",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0NKRJPPJJPQMPPKBNM",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0MYCZD0XAAC8S92YF6",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Filtering",
                "status": "Stopped",
                "additionalInformation": {
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "book",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0NAH3E50AJDV0MTY8P",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0MJQXCV6YA3WY6MZ79",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0NVBWN0WNZHCBMF32F",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0NAH3E50AJDV0MTY8P",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Add Postfix base on ConditionName",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "AsNew",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                },
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "Demo",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": [
                        {
                            "Op": "replace",
                            "Path": "$.title.en-GB",
                            "Value": "Super phone (As New)",
                            "From": null
                        }
                    ]
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3J0NFNCRWSTN7SNB4P3W",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0NVBWN0WNZHCBMF32F",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Filtering",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "phone",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3QKG3C29ZD3CY4TFD9FN",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3J0NFNCRWSTN7SNB4P3W",
                "createdAt": "2024-05-02T10:55:26.39+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Translating to German by DeepL",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "empty",
                                        "Path": "$.title.de-DE",
                                        "Value": null,
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "deepLTranslate",
                                            "Path": "$.title.de-DE",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": [
                        {
                            "Op": "replace",
                            "Path": "$.title.de-DE",
                            "Value": "Super Telefon (wie neu)",
                            "From": null
                        }
                    ]
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3SB0VV9M0FP9X37JKJ24",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3QKG3C29ZD3CY4TFD9FN",
                "createdAt": "2024-05-02T10:55:29.427+00:00",
                "step": "Egression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWF3SB09WTRCNX6AD9W1FT6",
                "transactionId": "01HWWF3GSCRK7X49XEMZVBAVM4",
                "parentId": "01HWWF3SB0VV9M0FP9X37JKJ24",
                "createdAt": "2024-05-02T10:55:29.427+00:00",
                "step": "OutputConnector",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            }
        ]
    },
    "pagination": null
}
```
</details>

### Create "phone" with ConditionName "Demo" product with defined German title
Product is synced to Marketplace Y with:
- English title has Postfix (Demo)
- German title not translated from English, keep same as beginning when creating

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/dff9154d-cce0-48b0-b91f-3d652d9534f5)

<details>
  <summary>View Full Product Payload</summary>

```JSON
{
    "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
    "productId": "prod_demo0205_006",
    "title": {
        "en-GB": "Super phone",
        "de-DE": "German original title"
    },
    "brandId": "brand_hh_nike",
    "description": {
        "en-GB": "Product description"
    },
    "GTINs": [
        "12341234"
    ],
    "SKUs": [
        "sku_hh_{{$randomPassword}}"
    ],
    "MPNs": [
        "mnp_1",
        "mpn_2"
    ],
    "shortDescription": {
        "en-GB": "this is short desc for product1"
    },
    "tags": ["phone"],
    "deepLinks": [
        "https://example.com/",
        "https://example2.com/"
    ],
    "seoTitle": {
        "en-GB": "this is seo title for product1"
    },
    "seoKeywords": {
        "en-GB": [
            "product1",
            "seo-product1",
            "ontop"
        ]
    },
    "seoDescription": {
        "en-GB": "this is seo desc for product1"
    },
    "length": 10,
    "width": 10,
    "height": 10,
    "weightNet": 10,
    "weightGross": 10,
    "variations": [],
    "variationGroupId": "",
    "categoryIds": [],
    "shippingClassificationId": "ship-1",
    "productGroup": {
    },
    "crossSellingIds": null,
    "ISBNs": [
        "978-3-16-148410-0"
    ],
    "ASINs": [
        "B017VXKVXE"
    ],
    "hazardCodes": [
        "hazardCode-1"
    ],
    "TARICs": [
        "taric-1",
        "taric-2"
    ],
    "countryOfOrigin": "VNM",
    "MSRP": {
        "amountInFractionalUnit": 10,
        "currency": "USD",
        "divisor": 100
    },
    "unit": 1,
    "container": "container-1",
    "basePriceReferenceVolume": 10,
    "basePriceReferenceUnit": 1,
    "minimumPurchaseQuantity": 10,
    "purchaseQuantity": 12,
    "condition": "Demo",
    "flexibleAttributes": null,
    "productStatus": "open",
    "updatedDateExternal": null
}
```
</details>

<details>
  <summary>View Full DFT</summary>

```JSON
{
    "message": null,
    "resultTime": "2024-05-02T10:59:53.1292842Z",
    "body": {
        "transaction": {
            "id": "01HWWFB5VB48J3GF4DCY856AG0",
            "subscriptionId": "bfc12c9e-821d-4351-93db-4092508f5a6e",
            "createdAt": "2024-05-02T10:59:30.405+00:00",
            "fields": {
                "objectType": "Product",
                "action": "create",
                "internalId": "0c7decc4-f14c-4523-aa97-b236ba675c9a",
                "externalId": "prod_demo0205_006",
                "sourceId": "e4afc249-90f9-4ea7-8829-fec8cc225c2c",
                "requestId": null,
                "correlationId": null,
                "targetIds": [
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                ]
            },
            "progress": {
                "prePipelines": null,
                "pipelines": {
                    "0f262e69-0aa5-4988-83cd-1a7b4e9444a3": {
                        "step": "Filtering",
                        "status": "Stopped"
                    },
                    "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2": {
                        "step": "OutputConnector",
                        "status": "Passed"
                    }
                }
            },
            "status": "Passed",
            "additionalInformation": {}
        },
        "blocks": [
            {
                "id": "01HWWFB7079K93CSK90C83KA5G",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB5VFN2MHDXGZQ90EZK4H",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Routing",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB707128C4W4PAHRSDW47",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB7079K93CSK90C83KA5G",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB707SB39QGKKZ37JQRXX",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB707128C4W4PAHRSDW47",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Filtering",
                "status": "Stopped",
                "additionalInformation": {
                    "TargetId": "0f262e69-0aa5-4988-83cd-1a7b4e9444a3",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "book",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB707BH3EHG517MBMG6B4",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB7079K93CSK90C83KA5G",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Pipeline",
                "status": "Passed",
                "additionalInformation": {
                    "TargetName": null,
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2"
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB70768AB84T4DKW8M49C",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB707BH3EHG517MBMG6B4",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Add Postfix base on ConditionName",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "AsNew",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                },
                                {
                                    "Predicate": {
                                        "Operator": "eq",
                                        "Path": "$.conditionName",
                                        "Value": "Demo",
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "addPostfix",
                                            "Path": "$.title.en-GB",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": [
                        {
                            "Op": "replace",
                            "Path": "$.title.en-GB",
                            "Value": "Super phone (Demo)",
                            "From": null
                        }
                    ]
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB707A3QZ6JEKHH105AT7",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB70768AB84T4DKW8M49C",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Filtering",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "Policy": {
                        "Operator": "arrayContains",
                        "Path": "$.tags",
                        "Value": "phone",
                        "Conditions": null
                    }
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB707NC5M87QJPTWC1AD3",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB707A3QZ6JEKHH105AT7",
                "createdAt": "2024-05-02T10:59:32.476+00:00",
                "step": "Enrichment",
                "status": "Passed",
                "additionalInformation": {
                    "TargetId": "adaa84e1-75dc-48f8-9f8d-14da1f4ac6a2",
                    "EnrichmentBlocks": [
                        {
                            "Name": "Translating to German by DeepL",
                            "Description": null,
                            "PredicateBranches": [
                                {
                                    "Predicate": {
                                        "Operator": "empty",
                                        "Path": "$.title.de-DE",
                                        "Value": null,
                                        "Conditions": null
                                    },
                                    "Actions": [
                                        {
                                            "Action": "deepLTranslate",
                                            "Path": "$.title.de-DE",
                                            "IsFailAccepted": false
                                        }
                                    ],
                                    "IsCompleted": false
                                }
                            ],
                            "DefaultBranch": {
                                "Actions": [],
                                "IsCompleted": false
                            }
                        }
                    ],
                    "Diff": []
                },
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB5VFN2MHDXGZQ90EZK4H",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": null,
                "createdAt": "2024-05-02T10:59:35.203+00:00",
                "step": "Ingression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB8BTC9GCN0YGXSJJHB41",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB707NC5M87QJPTWC1AD3",
                "createdAt": "2024-05-02T10:59:35.525+00:00",
                "step": "Egression",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            },
            {
                "id": "01HWWFB8BTF4Q70W6PK8YB2FWY",
                "transactionId": "01HWWFB5VB48J3GF4DCY856AG0",
                "parentId": "01HWWFB8BTC9GCN0YGXSJJHB41",
                "createdAt": "2024-05-02T10:59:35.525+00:00",
                "step": "OutputConnector",
                "status": "Passed",
                "additionalInformation": {},
                "exceptionMessage": null
            }
        ]
    },
    "pagination": null
}
```
</details>

<!-- Example & Setup Guideline END -->


# Data models & API specification

## FilterPredicate

- Is an expression containing conditions to check whether an object is satisfied or not. Each FilterPredicate, after being declared, will receive an object and return a boolean result.
- In detail, it defines what fields are used for verifying, the conditions and operations.
- FilterPredicate is used in Data Filtering & Data Enrichment

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/b1fa0b47-472a-4f6c-8a61-587e460b226e)
    

### Idea

We referred to JSON Predicate (http://www.watersprings.org/pub/id/draft-snell-json-test-01.html) to create the FilterPredicate model.

### Allowed operators

https://marcossoftware-my.sharepoint.com/:x:/p/m_costea/EdIfYsPzUtNFrlqmpOKc0f0BtFeAkLt-K-2Q470q3WjJSQ?rtime=wT6ha97-20g

- Generic: Null, NotNull, Equals (Eq), EqualIgnoreCase (EqIgnoreCase), NotEqual
- String: Empty, NotEmpty, Contains, ContainsIgnoreCase
- Number: GreaterThan (GT), GreaterThanOrEqual (GTE), LessThan (GT), LessThanOrEqual (LTE)
- Array: ArrayContains, ArrayEmpty, ArrayNotEmpty
- Logic: And, Or, Not, XOr

### Model
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/c22750ec-868d-4271-8df2-ea7548e5a456)

Example:
- Non-logical operator:
```
"FilterPredicate": {
   "operator": "Eq",
   "path": "$.BrandId",
   "value": "external-brand-53"
}
```
- Logical operator:
```
"FilterPredicate": {
    "operator": "And",
    "conditions": [
       {
           "operator": "ArrayContains",
           "path": "$.CategoryIds",
           "value": "category_external_id_1"
       },
       {
           "operator": "ArrayContains",
           "path": "$.CategoryIds",
           "value": "category_external_id_2"
       }
    ]
},
```

### Unsupported field for each Operator 
![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/fdf5e530-4652-4309-8a77-3b1cd99d2fb0)


## EnrichmentBlock
| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Name | string | Yes | The name of the EnrichmentBlock. |  |
| Description | string | No | The description of the ChannelMapping. |  |
| PredicateBranches | List<EnrichmentPredicateBranch> | Yes | A list of conditional enrichment actions in the enrichment block. | |
| DefaultBranch | EnrichmentBranch | Yes | A list of default enrichment actions in the enrichment block. | |

### EnrichmentPredicateBranch
| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Predicate | [FilterPredicate](/Qilin-Technical-Document/Transfering-data-with-Qilin.Cloud-Pipelines/Data-models-&-API-specification/FilterPredicate) | Yes | The condition to execute the data enrichment action. | |
| Actions | List<[EnrichmentAction](/Qilin-Technical-Document/Transfering-data-with-Qilin.Cloud-Pipelines/Data-models-&-API-specification/EnrichmentAction)> | Yes | A list of actions to execute if the condition is true. | |
| IsCompleted | bool | Yes | Indicates if the successful execution of this enrichment branch causes the completion of data enrichment. | |

### EnrichmentBranch
| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Actions | List<[EnrichmentAction](/Qilin-Technical-Document/Transfering-data-with-Qilin.Cloud-Pipelines/Data-models-&-API-specification/EnrichmentAction)> | Yes | A list of actions to execute if the condition is true. | |
| IsCompleted | bool | Yes | Indicates if the successful execution of this enrichment branch causes the completion of data enrichment. | |

## EnrichmentAction
### Main Model

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Action | string | Yes | The type of action. |  |
| Path | string | Yes | The path of the property for enrichment. |  |
| IsFailAccepted | bool | Yes | Indicates if failure is acceptable for this action | |

These are the base properties of EnrichmentAction, which means that every type of EnrichmentAction will have these fields AND other fields that belong to that action type.

### Numeric actions

#### EnrichmentAddAction (Action == "add")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | decimal | Yes | The value to perform addition with the designated property's value. |  |

#### EnrichmentSubstractAction (Action == "substract")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | decimal | Yes | The value to perform subtraction with the designated property's value. |  |

#### EnrichmentMultiplyAction (Action == "multiply")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | decimal | Yes | The value to perform multiplication with the designated property's value. |  |

#### EnrichmentDivideAction (Action == "divide")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | decimal | Yes | The value to perform division with the designated property's value. |  |

#### EnrichmentRoundUpAction (Action == "roundUp") & EnrichmentRoundDownAction (Action == "roundDown")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Precision | int | Yes |  |  |

### String actions

#### EnrichmentAddPrefixAction (Action == "addPrefix")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | string | Yes | The value to be added as the prefix of a string. |  |

#### EnrichmentAddPostfixAction (Action == "addPostfix")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | string | Yes | The value to be added as the postfix of a string. |  |

#### EnrichmentReplaceAction (Action == "Replace")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| NewValue | string | Yes |  |  |
| ReplacedText | string | Yes |  |  |
| Pattern | string | No |  |  |
| IsReplaceAll | bool | Yes |  |  |
| IsCaseSensitive | bool | Yes |  |  |

#### EnrichmentChangeCaseAction (Action == "changeCase")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| NewValue | Enum[ChangeTo] | Yes |  | ToUpperCase = 0, ToLowerCase = 1 |

### Array actions

#### EnrichmentAddFirstAction (Action == "addFirst")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | object | Yes | The value to be added as the first element in an array. |  |

#### EnrichmentAddLastAction (Action == "addLast")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Value | object | Yes | The value to be added as the last element in an array. |  |

#### EnrichmentRemoveAtAction (Action == "removeAt")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Index | int | Yes | The index of the element to be removed from the array. |  |

### External action

#### EnrichmentDeepLTranslateAction (Action == "deepLTranslate")

| Column name | Type | IsRequired | Description | Remark |
|--|--|--|--|--|
| Secrets | Dictionary<string, string> | No | Credential details |  |
| InputPath | string | Yes |  |  |
| SourceLang | string | No |  |  |
| TargetLang | string | Yes |  |  |