# Increasing Access - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

This page provides details on the available permissions, guidance on upgrading your access level, and instructions for requesting access to APIs and permissions.

Tip

**Not sure where to start?** The **Advertising API**, **Community Management API**, **Events Management API**, **Lead Sync API**, **Conversions API**, and **Matched Audiences API** are open to all approved developers — apply through the standard process. Access to **Audience Insights** and **Media Planning** APIs is restricted to developers who meet additional qualification criteria evaluated by LinkedIn. The **Company Intelligence API** is not currently accepting new applications.

## What permissions are available?

The following table lists each LinkedIn Marketing API product, who can access it, how to request access, and the OAuth permissions granted upon approval. General Availability (GA) programs are open to all approved developers; restricted programs require meeting additional criteria evaluated by LinkedIn.

| API Product | Availability | How to Request | Permission |
| --- | --- | --- | --- |
| Advertising API | Available to all developers approved for Advertising API access. | [Apply](quick-start#step-1-apply-for-api-access) to Advertising API. | - `r_1st_connections_size`<br>- `r_ads_reporting`<br>- `r_basicprofile`<br>- `r_organization_admin`<br>- `r_organization_social`<br>- `r_ads`<br>- `rw_ads`<br>- `rw_organization_admin`<br>- `w_member_social`<br>- `w_organization_social`<br>- `r_member_boost`<br>- `rw_member_boost`<br>- `r_organization_boost`<br>- `rw_organization_boost` |
| Matched Audiences API | Available to all developers approved for Matched Audiences Access. | [Apply](matched-audiences/getting-access-matched-audiences) to Matched Audiences API. | - `rw_dmp_segments` |
| Audience Insights API | Available to qualified developers who meet additional criteria for access. | Submit the [application survey](https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbR5fbjjE-clZOgMCGtRk-dO5UMDlUN1k3RVpNTTdIT1RENElOWDVEOFNZVi4u&amp;route=shorturl). | Developer application is assigned the Audience Insights permission. Additional member permission is not required. |
| Media Planning API | Available to qualified developers who meet additional criteria for access. | Submit the [application survey](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR2nKQuSJfwlGv739TlchjNVUOFRKRTZNQkFMNkVLV1hHWDY2VUs4SExRMS4u). | Developer application is assigned the Media Planning permission. Additional member permission is not required unless you need to save and retrieve created media plans.<br>- `rw_media_plans` |
| Lead Sync API | Available to all developers approved for Lead Sync API access. | [Apply](lead-sync/getting-access-leadsync) to Lead Sync API. | - `r_marketing_leadgen_automation`<br>- `r_ads`<br>- `r_events`<br>- `r_liteprofile`<br>- `r_organization_admin` |
| Conversions API | Available to all developers approved for Conversions API access. | [Apply](conversions/getting-access-conversions) to Conversions API. | - `rw_conversions`<br>- `r_ads`<br>- `r_liteprofile` |
| Community Management API | Available to all developers approved for Community Management API access. | [Apply](quick-start#step-1-apply-for-api-access) for Community Management API. | - `r_1st_connections_size`<br>- `r_basicprofile`<br>- `r_organization_followers`<br>- `r_organization_social`<br>- `r_organization_social_feed`<br>- `rw_organization_admin`<br>- `w_member_social`<br>- `w_member_social_feed`<br>- `w_organization_social`<br>- `w_organization_social_feed`<br>- `r_member_profileAnalytics`<br>- `r_member_postAnalytics` |
| Events Management API | Available to all developers as a self-serve API product on request. | [Apply](quick-start#step-1-apply-for-api-access) to Events Management API. | - `r_events`<br>- `rw_events` |
| Company Intelligence API | Private API available only to previously approved developers. Not currently accepting new applications. | We are not currently accepting new applications for the Company Intelligence API. | Developer application is assigned the Company Intelligence API permission. The authenticated member must have consented to the `r_ads_reporting` permission of the Advertising API product for your developer app. If the member has already consented through an existing integration (e.g., Ad Analytics API), you can use their existing member access token and do not need to require re-authentication. |

In addition to these permissions, members must have the appropriate roles as defined in [Company Page Roles](getting-started#company-page-roles) and [Ad Account Roles](getting-started#ad-account-roles) to act on or read data from a given Company Page or Ad Account. See [How Do I Know What Roles a Member Has](getting-started#how-do-i-know-what-roles-a-member-has) to determine which roles an authenticated member has through the API.

Note

- Access to Advertising API is a mandatory requirement for applying to Matched Audiences API, Audience Insights API and Media Planning API.
- Audience Insights API does not require any additional member permission to be passed in `OAuth2` scope for member consent.
- For restricted APIs, LinkedIn evaluates applications based on partnership fit and access criteria. Restricted APIs are evaluated on a case-by-case basis with no fixed timeline — contact [Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi) for status updates.
- Refer to the list in the API Products and Permissions table.

## How to Upgrade your Access Tier

The Advertising API and Community Management API each have two access tiers with different access criteria. All applications start with Development tier. You must apply separately to upgrade to the Standard tier.

- Advertising API: Development tier is designed to build end-to-end workflows and supports read-only access for unlimited ad accounts and edit capabilities for up to five (5) Ad Accounts. Standard tier is designed to support campaign management solutions including edit capabilities for unlimited ad accounts.
- Community Management API: Development tier is designed to build and test integrations with API call restrictions. You must complete your integration and testing within twelve months of receiving the API access. Standard tier is designed for live production with no restrictions.

| API | Access Tier | Description | API Access Granted | Request Process |
| --- | --- | --- | --- | --- |
| Advertising | Development | Build end-to-end workflows | - Read: No limits on reading data related to Ad Accounts you administer<br>- Create : Access to create 1 test Ad Account through the API. All real Ad Accounts must be created through the Campaign Manager tool in this tier.<br>- Edit: Make updates related to up to 5 ad accounts that you administer. | Apply for access to [Advertising API](integrations/ads/getting-started) |
| Advertising | Standard | Support campaign management for multiple ad accounts | - Read : No limits on reading data for Ad Accounts you administer<br>- Create : Create unlimited Ad Accounts<br>- Edit : Make unlimited updates to Ad Accounts that you administer | The Standard API Access must be requested via a support ticket to be submitted on the [Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi). |
| Community Management | Development | This is the default tier provisioned. Developers are expected to build core business use cases, using the provided permissions and APIs, within twelve (12) months of the provisioning. | All APIs: <br>- **500** API calls for an app for **24** hrs<br>- **100** API calls per member of an App for **24** hrs<br><br>All APIs with BATCH\_GET: <br>- No API calls allowed<br><br>Webhook for Social Actions:<br>- Push notifications disabled | Apply for access to [Community Management API](community-management-app-review) Development tier |
| Community Management | Standard | This is the full-featured capability of the program | No restrictions | Apply for [Standard tier](community-management-app-review) |

Important

LinkedIn reserves the right to review applications and select partners at its discretion and a partner might not be upgraded even if they meet these minimum requirements.

## API Products and Permissions

The following table lists all OAuth permission scopes available across LinkedIn Marketing API products. All permissions listed are **Member Permissions (3-legged OAuth)**, meaning they require an authenticated LinkedIn member to grant consent — your application requests these scopes during the OAuth authorization flow. For details on implementing OAuth, see [Authorization Code Flow](../shared/authentication/authorization-code-flow). Once your API access is approved, the corresponding permissions are automatically granted to your application.

| Permission | Description | Type | API Products Accessible |
| --- | --- | --- | --- |
| `r_1st_connections_size` | Retrieve the number of 1st-degree connections within your network. | Member Permission (3-legged). | Advertising API, Community Management API. |
| `r_ads` | Retrieve your advertising accounts. | Member Permission (3-legged). | Advertising API, Lead Sync API, Conversions API. |
| `r_ads_reporting` | Retrieve reporting for your advertising accounts. | Member Permission (3-legged). | Advertising API. |
| `r_basicprofile` | Use your basic profile including your name, photo, headline, and public profile URL. | Member Permission (3-legged). | Advertising API, Community Management API. |
| `r_organization_followers` | Use follower data to enable your organization to mention them in posts. | Member Permission (3-legged). | Community Management API. |
| `r_organization_admin` | Retrieve your organization pages and reporting data, including follower, visitor, and content analytics. | Member Permission (3-legged). | Advertising API, Lead Sync API. |
| `r_organization_social` | Retrieve your organization posts, including any comments, likes, and other engagement data with AUTHOR injection. | Member Permission (3-legged). | Advertising API, Community Management API. |
| `r_organization_social_feed` | Read social actions for organizations that you are an administrator of to focus on Community Management partners. | Member Permission (3-legged). | Community Management API. |
| `rw_ads` | Manage and read an authenticated member's ad accounts. Restricted to ad accounts where the authenticated member has one of the following roles: `ACCOUNT_BILLING_ADMIN`, `ACCOUNT_MANAGER`, `CAMPAIGN_MANAGER`, `CREATIVE_MANAGER`. | Member Permission (3-legged). | Advertising API. |
| `rw_organization_admin` | Manage organizations pages and retrieve reporting data. Restricted to organizations in which the authenticated member has the following role: `ADMINISTRATOR`. | Member Permission (3-legged). | Community Management API, Advertising API. |
| `w_member_social` | Post, comment, and like posts on your behalf. | Member Permission (3-legged). | Advertising API, Community Management API. |
| `w_member_social_feed` | Create, modify, and delete comments and reactions on posts on your behalf. | Member Permission (3-legged). | Community Management API. |
| `w_organization_social` | Post, comment, and like posts on your organization's behalf. | Member Permission (3-legged). | Advertising API, Community Management API. |
| `w_organization_social_feed` | Manage social actions for organizations that you are an administrator of. | Member Permission (3-legged). | Community Management API. |
| `r_events` | Retrieve your organization's events. | Member Permission (3-legged). | Lead Sync API, Events Management API. |
| `rw_events` | Manage your organization's events. | Member Permission (3-legged). | Events Management API. |
| `r_liteprofile` | Use your name and photo. | Member Permission (3-legged). | Lead Sync API, Conversions API. |
| `r_marketing_leadgen_automation` | Access your lead generation forms and retrieve leads (including event leads, ad leads, and organization page leads). | Member Permission (3-legged). | Lead Sync API. |
| `rw_dmp_segments` | Create and manage your matched audiences. | Member Permission (3-legged). | Matched Audiences API. |
| `rw_conversions` | Upload your conversion data to LinkedIn and manage your conversion tracking data. | Member Permission (3-legged). | Conversions API. |
| `rw_media_plans` | Manage media plans for your advertising accounts. | Member Permission (3-legged). | Media Planning API. |
| `r_member_boost` | Retrieve boost status and analytics for the authenticated member's posts. | Member Permission (3-legged). | Advertising API. |
| `rw_member_boost` | Initialize, preview, and create boosts for the authenticated member's posts, including retrieving boost status and analytics. | Member Permission (3-legged). | Advertising API. |
| `r_organization_boost` | Retrieve boost status and analytics for posts in the specified sponsoring organization's context. | Member Permission (3-legged). | Advertising API. |
| `rw_organization_boost` | Initialize, preview, and create boosts for a sponsoring organization's posts, including retrieving boost status and analytics. | Member Permission (3-legged). | Advertising API. |
| `r_member_postAnalytics` | Retrieve analytics for your posts, including impressions, reactions, comments, and shares. | Member Permission (3-legged). | Community Management API. |
| `r_member_profileAnalytics` | Retrieve your profile analytics, including number of profile viewers, followers, and search appearances. | Member Permission (3-legged). | Community Management API. |

Note

The `r_member_boost`, `rw_member_boost`, `r_organization_boost`, and `rw_organization_boost` permissions are available from API version 202610 onwards.