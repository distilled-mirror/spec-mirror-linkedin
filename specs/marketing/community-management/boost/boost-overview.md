# Boost overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Boost lets a member or a Company Page turn an existing, eligible post into a sponsored ad without leaving the native post-boosting flow. The Boost APIs support two separate identity contexts:

- **Member Boost** - Boosts a post owned by the authenticated member. See [Member Post Boost](member-post-boost).
- **Company Page Boost** - Boosts a post on behalf of an organization the authenticated member can manage. See [Organization Post Boost](organization-post-boost).

Each context exposes a parallel set of REST.li actions and finders. Member Boost endpoints are prefixed `member` (for example, `memberBoostInit`) and Company Page Boost endpoints are prefixed `organization` (for example, `organizationBoostInit`).

::: moniker range="li-lms-2026-11"

The shared [targeting and saved-audience resource](boost-targeting-and-audiences) uses account ownership rather than a member or organization path prefix.

::: moniker-end

## Permissions

Your developer application must be approved for the Advertising API product for the relevant Boost permissions to call these endpoints.

Note

For fetching member posts, your application must have created the posts with the `w_member_social` permission and saved their post IDs from the response. Fetching member posts is restricted with the `r_member_social` permission under the "Member Posts Management API" product, which has closed access.

| Context | Permission | Description |
| --- | --- | --- |
| Member Posts | `r_member_social` | Retrieve your posts, comments, reactions, and other engagement data. |
| Member Boost | `r_member_boost` | Retrieve boost status and analytics for the authenticated member's posts. |
| Member Boost | `rw_member_boost` | Initialize, preview, and create boosts for the authenticated member's posts, including retrieving boost status and analytics. |
| Company Page Posts | `r_organization_social` | Retrieve your organization's posts, comments, reactions, and other engagement data. |
| Company Page Boost | `r_organization_boost` | Retrieve boost status and analytics for posts in the specified sponsoring organization's context. |
| Company Page Boost | `rw_organization_boost` | Initialize, preview, and create boosts for a sponsoring organization's posts, including retrieving boost status and analytics. |

## Endpoints

All paths below are relative to `https://api.linkedin.com`.

| Operation | Member path | Company Page path | Version |
| --- | --- | --- | --- |
| Status | `/rest/memberBoostStatus?q=boostStatus` | `/rest/organizationBoostStatus?q=boostStatus` | All |
| Init | `/rest/memberBoostInit?action=init` | `/rest/organizationBoostInit?action=init` | All |
| Hydrate | `/rest/memberBoostHydrate?action=hydrate` | `/rest/organizationBoostHydrate?action=hydrate` | All |
| Post | `/rest/memberBoostPost?action=post` | `/rest/organizationBoostPost?action=post` | All |
| Analytics | `/rest/boostAnalytics?q=boostAnalytics` | Same path, with `organization` query parameter. | All |
| Manage | `/rest/memberBoostManage/{campaignId}` | `/rest/organizationBoostManage/{campaignId}` | Version `202611` onwards |
| Saved audiences | `/rest/boostTargetingCriteria` and `/rest/boostTargetingCriteria/{id}` | Same account-owned resource. | Version `202611` onwards. |

For management and audience operation permissions, refer to [Manage boosts](manage-boosts#permissions) and [Boost targeting and saved audiences](boost-targeting-and-audiences#permissions).

## Versioning

All Boost requests require the `Linkedin-Version` header set to `202610` or a higher available version, and the `X-Restli-Protocol-Version: 2.0.0` header. The new resources require version `202611` or higher. For more information, see [Versioning](../../versioning).

### Version compatibility

| Capability | Version`202610` | Version`202611`or higher |
| --- | --- | --- |
| Audience targeting | Suggested `include.and.or` and `exclude.or` criteria passed back unchanged. | Custom or saved `includeAll` and `excludeAny` criteria, with discovery through Init. |
| Billing setup | Construct the account billing URL. | Use Init's returned `billingUrl` intact, including attribution parameters. |
| Existing boosts | Load details with Init; delete with the campaign resource. | Retrieve, update targeting and declarations, or delete through dedicated management resources. |
| Analytics | Flat post metrics and USD spend. | New `campaigns` shape without flat metrics. |

## Boost workflow

A typical Boost integration calls the following endpoints in sequence for a given post:

1. **Status** - Call `memberBoostStatus` or `organizationBoostStatus` to confirm the post is eligible to be boosted and to learn why it is ineligible if not.
2. **Init** - Call `memberBoostInit` or `organizationBoostInit` to resolve or create the sponsored account and billing configuration that will fund the boost.
3. **Hydrate** - Call `memberBoostHydrate` or `organizationBoostHydrate` to preview targeting, forecast, and pricing for a hypothetical budget and objective before committing.
4. **Post** - Call `memberBoostPost` or `organizationBoostPost` to create the sponsored campaign group, campaign, and creative that make up the boost.
5. **Analytics** - Call `boostAnalytics` (see [Boost Analytics](boost-analytics)) to retrieve performance metrics for member and organization posts that have already been boosted.

## How to call the APIs

Note

Applications must be authorized and authenticated before they can fetch data from LinkedIn or get access to LinkedIn member data. To learn more about the OAuth flows, see [Authentication](../../../shared/authentication/authentication).

::: moniker range="li-lms-2026-10"

Note

The advertiser doesn't need a payment method on file before you start. Init returns `billingConfigured: false` when billing setup is needed. Redirect the advertiser to `https://www.linkedin.com/campaignmanager/boost/billing/{account_id}?origin=partner`, replacing `{account_id}` with the numeric ID from the `account` URN that init returned. After the advertiser finishes billing setup, call init again and continue only when it returns `billingConfigured: true`.

### Member Boost flow

The user is the authenticated member boosting their own post.

1. **Authenticate.** Obtain a 3-legged OAuth token for the member with `r_member_boost` and `rw_member_boost`.
2. **Check eligibility.**`GET /rest/memberBoostStatus?q=boostStatus&targetPosts=List({encodedPostUrn})`.
3. **Initialize the boost.**`POST /rest/memberBoostInit?action=init`. If the response returns `billingConfigured: false`, redirect the member to the billing setup page, then call init again before continuing.
4. **Make the first hydrate call to get the suggested configuration.**`POST /rest/memberBoostHydrate?action=hydrate`.
    - Use the values from the init response in this first request.
    - Don't set `totalBudget` in the first hydrate request.
    - After the first hydrate call returns, the member can change **only** the objective, run schedule, and budget. Call hydrate each time one of these changes to get the latest forecast. Pass the suggested `targetingCriteria` into each later hydrate call, and stay within the boost limits (minimum spend) returned by the first hydrate call.
5. **Create and launch the boost.**`POST /rest/memberBoostPost?action=post`. Set `callToActionLabel.value` and `callToActionTarget` only when the goal is `LEAD_GENERATION`.
6. **Retrieve analytics.**`GET /rest/boostAnalytics?q=boostAnalytics&targetPosts=List({postUrn})`.
7. **Manage the ad.**Use this flow when a member wants to review or stop a boost they already started:
    1. **Find the boost.** Call `GET /rest/memberBoostStatus` for the post. If the post has a current or past boost, the status is `CURRENTLY_BOOSTED`, `IN_REVIEW`, `SCHEDULED`, or `PREVIOUSLY_BOOSTED`, and the response includes the campaign URN and account URN for that boost. You need both URNs for the next steps.
    2. **Load the boost details.** Pass the campaign URN and account URN to `POST /rest/memberBoostInit?action=init`. The response contains the campaign's objective and run schedule, so you can show the member those settings.
    3. **End the boost.** When the member confirms they want to stop the boost, call `DELETE /rest/memberBoostCampaign/{campaignId}?account={encodedAccountUrn}` using the numeric campaign ID and URL-encoded account URN.

Note

`memberBoostPost` (at creation) and `memberBoostInit` also return the campaign and account URNs, so you can reuse them from an earlier step. `memberBoostStatus` is the most reliable way to look them up for any post.

### Company Page Boost flow

The user is a Company Page admin boosting a page post.

1. **Authenticate.** Obtain a 3-legged OAuth token for the page admin with `r_organization_boost` and `rw_organization_boost`.
2. **Check eligibility.**`GET /rest/organizationBoostStatus?q=boostStatus&organization={organizationUrn}&targetPosts=List({encodedPostUrn})`.
3. **Initialize the boost.**`POST /rest/organizationBoostInit?action=init`. If the response returns `billingConfigured: false`, redirect the admin to the billing setup page, then call init again before continuing.
4. **Make the first hydrate call to get the suggested configuration.**`POST /rest/organizationBoostHydrate?action=hydrate`.
    - Use the values from the init response in this first request.
    - Don't set `totalBudget` in the first hydrate request.
    - After the first hydrate call returns, the admin can change **only** the objective, run schedule, and budget. Call hydrate each time one of these changes. Pass the suggested `targetingCriteria` into each later hydrate call, and stay within the boost limits (minimum spend) returned by the first hydrate call.
5. **Create and launch the boost.**`POST /rest/organizationBoostPost?action=post`. Set `callToActionLabel.value` and `callToActionTarget` only when the goal is `LEAD_GENERATION`.
6. **Retrieve analytics.**`GET /rest/boostAnalytics?q=boostAnalytics&targetPosts=List({postUrn})&organization={encodedOrganizationUrn}`.
7. **Manage the ad.** Follow the same steps as the member flow, using the organization endpoints (`organizationBoostStatus`, `organizationBoostInit`, and `organizationBoostCampaign`).

::: moniker-end

::: moniker range="li-lms-2026-11"

1. Authenticate with `rw_member_boost` for Member Boost or `rw_organization_boost` for Company Page Boost. The end-to-end creation workflow requires write permission; read-only scopes aren't sufficient for Init, Hydrate, or Post.
2. Check eligibility with `GET /rest/memberBoostStatus?q=boostStatus&targetPosts=List({encodedPostUrn})`, or the organization equivalent `GET /rest/organizationBoostStatus?q=boostStatus&organization={organizationUrn}&targetPosts=List({encodedPostUrn})` with the sponsoring `organization`.
3. Initialize with `POST /rest/memberBoostInit?action=init` or `POST /rest/organizationBoostInit?action=init`. The organization action requires `organization` in its body. Optionally provide a locale with language and country/region.
4. If `billingConfigured` is `false`, open the returned `billingUrl` without rebuilding it or removing query parameters. After setup, call Init again and continue only when billing is configured. Your application never collects payment details.
5. Use Init's `targetingEntities` to discover targeting options, or select an account-owned [saved audience](boost-targeting-and-audiences).
6. Preview with `POST /rest/memberBoostHydrate?action=hydrate` or the organization equivalent `POST /rest/organizationBoostHydrate?action=hydrate`. Omit `totalBudget` on the first preview to obtain suggestions. Preview changes to audience, objective, schedule, or budget before creating the boost.
7. Collect a political declaration when Hydrate returns `politicalDeclarationRequired: true`. An absent flag isn't a confirmed `false`; don't treat it as permission to skip an otherwise required declaration. For EU targeting, display the mandatory consent using the [required wording and presentation](../../integrations/ads/account-structure/create-and-manage-campaigns#campaign-schema), clearly presented and checked by default before submitting or activating the boost. Sending `NOT_POLITICAL` alone doesn't satisfy the consent requirement. LinkedIn prohibits political advertising.
8. Create with `POST /rest/memberBoostPost?action=post` or the organization equivalent `POST /rest/organizationBoostPost?action=post`. Supply previewed targeting and, when required, `politicalIntent: {"value":"NOT_POLITICAL"}`. Use call-to-action fields only for `LEAD_GENERATION` goal (`callToActionLabel.value` and `callToActionTarget`).
9. Retrieve [analytics](boost-analytics) with `GET /rest/boostAnalytics?q=boostAnalytics&targetPosts=List({postUrn})`. Include `organization` for Company Page analytics.
10. [Manage the boost](manage-boosts) using the returned account and campaign: GET details, POST a partial update to targeting or political declaration, or DELETE after user confirmation.

Member Boost still rejects a start on a future UTC day. Company Page Boost supports future starts. Both require start and end timestamps covering at least two UTC calendar days, counted inclusively.

::: moniker-end

## Comparison with native boost experience

The following screenshots show where each Boost endpoint maps to an action in the native boost experience.

### Check boost status on a Company Page

The **Boost** button on the Page posts tab reflects the status returned by `organizationBoostStatus`. A disabled button indicates the post can't be boosted.

![Page posts tab showing enabled and disabled Boost buttons for the Boost status endpoint](../../../community-management/boost/media/boost-status-page-posts.png)

::: moniker range="li-lms-2026-11"

### Manage boost targeting

The **Audience** dropdown lets the advertiser select a suggested or saved audience. Retrieve saved audiences with `GET /rest/boostTargetingCriteria?q=account&account={encodedAccountUrn}`, then pass the selected targeting criteria to the hydrate endpoint to refresh the preview.

![Boost creation page showing the Audience dropdown with suggested and saved audiences](../../../community-management/boost/media/boost-targeting-audience-selection.png)

Selecting **Create audience** opens the targeting editor, where the advertiser can name an audience and choose attributes to include or exclude. Use Init's `targetingEntities` to populate the targeting controls, and save the audience with `POST /rest/boostTargetingCriteria`. See [Boost targeting and saved audiences](boost-targeting-and-audiences) for discovery, creation, and editing details.

![Create audience dialog showing the audience name, targeting attributes, and Create button](../../../community-management/boost/media/boost-targeting-create-audience.png)

::: moniker-end

### Configure and create a boost

Selecting **Boost** opens the boost creation flow. Selecting a goal calls the init endpoint, changing the audience, budget, or schedule calls the hydrate endpoint to refresh the preview, and selecting **Boost** calls the post endpoint.

![Boost creation page showing the goal, audience, budget, and Boost button mapped to the init, hydrate, and post endpoints](../../../community-management/boost/media/boost-create-flow.png)

### View boost analytics

After a post is boosted, the **Boost** tab on the post analytics page shows the performance data returned by `boostAnalytics`.

![Post analytics page showing the Boost details section for the analytics endpoint](../../../community-management/boost/media/boost-analytics-post-summary.png)