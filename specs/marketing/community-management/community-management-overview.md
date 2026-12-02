# Community Management - Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Community Management API enables developers to manage LinkedIn company pages for clients and access account details (admins, roles, followers) and analytics, including comments, reactions, and page activity. For more information, refer to [Apply for API Access](../quick-start#step-1-apply-for-api-access).

## Approved Use Cases

### [Page Management](organizations)

- Use Organizations and Brand APIs to create, update, and delete organization or brand information.
- Create and manage company posts, comments, and reactions while monitoring member engagement.
- Use organization access APIs to find admin roles for members and all admins for organizations. [Organization lookup APIs](organizations/organization-lookup-api) help find organizations, brands, or schools using vanity names or primary organization types.

### Page Analytics

Track post analytics and company page performance with:

- **[Follower Statistics](organizations/follower-statistics)**: Retrieve lifetime and time-bound follower statistics for organizations.
- **[Page Statistics](organizations/page-statistics)**: Retrieve lifetime and time-bound view and click statistics for organization or brand pages.
- **[Share Statistics](organizations/share-statistics)**: Retrieve lifetime and time-bound share statistics with aggregate data across selected date ranges.
- **[Social Metadata](shares/social-metadata-api)**: Access social actions (reactions, comments) on shares and posts, both organic and sponsored. Provides reactions content type functionality, expanding beyond likes and replacing the existing socialActions endpoint.
- **[Video Analytics](shares/video-analytics-api)**: Gather analytics about a video entity. The API provides the following metrics:
    - Watch time
    - Video views
    - Video viewers

### Member Analytics

Track post analytics and member performance with:

- **[Follower Statistics](members/follower-statistics)**: Retrieve lifetime and time-bound statistics on followers for a member.
- **[Post Statistics](members/post-statistics)**: Retrieve lifetime and time-bound post statistics for specific posts or members.
- **[Video Analytics](members/video-statistics)**: Gather analytics about a video entity owned by a member, including:
    - Watch time
    - Video views
    - Video viewers

### Profile Management

Create and manage [posts](shares/posts-api), [comments](shares/comments-api), and [reactions](shares/reactions-api) while monitoring engagement on behalf of individual profiles.

### Employee Advocacy

Enable brands to leverage employee networks for content resharing and amplification via employee profiles. Features include:

- **[Organization Social Actions Notifications](organizations/organization-social-action-notifications)**: Notify members about LinkedIn Company Page activity.
- **[People Typeahead](shares/posts-atmention-search-api)**: Discover members for @mentions in organization posts and enable page admins to search followers by keyword or vanity URL.

## Program Tiers

The Community Management program includes:

- **Development Tier**: Initial approval with limited API call volume.
- **Standard Tier**: Full access requiring upgrade from Development Tier.

When applying for Standard Tier, provide a screencast video demonstrating each use case specified in your access request form, matching the use cases described in the Standard Tier access request form.

## Apply for Access

| API Product | Availability | How to Request |
| --- | --- | --- |
| Community Management API | Vetted Product with development and standard tiers. | Use the increasing access link to [apply](../quick-start#step-1-apply-for-api-access). |

Note

Applications must be authorized and authenticated before accessing LinkedIn data or member information. For more information, refer to [authentication documentation](../../shared/authentication/authentication).

## Postman Collection

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/collection/17563548-ac814861-61ba-4313-9bb4-1c298b12e4ad)

## Versioning

LinkedIn's Marketing API Program uses versioning to allow API partners to release changes over time. For more information, refer to [versioning documentation](../versioning).

## Frequently Asked Questions

**1. How do I gain access to the Community Management API if I already have Advertising API access?**

Follow these steps to provision `Community Management` API for your current developer application:

1. Create a new developer application with the same company page as your Advertising API.
2. Apply for `Community Management` API Development [Tier access](../community-management-app-review#development-tier-access).
3. Upon approval, complete the Standard Tier access request form and submit a screen recording of your developer application for Standard Tier upgrade.
4. Once approved, request `Community Management` API Standard Tier access on your existing [Advertising API](../integrations/ads/ads-overview) developer application. Enter your new developer application's client ID in the access form to skip most questions.

**2. What do I do with my newly created developer application after my existing Ads API application has Community Management API access?**

The newly created developer application was used for verification purposes only and can be discarded.

**3. What are the updated API rate limits for Community Management API Development Tier?**

Default API rate limits for Community Management API Development Tier have been increased:

- **Per App**: Increased from 100 to **500** requests.
- **Per Member**: Increased from 10 to **100** requests.

**4. Why is the Community Management API access request option grayed out in `developer.linkedin.com/developers`?**

Only request Community Management API Development [Tier access](../community-management-app-review#development-tier-access) with new developer applications that don't have access to other API products.

**5. Can the Community Management API product be added to an existing app?**

Yes, follow the steps in FAQ #1.

**6. How do I get access to the Member Post Management program?**

`r_member_social` is a **closed** permission. We're not accepting access requests at this time due to resource constraints.

## Integration Requirements

If you are an API partner integrating with the Community Management API, please review the [Integration Requirements](integration-requirements-community-management) to understand the capabilities you need to build and demonstrate during the Technical Sign Off process.

## Stay Informed and Get Support

These resources help you stay current with new features, migrations, and deprecations:

- **[Recent Changes](../integrations/recent-changes)** - Latest API releases.
- **[Developer Portal](https://developer.linkedin.com/product-catalog/marketing)** - API product information.
- **[Migrations](../integrations/migrations)** - Breaking changes and updates.
- **[Developer Support](https://www.linkedin.com/help/linkedin/ask/dsapi)** - Submit support tickets.