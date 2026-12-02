# LinkedIn Marketing API URN Resolution - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

As an alternative to [API Decoration](../shared/api-guide/concepts/decoration), individual requests can be made to access the corresponding entity associated with a URN. This is useful when additional information about the entity is needed.

The table below lists the available APIs for retrieving entities of various URN types.

| URN Format | API |
| --- | --- |
| `urn:li:geo:{geoId}` | [/geo](../shared/references/v2/standardized-data/locations/geo) |
| `urn:li:industry:{industryId}` | [/industries](../shared/references/v2/standardized-data/industries) |
| `urn:li:function:{functionId}` | [/functions](../shared/references/v2/standardized-data/functions) |
| `urn:li:organization:{organizationId}` | [/organizationsLookup](community-management/organizations/organization-lookup-api) |
| `urn:li:seniority:{seniorityId}` | [/seniorities](../shared/references/v2/standardized-data/seniorities) |
| `urn:li:share:{shareId}` | [/posts](community-management/shares/posts-api) |
| `urn:li:sponsoredAccount:{sponsoredAccountId}` | [/adAccounts](integrations/ads/account-structure/create-and-manage-accounts) |
| `urn:li:sponsoredCampaign:{sponsoredCampaignId}` | [/adCampaigns](integrations/ads/account-structure/create-and-manage-campaigns) |
| `urn:li:sponsoredCreative:{sponsoredCreativeId}` | [/creatives](integrations/ads/account-structure/create-and-manage-creatives) |
| `urn:li:sponsoredCampaignGroup:{sponsoredCampaignGroupId}` | [/adCampaignGroups](integrations/ads/account-structure/create-and-manage-campaign-groups) |
| `urn:li:title:{titleId}` | [/titles](../shared/references/v2/standardized-data/titles) |
| `urn:lla:llaPartnerConversion:{llaPartnerConversionId}` | [/conversions](integrations/ads-reporting/conversion-tracking#get-conversions) |