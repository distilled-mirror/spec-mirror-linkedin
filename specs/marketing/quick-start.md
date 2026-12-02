# Quick Start - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Use this quick start guide to begin working with the LinkedIn APIs. Refer to the following steps to get started:

1. Apply for API access.
2. Get started with the Advertising API.
3. Get started with the Community Management.
4. Get started with the Lead Sync API.
5. Get started with the Conversions API.
6. Get started with the Events Management API.
7. Get started with the Matched Audiences API.
8. Learn about the tools to manage your app.

## Step 1: Apply for API Access

1. Create a [LinkedIn Page](https://www.linkedin.com/help/linkedin/answer/a543852).
2. Create a [developer application](https://www.linkedin.com/developers/apps/new) in the Developer Portal.
3. Review our [API and data restrictions](restricted-use-cases) to ensure your use case is supported and your application is not rejected due to a restricted use case.
4. [Apply](increasing-access#increasing-access) to the desired API under the *Products* tab of your app. ![apply](../media/apply-program.png)
5. Complete the access form.

    - Learn more about the application process for the [Community Management API](community-management-app-review).
    - Learn more about the application process for the [Lead Sync API](lead-sync/getting-access-leadsync).
    - Learn more about the application process for the [Conversions API](conversions/getting-access-conversions).
    - Learn more about the application process for the [Matched Audiences API](matched-audiences/getting-access-matched-audiences).

## Step 2: Get Started with the Advertising API

1. Generate an access token to make authenticated API calls for testing, either by using the [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal or the [LinkedIn Marketing Solutions Workspace](authentication/lms-generate-an-access-token) on the Postman Network.
2. Ensure you have the right permission based on your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm you have access to the required permissions in the Developer Portal under the Auth tab for your app.
3. Validate the ad accounts a user can access. The `/adAccountUsers` endpoint provides methods to determine which members have access to specific ad accounts. Refer to the following links for specific examples.

    - [Find ad account users by ad accounts](integrations/ads/account-structure/create-and-manage-account-users#find-ad-account-users-by-accounts)
    - [Find ad accounts by Authenticated User](integrations/ads/account-structure/create-and-manage-account-users#find-ad-accounts-by-authenticated-user)
    - [Get ad account user](integrations/ads/account-structure/create-and-manage-account-users#get-ad-account-user)

    Additionally, `/adAccountUsers` can be used to grant, update, or revoke access to an ad account. This action must be performed using the token of a member who has either an `ACCOUNT_BILLING_ADMIN` or `ACCOUNT_MANAGER` role.

    - [Grant Access](integrations/ads/account-structure/create-and-manage-account-users#create-ad-account-user)
    - [Update Access](integrations/ads/account-structure/create-and-manage-account-users#update-existing-ad-account-user)
    - [Revoke Access](integrations/ads/account-structure/create-and-manage-account-users#delete-an-ad-account-user)

    To map the ad account ID(s) to your developer application in the Development tier, refer to the following steps:

    1. From the [Campaign Manager](https://www.linkedin.com/campaignmanager/accounts) tool, copy the nine-digit Ad **Account ID**.
    2. Open the [Developer Portal](https://www.linkedin.com/developers/apps) and select your application.
    3. From the **Products** tab, click **View Ad Accounts**. ![view ad](../media/view-ad.png)
    4. Choose **Add Ad Account**, enter the Ad Account ID, and save the changes.
    5. Review the [Tips to Get Started](tips-to-get-started).
    6. Check out the Advertising [Use Case Guide](usecases/ad-tech/) to build your solution.
    7. After you build and test your application, apply for Standard tier access. To upgrade to [Advertising API Standard tier](increasing-access#how-to-upgrade-your-access-tier), submit a tier upgrade request with a video demonstrating how your platform creates, edits, or optimizes LinkedIn campaigns.

## Step 3: Get Started with the Community Management API

If you have an existing integration and need to migrate to the new API, check out the [migration guide](community-management/community-management-api-migration-guide). If you are new to LinkedIn Marketing APIs, refer to the following steps:

1. Generate an access token to make authenticated API calls for testing either through [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal or the [LinkedIn Marketing Solutions Workspace](authentication/lms-generate-an-access-token) on the Postman Network.
2. Ensure you have the right permission based on your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm access in the Developer Portal under the Auth tab for your app.
3. Validate all LinkedIn Pages a user can access. The `/organizationAcls` endpoint has the following methods to determine which members have access to each company Page. Refer to the following links for specific examples:

    - [Find an Organization's Members](community-management/organizations/organization-access-control-by-role#organization-access-control)
    - [Find a Member's Organizations](community-management/organizations/organization-access-control-by-role#find-a-members-organization-access-control-information)

Note

Access to a Company Page cannot be granted or updated through the API. Please use the UI tool to grant, update, or remove access.

1. Review the [Tips to Get Started](tips-to-get-started).
2. Check out the [Community Management Use Case Guides](usecases/page-management/organic-posts-usecase) to build your solution.
3. Once you have built and tested your application, apply for Standard tier access.

To upgrade to [Community Management Standard tier](increasing-access#how-to-upgrade-your-access-tier), you need to complete a Standard tier access form, submit a screen recording of your app, and share test credentials for your app. Learn more on the [Community Management App Review page](community-management-app-review).

## Step 4: Get Started with the Lead Sync API

If you have an existing integration and need to migrate to the new API, check out the migration guide. If you are new to LinkedIn Marketing APIs, refer to the following steps:

1. Generate an access token to make authenticated API calls for testing either through [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal or the [LinkedIn Marketing Solutions Workspace](authentication/lms-generate-an-access-token) on the Postman Network.
2. Ensure you have the right permission(s) based on your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm you have access to the right permissions in the Developer Portal under the Auth tab for your app.
3. Validate the member’s role on the ad account and company page.

    - Refer [Account Access Controls](integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions) for information on how to retrieve a member's ad account roles.
    - Refer [Organization Access Control](community-management/organizations/organization-access-control-by-role#organization-roles) for information on how to retrieve a member's company page/organization roles.
4. Review the [Tips to Get Started](tips-to-get-started).
5. Once you have built and tested your application, review the Integration Requirements to become a formally certified partner.

## Step 5: Get Started with the Conversions API

1. Generate an access token to make authenticated API calls either through [Direct API access in Campaign Manager](conversions/getting-access-conversions#direct-api-access-for-advertisers-through-campaign-manager) for advertisers or for testing through [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal or the [LinkedIn Marketing Solutions Workspace](authentication/lms-generate-an-access-token) on the Postman Network.
2. Ensure you have the right permission(s) for your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm you have access to the required permissions in the Developer Portal under the Auth tab for your app.
3. Validate if the member has the right role on the ad account. Refer [Account Access Controls](integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions) for information on how to retrieve a member's ad account roles.
4. Review the [Tips to Get Started](tips-to-get-started).

## Step 6: Get Started with the Event Management API

Event promotion, whether paid or organic, requires using these APIs together with the Advertising APIs or Community Management APIs.

1. Generate an access token to make authenticated API calls for testing through [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal.
2. Ensure you have the right permission(s) based on your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm you have access to the right permissions in the Developer Portal under the Auth tab for your app.
3. Validate whether the member has the right role in the organization. Refer [Account Access Controls](integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions) for information on how to retrieve a member's company page/organization roles.
4. Review the [Tips to Get Started](tips-to-get-started).

Note

Check out the [Event Management API](event-management/event-management-overview) overview page to understand the use cases and start building your solution.

## Step 7: Get Started with the Matched Audiences API

1. Generate an access token to make authenticated API calls for testing either through [Token Generator tool](../shared/authentication/developer-portal-tools) available on the Developer Portal or the [LinkedIn Marketing Solutions Workspace](authentication/lms-generate-an-access-token) on the Postman Network.
2. Ensure you have the right permission(s) for your use case. Review the [permissions available](increasing-access#what-permissions-are-available) and confirm you have access to the required permissions in the Developer Portal under the Auth tab for your app.
3. Validate if the member has the right role on the ad account. Refer [Account Access Controls](integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions) for information on how to retrieve a member's ad account roles.
4. Review the [Tips to Get Started](tips-to-get-started).

## Step 8: Tools to Manage Your App on the Developer Portal

- [Token generator](../shared/authentication/developer-portal-tools): Generate a new token for testing using the Developer Portal.
- [Token inspector](https://www.linkedin.com/developers/tools/oauth/token-inspector): Check the Time to Live (TTL) and status (active/expired) for all tokens.
- [API endpoint catalog](https://www.linkedin.com/developers/news/featured-updates/introducing-the-api-product-endpoint-catalog): Get a holistic view of the endpoints and permissions your application has access to.
- [App analytics](https://www.linkedin.com/developers/news/featured-updates/introducing-app-insights): Assess app performance to understand product health, diagnose issues, and stay informed on usage trends in order to better serve your users.
- [Webhooks](../shared/api-guide/webhook-validation): Register your webhook to receive real-time HTTP notifications for subscribed events.
- [Add team members](https://linkedin.com/developers/apps): Enable your team to manage your app and receive the API newsletter.