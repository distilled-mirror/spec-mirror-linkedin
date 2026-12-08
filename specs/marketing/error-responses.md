# Updated Marketing API Error Responses - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

## Overview

To make error messages more actionable, we have introduced a standardized error response schema that includes:

- New error response fields: errorDetailType and errorDetails.
- Standard HTTP status codes that will be specific to the error.
- Updated messages which are clear, actionable, and structured.

Note

These updates are available for [adCampaignGroups](integrations/ads/account-structure/create-and-manage-campaign-groups), [adCampaigns](integrations/ads/account-structure/create-and-manage-campaigns) and [adAccounts](integrations/ads/account-structure/create-and-manage-accounts) endpoints only.

By providing a machine-readable error response schema, you'll know exactly how to troubleshoot and be able to programmatically fix the error. These changes should make it easier for you to debug effectively on your own.

## Changes in Error Response

#### Sample of Old Error Response

```json
{
    "message": "Validation failed because [{reason=FIELD_VALUE_CONDITIONAL_TOO_LOW, field=totalBudget, type=INVALID_VALUE, message=/totalBudget/amount cannot be set to 10; it cannot be lower than /dailyBudget/amount 50, parameters={field1=/totalBudget/amount, value2=50, value1=10, field2=/dailyBudget/amount, key=348989835}}]",
    "serviceErrorCode": 10007,
    "status": 400,
}
```

### Old Error Response Schema

| Field | Type | Description |
| --- | --- | --- |
| message | string | A description of the error. |
| serviceErrorCode | int | A subcode that further classifies the error. |
| status | int | The HTTP status code. |

#### Sample of New Error Response

```json
{
    "message": "/Campaign/totalBudget/amount cannot be set to 10; it cannot be lower than /Campaign/dailyBudget/amount 50",
    "serviceErrorCode": 10007,
    "status": 400,
    "code": "CONDITIONAL_VALUE_TOO_LOW",
    "errorDetailType": "com.linkedin.common.error.BadRequest",
    "errorDetails": {
        "conditionalInputErrors": [
            {
                "input": {
                    "value": {
                        "decimalValue": "10"
                    },
                    "inputPath": {
                        "fieldPath": "/Campaign/totalBudget/amount"
                    }
                },
                "minValue": "50",
                "code": "CONDITIONAL_VALUE_TOO_LOW",
                "description": "/Campaign/totalBudget/amount cannot be set to 10; it cannot be lower than /Campaign/dailyBudget/amount 50",
                "relatedInputs": [
                    {
                        "value": {
                            "decimalValue": "50"
                        },
                        "inputPath": {
                            "fieldPath": "/Campaign/dailyBudget/amount"
                        }
                    }
                ]
            }
        ]
    }
}
```

### New Error Response Schema

| Field | Type | Description |
| --- | --- | --- |
| message | string | A description of the error. |
| serviceErrorCode | int | A subcode that further classifies the error. |
| status | int | The HTTP status code. |
| errorDetails | JSON object | Additional error details. Please see this section for schema. This field may be absent in certain cases. |
| errorDetailType | string | Name of the schema for error detail. `com.linkedin.common.error.BadRequest` is the only available type in this release and more will be added in the future. This field may be absent in certain cases. |
| code | string | The constant error code that defines the category of the error. Please see this section for all possible error codes. |

Note: If you're getting `code` in the response, it means you're getting the new error response.

#### ErrorDetails Schema

`com.linkedin.common.error.BadRequest` schema

| Field | Type | Description |
| --- | --- | --- |
| inputErrors | InputError[] | Input validation failures for the request query parameters and request body. |
| conditionalInputErrors | ConditionalInputError[] | Conditional input validation failures for the request query parameters and request body. |

#### InputError Schema

For examples of errors, please see this section

| Field | Type | Description |
| --- | --- | --- |
| code | string | The error code, e.g. FIELD\_VALUE\_TOO\_LOW. |
| input | Input | The input in user request causing the error. |
| key | optional string | The key or an index of an entity in the request for batch operations. |
| allowedType | optional string | The type that's allowed for the input field. |
| description | string | An explanation of why the query parameters in the request are bad. |
| minLength | optional int | The minimum length that's allowed for the input field. |
| maxLength | optional int | The maximum length that's allowed for the input field. |
| encoding | optional string | String encoding that's used for the input field. |
| minValue | optional BigDecimal | The minimum value that's allowed for an input field. |
| maxValue | optional BigDecimal | The maximum value that's allowed for an input field. |
| regex | optional string | The regular expression pattern that input must match. |

#### ConditionalInputError Schema

ConditionalInputError has all fields in InputError, along with the below field.

| Field | Type | Description |
| --- | --- | --- |
| relatedInputs | Input[] | Other inputs that cause the error when combined with the “input” field. |

#### Input Schema

| Field | Type | Description |
| --- | --- | --- |
| inputPath | oneOf [fieldPath: string, parameterPath: string] | - `fieldPath`: a path to the field that caused the error e.g. `/Campaign/runSchedule/start`.<br>- `parameterPath`: a path to the parameter within a field that caused the error e.g. `/Campaign/targetingCriteria/include urn:li:adTargetingFacet:locations` |
| value | optional oneOf [decimalValue: BigDecimal, stringValue: string, booleanValue:boolean] | - `decimalValue`: the provided value with type `BigDecimal` in client request for "inputPath"<br>- `stringValue`: the provided value with type `string` in client request for "inputPath"<br>- `booleanValue`: the provided value with type `boolean` in client request for "inputPath" |

### Http Status Code Changes

| Old Error Message | Old Http Status Code | New Error Message | New Http Status Code |
| --- | --- | --- | --- |
| Viewer may not have permission {permission} on entity {entity} | 400 | Viewer may not have permission {permission} on entity {entity} | 403 |
| Viewer may not have permission on field {field} | 400 | Viewer may not have permission on {field} | 403 |
| Viewer may not change {field} on {key} from {oldValue} to {newValue} | 400 | Viewer may not have permission to change {field} on {entity} from {oldValue} to {newValue} | 403 |
| Cannot fetch audience size for the given targetingCriteria field. | 400 | Cannot fetch audience size for the given targeting criteria field | 500 |
| Cannot fetch segment information for the given targetingFacets field. | 400 | Cannot fetch segment information for the given targeting facets field | 500 |

## Error Codes

Below is a list of all possible error codes along with the Http status code and message templates that could be present in the response.

### General Errors

| Code | HTTP Status Code | Error Message Template |
| --- | --- | --- |
| ACTION\_NOT\_ALLOWED\_FOR\_CANCELLED\_STATUS | 400 | Action {action} not allowed for cancelled campaigns |
| AUDIENCE\_SIZE\_TOO\_SMALL | 400 | The calculated audience size is too small for the given targeting. A minimum audience size of {minValue} is needed |
| BILLING\_NOT\_EDITABLE\_FOR\_LMS\_ENTERPRISE | 400 | {field} is not editable for LMS Enterprise accounts |
| CAMPAIGN\_GROUP\_CREATION\_NOT\_ALLOWED | 400 | Campaign Group creation is not allowed for Enterprise accounts |
| CANNOT\_UPDATE\_BACKFILLED\_CAMPAIGN\_GROUPS | 400 | Backfilled campaign groups can't be updated |
| CONDITIONAL\_FIELD\_NOT\_ALLOWED | 400 | {field1} is not allowed when field {field2} is set to {value2} |
| CONDITIONAL\_INVALID\_VALUE | 400 | {field1} can't be set to {value1} if {field2} is set to {value2} |
| CONDITIONAL\_MISSING\_FIELD | 400 | {field1} is required if {field2} is set to {value2} |
| CONDITIONAL\_VALUE\_TOO\_HIGH | 400 | {field1} can't be set to {value1}; it can't be higher than {field2} {value2} |
| CONDITIONAL\_VALUE\_TOO\_LOW | 400 | {field1} can't be set to {value1}; it can't be lower than {field2} {value2} |
| CONVERSION\_CAMPAIGN\_MISSING\_ASSOCIATED\_CONVERSION | 400 | Campaign being optimized for conversion should have at least one valid conversion associated with it |
| CREATE\_NOT\_ALLOWED\_WITH\_FAILED\_CREATIVES | 400 | Campaign creation is not allowed with creatives in failed state |
| DATE\_IMMUTABLE\_WHEN\_PASSED | 400 | {field} can't be updated when it has already passed |
| DATE\_TOO\_EARLY | 400 | {field} value {value} must be no earlier than {date} |
| DELETE\_ALLOWED\_ONLY\_FOR\_DRAFT\_STATUS | 400 | Delete is allowed only in draft state |
| ENTITY\_WITH\_SAME\_KEY\_ALREADY\_EXISTS | 400 | An entity with the same {field} already exists |
| FAILED\_TO\_GET\_VALID\_CAMPAIGN\_CONFIGURATION | 400 | Failed to fetch valid campaign configurations for account {account} and campaign group {campaignGroup} |
| FAILED\_TO\_PROCESS\_CAMPAIGN\_FOR\_AUDIENCE\_SIZE\_ESTIMATION | 400 | Failed to process campaign for audience size estimation |
| FAILED\_TO\_PROCESS\_TARGETING\_CRITERIA | 400 | Failed to process campaign for audience size estimation |
| FAILED\_TO\_RETRIEVE\_AUDIENCE\_SIZE | 500 | Cannot fetch audience size for the given targeting criteria field |
| FAILED\_TO\_RETRIEVE\_SEGMENTS | 500 | Cannot fetch segment information for the given targeting facets field |
| FAILED\_TO\_SETUP\_ACCOUNT\_REPORTING | 500 | Cannot create account because of internal error in setting up reporting during the creation process |
| FAILED\_TO\_VALIDATE\_AGAINST\_ALLOWED\_CAMPAIGN\_TYPES | 400 | Failed to validate against allowed campaign type(s) for account {account} |
| FIELD\_CANNOT\_BE\_BOTH\_IN\_INCLUDED\_AND\_EXCLUDED\_TARGETING | 400 | Cannot have {field} in both included and excluded targeting |
| FIELD\_IMMUTABLE\_FOR\_NON\_DRAFT\_CAMPAIGNS | 400 | {field} can't be updated unless in draft state |
| FIELD\_LENGTH\_TOO\_LONG | 400 | {field} length {length} can't exceeded maximum {max} length |
| FIELD\_NOT\_ALLOWED\_FOR\_ENTERPRISE\_LMS\_ACCOUNTS | 400 | Account {field} must be null for Enterprise LMS accounts |
| FIELD\_NOT\_ALLOWED | 400 | {field} is not allowed to be set |
| FIELD\_VALUE\_DOES\_NOT\_EXIST | 400 | {field} value {value} doesn't exist |
| FIELD\_VALUE\_NOT\_ACTIVE | 400 | {field} value {value} is not active |
| FIELD\_VALUE\_NOT\_ALLOWED\_FOR\_SEGMENT\_STATUS | 400 | {field} field with Ad Segment {adSegmentId} can't be added to campaign {campaignId} due to invalid segment status value {status} |
| FIELD\_VALUE\_TOO\_HIGH | 400 | {field} value {value} can't be higher than {max} |
| FIELD\_VALUE\_TOO\_LOW | 400 | {field} value {value} can't be lower than {min} |
| IMMUTABLE\_ASSOCIATED\_ENTITY | 400 | Associated entity can't be changed for talent landing or sponsored update campaigns |
| IMMUTABLE\_CAMPAIGN\_FLOOR\_PRICE | 400 | Campaign floor price can't be updated once set for Sponsored Updates, InMail, and Dynamic campaigns |
| IMMUTABLE\_CAMPAIGN\_OBJECTIVE\_TYPE | 400 | Campaign objective type can't be updated once set |
| IMMUTABLE\_CAMPAIGN\_TARGETING\_AD\_ZONES | 400 | Dynamic Ad Campaigns may not change the size or switch between mobile and non-mobile adzones unless in draft mode |
| INSUFFICIENT\_CAMPAIGN\_GROUP\_BUDGET | 400 | The campaign group needs a minimum available budget of {value1}. Currently the remaining campaign group budget is {value2}. Please increase your campaign group total budget to {value3} to meet the minimum amount required to proceed |
| INVALID\_CAMPAIGN\_CONFIGURATION | 400 | ObjectiveType {objectiveType}, CampaignFormat {format}, CampaignType {type}, OptimizationTargetType {optimizationTargetType}, CostType {costType}, OffsiteDeliveryEnabled {offsiteDeliveryEnabled}, audienceExpansionEnabled {audienceExpansionEnabled} is not a valid CampaignConfiguration |
| INVALID\_ENTITLEMENT\_FOR\_TALENT\_LEAD | 400 | Talent Leads objective can't be created as account doesn't have valid entitlement |
| INVALID\_OBJECTIVE\_TYPE\_WITH\_MYNETWORK\_DELIVERY | 400 | Ads with objective type {objectiveType} can't be served on my network page. The allowed objective types are Engagement and Creative Engagement |
| INVALID\_PAST\_ATTRIBUTE\_COMBINATION | 400 | Only one {attributeName} field can be populated except past and current. Past must be inclusive while current is exclusive. {attributeName}sAll: {allValue} {attributeName}sPast: {pastValue} {attributeName}(Current): {currentValue} |
| INVALID\_SEGMENT\_ID\_AND\_FACET\_COMBINATION\_PROVIDED | 400 | Audience segment {adSegmentId} doesn't belong to the facet {value1}. The expected facet is {value2} |
| INVALID\_BILLING\_REFERENCE | 400 | Invalid value {value} for billing reference. Must be a valid URN |
| INVALID\_BILLING\_PARENT\_REFERENCE | 400 | Invalid value {value} for billing parent reference. Must be a valid URN |
| INVALID\_VALUE\_BLANK\_FIELD | 400 | {field} can't be blank |
| INCOMPATIBLE\_TARGETING\_COMBINATION | 400 | {field} can't be set in targeting as it's incompatible with other targeting facets |
| INVALID\_VALUE\_DUPLICATE\_EXIST | 400 | {field} value {value} includes duplicates |
| INVALID\_VALUE\_FOR\_FIELD | 400 | {field} can't be set to {value} |
| MISMATCH\_FIELDS | 400 | Value {value1} of {field1} expected to match value {value2} of {field2} |
| MISSING\_CAMPAIGN\_GROUP\_ID | 400 | Campaign creation failed. This account has multiple campaign groups, so a campaign group field must be specified |
| MISSING\_FIELD | 400 | {field} is required but missing |
| MISSING\_POSITIVE\_OPTION | 400 | The positive option is required for {field} but missing |
| MULTIPLE\_VALIDATIONS\_FAILED | 400 | Multiple errors occurred during the input validation. Please see errorDetails for more information. |
| MULTIPLE\_VALUES\_NOT\_ALLOWED | 400 | {field} can't have multiple values |
| NONCHARGEABLE\_NOT\_ALLOWED\_UNLESS\_ACTIVE\_ACCOUNT | 400 | Cannot create a non chargeable account unless its status is set to ACTIVE |
| NO\_DELETE\_ON\_LMS\_ENTERPRISE\_CAMPAIGN\_GROUPS | 400 | Deleting campaign groups in Marketing Solutions enterprise accounts is not allowed. You may change their statuses to Archived instead |
| NO\_PERMISSION\_ON\_ENTITY | 403 | Viewer may not have permission {permission} on entity {entity} |
| NO\_PERMISSION\_ON\_FIELD | 403 | Viewer may not have permission on {field} |
| NO\_PERMISSION\_TO\_UPDATE | 403 | Viewer may not have permission to change {field} on {entity} from {oldValue} to {newValue} |
| OBJECTIVE\_CHANGE\_NOT\_ALLOWED | 400 | Objective can only be changed from WEBSITE\_TRAFFIC/null to CREATIVE\_ENGAGEMENT and vice versa |
| ONLY\_DRAFT\_CAMPAIGNS\_ALLOWED\_IN\_DRAFT\_CAMPAIGN\_GROUPS | 400 | Only draft campaigns are allowed in draft campaign groups |
| SPONSORING\_LANDING\_PAGE\_NOT\_ALLOWED | 400 | Sponsoring landing page is allowed only for Enterprise LTS accounts for dynamic or sponsored updates campaigns |
| START\_DATE\_AFTER\_END\_DATE | 400 | Start date can't be set to a date after end date |
| STATUS\_CHANGE\_NOT\_ALLOWED | 400 | {field} can't be changed from {beforeValue} to {afterValue} |
| TARGETING\_ADZONE\_CHANGE\_NOT\_ALLOWED | 400 | {field} can't contain {values} as dynamic Ad Campaigns may not switch between mobile and non-mobile Ad Zones unless in draft mode |
| TARGETING\_ADZONE\_COMBINATION\_INVALID | 400 | Cannot target on both mobile and desktop adZones |
| TARGETING\_FIELD\_DEPRECATED | 400 | Field /targeting is deprecated, please use /targetingCriteria instead |
| NOT\_FOUND | 404 | Not Found |
| TIMEOUT | 408 | Request Timeout |
| CONFLICT | 409 | Write Conflict |
| PRECONDITION\_FAILED | 412 | HTTP precondition header failed |
| INTERNAL\_ERROR | 500 | Internal Error |
| NOT\_IMPLEMENTED | 501 | Not Implemented |
| UNDER\_MAINTENANCE | 503 | Under Maintenance |

### Account Errors

| Code | HTTP Status Code | Error Message Template |
| --- | --- | --- |
| BATCH\_CREATE\_TEST\_ACCOUNT\_LIMIT\_REACHED | 400 | Batch create request of {count} test accounts failed. Each developer application may have a maximum of {max} test account(s) associated with it. |
| BLANK\_ACCOUNT\_NAME | 400 | Account name can't be blank. |
| CURRENCY\_MISMATCH | 400 | The currency {totalBudgetCurrency} of the {totalBudgetField} doesn't match the currency {accountCurrency} of the account. |
| CURRENCY\_NOT\_SUPPORTED | 400 | The currency {currency} is not supported. |
| DELETE\_NOT\_ALLOWED | 400 | Cannot delete account {id} if the account status is not DRAFT. |
| INVALID\_STATUS\_TRANSITION | 400 | The status can't be updated to {afterStatus} if the previous status is {beforeStatus}. |
| MISSING\_PRODUCT\_TYPE\_FOR\_ENTERPRISE\_ACCOUNT | 400 | The productType is missing. The productType is required for creating an enterprise account. |
| TEST\_ACCOUNT\_LIMIT\_REACHED | 400 | Cannot create another test account. Each developer application may have a maximum of {max} test account(s) associated with it. |
| UPDATE\_REFERENCE\_NOT\_ALLOWED | 400 | Reference for personal business and enterprise accounts can't be updated if the account has campaigns. |

### Account User Errors

| Code | HTTP Status Code | Error Message Template |
| --- | --- | --- |
| ACCOUNT\_ID\_MISMATCH\_IN\_PARAM\_AND\_BODY | 400 | The account id {account\_id} in the query parameters doesn't match the account id {account\_id} in the body. |
| MEMBER\_HAD\_UNCONFIRMED\_EMAIL | 400 | A confirmed, primary email is required but is not present for account {account}. Please set a primary email and make sure it's confirmed. |
| MULTIPLE\_ACCOUNTS\_UNSUPPORTED | 400 | This request has multiple accounts associated with it, but batch request only supports operations on a single account. Separate the requests by account URN. |
| USER\_MISMATCH\_IN\_PARAM\_AND\_BODY | 400 | The user id {user\_id} in the query parameters doesn't match the user id {user\_id} in the body |

## Examples of New Error Response

### Example 1: Error response for single operation `PARTIAL_UPDATE`

This is the error response when trying to set invalid campaign schedule.

```json
{
    "serviceErrorCode": 10007,
    "message": "Multiple errors occurred during the input validation. Please see errorDetails for more information.",
    "status": 400,
    "code": "MULTIPLE_VALIDATIONS_FAILED",
    "errorDetailType": "com.linkedin.common.error.BadRequest",
    "errorDetails": {
        "inputErrors": [
            {
                "input": {
                    "inputPath": {
                        "fieldPath": "/Campaign/runSchedule/start"
                    },
                   "value": {
                       "decimalValue": "1104396800000",
                   }
                },
                "minValue": "1580407874019",
                "code": "DATE_TOO_EARLY",
                "description": "/Campaign/runSchedule/start value 1104396800000 must be no earlier than 1580407874019"
            }
        ],
        "conditionalInputErrors": [
            {
                "input": {
                    "inputPath": {
                        "fieldPath": "/Campaign/runSchedule/end"
                    },
                    "value": {
                       "decimalValue": "1104396800001",
                    }
                },
                "code": "DATE_IMMUTABLE_WHEN_PASSED",
                "description": "/Campaign/runSchedule/end cannot be updated when it has already passed",
                "relatedFields": [
                    {
                        "value": {
                            "stringValue": "COMPLETED"
                        },
                        "inputPath": {
                            "fieldPath": "/Campaign/status"
                        }
                    },
                ]
            }
        ]
    }
}
```

### Example 2: Error response for batch operation `BATCH_PARTIAL_UPDATE`, complete failure

This is the error response when trying to set a budget lower than minimum budget for multiple campaigns.

```json
{
    "results": {},
    "errors": {
        "635137355": {
            "serviceErrorCode": 10007,
            "code": "FIELD_VALUE_TOO_LOW",
            "errorDetailType": "com.linkedin.common.error.BadRequest",
            "message": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00",
            "status": 400,
            "errorDetails": {
                "inputErrors": [
                    {
                        "input": {
                            "value": {
                                "decimalValue": "31.0"
                            },
                            "inputPath": {
                                "fieldPath": "/Campaign/totalBudget/amount"
                            }
                        },
                        "minValue": "100.00",
                        "code": "FIELD_VALUE_TOO_LOW",
                        "description": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00"
                    }
                ]
            }
        },
        "632105125": {
            "serviceErrorCode": 10007,
            "code": "FIELD_VALUE_TOO_LOW",
            "errorDetailType": "com.linkedin.common.error.BadRequest",
            "message": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00",
            "status": 400,
            "errorDetails": {
                "inputErrors": [
                    {
                        "input": {
                            "value": {
                                "decimalValue": "31.0"
                            },
                            "inputPath": {
                                "fieldPath": "/Campaign/totalBudget/amount"
                            }
                        },
                        "minValue": "100.00",
                        "code": "FIELD_VALUE_TOO_LOW",
                        "description": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00"
                    }
                ]
            }
        }
    }
}
```

### Example 3: Error response for batch operation `BATCH_PARTIAL_UPDATE`, partial success

This is the error response when setting low budget for one campaign, but a correct value for the other.

```json
{
    "results": {
        "632105125": {
            "status": 204
        }
    },
    "errors": {
        "635137355": {
            "serviceErrorCode": 10007,
            "code": "FIELD_VALUE_TOO_LOW",
            "errorDetailType": "com.linkedin.common.error.BadRequest",
            "message": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00",
            "status": 400,
            "errorDetails": {
                "inputErrors": [
                    {
                        "input": {
                            "value": {
                                "decimalValue": "31.0"
                            },
                            "inputPath": {
                                "fieldPath": "/Campaign/totalBudget/amount"
                            }
                        },
                        "minValue": "100.00",
                        "code": "FIELD_VALUE_TOO_LOW",
                        "description": "/Campaign/totalBudget/amount value 31.0 cannot be lower than 100.00"
                    }
                ]
            }
        }
    }
}
```

### Example 4: Version header is missing in the request

This is the error response returned when the version header is missing in the request.

```json
{
  "status": 400,
  "code": "VERSION_MISSING",
  "message": "A version must be present. Please specify a version by adding the Linkedin-Version header."
}
```

### Example 5: Version header is deprecated

This is the error response returned when the version header is deprecated (e.g., 202401).

```json
{
  "status": 426,
  "code": "NONEXISTENT_VERSION",
  "message": "Requested version yyyymmdd is not active"
}
```