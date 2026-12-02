# Share Targeting - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Share targeting allows share owners to specify a target audience to which the post is broadcast within LinkedIn. To do this, specify share distribution targets when posting a share.

Share distribution targets represent the categories by which the audience is segmented. For example, the audience may be segmented by industry or geographic region - both are share distribution targets. For each target, share owners may specify values to limit distribution of the share to members matching that target within the category.

## Target Matching

### Matching Criteria

- Within each share distribution target, a member is matched if they have **any** of the target values.
- Across share distribution targets, a member is matched if they have **all** of the target values.
- Omitting a share distribution target matches members having **any** value for that category.

### Minimums

Each targeting segment requires a minimum of 300 members in that segment for the POST to be successful. For example, if a share owner wants a share to reach members who have a VP title, there must be a minimum of 300 members who fall into this segment. When testing against LinkedIn's test organizations, however, you only need 1 member per segment:

| Name | URL | Organization URN |
| --- | --- | --- |
| DevTestCo | https://www.linkedin.com/company/devtestco/ | `urn:li:organization:2414183` |
| Test University | http://www.linkedin.com/school/6177438 | `urn:li:organization:6177438` |

### Ensure Targeting Minimums

Use the [`organizationalEntityFollowerStatistics` API](../organizations/follower-statistics) to check if a particular segment meets the 300 follower minimum before attempting to POST an organization share. This API returns follower counts segmented across all relevant facets.