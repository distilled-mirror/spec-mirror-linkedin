# Ad Supply Forecasts - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/a0ttyoi/ads-forecasting)

The Ad Supply Forecasts API enables you to forecast impressions, spending, and other metrics based on:

- Targeting criteria
- Campaign settings such as campaign type and objective type.
- Bid and spending settings.
- Time period

To calculate the forecast, we analyze these data points for your campaign, take into account campaign performance from similar campaigns/advertisers, and simulate the ad auction and serving processes. While we aim for utmost accuracy in our forecasts, it’s important to remember that forecasted results are an estimate and don't guarantee the actual performance of your campaign.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. - ACCOUNT\_BILLING\_ADMIN<br>- ACCOUNT\_MANAGER<br>- CAMPAIGN\_MANAGER<br>- CREATIVE\_MANAGER |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. - ACCOUNT\_BILLING\_ADMIN<br>- ACCOUNT\_MANAGER<br>- CAMPAIGN\_MANAGER<br>- CREATIVE\_MANAGER<br>- VIEWER |

See [Account Access Controls](../account-structure/account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

## Schema

The following schema table documents the fields responses will contain. Query parameters are documented separately for the `criteriaV2` finder.

| Field Name | Sub-Field Name | Description |
| --- | --- | --- |
| granularity |  | The granularity of the forecast. Valid values: - DAILY - Denotes per day for the forecast supply value.<br>- SEVEN\_DAY - Denotes per a sum of the 7 days starting at the timestamp for the forecast supply value.<br>- THIRTY\_DAY - Denotes that the forecast supply value is per a sum of the 30 days starting at the timestamp.<br>- CUSTOM - Denotes per a sum of a custom number of days sent in the dateRange of the forecasting client request for the forecast supply value starting at the timestamp. |
| metricType |  | The forecast metric type. Metric types returned depend upon passed in values. Valid values include: - IMPRESSION - The number of ad impressions in a selected time period. The window starts at the specified timestamp with the length defined as the granularity. For Conversation Ad, this is the number of headline impressions in a selected time period<br>- CLICK - The number of ad clicks in a time window. The window starts at the specified timestamp with the length defined as the granularity. For Conversation Ad, this is the number of headline clicks in a time window.<br>- VIDEO\_VIEW - The number of video views in a time window. The window starts at the specified timestamp with the length defined as the granularity.<br>- SPENDING - The amount spent in campaign currency.<br>- LEAD - The lead generated from the campaign.<br>- MAX\_POTENTIAL\_BUDGET - The max budget for the campaign.<br>- SPONSORED\_INMAIL\_SEND - The sponsored inmail send.<br>- CONVERSION - The conversion from campaign.<br>- CLICK\_PER\_MILLION\_IMPRESSIONS - Forecasted number of clicks per one million campaign impressions, e.g. if the value is 1, the actual Click Through Rate should be 1/1000000.<br>- VIDEO\_VIEW\_PER\_MILLION\_IMPRESSIONS - The number of video views per one million campaign impressions, e.g. if the value is 1, the actual View Through Rate should be 1/1000000.<br>- LEAD\_PER\_MILLION\_IMPRESSIONS - The number of leads per one million campaign impressions, e.g. if the value is 1, the actual Lead Through Rate should be 1/1000000.<br>- REACH - The projected number of unique member accounts that are shown your campaign ad at least once in a time window. Starts with the specified timestamp and ends according to the listed granularity.<br>- REACH\_PER\_MILLION\_IMPRESSIONS - The projected reach per one million campaign impressions, in which reach is the estimated number of unique member accounts that are shown your campaign ad. e.g., if the value is 10,000, then the estimate indicates that your campaign ads will be shown to 10,000 unique member accounts for every million impressions.<br>- COST\_PER\_MILLION\_IMPRESSIONS - The projected number of cost per one million impressions for the campaign. e.g., if the value is 1, the actual Cost Per Impression is 1/1000000.<br>- COST\_PER\_MILLION\_CLICKS - The projected number of cost per one million clicks for the campaign. e.g., if the value is 1, the actual Cost Per Click is 1/1000000.<br>- COST\_PER\_MILLION\_VIEWS - The projected number of cost per one million video views for the campaign. e.g., if the value is 1, the actual Cost Per Video View is 1/1000000.<br>- COST\_PER\_MILLION\_LEADS - The projected number of cost per one million lead gen form submissions for the campaign. e.g., if the value is 1, the actual Cost Per Lead is 1/1000000.<br>- COST\_PER\_MILLION\_REACHES - The projected number of cost per one million member accounts reached for the campaign. e.g., if the value is 1, the actual Cost Per Reach is 1/1000000.<br>- COST\_PER\_MILLION\_MESSAGE\_SENDS - The projected number of cost per one million messages sent for the campaign. e.g., if the value is 1, the actual Cost Per Message Send is 1/1000000. |
| timeSeries |  | Time series value for the forecast. |
|  | timeStamp | The value timestamp. The time when the current forecast value is seen. |
|  | value | Forecasting supply value at a specific time. |
|  | adForecastRange | High and low range of the forecasting supply value at a specific time |

## Find Supply by CriteriaV2

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/a0ttyoi/ads-forecasting)

The `criteriaV2` finder uses the `targetingCriteria` format to return forecasts on particular audiences, bid configurations, and budgets. For more information on Targeting Criteria, see [here](../../../../shared/references/v2/ads/targeting-criteria?context=linkedin/marketing/context).

Note

The forecast reflects the user's daily and total budgets. When the total budget is specified, part of the forecasted time series may show as a 0 after the user's budget is forecasted to run out, depending on the user's total and daily budget. The daily spending forecast is capped at 1.2x the daily budget. The result metrics (clicks, impressions, etc.) reflect the user's forecasted spending.

All API requests are represented in protocol 2.0.0 and require the header `X-Restli-Protocol-Version: 2.0.0`.

Restli 2.0 requires URNs in query params to be URL encoded. For example, `urn:li:skill:17` would become `urn%3Ali%3Askill%3A17`.

Note that some API tools may not support these types of calls. Testing with curl is recommended if you encounter a 400 error with message `Invalid query parameters passed to request`.

Calls to this endpoint are structured as follows:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account={sponsored account urn}&campaignType={type}&timeRange.start={timestamp}&timeRange.end={timestamp} &targetingCriteria=(include:(and:List((or:({encoded facet_URN_1}:List({encoded facet_URN_1_value_1},{encoded facet_URN_1_value_2}))),(or:({encoded facet_URN_2}:List({encoded facet_URN_2_value_1},{encoded facet_URN_2_value_2}))))))&enableAudienceNetwork={true/false}&connectedTelevisionOnly={true/false}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account={sponsored account urn}&campaignType={type}&timeRange.start={timestamp}&timeRange.end={timestamp} &targetingCriteria=(include:(and:List((or:({encoded facet_URN_1}:List({encoded facet_URN_1_value_1},{encoded facet_URN_1_value_2}))),(or:({encoded facet_URN_2}:List({encoded facet_URN_2_value_1},{encoded facet_URN_2_value_2}))))))&enableAudienceNetwork={true/false}&connectedTelevisionOnly={true/false}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' 

```

---

#### Parameters

| Field Name | Description | Format | Required |
| --- | --- | --- | --- |
| q | This field should always be `criteriaV2` | String | Yes |
| account | The sponsored account for which the supply forecast is requested. | Sponsored Account URN | Required |
| campaignType | The campaign type. Valid values are: - SPONSORED\_UPDATES<br>- SPONSORED\_INMAILS<br>- DYNAMIC  For connected television campaigns, campaignType can only be SPONSORED\_UPDATES. | String | Required |
| campaign | The sponsored campaign, if available can be used to provide better forecasts | Sponsored Campaign URN | Optional |
| timeRange.start | Represents the inclusive start time range of the forecast. Must be after current UTC time. If unset, it will indicate an open range up to the end time. | String. Timestamp in milliseconds. | Required |
| timeRange.end | Represents the exclusive end time range of the forecast. Must be after start time. If unset, it will indicate an open range up of start time to everything after. | String. Timestamp in milliseconds. | Required |
| targetingCriteria | Specifies targeting criteria that the member should match. This is a more advanced boolean expression than the previous `targeting` field. It provides a generic AND / OR construct to include and exclude different targeting facets when defining the campaign audience. | [targetingCriteria](../../../../shared/references/v2/ads/targeting-criteria?context=linkedin/marketing/context) object | Required |
| creativeType | Creative type, if available can be used to provide better forecasts | creativeType | Optional |
| objectiveType | Objective type, if available can be used to provide better forecasts | [objectiveType](../account-structure/create-and-manage-campaigns) | Optional |
| competingBid.bidPrice.amount | Bid amount of the current campaign to forecast. Required for manual bid type forecasts. Required if other competingBid parameters are present. | String | Optional\* |
| competingBid.bidPrice.currencyCode | Bid currency of the current campaign. Represented by the three character [ISO currency codes](https://en.wikipedia.org/wiki/ISO_4217) (ie. USD). Required if other competingBid parameters are present. | String | Optional\* |
| competingBid.bidType | Valid enum values are: - CPM - Cost per thousand advertising impressions.<br>- CPC - Cost per individual click on the associated link.<br>- CPV - Cost per view for video ads Required for manual bid type forecasts. Required if other competingBid parameters are present. | String | Optional\* |
| dailyBudget | Maximum amount to spend per day. The currency must match that of the parent account. The amount of money as a real number string. Required if totalBudget is not specified. | BigDecimal | Required if totalBudget not present in call |
| totalBudget | Maximum amount to spend over the life of the Campaign. The currency must match that of the Account. The amount of money as a real number string. Required if dailyBudget is not specified. | BigDecimal | Required if dailyBudget not present in call |
| optimizationTarget | The optimizationTargetType is used to optimize spending for a campaign. A forecast will be provided for auto-bidding when certain optimizationTargetTypes are provided. When optimizationTargetTypes is absent, you must provide the competingBid parameter for a manual bidding forecast. | [Optimization Target Type](../account-structure/create-and-manage-campaigns#optimization-of-campaigns) | Optional, default="NONE" |
| enableAudienceNetwork | Include LinkedIn Audience Network inventory into campaign performance forecast. For connected television campaigns, enableAudienceNetwork must be set to true. | Boolean | default=false |
| enableAudienceExpansion | Include Audience Expansion inventory into campaign performance forecast. | Boolean | default=false |
| targetCost | Target cost for Target CPX (where CPX stands for cost per X where X is a result such as an impression, click, etc.) campaigns. Target CPX is an optimization target type designed to maximize results while maintaining a daily cost per X (impression, click, etc.) as specified by the advertiser. | BigDecimal | Required only for optimization target type of target cost |
| costCap | Cost cap for Cost Cap bidding. This value is the maximum cost the advertiser is willing to pay per result (for example, click, mille impressions, video view). | BigDecimal | Required only for optimization target type of cost cap |
| connectedTelevisionOnly | Generate forecasting for connected television campaigns. | Boolean | Optional,default=false |

### Sample Request

The following shows a sample request forecasting the impressions of a Sponsored Update which targets members located in both Canada and the United States. The example request also excludes members working in organizations with more than 10,000 employees.

Any URNs included in the parameters must be URL encoded. An unencoded sample request has also been provided for readability.

#### Unencoded Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account=urn:li:sponsoredAccount:518121035&timeRange=(start:1526348264000,end:1529026664000)&campaignType=SPONSORED_UPDATES&dailyBudget=(amount:300,currencyCode:USD)&competingBid=(bidType:CPM,bidPrice:(currencyCode:USD,amount:10))&targetingCriteria=(include:(and:List((or:({encoded urn:li:adTargetingFacet:locations}:List({encoded urn:li:geo:102221843}))))),exclude:(or:({encoded urn:li:adTargetingFacet:staffCountRanges}:List({encoded urn:li:staffCountRange:(10001,2147483647)}))))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account=urn:li:sponsoredAccount:518121035&timeRange=(start:1526348264000,end:1529026664000)&campaignType=SPONSORED_UPDATES&dailyBudget=(amount:300,currencyCode:USD)&competingBid=(bidType:CPM,bidPrice:(currencyCode:USD,amount:10))&targetingCriteria=(include:(and:List((or:({encoded urn:li:adTargetingFacet:locations}:List({encoded urn:li:geo:102221843}))))),exclude:(or:({encoded urn:li:adTargetingFacet:staffCountRanges}:List({encoded urn:li:staffCountRange:(10001,2147483647)}))))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
```

---

#### Encoded Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account=urn%3Ali%3AsponsoredAccount%3A507001111&timeRange=(start:1566284400000,end:1568962800000)&campaignType=SPONSORED_UPDATES&totalBudget=(amount:100.00,currencyCode:USD)&competingBid=(bidType:CPM,bidPrice:(currencyCode:USD,amount:10))&targetingCriteria=(include:(and:List((or:(urn%3Ali%3AadTargetingFacet%3Alocations:List(urn%3Ali%3Ageo%3A101165590))))),exclude:(or:(urn%3Ali%3AadTargetingFacet%3AstaffCountRanges:List(urn%3Ali%3AstaffCountRange%3A%2810001%2C2147483647%29))))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adSupplyForecasts?q=criteriaV2&account=urn%3Ali%3AsponsoredAccount%3A507001111&timeRange=(start:1566284400000,end:1568962800000)&campaignType=SPONSORED_UPDATES&totalBudget=(amount:100.00,currencyCode:USD)&competingBid=(bidType:CPM,bidPrice:(currencyCode:USD,amount:10))&targetingCriteria=(include:(and:List((or:(urn%3Ali%3AadTargetingFacet%3Alocations:List(urn%3Ali%3Ageo%3A101165590))))),exclude:(or:(urn%3Ali%3AadTargetingFacet%3AstaffCountRanges:List(urn%3Ali%3AstaffCountRange%3A%2810001%2C2147483647%29))))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' 

```

---

#### Sample Response

The API returns a list of `AdSupplyForecast` results based on the `targetingCriteria` parameters inputted from the previous example. Note that the metric forecasts that are returned are dependent on the request parameters, such as `campaignType` and `objectiveType`.

```json
{  
   "elements":[  
      {  
         "metricType":"IMPRESSION",
         "timeSeries":[  
            {  
               "adForecastRange":{  
                  "lowEnd":38,
                  "highEnd":210
               },
               "value":180,
               "timestamp":1566259200000
            },
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"IMPRESSION",
         "timeSeries":[  
            {  
               "adForecastRange":{  
                  "lowEnd":270,
                  "highEnd":1500
               },
               "value":1200,
               "timestamp":1566259200000
            }
         ],
         "granularity":"SEVEN_DAY"
      },
      {  
         "metricType":"IMPRESSION",
         "timeSeries":[  
            {  
               "adForecastRange":{  
                  "lowEnd":1200,
                  "highEnd":6300
               },
               "value":5300,
               "timestamp":1566259200000
            }
         ],
         "granularity":"THIRTY_DAY"
      },
      {  
         "metricType":"IMPRESSION",
         "timeSeries":[  
            {  
               "adForecastRange":{  
                  "lowEnd":1200,
                  "highEnd":6700
               },
               "value":5600,
               "timestamp":1566259200000
            }
         ],
         "granularity":"CUSTOM"
      },
      {  
         "metricType":"CLICK",
         "timeSeries":[  
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"CLICK",
         "timeSeries":[  
            ...
         ],
         "granularity":"SEVEN_DAY"
      },
      {  
         "metricType":"CLICK",
         "timeSeries":[  
            ...
         ],
         "granularity":"THIRTY_DAY"
      },
      {  
         "metricType":"CLICK",
         "timeSeries":[  
            ...
         ],
         "granularity":"CUSTOM"
      },
      {  
         "metricType":"CLICK_PER_MILLION_IMPRESSIONS",
         "timeSeries":[  
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"SPENDING",
         "timeSeries":[  
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"SPENDING",
         "timeSeries":[  
            ...
         ],
         "granularity":"SEVEN_DAY"
      },
      {  
         "metricType":"SPENDING",
         "timeSeries":[  
            ...
         ],
         "granularity":"THIRTY_DAY"
      },
      {  
         "metricType":"SPENDING",
         "timeSeries":[  
            ...
         ],
         "granularity":"CUSTOM"
      },
      {  
         "metricType":"MAX_POTENTIAL_BUDGET",
         "timeSeries":[  
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"MAX_POTENTIAL_BUDGET",
         "timeSeries":[  
            ...
         ],
         "granularity":"SEVEN_DAY"
      },
      {  
         "metricType":"MAX_POTENTIAL_BUDGET",
         "timeSeries":[  
            ...
         ],
         "granularity":"THIRTY_DAY"
      },
      {  
         "metricType":"MAX_POTENTIAL_BUDGET",
         "timeSeries":[  
            ...
         ],
         "granularity":"CUSTOM"
      },
      {  
         "metricType":"COST_PER_MILLION_IMPRESSIONS",
         "timeSeries":[  
            ...
         ],
         "granularity":"DAILY"
      },
      {  
         "metricType":"COST_PER_MILLION_IMPRESSIONS",
         "timeSeries":[  
            ...
         ],
         "granularity":"SEVEN_DAY"
      },
      {  
         "metricType":"COST_PER_MILLION_IMPRESSIONS",
         "timeSeries":[  
            ...
         ],
         "granularity":"THIRTY_DAY"
      },
      {  
         "metricType":"COST_PER_MILLION_IMPRESSIONS",
         "timeSeries":[  
            ...
         ],
         "granularity":"CUSTOM"
      }
   ],
   "paging":{  
      "count":10,
      "start":0,
      "links":[  

      ]
   }
}
```

Below is a list of some possible error codes along with the Http status code and message templates that could be present in the response.

## API Error Details

| HTTP STATUS CODE | ERROR MESSAGE | ERROR DESCRIPTION |
| --- | --- | --- |
| 422 | MISSING\_FIELD\_FOR\_FORECAST | The {field} is required but missing |
| 422 | DATE\_BEFORE\_TODAY\_FOR\_FORECAST | The {field} can't be before today. Update the {field} to be on or after {minValue} |
| 422 | START\_DATE\_AFTER\_END\_DATE\_FOR\_FORECAST | The campaign start date can't be after the campaign end date |
| 422 | END\_DATE\_MAX\_HORIZON\_FOR\_FORECAST | Forecasted results aren't available for campaigns that end more than {maxValue} days from today |
| 422 | UNSUPPORTED\_AUTO\_BIDDING\_CONVERSIONS\_CAMPAIGN\_SETUP\_FOR\_FORECAST | Forecasted results aren't available for maximum delivery bidding with a website conversions optimization goal |
| 422 | MISSING\_LOCATION\_ATTRIBUTE\_FOR\_FORECAST | The target audience is missing a location. Add at least one location |
| 422 | EMPTY\_OR\_INVALID\_FOR\_FORECAST | {field} is either empty or invalid |
| 422 | CONDITIONAL\_VALUE\_TOO\_HIGH\_FOR\_FORECAST | The {field1} can't be higher than the {field2} |
| 422 | FIELD\_VALUE\_ABOVE\_LIMITS\_FOR\_FORECAST | The {field} is over the maximum of {maxValue} |
| 422 | FIELD\_VALUE\_BELOW\_LIMITS\_FOR\_FORECAST | The {field} must be at least {minValue} |
| 422 | INVALID\_CURRENCY\_CODE\_FOR\_FORECAST | Currency {value} is not supported for {field} |
| 422 | AUDIENCE\_LIST\_STILL\_PROCESSING\_FOR\_FORECAST | Forecasting will update a few days after your selected lists have fully processed |
| 422 | AUDIENCE\_COUNT\_LESS\_THAN\_THRESHOLD\_FOR\_FORECAST | The target audience size is too small to show a forecast |
| 422 | INVALID\_FIELD\_FOR\_OPTIMIZATION\_TARGET | The field {field1} shouldn't be passed in when optimization target type is {field2} |
| 422 | UNSUPPORTED\_ENTITY | Forecasting doesn't support {field} {value} |
| 422 | CTV\_CAMPAIGN\_WITHOUT\_LAN\_ENABLED\_FOR\_FORECAST | CTV campaigns require LAN to be enabled for forecasting. |
| 422 | CTV\_CAMPAIGN\_INVALID\_CAMPAIGN\_TYPE\_FOR\_FORECAST | Currently only SPONSORED\_UPDATES campaign type is supported for forecasting with CTV campaigns. |