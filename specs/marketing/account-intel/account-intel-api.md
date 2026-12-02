# Company Intelligence API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/p0vwtmy/account-intelligence?action=share&amp;source=copy-link&amp;creator=33183470)

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03 li-lms-2026-04 li-lms-2026-05"

The Company Intelligence API delivers company (target account)-level data for all companies engaged through LinkedIn. It provides metrics such as engagement score, paid impressions, paid clicks, leads, paid qualified leads, conversions, paid video views, organic impressions, and organic engagements. Designed to support attribution tools, the API offers accurate company-level data. Use it to gain insights, improve targeting, and measure how companies across your ad accounts interact with your brand on LinkedIn effectively.

::: moniker-end

::: moniker range="li-lms-2026-06 li-lms-2026-07 li-lms-2026-08"

The Company Intelligence API delivers company (target account)-level data for all companies engaged through LinkedIn. It provides metrics such as engagement score, paid impressions, paid clicks, leads, paid qualified leads, conversions, paid video views, cost per paid qualified lead (CPQL), organic impressions, and organic engagements, along with firmographic attributes such as company size, industry, and headquarters country/region. Designed to support attribution tools, the API offers accurate company-level data. Use it to gain insights, improve targeting, and measure how companies across your ad accounts interact with your brand on LinkedIn effectively.

::: moniker-end

::: moniker range="li-lms-2026-09"

The Company Intelligence API delivers company (target account)-level data for all companies engaged through LinkedIn. It provides metrics such as engagement score, paid impressions, paid clicks, leads, paid qualified leads, conversions, paid video views, cost per paid qualified lead (CPQL), organic impressions, and organic engagements, along with firmographic attributes such as company size, industry, and headquarters country/region. You can filter results by campaign, campaign group, objective type, or member seniority. Designed to support attribution tools, the API offers accurate company-level data. Use it to gain insights, improve targeting, and measure how companies across your ad accounts interact with your brand on LinkedIn effectively.

::: moniker-end

::: moniker range="li-lms-2026-10 li-lms-2026-11"

The Company Intelligence API delivers company (target account)-level data for all companies engaged through LinkedIn. It provides metrics such as engagement score, paid impressions, paid clicks, leads, paid qualified leads, conversions, paid video views, cost per paid qualified lead (CPQL), organic impressions, and organic engagements, along with firmographic attributes such as company size, industry, and headquarters country/region. You can filter results by campaign, campaign group, objective type, member seniority, or job-function bucket. Designed to support attribution tools, the API offers accurate company-level data. Use it to gain insights, improve targeting, and measure how companies across your ad accounts interact with your brand on LinkedIn effectively.

::: moniker-end

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03 li-lms-2026-04 li-lms-2026-05"

Note

Metrics such as `paid qualified leads` and `conversions` are only supported for API versions starting from March 2026 and later. The `paidVideoViews` metric is only supported for API versions starting from May 2026 and later.

::: moniker-end

::: moniker range="li-lms-2026-06 li-lms-2026-07 li-lms-2026-08"

Note

Metrics such as `paid qualified leads` and `conversions` are only supported for API versions starting from March 2026 and later. The `paidVideoViews` metric is only supported for API versions starting from May 2026 and later. The `companySize`, `industry`, `countryCode`, and `costInLocalCurrencyPerPaidQualifiedLead` fields, along with the `LAST_365_DAYS` lookback window option, are only supported for API versions starting from June 2026 and later.

::: moniker-end

::: moniker range="li-lms-2026-09"

Note

Metrics such as `paid qualified leads` and `conversions` are only supported for API versions starting from March 2026 and later. The `paidVideoViews` metric is only supported for API versions starting from May 2026 and later. The `companySize`, `industry`, `countryCode`, and `costInLocalCurrencyPerPaidQualifiedLead` fields, along with the `LAST_365_DAYS` lookback window option, are only supported for API versions starting from June 2026 and later. The `campaignGroup`, `objectiveType`, and `seniority` filter fields are only supported for API versions starting from September 2026 and later.

::: moniker-end

::: moniker range="li-lms-2026-10 li-lms-2026-11"

Note

Metrics such as `paid qualified leads` and `conversions` are only supported for API versions starting from March 2026 and later. The `paidVideoViews` metric is only supported for API versions starting from May 2026 and later. The `companySize`, `industry`, `countryCode`, and `costInLocalCurrencyPerPaidQualifiedLead` fields, along with the `LAST_365_DAYS` lookback window option, are only supported for API versions starting from June 2026 and later. The `campaignGroup`, `objectiveType`, and `seniority` filter fields are only supported for API versions starting from September 2026 and later. The `jobFunction` filter field is only supported for API versions starting from October 2026 and later.

::: moniker-end

## Prerequisites

- The developer application must be provisioned with the Company Intelligence API access.
- The developer application must be provisioned with the Advertising API access.
- The authenticated member must have a valid user role `VIEWER` or above on the requested ad account for this API.
- The authenticated member must have consented to the `r_ads_reporting` permission of the Advertising API product for your developer app. If the member has already consented through an existing integration (e.g., Ad Analytics API), you can use their existing member access token and do not need to require re-authentication.

Note

This is a private API available only to previously approved developers. We are not currently accepting new applications for the Company Intelligence API. Use the [Ad Analytics API](../integrations/ads-reporting/ads-reporting) for your reporting needs. We will update our [recent changes](../integrations/recent-changes) documentation when we are ready to accept new applications.

## Retrieve Company Intelligence

Use the Company Intelligence API to retrieve company-level paid and organic engagement for a Sponsored Account, using filter criteria.

### Limits

- All results available are returned via the API with no upper limits. You can page through the results using the `start` and `count` parameters. You can leverage the `href` returned under `links` with `rel`: `next` in the response to make your next paginated request in a loop and exit when there are no elements in the response `elements`:[].
- The maximum supported page size (i.e., `count` parameter) is 1,000. We recommend a smaller page size (`count=500` or lower) to prevent server timeout issues.
- All impression, engagement, and click metrics must meet specific number thresholds to protect member privacy. If that threshold isn’t met, you’ll see a `0` value for those metrics in the response.

### Sort Order

Elements in the response are sorted by `paidImpressions` in descending order.

## Schema

### Request Schema

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| account | SponsoredAccountUrn | Ad Account URN of the advertiser requesting the account intelligence data. The format is `urn:li:sponsoredAccount:1234`. The authenticated user must have a valid role on this ad account. For more information, see [Find Ad Accounts by Authenticated User API](../integrations/ads/account-structure/create-and-manage-account-users#find-ad-account-users-by-accounts). | Yes |
| filterCriteria | Array [Company Intelligence Filter Criteria] | Contains filters to apply to the request as described in Company Intelligence Filter Criteria. | Yes |
| skipCompanyDecoration | boolean | Indicates whether to skip fetching `companyName` in response. Currently returns `companyName` even if specified true due to an API issue. | No (defaults to false) |

#### Company Intelligence Filter Criteria

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| lookbackWindow | LAST\_90\_DAYS, LAST\_60\_DAYS, LAST\_30\_DAYS, LAST\_7\_DAYS | The inclusive lookback window in days to filter results. Engagement events are included only if they fall within this lookback range from the day the results are calculated. The lookback window starts approximately 2 days prior to the current date and extends backward 90, 60, 30, or 7 days. The range is rounded to the start of day (00:00 UTC) for the beginning and to the end of day (23:00 UTC) for the end.For example, for a LAST\_7\_DAYS request sent on 5/21, response data will be from 5/12 00:00 UTC to 5/19 23:00 UTC.If this field is not provided, a default lookback of 90 days is applied. | No (defaults to last 90 days) |
| adSegments | Array[Ad Segment URN] | The collection of ad segment URNs to filter results. You can provide none, one, or multiple ad segments.Example: ["urn:li:adSegment:1234", "urn:li:adSegment:4567"].For more information, see [Find Ad Segments by Ad Account](../matched-audiences/create-and-manage-segments#find-dmp-segments-by-account) API. | No (defaults to all ad segments) |
| campaign | Sponsored Campaign URN | You can provide none or one campaign URN to filter results. Multiple campaigns are not supported.Example: urn:li:sponsoredCampaign:1234.For more information, see [Search for Campaigns API](../integrations/ads/account-structure/create-and-manage-campaigns#search-for-campaigns).Note: Organic metrics will be 0 when the campaign filter is used. | No (defaults to all campaigns) |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| lookbackWindow | LAST\_180\_DAYS, LAST\_90\_DAYS, LAST\_60\_DAYS, LAST\_30\_DAYS, LAST\_7\_DAYS | The inclusive lookback window in days to filter results. Engagement events are included only if they fall within this lookback range from the day the results are calculated. The lookback window starts approximately 2 days prior to the current date and extends backward 180, 90, 60, 30, or 7 days. The range is rounded to the start of day (00:00 UTC) for the beginning and to the end of day (23:00 UTC) for the end.For example, for a LAST\_7\_DAYS request sent on 5/21, response data will be from 5/12 00:00 UTC to 5/19 23:00 UTC.If this field is not provided, a default lookback of 90 days is applied. **Note**: Pass `lookbackWindow:LAST_180_DAYS` in the `filterCriteria` parameter of the `accountIntelligence` finder query. When no lookback window is specified, the default of 90 days continues to apply. | No (defaults to last 90 days) |
| adSegments | Array[Ad Segment URN] | The collection of ad segment URNs to filter results. You can provide none, one, or multiple ad segments.Example: ["urn:li:adSegment:1234", "urn:li:adSegment:4567"].For more information, see [Find Ad Segments by Ad Account](../matched-audiences/create-and-manage-segments#find-dmp-segments-by-account) API. | No (defaults to all ad segments) |
| campaign | Sponsored Campaign URN | You can provide none or one campaign URN to filter results. Multiple campaigns are not supported.Example: urn:li:sponsoredCampaign:1234.For more information, see [Search for Campaigns API](../integrations/ads/account-structure/create-and-manage-campaigns#search-for-campaigns).Note: Organic metrics will be 0 when the campaign filter is used. | No (defaults to all campaigns) |

::: moniker-end

::: moniker range="li-lms-2026-06 li-lms-2026-07 li-lms-2026-08"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| lookbackWindow | LAST\_365\_DAYS, LAST\_180\_DAYS, LAST\_90\_DAYS, LAST\_60\_DAYS, LAST\_30\_DAYS, LAST\_7\_DAYS | The inclusive lookback window in days to filter results. Engagement events are included only if they fall within this lookback range from the day the results are calculated. The lookback window starts approximately 2 days prior to the current date and extends backward 365, 180, 90, 60, 30, or 7 days. The range is rounded to the start of day (00:00 UTC) for the beginning and to the end of day (23:00 UTC) for the end.For example, for a LAST\_7\_DAYS request sent on 5/21, response data will be from 5/12 00:00 UTC to 5/19 23:00 UTC.If this field is not provided, a default lookback of 90 days is applied. **Note**: Pass `lookbackWindow:LAST_365_DAYS` in the `filterCriteria` parameter of the `accountIntelligence` finder query to retrieve a full year of engagement history. When no lookback window is specified, the default of 90 days continues to apply. | No (defaults to last 90 days) |
| adSegments | Array[Ad Segment URN] | The collection of ad segment URNs to filter results. You can provide none, one, or multiple ad segments.Example: ["urn:li:adSegment:1234", "urn:li:adSegment:4567"].For more information, see [Find Ad Segments by Ad Account](../matched-audiences/create-and-manage-segments#find-dmp-segments-by-account) API. | No (defaults to all ad segments) |
| campaign | Sponsored Campaign URN | You can provide none or one campaign URN to filter results. Multiple campaigns are not supported.Example: urn:li:sponsoredCampaign:1234.For more information, see [Search for Campaigns API](../integrations/ads/account-structure/create-and-manage-campaigns#search-for-campaigns).Note: Organic metrics will be 0 when the campaign filter is used. | No (defaults to all campaigns) |

::: moniker-end

::: moniker range="li-lms-2026-09"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| lookbackWindow | LAST\_365\_DAYS, LAST\_180\_DAYS, LAST\_90\_DAYS, LAST\_60\_DAYS, LAST\_30\_DAYS, LAST\_7\_DAYS | The inclusive lookback window in days to filter results. Engagement events are included only if they fall within this lookback range from the day the results are calculated. The lookback window starts approximately 2 days prior to the current date and extends backward 365, 180, 90, 60, 30, or 7 days. The range is rounded to the start of day (00:00 UTC) for the beginning and to the end of day (23:00 UTC) for the end.For example, for a LAST\_7\_DAYS request sent on 5/21, response data will be from 5/12 00:00 UTC to 5/19 23:00 UTC.If this field is not provided, a default lookback of 90 days is applied. **Note**: Pass `lookbackWindow:LAST_365_DAYS` in the `filterCriteria` parameter of the `accountIntelligence` finder query to retrieve a full year of engagement history. When no lookback window is specified, the default of 90 days continues to apply. | No (defaults to last 90 days) |
| adSegments | Array[Ad Segment URN] | The collection of ad segment URNs to filter results. You can provide none, one, or multiple ad segments.Example: ["urn:li:adSegment:1234", "urn:li:adSegment:4567"].For more information, see [Find Ad Segments by Ad Account](../matched-audiences/create-and-manage-segments#find-dmp-segments-by-account) API. | No (defaults to all ad segments) |
| campaign | Sponsored Campaign URN | You can provide none or one campaign URN to filter results. Multiple campaigns are not supported.Example: urn:li:sponsoredCampaign:1234.For more information, see [Search for Campaigns API](../integrations/ads/account-structure/create-and-manage-campaigns#search-for-campaigns).Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the campaign filter is used. | No (defaults to all campaigns) |
| campaignGroup | Sponsored Campaign Group URN | You can provide none or one campaign group URN to filter results. Multiple campaign groups are not supported.Example: urn:li:sponsoredCampaignGroup:1234.Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the campaign group filter is used. | No (defaults to all campaign groups) |
| objectiveType | string | You can provide none or one campaign objective type to filter results.Example: `BRAND_AWARENESS`.Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the objective type filter is used. | No (defaults to all objective types) |
| seniority | string (numeric ID) | You can provide none or one standardized seniority ID. The [Standardized Seniorities](../../shared/references/v2/standardized-data/seniorities#get_all) API returns `id` as a number; pass its decimal representation as a string in this field.Example: standardized seniority ID `4` (Senior) is passed as string value `"4"`. In Rest.li finder syntax, scalar string values within a complex query parameter are not enclosed in quotation marks, so the request uses `seniority:4`.The seniority filter is supported only with `LAST_90_DAYS` and when `campaign`, `campaignGroup`, and `objectiveType` are not provided. Other combinations return no results. The seniority filter applies to member-attributable paid and organic engagement metrics; `paidQualifiedLeads`, `conversions`, and `costInLocalCurrencyPerPaidQualifiedLead` are not broken down by seniority. | No (defaults to all seniorities) |

::: moniker-end

::: moniker range="li-lms-2026-10 li-lms-2026-11"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| lookbackWindow | LAST\_365\_DAYS, LAST\_180\_DAYS, LAST\_90\_DAYS, LAST\_60\_DAYS, LAST\_30\_DAYS, LAST\_7\_DAYS | The inclusive lookback window in days to filter results. Engagement events are included only if they fall within this lookback range from the day the results are calculated. The lookback window starts approximately 2 days prior to the current date and extends backward 365, 180, 90, 60, 30, or 7 days. The range is rounded to the start of day (00:00 UTC) for the beginning and to the end of day (23:00 UTC) for the end.For example, for a LAST\_7\_DAYS request sent on 5/21, response data will be from 5/12 00:00 UTC to 5/19 23:00 UTC.If this field is not provided, a default lookback of 90 days is applied. **Note**: Pass `lookbackWindow:LAST_365_DAYS` in the `filterCriteria` parameter of the `accountIntelligence` finder query to retrieve a full year of engagement history. When no lookback window is specified, the default of 90 days continues to apply. | No (defaults to last 90 days) |
| adSegments | Array[Ad Segment URN] | The collection of ad segment URNs to filter results. You can provide none, one, or multiple ad segments.Example: ["urn:li:adSegment:1234", "urn:li:adSegment:4567"].For more information, see [Find Ad Segments by Ad Account](../matched-audiences/create-and-manage-segments#find-dmp-segments-by-account) API. | No (defaults to all ad segments) |
| campaign | Sponsored Campaign URN | You can provide none or one campaign URN to filter results. Multiple campaigns are not supported.Example: urn:li:sponsoredCampaign:1234.For more information, see [Search for Campaigns API](../integrations/ads/account-structure/create-and-manage-campaigns#search-for-campaigns).Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the campaign filter is used. | No (defaults to all campaigns) |
| campaignGroup | Sponsored Campaign Group URN | You can provide none or one campaign group URN to filter results. Multiple campaign groups are not supported.Example: urn:li:sponsoredCampaignGroup:1234.Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the campaign group filter is used. | No (defaults to all campaign groups) |
| objectiveType | string | You can provide none or one campaign objective type to filter results.Example: `BRAND_AWARENESS`.Use only one of `campaign`, `campaignGroup`, or `objectiveType` in a request. Organic metrics will be 0 when the objective type filter is used. | No (defaults to all objective types) |
| seniority | string (numeric ID) | You can provide none or one standardized seniority ID. The [Standardized Seniorities](../../shared/references/v2/standardized-data/seniorities#get_all) API returns `id` as a number; pass its decimal representation as a string in this field.Example: standardized seniority ID `4` (Senior) is passed as string value `"4"`. In Rest.li finder syntax, scalar string values within a complex query parameter are not enclosed in quotation marks, so the request uses `seniority:4`.The seniority filter is supported only with `LAST_90_DAYS` and when `campaign`, `campaignGroup`, `objectiveType`, and `jobFunction` are not provided. Other combinations return no results. The seniority filter applies to member-attributable paid and organic engagement metrics; `paidQualifiedLeads`, `conversions`, and `costInLocalCurrencyPerPaidQualifiedLead` are not broken down by seniority. | No (defaults to all seniorities) |
| jobFunction | INFORMATION\_TECHNOLOGY, PRODUCT, SALES, MARKETING, OPERATIONS, FINANCE, HUMAN\_RESOURCES, OTHER | You can provide none or one job-function bucket to filter results.Example: `SALES`.This field accepts a coarse bucket value; don't pass a standardized-data job function URN or numeric job function ID.The job-function filter is supported only with `LAST_90_DAYS` and when `campaign`, `campaignGroup`, `objectiveType`, and `seniority` are not provided. Other combinations return no results. The job-function filter applies to member-attributable paid and organic engagement metrics; `paidQualifiedLeads`, `conversions`, and `costInLocalCurrencyPerPaidQualifiedLead` are not broken down by job function. | No (defaults to all job functions) |

::: moniker-end

### Response Schema

| Field Name | Type | Description |
| --- | --- | --- |
| companyName | string | Name of the engaged member’s company (target company). Returns empty string if `skipCompanyDecoration` is set to true. |
| companyPageUrl | string | URL of the target company's company page on linkedin.com (e.g., http://linkedin.com/company/linkedin). |
| companyWebsite | string | URL of the target company’s website domain (e.g., https://www.microsoft.com). |
| engagementLevel | string | The engagement level of the target company is calculated based on the number of paid and organic member engagements, normalized over the selected time range. The possible values are LOW, VERY\_LOW, MEDIUM, HIGH, VERY\_HIGH. |
| organicImpressions | long | Number of visits to the advertiser's LinkedIn company page, feed impressions, and product page impressions from members in the target company. |
| organicEngagements | long | Number of interactions with page posts and product pages on the advertiser's LinkedIn company page from members in the target company. |
| paidImpressions | long | Number of times sponsored ads were shown to members from the target company. |
| paidClicks | long | Number of clicks on sponsored ads and ads virally shared from the members of the target company. |
| paidEngagements | long | Sum of all social actions, clicks to ad landing page, and clicks to LinkedIn company page (chargeable and free). |
| paidLeads | long | Number of leads collected from the target company. |
| paidQualifiedLeads | long | Number of qualified-lead conversions attributed to your ads from members of the target company within the lookback window. Includes conversion types `QUALIFIED_LEAD`, `MARKETING_QUALIFIED_LEAD`, and `SALES_QUALIFIED_LEAD`, regardless of how they are sent (for example, through the Conversions API (CAPI)). Conversion events are counted, not unique leads: a lead reported to more than one of these conversion rules (for example, as both an MQL and an SQL) is counted once per rule. Returns `0` when `seniority` or `jobFunction` is specified. `Note`: Applicable only from API versions 202603 and later. |
| conversions | long | The count of conversions based on actions performed by a member after viewing or clicking on an ad. This includes Conversions API (CAPI) and insights tag conversions. `Note`: Applicable only from API versions 202603 and later. |
| paidVideoViews | long | Number of paid video ad views from target company members within the lookback window. `Note`: Applicable only from API versions 202605 and later. |
| companySize | string | The range of the number of staff employed by the target company. Possible values: `SIZE_1`, `SIZE_2_TO_10`, `SIZE_11_TO_50`, `SIZE_51_TO_200`, `SIZE_201_TO_500`, `SIZE_501_TO_1000`, `SIZE_1001_TO_5000`, `SIZE_5001_TO_10000`, `SIZE_10001_OR_MORE`. `Note`: Applicable only from API versions 202606 and later. |
| industry | IndustryUrn | URN of the industry the target company is associated with, based on its primary business activities and products (e.g., `urn:li:industry:1`). `Note`: Applicable only from API versions 202606 and later. |
| countryCode | string | ISO country/region code of the target company's headquarters (e.g., `US`, `GB`). `Note`: Applicable only from API versions 202606 and later. |
| costInLocalCurrencyPerPaidQualifiedLead | double | Cost per paid qualified lead (CPQL) attributed to the target company, in the advertiser's local currency. Derived as the ratio of total ad spend over the number of paid qualified leads collected from members of the target company within the lookback window. `Note`: Applicable only from API versions 202606 and later. |

## Sample Requests

### Lookback Window Filter

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS)' \
  -H 'Authorization: Bearer {INSERT_TOKEN}' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05"

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_180_DAYS)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_180_DAYS)' \
  -H 'Authorization: Bearer {INSERT_TOKEN}' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker-end

::: moniker range="li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_365_DAYS)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_365_DAYS)' \
  -H 'Authorization: Bearer {INSERT_TOKEN}' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker-end

### Ad Segment Filter

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_7_DAYS,adSegments:List(urn%3Ali%3AadSegment%3A1234,urn%3Ali%3AadSegment%3A5678))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_7_DAYS,adSegments:List(urn%3Ali%3AadSegment%3A1234,urn%3Ali%3AadSegment%3A5678))' \
  -H 'Authorization: Bearer {INSERT_TOKEN}' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Campaign Filter

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_30_DAYS,campaign:urn%3Ali%3AsponsoredCampaign%3A12345678)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_30_DAYS,campaign:urn%3Ali%3AsponsoredCampaign%3A12345678)' \
  -H 'Authorization: Bearer {INSERT_TOKEN}' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker range="li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

### Campaign Group Filter

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,campaignGroup:urn%3Ali%3AsponsoredCampaignGroup%3A12345678)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,campaignGroup:urn%3Ali%3AsponsoredCampaignGroup%3A12345678)' \
  -H 'Authorization: ******' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Objective Type Filter

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,objectiveType:BRAND_AWARENESS)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,objectiveType:BRAND_AWARENESS)' \
  -H 'Authorization: ******' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Seniority Filter

Note

The `seniority` field is string-typed. Pass the decimal string representation of the numeric `id` returned by the Standardized Seniorities API. Rest.li finder syntax does not enclose scalar string values in quotation marks, so seniority ID `4` is sent as `seniority:4`.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,seniority:4)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,seniority:4)' \
  -H 'Authorization: ******' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker-end

::: moniker range="li-lms-2026-10 li-lms-2026-11"

### Job function filter

Note

Pass one of the supported job-function bucket values directly: `INFORMATION_TECHNOLOGY`, `PRODUCT`, `SALES`, `MARKETING`, `OPERATIONS`, `FINANCE`, `HUMAN_RESOURCES`, or `OTHER`. Don't pass a standardized-data job function URN or numeric job function ID. Use this filter only with `LAST_90_DAYS` and without `campaign`, `campaignGroup`, `objectiveType`, or `seniority`.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,jobFunction:SALES)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/accountIntelligence?q=account&start=0&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789&filterCriteria=(lookbackWindow:LAST_90_DAYS,jobFunction:SALES)' \
  -H 'Authorization: ******' \
  -H 'Linkedin-Version: {version number in the format YYYYMM}' \
  -H 'Content-Type: application/json' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

---

::: moniker-end

## Sample Response

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

```json
{
    "elements": [
        {
            "companyPageUrl": "https://www.linkedin.com/company/microsoft",
            "companyWebsite": "http://www.microsoft.com",
            "paidClicks": 20,
            "organicEngagements": 50,
            "companyName": "Microsoft",
            "paidLeads": 40,
            "paidEngagements": 300,
            "paidImpressions": 133,
            "organicImpressions": 50,
            "engagementLevel": "VERY_LOW",
            "paidQualifiedLeads": 5,
            "conversions": 12
        }
        // ...
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "total": 30,
        "links": [
            {
                "rel": "next",
                "type": "application/json",
                "href": "/rest/accountIntelligence?q=account&filterCriteria=(lookbackWindow:LAST_90_DAYS,adSegments:List())&start=10&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789"
            }
        ]
    }
}
```

::: moniker-end

::: moniker range="li-lms-2026-04"

```json
{
    "elements": [
        {
            "companyPageUrl": "https://www.linkedin.com/company/microsoft",
            "companyWebsite": "http://www.microsoft.com",
            "paidClicks": 40,
            "organicEngagements": 100,
            "companyName": "Microsoft",
            "paidLeads": 80,
            "paidEngagements": 600,
            "paidImpressions": 266,
            "organicImpressions": 100,
            "engagementLevel": "VERY_LOW",
            "paidQualifiedLeads": 8,
            "conversions": 18
        }
        // ...
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "total": 30,
        "links": [
            {
                "rel": "next",
                "type": "application/json",
                "href": "/rest/accountIntelligence?q=account&filterCriteria=(lookbackWindow:LAST_180_DAYS)&start=10&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789"
            }
        ]
    }
}
```

::: moniker-end

::: moniker range="li-lms-2026-05"

```json
{
    "elements": [
        {
            "companyPageUrl": "https://www.linkedin.com/company/microsoft",
            "companyWebsite": "http://www.microsoft.com",
            "paidClicks": 40,
            "organicEngagements": 100,
            "companyName": "Microsoft",
            "paidLeads": 80,
            "paidEngagements": 600,
            "paidImpressions": 266,
            "organicImpressions": 100,
            "engagementLevel": "VERY_LOW",
            "paidQualifiedLeads": 8,
            "conversions": 18,
            "paidVideoViews": 160
        }
        // ...
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "total": 30,
        "links": [
            {
                "rel": "next",
                "type": "application/json",
                "href": "/rest/accountIntelligence?q=account&filterCriteria=(lookbackWindow:LAST_180_DAYS)&start=10&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789"
            }
        ]
    }
}
```

::: moniker-end

::: moniker range="li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

```json
{
    "elements": [
        {
            "companyPageUrl": "https://www.linkedin.com/company/microsoft",
            "companyWebsite": "http://www.microsoft.com",
            "paidClicks": 40,
            "organicEngagements": 100,
            "companyName": "Microsoft",
            "paidLeads": 80,
            "paidEngagements": 600,
            "paidImpressions": 266,
            "organicImpressions": 100,
            "engagementLevel": "VERY_LOW",
            "paidQualifiedLeads": 8,
            "conversions": 18,
            "paidVideoViews": 160,
            "companySize": "SIZE_10001_OR_MORE",
            "industry": "urn:li:industry:4",
            "countryCode": "US",
            "costInLocalCurrencyPerPaidQualifiedLead": 145.5
        }
        // ...
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "total": 30,
        "links": [
            {
                "rel": "next",
                "type": "application/json",
                "href": "/rest/accountIntelligence?q=account&filterCriteria=(lookbackWindow:LAST_365_DAYS)&start=10&count=10&account=urn%3Ali%3AsponsoredAccount%3A123456789"
            }
        ]
    }
}
```

::: moniker-end

## API Error Details

| HTTP STATUS | ERROR MESSAGE | ERROR DESCRIPTION |
| --- | --- | --- |
| 403 | ACCESS\_DENIED: Not enough permissions to access /accountIntelligence API | Your developer application may not be provisioned with the Company Intelligence API product. |
| 403 | PERMISSION\_DENIED: Access request for sponsored account denied for READ\_SPONSORED\_ACCOUNT permissions. | The authenticated member doesn't have the required user role on the sponsored ad account to view the data. |
| 403 | Ads reporting permission is required to fetch Company Intelligence data. | The authenticated member hasn’t granted access to `r_ads_reporting` permission to your developer app. |