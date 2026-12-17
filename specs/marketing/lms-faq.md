# Marketing API FAQ - LinkedIn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

This section covers the most frequently asked questions about the Marketing Developer Platform.

## General

#### Do I need to upgrade my app to Standard tier?

The Advertising API and Community Management API each have two access tiers (Development, Standard) with different access criteria. All applications start with Development tier.

- For the Advertising API, you don't need to upgrade to Standard tier unless you plan to build a campaign management solution for multiple ad accounts.
- For the Community Management API, you do need to upgrade to Standard tier within twelve months of receiving API access to move your application to live production phase and to remove API call restrictions. If you don't apply for Standard tier within twelve months, we'll remove your API access due to inactivity.

#### Why do my results differ from those presented in LinkedIn Campaign Manager?

If you're using a professional demographic pivot, LinkedIn will approximate data in order to protect member privacy at the more granular levels. The professional demographic metrics will be within three units (impressions, clicks, or conversions) of actual results in almost all cases.

If a campaign is queried at the daily level, noise (+/- 3) will be added to each result per day. If a campaign is queried at the week level noise will be added in once per week. Additionally, a minimum 3 threshold exists for reporting metrics such impressions, clicks, conversions, spend. Because of this, summing daily professional demographic results gives inaccurate totals; use `timeGranularity=ALL` or `MONTHLY` for demographic pivots and take totals from a non-demographic pivot.

Because metrics are approximate for privacy protection, you may observe inconsistencies when:

- Comparing similar time ranges, for example, reporting on results over seven days vs. eight days.
- Comparing the sum of daily metrics to the full corresponding time period.
- Comparing reporting levels, for example, adding campaign level data and comparing it to account level data.

To minimize the effect of privacy approximation, we recommend you select:

- A full time period instead of adding up daily metrics for that time period.
- The highest reporting level you want to view, for example, select account level data instead of adding up campaign level data.

Learn more about [Ads Reporting accuracy](integrations/ads-reporting/ads-reporting#accuracy) and [Professional Demographics for Your Ads](https://www.linkedin.com/help/lms/answer/a424171)

#### What time granularity should I use for professional demographic reporting?

LinkedIn’s Campaign Manager professional demographics reports are the result of a single API call for the specified date range and reporting level (creative, campaign, account etc.), so we recommend following the same practice and use `timegranularity=ALL` and avoid aggregating data (i.e. from creative to campaign or account), to ensure your data is consistent with LinkedIn’s native results.

#### Can I create a social feed display with your APIs?

No - displaying a company page feed on your website or any other digital channel off LinkedIn is not an Approved use case

## Permissions

#### How do I get access to `r_full_profile`?

`r_full_profile` is a closed permission, and we're not accepting access requests currently. Learn more about [Profile API permissions.](../shared/integrations/people/profile-api)

#### How do I get access to `r_member_social`?

`r_member_social` is a closed permission, and we're not accepting access requests this time due to resource constraints. Learn more about available [Marketing APIs and permissions.](increasing-access#what-permissions-are-available)

#### How do I get access to `rw_dmp_segments`?

`rw_dmp_segments` is available in the Matched Audiences API, which is a private API program that is available to qualified developers who meet additional criteria for access. If you’d like to express interest in access to those APIs please complete the interest form [here](https://forms.office.com/r/eiffXL3iUW). LinkedIn will contact you up to 60 days after the form submission only if we will identify meeting access criteria and a strong partnership fit.

#### How do I get access to `r_marketing_leadgen_automation`?

`r_marketing_leadgen_automation` is available in the Lead Sync API product which can directly be requested for access from the Developer Portal. Check the [Getting Access to Lead Sync](lead-sync/getting-access-leadsync) API for pre-requisites and application process.

#### How do I get access to `r_ads_leadgen_automation`?

`r_ads_leadgen_automation` permission was deprecated in July 2023. New developments should request access to `r_marketing_leadgen_automation`.

#### How do I get access to `rw_offlineConversions`?

`rw_offlineConversions` permission was deprecated in October 2023. New developments should request access to `rw_conversions`.

#### How do I get access to `rw_conversions`?

`rw_conversions` is available in the Conversions API product which can directly be requested for access from the [Developer Portal](https://www.linkedin.com/developers/apps). Check the [Getting Access to Conversions API](conversions/getting-access-conversions) for pre-requisites and application process.

#### How do I get access to `Audience Insights API` product?

This API product is currently private and requires additional approval. If you meet the eligibility criteria and qualifications and wish to apply for access, please complete this [application](https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR5fbjjE-clZOgMCGtRk-dO5UMDlUN1k3RVpNTTdIT1RENElOWDVEOFNZVi4u&amp;route=shorturl).

Who’s eligible to access the Audience Insights API: B2B marketing technology companies that are audience focused and support audience discovery, planning, activation, or campaign creation partners, or data platforms that aggregate and analyse audience interests and behavior to provide insights for campaign strategy.

You're encouraged to apply if you meet the eligibility criteria and the following qualifications (although access remains subject to LinkedIn’s approval and any other program requirements):

- You have a B2B marketing company with an established use case for the API.
- You have access to LinkedIn Advertising APIs. If you're new to our APIs, get started by [applying for Advertising API access](https://developer.linkedin.com/product-catalog/marketing).
- You agree to comply with the [LinkedIn Marketing API Program Terms of Use](https://www.linkedin.com/legal/l/marketing-api-terms).
- Demonstrate your data management practices, where applicable.
- Demonstrate Engineering readiness and the ability to complete integration with LinkedIn's Audience Insights API in a reasonable timeframe.
- You are able to dedicate go-to-market resources to launch your solution to customers.
- You plan to join the LinkedIn Marketing Partner Program by completing the certification.

Once you have submitted [application survey](https://forms.office.com/r/HXNA4M7QsD) to the best of your ability, you will receive a response from the LinkedIn team with the status of your application.

#### How do I get access to `Media Planning API` product?

This API product is currently private and requires additional approval. If you meet the eligibility criteria and qualifications and wish to apply for access, submit the [application survey](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR2nKQuSJfwlGv739TlchjNVUOFRKRTZNQkFMNkVLV1hHWDY2VUs4SExRMS4u).

Who’s eligible to access the Media Planning API: B2B marketing technology companies that enables marketers to have a better understanding of investment delivery against valuable audiences and objectives.

You're encouraged to apply if you meet the eligibility criteria and the following qualifications (although access remains subject to LinkedIn’s approval and any other program requirements):

- You have a B2B marketing company with an established use case for the API.
- You have access to LinkedIn Advertising APIs. If you're new to our APIs, get started by [applying for Advertising API access](https://developer.linkedin.com/product-catalog/marketing).
- You agree to comply with the [LinkedIn Marketing API Program Terms of Use](https://www.linkedin.com/legal/l/marketing-api-terms).
- Demonstrate your data management practices, where applicable.
- Demonstrate Engineering readiness and the ability to complete integration with LinkedIn's Audience Insights API in a reasonable timeframe.
- You are able to dedicate go-to-market resources to launch your solution to customers.
- You plan to join the LinkedIn Marketing Partner Program by completing the certification.

Complete the [application survey](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR2nKQuSJfwlGv739TlchjNVUOFRKRTZNQkFMNkVLV1hHWDY2VUs4SExRMS4u) to the best of your ability. You will receive a response from the LinkedIn team with the status of your application.

#### Is `2-legged OAuth` available?

All LinkedIn Marketing API Program permissions are [three-legged permissions.](../shared/authentication/authorization-code-flow?context=linkedin/marketing/context) Two-legged auth is not available for marketing use cases.

## Error Handling

#### What does a 200 response status code with empty response from the adAnalytics API indicate?

An empty response is returned if there's no activity to report or if you don't have read access to the requested data. Read more about [Ad Analytics.](integrations/ads-reporting/ads-reporting#ad-analytics)

#### What does a 403 error mean when creating or updating an ad account?

This indicates a member’s access token doesn’t have the right scope permissions. Often, if your app is on Developer access tier, it may indicate the ad account hasn't been added to your app in Developer Portal. To add an Ad Account to your app, select your app in the Developer Portal, then choose Products &gt; View Ad Accounts, or request an upgrade to Standard access tier. Learn more about [403 error responses.](../shared/api-guide/concepts/error-handling?context=linkedin/marketing/context)