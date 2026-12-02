# Media Planning - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/overview)

## Overview

Media Planning API can help Media Planners understand the reach and ROI that LinkedIn can offer to their client. It allows them to make budget allocation recommendations with confidence and know how to improve the results, even before spending the first dollar.

Media Planning API helps Media Planners make that decision by giving the forecasted reach, impressions, and lead curves over the budget (and more in the future, like clicks), based on inputs provided, like the targeted audience, campaign start/end date, and more.

Note

This is a private API that's available to qualified developers who meet additional criteria for access. To learn more about eligibility qualifications and how to request access, please see the [FAQ](../lms-faq#how-do-i-get-access-to-media-planning-api-product). If you wish to apply for access, submit the [application survey](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR2nKQuSJfwlGv739TlchjNVUOFRKRTZNQkFMNkVLV1hHWDY2VUs4SExRMS4u).

## Permissions

Media Planning API requires a [3-legged OAuth](../../shared/authentication/authorization-code-flow) member token, and your developer application needs to be provisioned with the Media Planning API product. Once you have been approved to access, you can use any valid member access token associated with the authenticated user with any valid scope permissions for member authentication. If there's no valid member token for the relevant user from any previous integration, we recommend using the bare minimum scope permissions like `r_ads` which will be required to fetch authenticated user's ad accounts.

Note

This API is application-specific; hence, explicit member consent is not required. Any valid member access token associated with the authenticated user can be used, and you don't need to add any additional permission in the scope of your Oauth2 flow for authorization.

## Request Schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| request | request Object | request Object that wraps the entire request body. See details below. | Yes |

### Request Object

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| sponsoredAccountUrn | URN | The sponsored ad account URN where the authenticated user has a valid ad account user role. | Yes |
| targetingCriteria | targetingCriteria Object | targetingCriteria Object defines the audience that the desired insights are for. This is a boolean expression of ad targeting facets and entities that identifies the member attributes to be included/excluded in the audience. See details below. | Yes |
| currencyCode | string | The currency units for the forecasting curve. | Optional(default=`USD`) |
| objectiveType | string (Enum) | The objective of your marketing campaign. Refer [objectivetype](../integrations/ads/account-structure/create-and-manage-campaigns). | Yes |
| optimizationType | string (Enum) | The marketing results that you’re optimizing for. | Optional (default=MAX\_REACH for BRAND\_AWARENESS objectiveType, default=MAX\_VIDEO\_VIEW for VIDEO\_VIEW objective type, and default=MAX\_LEAD for LEAD\_GENERATION objective type) |
| startDateOn | [Date](media-plan#date) | The start date of the media plan. | Optional (default=today’s date in UTC) |
| endDateOn | [Date](media-plan#date) | The end date of the media plan. | Optional (default=90 days since today’s date in UTC) |
| targetBudgetMicros | long | A specific budget that the caller is interested in. More metrics will be returned about this point.`Note`: This budget is represented in micros for precision ($1 USD = 1000000 micros) | Optional (default=none) |
| enableAudienceNetwork | boolean | The LinkedIn Audience Network status. (It’s enabled if true and disabled if false.) | Optional (default=true) |
| enableAudienceExpansion | boolean | The Audience Expansion status. (It’s enabled if true and disabled if false.) | Optional (default=true) |
| ctvOnly | boolean | Forecast for connected TV only campaigns if true. This only be supported if objective is BRAND\_AWARENESS and enableAudienceNetwork is set to true. | Optional (default=false) |

Ad Account User Roles:

- `ACCOUNT_BILLING_ADMIN`
- `ACCOUNT_MANAGER`
- `CAMPAIGN_MANAGER`
- `CREATIVE_MANAGER`
- `VIEWER`

To make a request on behalf of a given user, you should fetch that authenticated user’s ad accounts and select one of their ad accounts. Refer [Find Ad Accounts By Authenticated User](../integrations/ads/account-structure/create-and-manage-account-users#find-ad-accounts-by-authenticated-user) to find and select an ad account.

For more information on Ad Account roles and permissions:

- [Ad Account User Role Definitions](../integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions)
- [Create and Manage Ad Account Users](../integrations/ads/account-structure/create-and-manage-account-users)

#### targetingCriteria Object

`targetingCriteria` provides a generic AND / OR construct to include and exclude different [adTargetingFacets](../../shared/references/v2/ads/targeting-criteria-facet-urns) when defining the audience. The targeting criteria can be composed of LinkedIn Audience Attributes and/or existing matched audience Ad Segments (Contact/Company lists). See [Ad Segments](../matched-audiences/adsegments#find-ad-segments-by-ad-account) to fetch existing matched audience ad segment URNs that can be passed to `urn:li:adTargetingFacet:audienceMatchingSegments`.

The basic structure for a `targetingCriteria` object is as follows:

```json
{
    "targetingCriteria":{
        "include":{
            "and":[
                {
                    "or":{
                        "urn:li:adTargetingFacet:{facet1}":[
                            "{facet1_value1}",
                            "{facet1_value2}"
                        ],
                        "urn:li:adTargetingFacet:{facet2}":[
                            "{facet2_value1}"
                        ]
                    }
                },
                {
                    "or":{
                        "urn:li:adTargetingFacet:{facet3}":[
                            "{facet3_value1}",
                            "{facet3_value2}"
                        ]
                    }
                }
            ]
        },
        "exclude":{
            "or":{
                "urn:li:adTargetingFacet:{facet4}":[
                    "{facet4_value1}"
                ]
            }
        }
    }
}
```

Refer the below links for additional details:

- [targetingCriteria object](../../shared/references/v2/ads/targeting-criteria)
- [Descriptive examples for targetingCriteria object](../../shared/references/v2/ads/targeting-criteria-examples)
- [List of supported adTargetingFacets in targetingCriteria object](../../shared/references/v2/ads/targeting-criteria-facet-urns)
- [Ad Targeting Entities](../../shared/references/v2/ads/adtargetingentities)

### Validations and Minimum Requirements

- A sponsored ad account ID must be provided in the request. Authenticated members must have access to that sponsored ad account (any role VIEWER or above)..
- For the MVP version of the API, the only currency supported as input is USD (default).
- An objectiveType must always be present as input in the API request. Current supported values are "BRAND\_AWARENESS", "VIDEO\_VIEW", and "LEAD\_GENERATION".
- The optimizationType values supported are "MAX\_REACH", "MAX\_IMPRESSION", "MAX\_VIDEO\_VIEW" and "MAX\_LEAD". This is an optional input in the API request and defaults to "MAX\_REACH" for the objectiveType "BRAND\_AWARENESS", "MAX\_VIDEO\_VIEW" for the objectiveType "VIDEO\_VIEW", and "MAX\_LEAD" for the objectiveType "LEAD\_GENERATION".
- The minimum target budget to be input for a single point metric corresponding to that budget is $100 USD. The upper bound of the metric curve is dynamic instead of fixed, any request with budget value exceeding the upper bound won't be served.
- The total audience counts for the Targeting Criteria provided should be at least 300 for the API to predict reach metrics.
- The targeting criteria provided in the request should always have a geo or profileGeo criteria in the input.
- The start date and end date are optional inputs and defaults to today’s date in UTC and 90 days after respectively. If set explicitly, both the dates must be in the future and the duration between them shouldn't exceed 90 days.

Note

Applications utilizing LinkedIn's targeting capabilities are required to clearly and prominently display a notice in their user interface notifying advertisers that they can't use LinkedIn to discriminate against members based on personal characteristics. The notice should include the following text: LinkedIn tools may not be used to discriminate based on personal characteristics like gender, age, race, or ethnicity. [Learn more](https://www.linkedin.com/help/lms/answer/86856). Applications utilizing the Media Planning API need to clearly and prominently display notice in their user interface notifying advertisers the forecasted results are directional estimates and don't guarantee performance. The notice should include the following text: The forecasted results are directional estimates and don't guarantee the actual performance of campaigns.

### Sample Request

Note

All API requests are represented in Rest.li Protocol 2.0.0 and require the header: `X-Restli-Protocol-Version: 2.0.0`. Read the [Protocol Versions](../../shared/api-guide/concepts/protocol-version) document to learn about using Rest.li Protocol 2.0.0. To generate Reach/Reach Percentage curve use action=forecastReaches, to generate Impression/Average Lifetime Frequency curve action=forecastImpressions and to generate Lead Generation curve use action=forecastLeads.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/mediaPlanning?action=forecastReaches
```

```json
{
    "request": {
        "sponsoredAccountUrn": "urn:li:sponsoredAccount:123",
        "targetingCriteria": {
            "include": {
                "and": [
                    {
                        "or": {
                            "urn:li:adTargetingFacet:locations": [
                                "urn:li:geo:105080838"
                            ]
                        }
                    },
                    {
                        "or": {
                            "urn:li:adTargetingFacet:interfaceLocales": [
                                "urn:li:locale:en_US"
                            ]
                        }
                    },
                    {
                        "or": {
                            "urn:li:adTargetingFacet:skills": [
                                "urn:li:skill:236",
                                "urn:li:skill:242",
                                "urn:li:skill:252"
                            ]
                        }
                    }
                ]
            }
        },
        "targetBudgetMicros": 300000000,
        "optimizationType": "MAX_IMPRESSION",
        "objectiveType": "VIDEO_VIEW",
        "startDateOn": {
            "day": 20,
            "month": 8,
            "year": 2025
        },
        "endDateOn": {
            "day": 25,
            "month": 9,
            "year": 2025
        },
        "enableAudienceNetwork": true,
        "enableAudienceExpansion": true
    }
} 
```

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/mediaPlanning?action=forecastReaches' \
--header 'X-RestLi-Method: action' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'X-Restli-Protocol-Version: 2.0.0' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--data '{
    "request": {
        "sponsoredAccountUrn": "urn:li:sponsoredAccount:123",
        "targetingCriteria": {
            "include": {
                "and": [
                    {
                        "or": {
                            "urn:li:adTargetingFacet:locations": [
                                "urn:li:geo:105080838"
                            ]
                        }
                    },
                    {
                        "or": {
                            "urn:li:adTargetingFacet:interfaceLocales": [
                                "urn:li:locale:en_US"
                            ]
                        }
                    },
                    {
                        "or": {
                            "urn:li:adTargetingFacet:skills": [
                                "urn:li:skill:236",
                                "urn:li:skill:242",
                                "urn:li:skill:252"
                            ]
                        }
                    }
                ]
            }
        },
        "targetBudgetMicros": 300000000,
        "optimizationType": "MAX_IMPRESSION",
        "objectiveType": "VIDEO_VIEW",
        "startDateOn": {
            "day": 20,
            "month": 8,
            "year": 2025
        },
        "endDateOn": {
            "day": 25,
            "month": 9,
            "year": 2025
        },
        "enableAudienceNetwork": true,
        "enableAudienceExpansion": true
    }
}'
```

---

## Response Schema

| Field Name | Type | Description |
| --- | --- | --- |
| reachCurve | ForecastMetrics | The array of points along the reach curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action= forecastReaches). The forecasted results are directional estimates and don’t guarantee the actual performance of campaigns. |
| reachPercentageCurve | ForecastMetrics object | The array of points along the reach percentage curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action= forecastReaches and enableAudienceExpansion=false). The forecasted results are directional estimates and don’t guarantee the actual performance of campaigns. |
| impressionCurve | ForecastMetrics object | The array of points along the impressions curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action= forecastImpressions). The forecasted results are directional estimates and don’t guarantee the actual performance of campaigns. |
| averageFrequency | ForecastMetrics object | Average Frequency is a single point value calculated by impression/reach assuming the single point budget in the request was used to forecast impression and reach results. It would be returned together with the impression curve if the forecasted impression is requested. Optional (returned when action=forecastImpressions and targetBudgetMicros is set in the input). The forecasted results are directional estimates and don’t guarantee the actual performance of campaigns. |
| leadCurve | ForecastMetrics object | The array of points along the lead generation curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and leads generated would be on the y-axis. Optional(returned only when action= forecastLeads). The forecasted results are directional estimates and don’t guarantee the actual performance of campaigns. |
| costPerReach | ForecastMetrics object | Cost Per Reach is a single point value calculated by spend/reach assuming the single point budget in the request was used to forecast cost per each reach, currently supports USD only. The forecasted results are directional estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerReach` is only supported for API Versions starting from February 2025 and above. |
| costPerThousandImpressions | ForecastMetrics object | Cost Per Thousand Impressions is a single point value calculated by (spend/impression)\*1000, assuming the single point budget in the request was used to forecast cost per thousand impressions, currently supports USD only. The forecasted results are directional estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerThousandImpressions` is only supported for API Versions starting from February 2025 and above. |
| costPerLead | ForecastMetrics object | Cost Per Lead is a single point value calculated by spend/lead assuming the single point budget in the request was used to forecast cost per each lead, currently supports USD only. The forecasted results are directional estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerLead` is only supported for API Versions starting from February 2025 and above. |

#### ForecastMetrics Object

| Field Name | Type | Description |
| --- | --- | --- |
| metricCurve | array [MediaPlanningForecastDataPoint] | The array of points along the reach, impressions, reachPercentage or averageFrequency curve. |
| singlePointMetric | array [MediaPlanningForecastDataPoint]] | Optional metrics on a specific point (only returned when targetBudget in the request is populated). |

#### MediaPlanningForecastDatapoint Object

| Field Name | Type | Description |
| --- | --- | --- |
| budgetMicros | long | The position on the budget axis of the curve. That is, how much budget is required to reach this point on the curve. |
| metricValue | double | The metric number on the curve. |
| metricUpper | double | Optional, the upper bound of the metric. |
| metricLower | double | Optional, the lower bound of the metric. |

### Sample Response

```json
{
    "value": {
        "reachCurve": {
            "metricCurve": [
                {
                    "metricValue": 21137.181640625,
                    "budgetMicros": 100000000
                },
                {
                    "metricValue": 22540.12109375,
                    "budgetMicros": 109020202
                },
                {
                    "metricValue": 23913.630859375,
                    "budgetMicros": 118040405
                },
                {
                    "metricValue": 25260.513671875,
                    "budgetMicros": 127060607
                } 
                ... 96 other points
            ],
            "singlePointMetric": {
                "metricValue": 21137.181640625,
                "budgetMicros": 100000000
            }
        },
        "costPerReach": {
            "singlePointMetric": {
                "budgetMicros": 100000000,
                "metricValue": 4.23
            }
        }
    }
}

```

After fetching the required forecasts, you can save the targeting criteria used to plan for campaign planning with the [Saved Audience Templates API](../integrations/ads/advertising-targeting/saved-audience-templates). This allows you to activate them through the campaign API or the Campaign Manager User Interface.

## API Error Details

| HTTP Status Code | ERROR MESSAGE | DESCRIPTION | ERROR RESOLUTION |
| --- | --- | --- | --- |
| 401 | EMPTY\_ACCESS\_TOKEN | Empty or expired oauth2 access token | Use a valid member access token. |
| 403 | ACCESS\_DENIED | Not enough permissions to access: targetingAudienceInsights | Make sure your developer application is provisioned with the (Private) Media Planning API. |
| 403 | USER\_NOT\_AUTHORIZED | Caller should have access to the Ad Account provided in the request | Make sure the member associated with access token has a user role on the provided Ad Account. |
| 422 | FAILED\_VALIDATION\_CONDITION | Request fails structure validation. / Missing required fields in the request. | Make sure all required fields are passed and follow valid structure. |
| 500 | INTERNAL\_SERVER\_ERROR | Internal server side error | N/A |