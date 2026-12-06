# Getting Started with Organization Authorizations - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Members require more granular permissions to assign administrator roles to an employee's job function. In the past, this may have required assigning everyone as an administrator. As new roles are introduced, the task of discovering, mapping, and assigning roles to permissions can be time-consuming.

Current role-based permissions using `/organizationAcls` are either too powerful or too restrictive.

LinkedIn recommends that partners call the *permission-based* endpoint `/organizationAuthorizations`, to check a user's permission level, e.g., authorize user to post as an organization (company.)

```https
host: api.linkedin.com
basePath: /v2
scheme: https
endpoint: /organizationAuthorizations
methods: GET, BATCH_GET, BATCH_FIND
```

Caution

All request headers should have X-Restli-Protocol-Version: 2.0.0

## Role Checking Types

| Endpoint | Authorization type | Access Control | Code changes |
| --- | --- | --- | --- |
| `/organizationAcls` | role-based | [Organization Access Controls](../organization-access-control-by-role) | For every new role |
| `/organizationAuthorizations` | permission-based | [Organization Authorizations](organization-authorizations) | None |

Note

Using /organizationAuthorizations is optional but recommended.

### Why Use Organization Authorizations?

The `/organizationAuthorizations` endpoint provides a way to determine if a user has access to a particular feature without needing to know which roles the user has.

When using `/organizationAcls`, every new Role introduced by LinkedIn will require additional checks for each of your user's permissions. For example, if you're checking `/organizationAcls` "isAdmin" to determine whether or not they can post as the company, you'll need to also check `is admin || content admin ||` each time a new role is released.

## Role to Permission Mapping

Each Role is authorized to perform a certain behavior which is mapped to a list of permissions with same `OrganizationAuthorizationAction`, or permission type.

#### ADMINISTRATOR ROLE

| *Behavior* | *Authorization Actions (permissions)* |
| --- | --- |
| Retrieve and Update Access Control Assignments | *OrganizationRoleAuthorizationActionType*ADMINISTRATOR\_READADMINISTRATOR\_WRITEDIRECT\_SPONSORED\_CONTENT\_POSTER\_READDIRECT\_SPONSORED\_CONTENT\_POSTER\_WRITEPIPELINE\_BUILDER\_READ PIPELINE\_BUILDER\_WRITE PENDING\_ADMIN\_READ PENDING\_ADMIN\_WRITE PENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_READPENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_WRITE |
| Create, Edit, and Read Posts | *OrganizationContentAuthorizationActionType*ORGANIC\_SHARE\_VIEW\_AS\_AUTHORORGANIC\_SHARE\_CREATEORGANIC\_SHARE\_EDITORGANIC\_SHARE\_DELETEDARK\_SHARE\_CREATE DARK\_SHARE\_EDIT DARK\_SHARE\_DELETE DARK\_SHARE\_VIEW\_AS\_AUTHOR |
| Read Company Information | *OrganizationProfileAuthorizationActionType*ADMINISTRATION\_PAGE\_VIEW |
| View Notifications | *OrganizationActivityAuthorizationActionType*ORGANIZATION\_ACTIVITY\_READ |
| View Analytics | *OrganizationAnalyticsAuthorizationActionType*VISITOR\_ANALYTICS\_READFOLLOWER\_ANALYTICS\_READUPDATE\_ANALYTICS\_READ |
| Associate Developer Application | *OrganizationApplicationAuthorizationActionType*APPLICATION\_ASSOCIATE |

#### CONTENT ADMIN ROLE

| *Behavior* | *Authorization Actions (permissions)* |
| --- | --- |
| Retrieve Access Control Assignments | *OrganizationRoleAuthorizationActionType*ADMINISTRATOR\_READDIRECT\_SPONSORED\_CONTENT\_POSTER\_READPIPELINE\_BUILDER\_READ PIPELINE\_BUILDER\_WRITE PENDING\_ADMIN\_READ PENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_READ |
| Create, Edit, and Read Posts | *OrganizationContentAuthorizationActionType*ORGANIC\_SHARE\_VIEW\_AS\_AUTHORORGANIC\_SHARE\_CREATEORGANIC\_SHARE\_EDITORGANIC\_SHARE\_DELETEDARK\_SHARE\_CREATE DARK\_SHARE\_EDIT DARK\_SHARE\_DELETE DARK\_SHARE\_VIEW\_AS\_AUTHOR |
| Read Company Information | *OrganizationProfileAuthorizationActionType* ADMINISTRATION\_PAGE\_VIEW |
| View Notifications | *OrganizationActivityAuthorizationActionType*ORGANIZATION\_ACTIVITY\_READ |
| View Analytics | *OrganizationAnalyticsAuthorizationActionType*VISITOR\_ANALYTICS\_READFOLLOWER\_ANALYTICS\_READUPDATE\_ANALYTICS\_READ |

### ANALYST ROLE

| *Behavior* | *Authorization Actions (permissions)* |
| --- | --- |
| Retrieve Access Control Assignments | *OrganizationRoleAuthorizationActionType*ADMINISTRATOR\_READDIRECT\_SPONSORED\_CONTENT\_POSTER\_READPIPELINE\_BUILDER\_READ PIPELINE\_BUILDER\_WRITE PENDING\_ADMIN\_READ PENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_READ |
| Read Posts | *OrganizationContentAuthorizationActionType*ORGANIC\_SHARE\_VIEW\_AS\_AUTHORDARK\_SHARE\_VIEW\_AS\_AUTHOR |
| Read Company Information | *OrganizationProfileAuthorizationActionType*ADMINISTRATION\_PAGE\_VIEW |
| View Notifications | *OrganizationActivityAuthorizationActionType*ORGANIZATION\_ACTIVITY\_READ |
| View Analytics | *OrganizationAnalyticsAuthorizationActionType*VISITOR\_ANALYTICS\_READFOLLOWER\_ANALYTICS\_READUPDATE\_ANALYTICS\_READ |

### CURATOR ROLE

| *Behavior* | *Authorization Actions (permissions)* |
| --- | --- |
| View Notifications | *OrganizationActivityAuthorizationActionType*ORGANIZATION\_ACTIVITY\_READ |
| View Analytics | *OrganizationAnalyticsAuthorizationActionType*VISITOR\_ANALYTICS\_READFOLLOWER\_ANALYTICS\_READUPDATE\_ANALYTICS\_READ |

Next steps: [Organization Authorizations](organization-authorizations)