# Organizations and Brands Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Use the Organizations and Brand APIs to create, update, and delete your organization and brand information. Additionally, the APIs support viewing analytics, notifications, sharing content, enable members to follow organizations, and view suggested organizations.

Unless otherwise specified, authenticated members must be assigned specific organization roles to use endpoints that retrieve, create, or modify an organization or its related data.

## Organizational Entities

URNs uniquely identify organizational entities and can be generated with existing company or showcase IDs.

Both resources share common fields and similarities in how data is accessed, and can only be modified by members who have been granted specific [Organization Roles](organizations/organization-access-control-by-role).

| Page | Organizational Entity | URN |
| --- | --- | --- |
| Company Pages | Organization | `urn:li:organization:{company id}` |
| Showcase Pages | Brand | `urn:li:organizationBrand:{showcase id}` |

### Resources

- [Organization Access Control](organizations/organization-access-control-by-role)
- [Organizations Lookup API](organizations/organization-lookup-api)
- [Organization Authorizations](organizations/organization-authorizations/getting-started)

### Organization Statistics and Analytics

You must be an authenticated member with role type `ADMINISTRATOR` for an organization to make the following API calls:

- [Retrieve Follower Statistics](organizations/follower-statistics)
- [Retrieve Share Statistics](organizations/share-statistics)
- [Retrieve Page Statistics](organizations/page-statistics)

### Test Organizations

LinkedIn offers two dedicated organizations for testing and you **don't** need the `ADMINISTRATOR` role to make API calls to these organizations.

Warning

Anyone can view shares posted to a test organization. When you post shares, make sure to exclude information that shouldn't be public.

| Name | URL | Organization URN |
| --- | --- | --- |
| DevTestCo | https://www.linkedin.com/company/test-company-for-developers/ | `urn:li:organization:2414183` |
| Test University | https://www.linkedin.com/school/test-university-for-developers/ | `urn:li:organization:6177438` |

Important

Notwithstanding anything to the contrary in the Microsoft Terms of Use and Microsoft Privacy Statement (please find the relevant links in the footer below), your use of the LinkedIn programmatic web APIs, software, and other functionality and their associated tools and documentation that LinkedIn makes available to developers are governed by the [LinkedIn API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use) unless you have executed a separate signed partnership agreement, in which case that agreement shall apply.