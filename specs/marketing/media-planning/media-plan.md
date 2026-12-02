# Manage Media Plans - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/overview)

## Overview

Media Planners can utilize the `/mediaPlan` API to save and retrieve media plans within an advertising account, allowing them to reference previously created media plans.

Note

This is a private API that's available to qualified developers who meet additional criteria for access. To learn more about eligibility qualifications and how to request access, please see the [FAQ](../lms-faq#how-do-i-get-access-to-media-planning-api-product). If you wish to apply for access, submit the [application survey](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR2nKQuSJfwlGv739TlchjNVUOFRKRTZNQkFMNkVLV1hHWDY2VUs4SExRMS4u).

## Permissions

| Permission | Description |
| --- | --- |
| rw\_media\_plans | Manage an authenticated member's Media Plans. Can manage and read Media Plans. This permission belongs to the Media Planning API program and is not granted automatically as part of the LinkedIn Marketing API Program. |

## Schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| mediaPlanUrn | URN | The URN of the media plan. | `read-only` Yes |
| name | string | The name of the media plan. | Yes |
| createdAt | timestamp | The timestamp when the media plan was created. | `read-only` Yes |
| creator | URN | The URN of the creator of the media plan. | `read-only` Yes |
| sponsoredAccountUrn | URN | The sponsored ad account URN where the authenticated user has a valid ad account user role. | Yes |
| targetingCriteria | [targetingCriteria Object](media-planning-api#targetingcriteria-object) | targetingCriteria Object defines the audience that the desired insights are for. This is a boolean expression of ad targeting facets and entities that identifies the member attributes to be included/excluded in the audience. | Yes |
| currencyCode | string | The currency units for the forecasting curve. | Optional(default=`USD`) |
| objectiveType | string (Enum) | The objective of your marketing campaign. Refer [objectivetype](../integrations/ads/account-structure/create-and-manage-campaigns). | Yes |
| optimizationType | string (Enum) | The marketing results that you’re optimizing for. | Optional (default=MAX\_REACH for BRAND\_AWARENESS objectiveType, default=MAX\_VIDEO\_VIEW for VIDEO\_VIEW objective type, and default=MAX\_LEAD for LEAD\_GENERATION objective type) |
| startDateOn | Date | The start date of the media plan. | Optional (default=today’s date in UTC) |
| endDateOn | Date | The end date of the media plan. | Optional (default=`90 days from today’s date in UTC`) |
| targetBudgetMicros | long | A specific budget that the caller is interested in. More metrics will be returned about this point. Note that this budget is represented in micros for precision ($1 USD = 1000000 micros) | Optional (default=`none`) |
| enableAudienceNetwork | boolean | The LinkedIn Audience Network status. (It’s enabled if true and disabled if false.) | Optional (default=`true`) |
| enableAudienceExpansion | boolean | The Audience Expansion status. (It’s enabled if true and disabled if false.) | Optional (default=`true`) |
| ctvOnly | boolean | Forecast for connected TV only campaigns if true. This only be supported if objective is BRAND\_AWARENESS and enableAudienceNetwork is set to true. | Optional (default=`false`) |
| reachCurve | [ForecastMetrics](media-planning-api#forecastmetrics-object) | The array of points along the reach curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action=REACH). The forecasted results are direction estimates and don’t guarantee the actual performance of campaigns. | `read-only` Optional |
| reachPercentageCurve | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | The array of points along the reach percentage curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action=REACH and enableAudienceExpansion=false). The forecasted results are direction estimates and don’t guarantee the actual performance of campaigns. | `read-only` Optional |
| impressionCurve | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | The array of points along the impressions curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and reach would be on the y-axis. Optional(returned only when action=IMPRESSION). The forecasted results are direction estimates and don’t guarantee the actual performance of campaigns. | `read-only` Optional |
| averageFrequency | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | Average Frequency is a single point value calculated by impression/reach assuming the single point budget in the request was used to forecast impression and reach results. It would be returned together with the impression curve if the forecasted impression is requested. Optional (returned when action=IMPRESSION and targetBudgetMicros is set in the input). The forecasted results are direction estimates and don’t guarantee the actual performance of campaigns. | `read-only` Optional |
| leadCurve | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | The array of points along the lead generation curve. Will currently return 100 points and an additional point if an input targetBudget was provided. If we were illustrating the curve, budget would be on the x-axis and leads generated would be on the y-axis. Optional(returned only when action=LEAD). The forecasted results are direction estimates and don’t guarantee the actual performance of campaigns. | `read-only` Optional |
| costPerReach | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | Cost Per Reach is a single point value calculated by spend/reach assuming the single point budget in the request was used to forecast cost per each reach, currently supports USD only. Optional(returned only when action=REACH). The forecasted results are direction estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerReach` is only supported for API Versions starting from February 2025 and above. | `read-only` Optional |
| costPerThousandImpressions | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | Cost Per Thousand Impressions is a single point value calculated by spend/(impression \* 1000), assuming the single point budget in the request was used to forecast cost per each impression, currently supports USD only. Optional(returned only when action=IMPRESSION). The forecasted results are direction estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerThousandImpressions` is only supported for API Versions starting from February 2025 and above. | `read-only` Optional |
| costPerLead | [ForecastMetrics](media-planning-api#forecastmetrics-object) object | Cost Per Lead is a single point value calculated by spend/lead, assuming the single point budget in the request was used to forecast cost per each lead, currently supports USD only. Optional(returned only when action=LEAD). The forecasted results are direction estimates and don't guarantee the actual performance of campaigns. `NOTE`: `costPerLead` is only supported for API Versions starting from February 2025 and above. | `read-only` Optional |

### Forecast Metric Type

Forecast metrics type is an enum that specifies the type of forecast metrics to include when creating a media plan. The following forecast metric types are supported:

| Forecast Metric Type | Description |
| --- | --- |
| REACH | This metric describes the forecasted amount of unique members that will see the ad. Media plan will be created with reach and reach percentage curve. |
| IMPRESSION | This metric describes the forecasted number of impressions on the ad. Media plan will be created with impression and average frequency curve. |
| LEAD | This metric describes the forecasted number of leads generated from the campaign. Media Plan will be created with lead curve. |

## Sub-schemas

### Date

| Field | Type | Description |
| --- | --- | --- |
| day | Integer | Day represented in integer. Valid range from 1 to 31 depending on month. |
| month | Integer | Month represented in integer. Valid range from 1 to 12. |
| year | Integer | Year represented in integer. |

## Create a Media Plan

Create a media plan to retrieve and refer later. Types of curves included in media plan depends on ForecastMetricType.

### Validations and Minimum Requirements

- A sponsored ad account ID must be provided in the request. Authenticated members must have access to that sponsored ad account (any role VIEWER or above).
- For the MVP version of the API, the only currency supported as input is `USD` (default).
- An objectiveType must always be present as input in the API request. Current supported values are: `BRAND_AWARENESS`, `VIDEO_VIEW`, and `LEAD_GENERATION`.
- The optimizationType values supported are `MAX_REACH`, `MAX_IMPRESSION`, `MAX_VIDEO_VIEW` and `MAX_LEAD`. This is an optional input in the API request and defaults to `MAX_REACH` for the objectiveType `BRAND_AWARENESS`, `MAX_VIDEO_VIEW` for the objectiveType `VIDEO_VIEW`, and `MAX_LEAD` for the objectiveType `LEAD_GENERATION`.
- The minimum target budget to be input for a single point metric corresponding to that budget is $100 USD. The upper bound of the metric curve is dynamic instead of fixed, any request with budget value exceeding the upper bound won't be served.
- The total audience counts for the Targeting Criteria provided should be at least 300 for the API to predict reach metrics.
- The targeting criteria provided in the request should always have a geo or profileGeo criteria in the input.
- The start date and end date are optional inputs and defaults to today’s date in UTC and 90 days after respectively. If set explicitly, both the dates must be in the future and the duration between them shouldn't exceed 90 days.

### Sample Request

Note

All API requests are represented in Rest.li Protocol 2.0.0 and require the header: `X-Restli-Protocol-Version: 2.0.0`. Read the [Protocol Versions](../../shared/api-guide/concepts/protocol-version) document to learn about using Rest.li Protocol 2.0.0.

This sample request creates media plan with the `Reach` curve.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/mediaPlans?forecastMetricType=REACH
```

```json
{
  "name": "TEST_MEDIA_PLAN",
  "sponsoredAccountUrn": "urn:li:sponsoredAccount:2",
  "targetingCriteria":{
    "include":{
      "and":[
        {
          "or":{
            "urn:li:adTargetingFacet:locations":[
              "urn:li:geo:105080838"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:interfaceLocales":[
              "urn:li:locale:en_US"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:skills":[
              "urn:li:skill:236",
              "urn:li:skill:242",
              "urn:li:skill:252"
            ]
          }
        }
      ]
    }
  },
  "currencyCode": "USD",
  "objectiveType": "BRAND_AWARENESS",
  "optimizationType": "MAX_REACH",
  "startDateOn": {
    "day": 24,
    "month": 5,
    "year": 2024
  },
  "endDateOn": {
    "day": 24,
    "month": 7,
    "year": 2024
  },
  "targetBudgetMicros": 200,
  "enableAudienceNetwork": true,
  "enableAudienceExpansion": true,
  "ctvOnly": false
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/mediaPlans?forecastMetricType=REACH' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
--data '
{
  "name": "TEST_MEDIA_PLAN",
  "sponsoredAccountUrn": "urn:li:sponsoredAccount:2",
  "targetingCriteria":{
    "include":{
      "and":[
        {
          "or":{
            "urn:li:adTargetingFacet:locations":[
              "urn:li:geo:105080838"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:interfaceLocales":[
              "urn:li:locale:en_US"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:skills":[
              "urn:li:skill:236",
              "urn:li:skill:242",
              "urn:li:skill:252"
            ]
          }
        }
      ]
    }
  },
  "currencyCode": "USD",
  "objectiveType": "BRAND_AWARENESS",
  "optimizationType": "MAX_REACH",
  "startDateOn": {
    "day": 24,
    "month": 5,
    "year": 2024
  },
  "endDateOn": {
    "day": 24,
    "month": 7,
    "year": 2024
  },
  "targetBudgetMicros": 200,
  "enableAudienceNetwork": true,
  "enableAudienceExpansion": true,
  "ctvOnly": false
} '
```

The Media plan is created with a `201 Created` response and the response header `x-restli-id` contains the URN of the media plan.

---

## Get a Media Plan by ID

Retrieve a media plan with specific URN.

### Search Parameters

| Field Name | Required | Description |
| --- | --- | --- |
| accountUrn | yes | Ad account URN in which the media plan is saved |

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/mediaPlans/urn%3Ali%3AmediaPlan%3A4f1dc5d9-3ed2-41d6-8c7c-2aa4c46756a6?accountUrn=urn%3Ali%3AsponsoredAccount%3A1234567
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/mediaPlans/urn%3Ali%3AmediaPlan%3A4f1dc5d9-3ed2-41d6-8c7c-2aa4c46756a6?accountUrn=urn%3Ali%3AsponsoredAccount%3A1234567' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

### Sample Response

```json
{
  "mediaPlanUrn": "urn:li:mediaPlan:4f1dc5d9-3ed2-41d6-8c7c-2aa4c46756a6",
  "name": "MyFirstMediaPlan",
  "createdAt": 1716526432,
  "creator": "urn:li:person:OANpIJkysG",
  "sponsoredAccountUrn": "urn:li:sponsoredAccount:1234567",
  "targetingCriteria":{
    "include":{
      "and":[
        {
          "or":{
            "urn:li:adTargetingFacet:locations":[
              "urn:li:geo:105080838"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:interfaceLocales":[
              "urn:li:locale:en_US"
            ]
          }
        },
        {
          "or":{
            "urn:li:adTargetingFacet:skills":[
              "urn:li:skill:236",
              "urn:li:skill:242",
              "urn:li:skill:252"
            ]
          }
        }
      ]
    }
  },
  "currencyCode": "USD",
  "objectiveType": "BRAND_AWARENESS",
  "optimizationType": "MAX_REACH",
  "startDateOn": {
    "day": 24,
    "month": 5,
    "year": 2024
  },
  "endDateOn": {
    "day": 24,
    "month": 7,
    "year": 2024
  },
  "targetBudgetMicros": 200,
  "enableAudienceNetwork": true,
  "enableAudienceExpansion": true,
  "reachCurve": {
    "metricCurve": [
      {
        "budgetMicros": 100000000,
        "metricValue": 26973.962890625,
        "metricUpper": 30480.577937784372,
        "metricLower": 23467.347843465628
      },
      ..........
      ..........
      98 more points
      {
        "budgetMicros": 2459575683,
        "metricValue": 213905.078125,
        "metricUpper": 261662.54896138102,
        "metricLower": 175159.79484779478
      }
    ],
    "singlePointMetric": {
      "budgetMicros": 200000000,
      "metricValue": 16094.2763671875,
      "metricUpper": 18486.50121314139,
      "metricLower": 13702.074113565037
    }
  },
  "costPerReach": {
    "singlePointMetric": {
      "budgetMicros": 200000000,
      "metricValue": 7.46
    }
  }
}
```

---

## Finder To Get All Media Plans For An Account

Retrieve all media plans saved for specific account.

### Search Parameters

| Field Name | Required | Description |
| --- | --- | --- |
| accountUrn | yes | Ad account URN in which the media plan is saved |

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/mediaPlans?q=getAllMediaPlans&accountUrn=urn%3Ali%3AsponsoredAccount%3A1234567
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/mediaPlans?q=getAllMediaPlans&accountUrn=urn%3Ali%3AsponsoredAccount%3A1234567' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
```

### Sample Response

```json
{
  "elements": 
  [
    {
      "mediaPlanUrn": "urn:li:mediaPlan:4f1dc5d9-3ed2-41d6-8c7c-2aa4c46756a6",
      "name": "MyFirstMediaPlan",
      "createdAt": 1716526432,
      "creator": "urn:li:person:OANpIJkysG",
      "sponsoredAccountUrn": "urn:li:sponsoredAccount:1234567",
      "targetingCriteria":{
        "include":{
          "and":[
            {
              "or":{
                "urn:li:adTargetingFacet:locations":[
                  "urn:li:geo:105080838"
                ]
              }
            },
            {
              "or":{
                "urn:li:adTargetingFacet:interfaceLocales":[
                  "urn:li:locale:en_US"
                ]
              }
            },
            {
              "or":{
                "urn:li:adTargetingFacet:skills":[
                  "urn:li:skill:236",
                  "urn:li:skill:242",
                  "urn:li:skill:252"
                ]
              }
            }
          ]
        }
      },
      "currencyCode": "USD",
      "objectiveType": "BRAND_AWARENESS",
      "optimizationType": "MAX_REACH",
      "startDateOn": {
        "day": 24,
        "month": 5,
        "year": 2024
      },
      "endDateOn": {
        "day": 24,
        "month": 7,
        "year": 2024
      },
      "targetBudgetMicros": 200,
      "enableAudienceNetwork": true,
      "enableAudienceExpansion": true,
      "reachCurve": {
        "metricCurve": [
          {
            "budgetMicros": 100000000,
            "metricValue": 26973.962890625,
            "metricUpper": 30480.577937784372,
            "metricLower": 23467.347843465628
          },
          ..........
          ..........
          98 more points
          {
            "budgetMicros": 2459575683,
            "metricValue": 213905.078125,
            "metricUpper": 261662.54896138102,
            "metricLower": 175159.79484779478
          }
        ],
        "singlePointMetric": {
            "budgetMicros": 200000000,
            "metricValue": 16094.2763671875,
            "metricUpper": 18486.50121314139,
            "metricLower": 13702.074113565037
        }
      },
      "costPerReach": {
        "singlePointMetric": {
          "budgetMicros": 200000000,
          "metricValue": 7.46
        }
      }
    },
    {
      "mediaPlanUrn": "urn:li:mediaPlan:3g2dw5f9-3yu2-4ki6-8c7c-2aa4c46756a6",
      "name": "MySecondMediaPlan",
      "createdAt": 1716526432,
      "creator": "urn:li:person:OANpIJkysG",
      "sponsoredAccountUrn": "urn:li:sponsoredAccount:1234567",
      "targetingCriteria": {
        "include": {
          "and": [
            {
              "or":{
                "urn:li:adTargetingFacet:locations":[
                  "urn:li:geo:105080838"
                ]
              }
            }
          ]
        }
      },
      "currencyCode": "USD",
      "objectiveType": "BRAND_AWARENESS",
      "optimizationType": "MAX_IMPRESSION",
      "startDateOn": {
        "day": 24,
        "month": 5,
        "year": 2024
      },
      "endDateOn": {
        "day": 24,
        "month": 7,
        "year": 2024
      },
      "targetBudgetMicros": 200,
      "enableAudienceNetwork": true,
      "enableAudienceExpansion": true,
      "impressionCurve": {
        "metricCurve": [
          {
            "budgetMicros": 3639363525,
            "metricValue": 275577.25,
            "metricUpper": 333327.74220089556,
            "metricLower": 222516.08399543885
          },
          ..........
          ..........
          98 more points
          {
            "budgetMicros": 5998939453,
            "metricValue": 380696.46875,
            "metricUpper": 456045.3624927355,
            "metricLower": 303762.8600794339
          }
        ],
        "singlePointMetric": {
            "budgetMicros": 200000000,
            "metricValue": 16094.2763671875,
            "metricUpper": 18486.50121314139,
            "metricLower": 13702.074113565037
        }
      },
      "averageFrequency": {
        "metricCurve": [],
        "singlePointMetric": {
          "budgetMicros": 4819151367,
          "metricValue": 330436.75,
          "metricUpper": 397279.1031530626,
          "metricLower": 264834.70810107223
        }
      },
      "costPerThousandImpressions": {
        "singlePointMetric": {
          "budgetMicros": 200000000,
          "metricValue": 0.16
        }
      }
    }
  ],
  "paging": {
    "count": 10,
    "start": 0,
    "links": []
  }
}
```

---

## API Error Details

| HTTP Status Code | ERROR MESSAGE | DESCRIPTION | ERROR RESOLUTION |
| --- | --- | --- | --- |
| 401 | EMPTY\_ACCESS\_TOKEN | Empty or expired oauth2 access token | Use a valid member access token. |
| 403 | ACCESS\_DENIED | Not enough permissions to access: targetingAudienceInsights | Make sure your developer application is provisioned with the (Private) Media Plan API. |
| 404 | NOT\_FOUND | Media plan not found while getting media plan by ID | Make sure media plan URN provided is correct. |
| 403 | USER\_NOT\_AUTHORIZED | Caller should have access to the Ad Account provided in the request | Make sure the member associated with access token has a user role on the provided Ad Account. |
| 422 | FAILED\_VALIDATION\_CONDITION | Request fails structure validation. / Missing required fields in the request. | Make sure all required fields are passed and follow valid structure. |
| 500 | INTERNAL\_SERVER\_ERROR | Internal server side error | N/A |