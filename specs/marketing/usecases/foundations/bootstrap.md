# User Access for Campaign Management - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

For all LMS integrations, it's important to have the ability to determine a user’s access level in all the Sponsored Account that they're a part of. 
- `ACCOUNT_BILLING_ADMIN`
- `ACCOUNT_MANAGER`
- `CAMPAIGN_MANAGER`
- `CREATIVE_MANAGER`
- `VIEWER`
For a logged In (authenticated) user, the two APIs which can provide this information are:

```http
GET https://api.linkedin.com/rest/adAccountUsers?q=authenticatedUser
GET https://api.linkedin.com/rest/organizationAcls?q=roleAssignee
```

The nature of these calls are analogous to the [/me](../../../shared/integrations/people/profile-api#retrieve-current-members-profile) endpoint. It answers the fundamental question, "Who am I and what can I do on LinkedIn Ads (and pages) and in what capacity?"

### API Links

- [Verifying Ad Accounts Access](../../integrations/ads/account-structure/create-and-manage-account-users#find-ad-accounts-by-authenticated-user)
- [Verifying Company Pages Access](../../community-management/organizations/organization-access-control-by-role#find-a-members-organization-access-control-information)