# Conversions API Use Cases - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Conversions are actions taken by your potential or existing customer that are valuable to your business. These actions include submitting leads, downloading content, signing up for a free trial, and making purchases. With LinkedIn Conversion Tracking, you can share your conversions with LinkedIn to measure the impact of advertising on the platform.

Create specific conversion rules and associate these with your LinkedIn ad campaigns to better understand which campaigns helped drive conversions.

For the end-to-end integration flow, see [Conversions API Workflow](conversions-workflow).

## Use Cases

### Use case 1: Using Conversions API in Conjunction with Insight Tag

LinkedIn supports three main types of conversions for Conversion Tracking:

- Insight Tag conversions
- Conversions API
- CSV conversions

To help ensure that you get the most complete view of the customer journey, we recommend that advertisers send conversions through both the Insight Tag as well as Conversions API for increased reliability. You can [set up Insight Tag](https://www.linkedin.com/help/lms/answer/a418880) and then set up [deduplication for Conversions](https://www.linkedin.com/help/lms/answer/a418880) API. We can then deduplicate information sent through Conversions API and Insight Tag, which means we identify if an event has been sent through both and only count it once. When you send a conversion through multiple methods, you need to create a conversion rule for each data source (browser and server). Once deduplication is implemented, Conversions API can identify and discard duplicate events. So, if a conversion event is received from both Insight Tag and Conversions API with the same event id, only the Insight tag event is counted.

### Use case 2: Using Conversions API for Tracking on LinkedIn’s First-Party Click IDs

When [enhanced conversion tracking](enabling-first-party-cookies#prerequisites) is enabled on the Insight Tag, advertisers can capture LinkedIn’s First-Party Ad Tracking Click ID (`li_fat_id`) from ad landing page URLs. This ID, added automatically by LinkedIn, enables first-party cookie tracking. Advertisers can [capture Click IDs](enabling-first-party-cookies#capturing-click-ids) by parsing them from landing page URLs or reading them from cookies (if the Insight Tag is implemented on the website). Once captured, include the `li_fat_id` as `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID` when [streaming conversion events](../integrations/ads-reporting/conversions-api#streaming-conversion-events) via the API. This improves match rates with LinkedIn profiles by using it as a supported user match identifier [`idType`](../integrations/ads-reporting/conversions-api-schema#idtype).

### Use case 3: Measurement in Campaign Manager

After streaming Conversions API events to LinkedIn, we assess signal quality to determine how effectively events match LinkedIn profiles. You can [check the conversions status in Campaign Manager](https://www.linkedin.com/help/lms/answer/a489395) to validate that the conversion events were received and user identities were matched with LinkedIn profiles. If you see Low Match Rate below Active on your conversion rule, this means that the information streamed to LinkedIn has a low likelihood of successful event-to-profile matching. We recommend checking these [best practices](https://www.linkedin.com/help/lms/answer/a5538676) when setting up your Conversions API and ways to [improve signal quality](https://www.linkedin.com/help/lms/answer/a5938392).

After conversion events have been matched with LinkedIn profiles, we look for attribution to ads in the campaigns associated with the conversion rule. Consider using the Last Touch - Each Campaign attribution model on the conversion rule, which gives credit to all campaigns that had an ad interaction within the lookback window. With this model, each conversion event counts across all campaigns that served an impression within the conversion window to the converting member.

When you view [campaign metrics and performance charts](https://www.linkedin.com/help/lms/answer/a423777) in Campaign Manager, you can check the conversion tracking reporting metrics in the Conversion & Leads view. These metrics are available at the campaign groups level, campaign level, and ads level to help you understand your conversion performance.

To find your Conversions & Leads view, go to the Campaigns, Campaign Groups, or Ads tab for your account, click the **Columns** dropdown menu and select **Conversions & Leads**. To view breakdown by Conversions, click the Breakdown menu and select Conversions.

![conversion screens](../../media/screenshot-showing-conversions.png)

Review the following key metrics to measure how effectively your marketing campaigns are producing outcomes.

| Metric | Explanation |
| --- | --- |
| Conversion rate | A direct measure of campaign effectiveness, conversion rate shows how well your marketing converts interest into actual results. The higher the conversion rate, the more you can attribute your ads to producing the intended action. |
| Cost per conversion | Cost per conversion shows you the average amount you spent on each conversion, so you can see the efficiency of your campaign's spend and directly link the cost to outcomes. |
| Return on ad spend | The revenue generated for ad spend, this metric allows you to monitor not just that your campaign is driving conversions, but that it's also justifying your investment. |
| Click Conversions | The number of clicks on your ads that led to a conversion. |
| View Conversions | The number of views of your ads that led to a conversion. |
| Total Conversion Value | The total value generated by your conversions (value per conversion multiplied by conversions). |

[Learn more about Conversion Tracking Reporting Metrics](https://www.linkedin.com/help/lms/answer/a422513).

These metrics are also available from the [Ad Analytics API](../integrations/ads-reporting/ads-reporting-schema). Use `pivot.value` as `CONVERSION` to group results by conversion and fetch metrics like `externalWebsiteConversions`, `externalWebsitePostClickConversions`, `externalWebsitePostViewConversions`, and `conversionValueInLocalCurrency`, and derive other metrics as needed.

### Use case 4: Multiple Conversion Types

Send multiple types of conversions together to provide the most comprehensive and accurate picture of the complete customer journey. Most conversion types count only the first instance of a repeated conversion within the configured lookback window. Example, multiple sign-up conversions from a single ad will count as one conversion. Exceptions are when you select Purchase or Add to Cart as conversion type, which are always counted individually, even if repeated by the same member within the lookback window, we’ll count each of the conversion events. Learn more about [Conversion lookback window](https://www.linkedin.com/help/lms/answer/a426359) and [Conversion attribution model](https://www.linkedin.com/help/lms/answer/a426349). In order to measure unique conversions, you need to check at individual entity level (for each campaign) versus the aggregated number that you see like the campaign group aggregate because the same conversion could be attributed to multiple campaigns.

Create multiple conversion rules to attribute the impact of ad campaigns on your different sales stages in CRM that represent both pipeline and closed won deals. For Brand Awareness and upper funnel pipeline objectives, you can calculate Cost per influenced conversion as Spend divided by Conversions. For lower funnel pipeline objectives and closed won deals, Conversion value can be passed dynamically through CRM which can help you to calculate ROAS (Return on Ad Spend) as Total Conversion Value divided by Spend.

![conversions usecases](../../media/conversions-usecase-3.png)

### Use case 5: Qualified Leads Optimization Goal

Subject to members' preferences, the qualified leads optimization goal helps LinkedIn deliver higher-quality leads by using qualified lead data sent through your Conversions API (CAPI) integration, supported through both direct API integrations and third-party partner integrations. As you process new leads and identify those that meet your criteria for a qualified lead, such as Marketing Qualified Lead or Sales Qualified Lead, this information allows LinkedIn to more accurately identify the most promising prospects.

When creating a qualified leads ad set, choose the lead generation objective, select the qualified leads optimization goal, and choose one or more qualified lead conversions from your Conversions API (CAPI) integration. When creating your conversion rule, you must select `QUALIFIED_LEAD` as the conversion type in order for the associated conversions to be eligible for optimization under this goal.

Qualified leads data must be shared with LinkedIn within 30 days to be included in ad set optimization; however, we recommend sharing qualified leads as soon as the information is available. Optimization also requires a two-week learning phase for peak performance, so we recommend sharing five or more qualified leads within two weeks to expedite this phase. Learn more about the [qualified leads optimization goal](https://www.linkedin.com/help/lms/answer/a6553958).

Attributed conversion events of this type are also reported in Campaign Manager as the `qualifiedLeads` metric, which shows the count of qualified leads attributed to ad entities in the selected date range, and the `costPerQualifiedLead` metric, which shows the count of qualified leads divided by ad spend.

### Use case 6: Retargeting Audience

Subject to members' preferences, you can build [Matched Audiences](../matched-audiences/matched-audiences) using signals from your Conversions API (CAPI) integration to retarget and nurture audiences who have shown interest and are more likely to convert into customers down the funnel. Learn more about [Conversions API (CAPI) audiences](https://www.linkedin.com/help/lms/answer/a427551).

Advertisers stream Conversions API events to LinkedIn, and each streamed event is matched to a LinkedIn member based on the matching identifiers sent by the advertiser, such as a hashed email (HEM) or other supported `idType`. If a CAPI event successfully matches to a LinkedIn member, that member is added to the advertiser's audience, which can then be used for ad targeting inclusion or exclusion once it meets the minimum audience size requirement of 300 members.

![Choose a matched audience source dialog with Conversions API selected as the retargeting source](../../media/conversions-usecase-4.png)

### Use case 7: Source Data for Predictive Audiences

Subject to members' preferences, the CAPI-matched audience described in Use case 6 can also be used as source data for [Predictive Audiences](../matched-audiences/predictive-audiences). Predictive audiences use your first-party or third-party data combined with LinkedIn's AI to auto-generate a custom audience that is predicted to perform actions similar to those within your source data. They can help expand your campaign's reach by finding prospects likely to engage and convert for your business, making them a good choice for your bottom-funnel advertising strategy.

When creating a predictive audience, select the source you'd like to build it from: Contact list, Company list, Conversion, Lead gen form, or Retargeting. You can only choose one source per predictive audience. Selecting Conversion lets you use a CAPI-matched audience as the source data, so LinkedIn's AI can find prospects that are likely to take similar actions to the members already matched through your Conversions API integration. Learn more about [creating predictive audiences](https://www.linkedin.com/help/lms/answer/a1634068) and [Predictive Audiences](https://www.linkedin.com/help/lms/answer/a1631056).

### Use case 8: Use Conversion Lift Testing to measure and prove impact

Conversion Lift Testing helps you understand the value of your campaigns by measuring how effectively they drive incremental conversions on both LinkedIn and the LinkedIn Audience Network.

Conversion Lift Testing splits your target audience into control and test groups. The ad sets being tested are only shown to the test group, and then both groups are tracked for conversion events relevant to your campaign goals. This allows you to compare the conversions between the control and test groups to calculate the incremental lift.

Learn more about [Conversion Lift Testing](https://www.linkedin.com/help/lms/answer/a7413311) and how to [set up a Conversion Lift test](https://www.linkedin.com/help/lms/answer/a7416235).