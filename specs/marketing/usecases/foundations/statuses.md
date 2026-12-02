# Statuses and Propagation - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

### `status`

Campaign Manager offers control by providing a user-defined `status` field at every level. The following table lists the available statuses for Account, Campaign Group, Campaign, and Creatives.

| Sponsored Account | Campaign Group | Campaign | Creative |
| --- | --- | --- | --- |
| DRAFT | DRAFT | DRAFT | DRAFT |
| ACTIVE | ACTIVE | ACTIVE | ACTIVE |
|  | PAUSED | PAUSED | PAUSED |
|  | ARCHIVED | ARCHIVED | ARCHIVED |
|  |  | COMPLETED |  |
|  | CANCELED | CANCELED | CANCELED |
| PENDING\_DELETION | PENDING\_DELETION | PENDING\_DELETION | PENDING\_DELETION |
| REMOVED | REMOVED | REMOVED | REMOVED |

### `servingStatus`

The `servingStatus` of a CampaignGroup, Campaign, and Creative is a system-defined status which reflects whether a campaign and creative is actually reaching its targeted audience. The `servingStatus` is decided by user-defined `status`, hierarchy (i.e `status` of parent entity) and factors such as dates, budget, review status, billing information completeness.

| Sponsored Account | Campaign Group | Campaign | Creative |
| --- | --- | --- | --- |
| RUNNABLE | RUNNABLE | RUNNABLE | RUNNABLE |
| STOPPED | STOPPED | STOPPED | STOPPED |
| BILLING\_HOLD | BILLING\_HOLD | ACCOUNT\_SERVING\_HOLD | UNDER\_REVIEW |
| ACCOUNT\_TOTAL\_BUDGET\_HOLD | ACCOUNT\_TOTAL\_BUDGET\_HOLD | ACCOUNT\_TOTAL\_BUDGET\_HOLD | REJECTED |
| ACCOUNT\_END\_DATE\_HOLD | ACCOUNT\_END\_DATE\_HOLD | ACCOUNT\_END\_DATE\_HOLD | FORM\_HOLD |
| RESTRICTED\_HOLD | CAMPAIGN\_GROUP\_TOTAL\_BUDGET\_HOLD | CAMPAIGN\_GROUP\_TOTAL\_BUDGET\_HOLD | PROCESSING |
| INTERNAL\_HOLD | CAMPAIGN\_GROUP\_START\_DATE\_HOLD | CAMPAIGN\_GROUP\_START\_DATE\_HOLD | PROCESSING\_FAILED |
|  | CAMPAIGN\_GROUP\_END\_DATE\_HOLD | CAMPAIGN\_GROUP\_END\_DATE\_HOLD | REFERRED\_CONTENT\_QUALITY\_HOLD |

### Explanation of serving statuses

| Serving Status | Meaning |
| --- | --- |
| RUNNABLE | The account is in currently active; billing has been validated, any end dates haven't been met, cumulative spending so far is within any set limits. |
| STOPPED | Account is currently not servable for reasons other than billing information, budgetary constraints, or termination dates. For instance, an account will be STOPPED if it has been canceled by the user. |
| BILLING\_HOLD | The account is on hold with respect to serving, pending completion or correction of billing-related metadata. This usually means supplying current credit-card details. |
| ACCOUNT\_TOTAL\_BUDGET\_HOLD | Total spending for all associated campaigns and creatives has reached the specified total budget. |
| ACCOUNT\_END\_DATE\_HOLD | The specified account end date has been reached. |
| RESTRICTED\_HOLD | The account is flagged for termination and has limited functionality. |
| INTERNAL\_HOLD | The account has been put on hold for a miscellaneous reasons. |

### Integration Notes

- When building a UI integration, the `status` field is mutable (allowed to be changed by end-users).
- The `servingStatus` is immutable (It is the serving readiness status as decided by the ad serving platform).