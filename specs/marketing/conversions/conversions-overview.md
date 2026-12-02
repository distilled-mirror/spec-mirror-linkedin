# Conversions - Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Conversions API creates a direct connection between marketing data from an advertiser's server and LinkedIn. This enables advertisers to measure the performance of their LinkedIn marketing campaigns no matter where the conversion happens and use this data to power campaign optimization. Conversions API can help strengthen performance and decrease cost per action with more complete attribution and improved data reliability.

Once properly ingested, LinkedIn will attribute these events to campaigns and customers will see Conversions API reporting directly in Campaign Manager at the account, campaign group, campaign, and ad level. Refer to [LinkedIn Conversions API](https://www.linkedin.com/help/lms/answer/a1655394) for more information.

Understand some of the supported [usecases](conversions-usecase), before applying for access to the Conversions API.

![conversions overview](../../media/conversions-overview.png)

**What types of businesses should use Conversions API?**

- Customers who want to understand a fuller picture of their marketing impact and have important business outcomes that take place across online, offline, or custom touch points.
- Customers who want to prepare their business for upcoming privacy changes, including cookie deprecation and browser-related issues.
- Customers who are looking for more control and flexibility over what data they share and when they share it, perhaps due to compliance or privacy requirements.

**What are the key benefits of Conversions API?**

- **Improve full-funnel measurement:** Connect online and offline conversions to LinkedIn to measure performance across your entire customer journey
- **Unlock stronger optimization:** Power your campaign optimization with all kinds of conversion data to drive more of the actions you care about, cost-effectively
- **Strengthen performance and privacy:** Drive a more efficient Cost Per Action with a reliable and secure data connection that doesn't require cookie-based tracking.
- **Increase data control:** Decide what, when, and how you share data with LinkedIn, meeting your business' exact needs

**What is server-to-server tracking?**

Server-to-server refers to the connection between the customer's server and LinkedIn's server. The data is shared from one server to another, so this form of conversion tracking is sometimes called server-to-server (S2S) or server-side.

## Apply for Access

### Direct API access for Advertisers (through Campaign Manager)

Advertisers who want to send their conversion data directly to LinkedIn, without integrating through supported partner platforms, can generate access tokens for authentication from their Campaign Manager ad account. They don't need to create a developer application or apply for the Conversions API through the developer portal. The generated access tokens don't expire. [Learn more](https://www.linkedin.com/help/lms/answer/a1711116).

Note

Campaign Manager doesn't store previously generated access tokens, so be sure to copy and save your token in a secure location.

### API access for Partners (through Developer Portal)

| API product | Availability | How to Request |
| --- | --- | --- |
| Conversions API | Available to qualified developers vetted for Conversions API with Standard tier access. | [Apply](getting-access-conversions#api-access-for-partners-through-developer-portal) to Conversions API. |

You have access to the following permissions under the Conversions API product bundle from [Developer Portal](https://developer.linkedin.com/):

- Conversions: APIs to create/retrieve conversion rules, stream conversion events, associate campaigns to conversions. Permission required is `rw_conversions`.
- Account Structure: APIs to retrieve information across sponsored accounts, campaign groups, campaigns, and creatives. Permission required is `r_ads`.
- Lite profile information: APIs to retrieve the name and photo of the authenticated user. Permission required is `r_liteprofile`.

Note

Applications must be authorized and authenticated before they can fetch data from LinkedIn or get access to LinkedIn member data. To know more about the OAuth flows, see [here](../../shared/authentication/authentication).

## Integration Requirements

If you are an API partner integrating with the Conversions API, please review the [Integration Requirements](integration-requirements-conversions) to understand the capabilities you need to build and demonstrate during the Technical Sign Off process.

## API Workflow and Use Cases

To know more about conversions API workflow and some of the use cases, see [Conversions API Use cases](conversions-usecase).

## Postman Collection

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/collection/15771290-cff35009-91ec-4af6-bf8e-20cf6d358f99)

## Payload Builder

The payload builder supports building the payload for steaming the Conversion Events. For more information, see:

- [Payload Builder](https://www.linkedin.com/developers/payload-builder)
- [Conversions Payload Builder Documentation](conversions-payload-builder)

## Versioning

LinkedIn’s Marketing API Program supports versioning so that developers can release changes over time. To know more about how to use versioned APIs, see [here](../versioning).

## Frequently Asked Questions

We have prepared a list of [FAQs](conversions-faq) that would help answer frequently asked questions related to this API.

## Stay Informed and Get Support

These resources can help you stay on top of new features, migrations, and deprecations:

- Check out the [Recent Changes](../integrations/recent-changes) page to see the latest API releases.
- Check out the [Developer Portal](https://developer.linkedin.com/product-catalog/marketing) to know more about our API products.
- Use the [Migrations](../integrations/migrations) page to stay on top of breaking changes.
- Need help? Reach out to Developer Support by submitting a [support ticket](https://www.linkedin.com/help/linkedin/ask/dsapi).