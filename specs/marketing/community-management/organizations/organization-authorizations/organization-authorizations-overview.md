# Organization Authorizations Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Using the `/organizationalAuthorizations` endpoint is optional; you may continue using `/organizationAcls`

Read more:

- [Role to Permission Mapping](getting-started#role-to-permission-mapping)
- [Organization Authorization Actions](organization-authorizations#organizationauthorizationaction)

## What is Changing

### Features

There are currently more than 100 features available across the LinkedIn ecosystem, and there are multiple feature sets for content creators.

Consider this workflow:

1. Five (5) Pages Partners.
2. Each Partner makes 20 checks across the Apps.
3. The manual procedure for feature checks for each new partner will multiply the effort required to administer or maintain user permissions by role.

### New Roles

This change includes newly added roles, which

- Provide structure and granularity to page admin roles.
- Provide instant access to new roles available in existing API.
- Eliminates role-based permissions using `/organizationAcls` which provides too much privilege or restricts access.

## Frequently Asked Questions

### What are the benefits?

Organization Authorizations provides a more granular delegation of access to company page management. User Roles may still be provisioned using `/organizationAcls`

`/organizationAuthorizations` exists as a convenient utility for permission checking, which is useful for permissions that span multiple roles.

### Why would I spend resources to build a complex feature check?

Using `/organizationAuthorizations` eliminates the need to check multiple user roles, provides more granular page admin roles/permissions, and requires no code changes for newly added roles in the future.

### What about Page additions?

LinkedIn anticipates a 20+ increase in Roles over the next few years for pages. To use `/organizationAuthorizations` you'll need to find the following existing roles and how they're mapped to the new endpoint.

Learn more:

- [Role to Permission mapping](getting-started#role-to-permission-mapping)
- [Organization Auth Actions](organization-authorizations#organizationauthorizationaction)

### How do I find an authenticated member’s organization role assignee?

You don't need to maintain a list of roles that have permissions, Users are allowed to continue using cURL `/organizationAuthorizations -X GET` method to determine if the member has a particular permission at an organization.

### How do new permission sets simplify the way you compute permissions?

You can easily:

- View analytics (statistics), notifications, and posts.
- Manage (create/edit/delete) posts.
- Find access control information.
- Associate developer applications (in rare cases.).

Learn more:

- Retrieve Organization info using [Organization Lookup API](../organization-lookup-api#retrieve-organizations).
- View auth tables for `/organizationAuthorizations`[Organization Auth Actions](organization-authorizations#organizationauthorizationaction).

### How do I provision a user with the DIRECT\_SPONSORED\_CONTENT\_POSTER role?

For a given organization *and* member you may continue to use the cURL method `/organizationAcls -X PUT`

### How do I find additional Admin info?

Use Decoration to find users First/Last name. This procedure hasn't changed, however, the field name may be slightly different in `/organizationAuthorizations` to get member info.

### How do I find Admin Data using Response Decoration?

The call is basically identical to `/organizationAcls`

See: [Response Decoration](../../../../shared/api-guide/concepts/decoration)

### How do I find all Role Permissions?

The Organization Authorizations endpoint has a finder to return all the permissions for a given role.

Read more:

- [Organization Authorization Actions table](organization-authorizations#organizationauthorizationaction)