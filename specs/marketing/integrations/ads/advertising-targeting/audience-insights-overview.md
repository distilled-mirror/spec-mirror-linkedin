# Audience Insights - Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

LinkedIn's Audience Insights API empowers marketers to discover, analyze, and understand their target audiences using LinkedIn’s rich professional data. By providing detailed insights into audience demographics, job titles, skills, locations, and behaviors, the API helps define precise audience segments and optimize content and media strategies. Marketers can answer key questions about their audiences—such as where they work, what skills they have, and how they compare to other segments.

With these insights, marketers can:

- Push discovered audiences to Campaign Manager to streamline workflows.
- Target audiences based on specific campaign objectives (e.g., reach, frequency, demand generation).
- Personalize messaging for greater relevance and impact.
- Support go-to-market strategies with audience-first and account-based marketing (ABM) approaches.
- Mitigate the impact of third-party data loss by leveraging LinkedIn’s professional demographic, firmographic, behavioral, and engagement data.

This enables more effective:

- Audience discovery
- Audience activation
- Audience and content planning.

## Apply for Access

| API product | Availability | How to Request |
| --- | --- | --- |
| Audience Insights | Available to qualified developers who meet additional criteria for access. | Submit a request through [application survey](https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR5fbjjE-clZOgMCGtRk-dO5UMDlUN1k3RVpNTTdIT1RENElOWDVEOFNZVi4u&amp;route=shorturl). **Note:** You must also have access to the Advertising API to access the Audience Insights API. |

> 
> **Note** Applications must be authorized and authenticated before they can fetch data from LinkedIn or get access to LinkedIn member data. To know more about the OAuth flows, see [here](../../../../shared/authentication/authentication).

## Postman Collection

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/eitvsd9/audience-insights)

## Versioning

LinkedIn’s Marketing API Program supports versioning so API partners can release changes over time. This document explains how to use versioned APIs, see [here](../../../versioning).

## Frequently Asked Questions

1. **How to generate a token for Audience Insights API use?**. Audience Insights API requires a 3-legged OAuth member token, and your developer application needs to be provisioned with the Audience Insights API product. Once you have been approved to access, you can use any valid member access token associated with the authenticated user with any valid scope permissions for member authentication. If there's no valid member token for the relevant user from any previous integration, we recommend using the bare minimum scope permissions like `r_ads` which will be required to fetch authenticated user's ad accounts. This API is application-specific; hence, explicit member consent is not required. Any valid member access token associated with the authenticated user can be used, and you don't need to add any additional permission in the scope of your OAuth2 flow for authorization.
2. **Who’s eligible to access the Audience Insights API:** B2B marketing technology companies that are audience focused and support audience discovery, planning, activation, or campaign creation partners, or data platforms that aggregate and analyse audience interests and behavior to provide insights for campaign strategy.

You are encouraged to apply if you meet the eligibility criteria and the following qualifications (although access remains subject to LinkedIn’s approval and any other program requirements):

- You have a B2B marketing company with an established use case for the API.
- You have access to LinkedIn Advertising APIs. If you're new to our APIs, get started by applying for Advertising API access.
- You agree to comply with the LinkedIn Marketing API Program Terms of Use.
- Demonstrate your data management practices, where applicable.
- Demonstrate Engineering readiness and the ability to complete integration with Media Planning API in a reasonable time frame.
- You are able to dedicate go-to-market resources to launch your solution to customers.
- You plan to join the LinkedIn Marketing Partner Program by completing the certification.

Complete the [application survey](https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR5fbjjE-clZOgMCGtRk-dO5UMDlUN1k3RVpNTTdIT1RENElOWDVEOFNZVi4u&amp;route=shorturl)to the best of your ability. You will receive a response from the LinkedIn team with the status of your application.

1. **Why do we see only 5 segments in the response?**. By default only the top five results appear in the breakdown in response. But up to 100 segments can be returned. Include `"maxReturnCount": 100` in your request body.
2. **Is it possible to fetch insights on specific matched audience company/contact lists?**. Yes, you can first fetch matched audience’s ad segment destinations from `GET /adSegmentsV2` that's accessible from MDP permissions `r_ads` and `rw_ads`, parse its response to get ids and then pass the adSegment URN in `urn:li:adTargetingFacet:audienceMatchingSegments`.

## Integration Requirements

If you are an API partner integrating with the Audience Insights API, please review the [Integration Requirements](integration-requirements-audience-insights) to understand the capabilities you need to build and demonstrate during the Technical Sign Off process.

## Stay Informed and Get Support

These resources can help you stay on top of new features, migrations, and deprecations:

- Check out the [Recent Changes](../../recent-changes) page to see the latest API releases.
- Check out the [Developer Portal](https://developer.linkedin.com/product-catalog/marketing) to know more about our API products.
- Use the [Migrations](../../migrations) page to stay on top of breaking changes.
- Need help? Reach out to Developer Support by submitting a [support ticket](https://www.linkedin.com/help/linkedin/ask/dsapi).