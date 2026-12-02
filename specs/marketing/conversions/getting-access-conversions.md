# Getting Access to Conversions API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

## API Endpoints and Permissions

You have access to the following permissions under the **Conversions API** product bundle:

- [Conversions](../integrations/ads-reporting/conversions-api): APIs to create/retrieve conversion rules, stream conversion events, associate campaigns to conversions. Permission required is `rw_conversions`.
- [Account Structure](../integrations/ads/account-structure/create-and-manage-accounts): APIs to retrieve information across sponsored accounts, campaign groups, campaigns, and creatives. Permission required is `r_ads`.
- [Lite profile information](../../shared/integrations/people/profile-api): APIs to retrieve the name and photo of the authenticated user. Permission required is `r_liteprofile`.

## Direct API access for Advertisers (through Campaign Manager)

Advertisers who want to send their conversion data directly to LinkedIn, without integrating through supported partner platforms, can generate access tokens for authentication from their Campaign Manager ad account. They don't need to create a developer application or apply for the Conversions API through the developer portal. The generated access tokens don't expire. [Learn more](https://www.linkedin.com/help/lms/answer/a1711116).

Instructions for advertisers on generating access tokens directly in Campaign Manager for authentication:

- In the left menu of your Campaign Manager ad account, click **Data** then select **Signals Manager**.
- Click **Direct API**, then click **Generate access token**.
- Sign in to your LinkedIn account and follow the instructions.
- Once your access token is displayed, click anywhere on the token to copy it. Then paste and store it securely in your system, close when done.

Note

Campaign Manager doesn't store previously generated access tokens, so ensure you copy and store your token in a secure place.

## API access for Partners (through Developer Portal)

### Prerequisites

- You have read the [LinkedIn Marketing API Terms](https://www.linkedin.com/legal/l/marketing-api-terms) and [API specs](../integrations/ads-reporting/conversions-api).
- You have one of the following use cases:
    - Utilize Conversions API and Insight Tag together to measure and optimize campaign performance.
    - To track and measure both online and offline events across customer journey.
    - Connect data to LinkedIn in a way that doesn’t require cookie-based tracking.
    - Compliance requirements that prevent installing Insight Tag on advertiser's website.
    - To provide alternative mechanism to track conversion events for LinkedIn ads.
- Be prepared to share your business email address and your organization’s legal name, registered address, website. Your business email address will have to be verified. If you don’t receive the verification email, be sure to check your email's spam folder, junk folder, social tab, and promotional tab. Personal email addresses won't pass the review process.
- [Company Page Verification](https://www.linkedin.com/help/linkedin/answer/a548360/associate-an-app-with-a-linkedin-page) is required for a developer application applying for access to Conversions API. Ensure that you're not using a fake or test company page.
- Ensure that a super admin of the LinkedIn Page associated with your organization has [verified](https://www.linkedin.com/help/linkedin/answer/a1665329) your developer application.
- Ensure that your application doesn't include any portion of the LinkedIn or Microsoft names or logos (e.g. Linked or In).
- Ensure that you have filled out all required fields in the access request form accurately and completely.

Important

Any failure to meet the above prerequisites will result in your access request being rejected.

### Apply for Access

1. Login to [Developer Portal](https://developer.linkedin.com/) with your LinkedIn account.
2. Choose your developer app from **[My Apps](https://www.linkedin.com/developers/apps)**. 
    Note

    If you or your organization doesn't have an existing developer app, create a [new developer application](https://www.linkedin.com/developers/apps/new).
3. Navigate to the **Products** tab under your App name.
4. From the list of **Additional available products**, search for the **Conversions API** product and select **Request Access**.
5. Submit the form for LinkedIn to review your application.

### Review Process

Once you have submitted the access request form, it will be reviewed by LinkedIn for the following:

- Verified business email address.
- Verified organization
- Verified organization website and domain address
- Application [verified](https://www.linkedin.com/help/linkedin/answer/a548360/associate-an-app-with-a-linkedin-page?lang=en-us&amp;intendedLocale=en) by LinkedIn Page associated with same organization.
- Approved use case
- Compliance with our terms, restrictions, and security, privacy, and trust requirements.

### Next Steps

If your application is approved, you'll be notified over email about your access to the Conversions API and your developer application will be provisioned with the required permission.

If your application is denied due to identity vetting failure, for example, when we were unable to verify that your organization is a legally registered active entity, you'll see an option to appeal for it from your developer portal application products, when you click on the **Access denied** link next to Conversions API product. Please reach out via a [Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi) ticket.

If your application is rejected, for example, when your access request form provided insufficient details to approve your request, review the Prerequisites and Review Process to ensure your application is in compliance, and if you don't see any option to appeal for it, then you may create a new developer application, and submit a new access request form. Please see the [Developer application review status definitions](https://www.linkedin.com/help/linkedin/answer/a1449586) for details about each status and rejection message.

Please note that even if LinkedIn approves your integration, you're solely responsible for ensuring that your integration (including all use, disclosure, and storage of LinkedIn data) is, at all times, in compliance with: (a) the [LinkedIn Marketing API Terms](https://www.linkedin.com/legal/l/marketing-api-terms) and the LinkedIn developer documentation; and (b) all other requirements or restrictions that LinkedIn separately communicates to you (e.g. during or after the review process). LinkedIn retains the right to monitor your application and suspend or discontinue access to the Conversions API for any non-compliance with the [LinkedIn Marketing API Terms](https://www.linkedin.com/legal/l/marketing-api-terms), even if your application was previously approved by LinkedIn.

If you have additional questions or concerns, please reach out via a [Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi) ticket.