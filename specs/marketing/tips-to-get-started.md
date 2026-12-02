# Tips to Get Started - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

### Know Your Access Levels

#### Access Tiers

The Advertising API and Community Management API each have two access tiers (Development, Standard) with different access criteria. All applications start with Development tier. You have to apply separately for Standard tier.

- For Advertising API, Development tier is designed to build end-to-end workflows and supports read-only access for unlimited ad accounts and edit capabilities for up to five (5) Ad Accounts. Standard tier is designed to support campaign management solutions for multiple ad accounts.
- For Community Management API, Development tier is designed to build and test integrations with API call restrictions; you're expected to complete your integration and testing within twelve months after you received API access. Standard tier is designed for live production with no restrictions.

#### Permissions

Our platform uses [permission scopes](increasing-access#what-permissions-are-available) which provide transparent access control for our members and their data. Your application must have the appropriate permissions before it can access data.​ Make sure you have the right permissions for your application through the developer portal.

#### Roles

Know [which roles can manage](getting-started#company-page-roles) a LinkedIn Page and Ad Account.

#### Test Artifacts

You may create LinkedIn test profiles to test your Application, provided that they don't interact with real Members or company or other organization pages on LinkedIn.

You may create up to five test LinkedIn Member profiles for purposes of testing your Application only. You must create the profiles manually and not via automated means, such as scripts. Test profiles must: (a) generally appear to be standard LinkedIn Member profiles; (b) not interact with non-test profiles (for example, you may only share Content with other test profiles, you can't use test profiles to comment on posts, and you can't connect test profiles with non-test profiles, such as your own personal LinkedIn profile); (c) not use a stock photo or any photo that's not your own; and (d) not override our API call limits. You must clearly identify the profiles as test profiles using your company’s name (if applicable) in the headline “Test Profile at [insert real company name]”. You may not: (1) use a test profile to manage your Application; (2) create any profile positions at real companies (besides your own) for the test profiles; or (3) create any test companies. Refer [API Terms of use](https://www.linkedin.com/legal/l/api-terms-of-use) for more information. Also refer to [Page Terms](https://www.linkedin.com/legal/l/linkedin-pages-terms) for more information on LinkedIn Page terms.

Related help center articles as follows.

- [Account or Content Restricted or Removed](https://www.linkedin.com/help/linkedin/answer/82934)
- [Reactivate Your LinkedIn Page or Showcase Page](https://www.linkedin.com/help/linkedin/answer/a567546)

### Know the platform

#### Error codes

LinkedIn provides standard [HTTP Status Codes](../shared/api-guide/concepts/error-handling?context=linkedin/marketing/context) and clear and concise messages to help you easily troubleshoot and provide a better customer experience. ​

#### Policies

Ensure that you adhere to the [Data Storage Requirements.](data-storage-requirements) and [MDP terms.](https://business.linkedin.com/marketing-solutions/marketing-partners/become-a-partner/marketing-developer-program/terms-and-conditions) Make sure to review our [Breaking Change Policy.](../shared/breaking-change-policy)

#### Get an Access Token

Generate an access token to make API calls on behalf of authenticated members — either using the [Token Generator tool](../shared/authentication/developer-portal-tools) on the Developer Portal, or [Postman](authentication/lms-generate-an-access-token?context=linkedin/marketing/context). Use [refresh tokens](../shared/authentication/programmatic-refresh-tokens) to get new access tokens without interrupting your customers.

#### Know how versioning works at LinkedIn

Starting June 2022, LinkedIn Marketing APIs will be [versioned](https://www.youtube.com/watch?v=N4i1A_r4HIc) and released under the base path: `https://api.linkedin.com/rest/`. Each version will be supported for 12 months. When [making API calls](versioning) make sure to specify the version you want and include the request header with key “Linkedin-Version” and date (YYYYMM).

### Support Resources

- Reach Developer Support through [Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi).
- [API product endpoint catalog](https://www.linkedin.com/developers/news/featured-updates/introducing-the-api-product-endpoint-catalog)
- [Test Ad Accounts](integrations/ads/account-structure/create-and-manage-accounts#working-with-test-ad-accounts)
- [API Status and Incidents](https://linkedin.statuspage.io/) page
- [Usage Insights](https://www.linkedin.com/developers/news/featured-updates/introducing-app-insights) on your app.
- [Token generator tool](https://www.linkedin.com/developers/tools/oauth)
- [Token inspector](https://www.linkedin.com/developers/tools/oauth)
- [Sample application](sample-apps-lms)

### Stay Informed

These resources will keep you up to date on the latest releases, changes to the platform, and other relevant news.

- Monthly Newsletter
- [Developer Blog](https://www.linkedin.com/content/developers/news)
- [Recent Changes](integrations/recent-changes#recent-marketing-api-changes) and [Migration](integrations/migrations) page

Tip

The *Monthly Newsletter Email* is sent to your primary email associated with your LinkedIn profile. To ensure your colleagues ​ receive the monthly email, make sure to add them as a team member under [My Apps](https://www.linkedin.com/developers/apps) in the Developer Portal.