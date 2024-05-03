<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [FilterPredicate](#filterpredicate)
   * [Idea](#idea)
   * [Allowed operators](#allowed-operators)
   * [Model](#model)
   * [Unsupported field for each Operator ](#unsupported-field-for-each-operator)
- [EnrichmentBlock](#enrichmentblock)
   * [EnrichmentPredicateBranch](#enrichmentpredicatebranch)
   * [EnrichmentBranch](#enrichmentbranch)
- [EnrichmentAction](#enrichmentaction)
   * [Main Model](#main-model)
   * [Numeric actions](#numeric-actions)
   * [String actions](#string-actions)
   * [Array actions](#array-actions)
   * [External action](#external-action)

<!-- TOC end -->

## FilterPredicate

- Is an expression containing conditions to check whether an object is satisfied or not. Each FilterPredicate, after being declared, will receive an object and return a boolean result.
- In detail, it defines what fields are used for verifying, the conditions and operations.
- FilterPredicate is used in Data Filtering & Data Enrichment

![image](https://github.com/QilinCloud/QilinCloud/assets/47022612/48f92783-b7e0-49d9-96dc-69c60e6de4b0)
    

### Idea

We referred to JSON Predicate (http://www.watersprings.org/pub/id/draft-snell-json-test-01.html) to create the FilterPredicate model.

### Allowed operators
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