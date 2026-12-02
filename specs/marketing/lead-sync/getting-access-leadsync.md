# Getting Access to Lead Sync - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Lead Sync API makes it easy for your customers to automatically collect and sync leads to your platform – saving them time and enabling their sales teams to act on them in real-time. The new API provides access to leads for all marketing use cases, including ads and events as well as the capability to map custom field names to your CRM.

## Supported Use Cases

- **Lead Sync**: Sync leads directly to a destination such as a marketing automation platform, CRM, or CDP
- **Reporting**: Connect leads with sales data to understand if a lead translated to a purchase
- **Notification**: Create real-time notifications to inform sales of new leads for immediate follow-up.

You have access to the following permissions:

- [Lead Sync](leadsync): APIs to retrieve lead gen forms and form response (lead) data. Permission required is `r_marketing_leadgen_automation`.
- [Events](../../compliance/integrations/compliance-events/resource-references/events): The APIs that retrieve your organization's events. Permission required is `r_events`.
- [Page Access](../community-management/organizations/organization-access-control-by-role): APIs to find organizations and organizations' administrators and access control details by roles. Permission required is `r_organization_admin`. This permission is only available from Linkedin-Version: 202210 or later.
- [Account Structure](../integrations/ads/account-structure/create-and-manage-accounts): APIs to retrieve information across sponsored accounts, campaign groups, campaigns, and creatives. Permission required is `r_ads`.
- [Lite profile information](../../shared/integrations/people/profile-api): APIs to retrieve the name and photo of the authenticated user. Permission required is `r_liteprofile`.

If you want to create and manage LinkedIn Lead Gen Forms, you should request access to the [Advertising API](../increasing-access) and use the [lead syncing](leadsync) endpoints available within the `rw_ads` permission to create a Lead Gen Form.

## Applying for Lead Sync API Access

### Prerequisites

- Read the [LinkedIn Marketing API Terms](https://www.linkedin.com/legal/l/marketing-api-terms) and [developer documentation](leadsync).
- Ensure your use case matches one of the Supported Use Cases.
- Be prepared to share your business email address and your organization’s legal name, registered address, website. Your business email address will have to be verified. If you don’t receive the verification email, be sure to check your email's spam folder, junk folder, social tab, and promotional tab. Personal email addresses won't pass the review process.
- [Company Page Verification](https://www.linkedin.com/help/linkedin/answer/a548360/associate-an-app-with-a-linkedin-page) is required for a developer application applying for access to API. Ensure that you're not using a fake or test company page.
- Ensure that a super admin of the LinkedIn Page associated with your organization has [verified](https://www.linkedin.com/help/linkedin/answer/a1665329) your developer application.
- Ensure that your application doesn't include any portion of the LinkedIn or Microsoft names or logos (e.g. Linked or In).
- Ensure that you have filled out all required fields in the access request form accurately and completely.

Important

Any failure to meet the above prerequisites will result in your access request being rejected.

## Apply for Access

1. Login to [Developer Portal](https://developer.linkedin.com/) with your LinkedIn account.
2. Choose your developer app from **[My Apps](https://www.linkedin.com/developers/apps)**.

Note

If you or your organization doesn't have an existing developer app, create a [new developer application](https://www.linkedin.com/developers/apps/new). 3. Navigate to the **Products** tab under your App name. 4. From the list of **Additional available products**, search for the **Lead Sync API** product and select **Request Access**. 5. Submit the form for LinkedIn to review your application.

## Review Process

Once you have submitted the access request form, it will be reviewed by LinkedIn for the following:

- Verified business email address.
- Verified organization
- Verified organization website and domain address
- Application [verified](https://www.linkedin.com/help/linkedin/answer/a548360/associate-an-app-with-a-linkedin-page?lang=en-us&amp;intendedLocale=en) by LinkedIn Page associated with same organization.
- Approved use case
- Compliance with our terms, restrictions, and security, privacy, and trust requirements.