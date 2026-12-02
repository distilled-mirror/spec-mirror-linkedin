# Media Planning - Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Media Planning API helps media planners to maximize their return on ad spend before making decisions on the advertising platform by forecasting the reach, impression (and more in future, like leads, clicks) curve over the budget, based on inputs provided like targeted audience, campaign start/end date and more. It allows them to make budget allocation recommendations with confidence and know how to improve the results—even before spending the first dollar. Media Planning API Product has one API [`/mediaPlanning`](media-planning-api) with ACTION method. For more information, refer to [Media Planning API](/en-us/linkedin/marketing/media-planning/media-planning-api). You can use this API for forecasting reach and impressions by specifying `action=forecastReaches` and `action=forecastImpressions`, respectively.

Two main use cases for Media Planning APIs:

1. Cross-Channel Planning. Use common attributes like age and gender to plan across channels.
2. Deeper B2B focused planning. Where LinkedIn has been identified as an interest and the API can be used to fine tune the planning.

## Apply for Access

| API product | Availability | How to Request |
| --- | --- | --- |
| Media Planning | Available to qualified developers who meet additional criteria for access. | Submit a request through [Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi). **Note**: You must also have access to the Advertising API to access the Media Planning API. |

Note

Applications must be authorized and authenticated before they can fetch data from LinkedIn or get access to LinkedIn member data. For more information about OAuth flows, refer to [Authentication](../../shared/authentication/authentication).

## Postman Collection

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/collection/33183470-a0c83529-1220-4a11-a370-85246841e008?action=share&amp;creator=16851357)

## Frequently Asked Questions

1. **How to generate a token for Media Planning API use?**.

Media Planning API requires a 3-legged OAuth member token, and your developer application needs to be provisioned with the Media Planning API product. Once you have been approved to access, you can use any valid member access token associated with the authenticated user with any valid scope permissions for member authentication. If there's no valid member token for the relevant user from any previous integration, we recommend using the bare minimum scope permissions like `r_ads` which will be required to fetch authenticated user's ad accounts. This API is application-specific; hence, explicit member consent is not required. Any valid member access token associated with the authenticated user can be used, and you don't need to add any additional permission in the scope of your OAuth2 flow for authorization.

1. **Who’s eligible to access the Media Planning API:**

B2B marketing technology companies that enable marketers to have a better understanding of investment delivery against valuable audiences and objectives.

You are encouraged to apply if you meet the eligibility criteria and the following qualifications (although access remains subject to LinkedIn’s approval and any other program requirements):

- You have a B2B marketing company with an established use case for the API.
- You have access to LinkedIn Advertising APIs. If you're new to our APIs, get started by applying for Advertising API access.
- You agree to comply with the LinkedIn Marketing API Program Terms of Use.
- Demonstrate your data management practices, where applicable.
- Demonstrate Engineering readiness and the ability to complete integration with Media Planning API in a reasonable time frame.
- You are able to dedicate go-to-market resources to launch your solution to customers.
- You plan to join the LinkedIn Marketing Partner Program by completing the certification.

Once you’ve submitted a support ticket, you'll receive an application survey in response. Complete the survey to the best of your ability. You receive a response from the LinkedIn team with the status of your application.

1. **Why is the input budget defined in micros?**.

To give the developers precision flexibility. 1000000 micros = 1USD.

1. **What are the supported currencies as input to the API?**.

Only USD currently, defaults to USD if not provided explicitly as input. The conversion to other currency types must be handled on the client side.

## Integration Requirements

If you are an API partner integrating with the Media Planning API, please review the [Integration Requirements](integration-requirements-media-planning) to understand the capabilities you need to build and demonstrate during the Technical Sign Off process.

## Stay Informed and Get Support

These resources can help you stay on top of new features, migrations, and deprecations:

- Refer to the [Recent Changes](../integrations/recent-changes) page to see the latest API releases.
- Check out the [Developer Portal](https://developer.linkedin.com/product-catalog/marketing) to know more about our API products.
- Use the [Migrations](../integrations/migrations) page to stay on top of breaking changes.
- Need help? Reach out to Developer Support by submitting a [support ticket](https://www.linkedin.com/help/linkedin/ask/dsapi).