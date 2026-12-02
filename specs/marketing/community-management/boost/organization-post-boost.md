# Organization post boost - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Company Page Boost lets an authenticated member turn an eligible post on a Company Page they can manage into a sponsored ad on behalf of the sponsoring organization. This page documents the full Company Page Boost workflow: checking boost status, initializing boost setup, previewing targeting and pricing, and creating the boost. To retrieve boost analytics, see [Boost Analytics](boost-analytics). For the equivalent member workflow, see [Member Post Boost](member-post-boost).

All requests use the versioned REST base URL `https://api.linkedin.com/rest/`, require a member access token for a member who can manage the specified organization, and must include the `Linkedin-Version` header set to `202610` or a higher available version, and the `X-Restli-Protocol-Version: 2.0.0` header.

## Permissions

| Permission | Description |
| --- | --- |
| `r_organization_boost` | Retrieve boost status and analytics for posts in the specified sponsoring organization's Company Page Boost context. |
| `rw_organization_boost` | Initialize boost setup, preview a boost, and create boosts for the sponsoring organization's posts, including retrieving boost status and analytics. |

## Retrieve boost status

The `organizationBoostStatus` API returns boost status for up to 50 posts in the Company Page Boost context. Use this finder to determine whether each target post can currently be boosted on behalf of a sponsoring organization and, when it cannot, why it is ineligible. For a post that already has a boost, it also returns the boost status and the campaign and account URNs that you need to manage the boost.

Note

This endpoint is organization-scoped. Pass the sponsoring organization in the `organization` query parameter, and use an authenticated member access token who can manage the specified organization.

```http
GET /organizationBoostStatus?q=boostStatus&targetPosts=List({ugcPostURN/shareURN})&organization={encodedOrganizationURN}
```

### Query parameters

| Name | Description | Format | Required |
| --- | --- | --- | --- |
| `q` | Finder name. Value must be `boostStatus`. | String | Yes |
| `targetPosts` | The post URNs to evaluate. Supported entity types are `ugcPost` and `share`. Provide between 1 and 50 values. | Array of URNs.For example, `List(urn%3Ali%3AugcPost%3A1234567890, urn%3Ali%3Ashare%3A9876543210)` | Yes |
| `organization` | The sponsoring organization URN for the Company Page Boost context. | URN.For example, `urn%3Ali%3Aorganization%3A2414183` | Yes |

### Response schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `elements[]` | Array of objects | One result per requested target post. | Yes |
| `elements[].targetPost` | URN | The target post URN. Supported entity types are `ugcPost` and `share`. | Yes |
| `elements[].status` | String | The post's current boost status. Values: `ELIGIBLE`, `INELIGIBLE`, `IN_REVIEW`, `SCHEDULED`, `CURRENTLY_BOOSTED`, `PREVIOUSLY_BOOSTED`. See Boost status lifecycle. | Yes |
| `elements[].ineligibleReason` | String | The reason the post is ineligible for boosting. Present only when `status` is `INELIGIBLE`. | No |
| `elements[].campaignUrn` | URN | The sponsored campaign created for the post. Returned only when `status` is `IN_REVIEW`, `CURRENTLY_BOOSTED`, `SCHEDULED`, or `PREVIOUSLY_BOOSTED`. | No |
| `elements[].accountUrn` | URN | The sponsored account used for the post. Returned only when `status` is `IN_REVIEW`, `CURRENTLY_BOOSTED`, `SCHEDULED`, or `PREVIOUSLY_BOOSTED`. | No |
| `paging` | Object | Standard paging metadata for the collection response. | Yes |
| `paging.start` | Integer | Start index of the returned collection. | Yes |
| `paging.count` | Integer | Number of elements requested for the page. | Yes |
| `paging.links[]` | Array | Paging links. | Yes |

#### Boost status lifecycle

A boost normally moves from `ELIGIBLE` to `IN_REVIEW`, then to `SCHEDULED` or `CURRENTLY_BOOSTED`, and finally to `PREVIOUSLY_BOOSTED`.

| Status | Description |
| --- | --- |
| `ELIGIBLE` | The post can be boosted. Continue to init. |
| `INELIGIBLE` | The post can't be boosted. Check `ineligibleReason` for the cause. See Ineligible reason values. |
| `IN_REVIEW` | A boost was created and is being reviewed before it runs. Many ads are auto-approved and begin serving immediately. Manual checks typically pass review within 24 hours. If a review is escalated to Policy or Legal, expect 5 to 7 days. |
| `SCHEDULED` | The boost starts at its scheduled start time. Only Company Page Boost can schedule a future start. |
| `CURRENTLY_BOOSTED` | The boost is running. |
| `PREVIOUSLY_BOOSTED` | The boost has ended or was canceled. |

#### Ineligible reason values

| Value | Description |
| --- | --- |
| `POST_NOT_FOUND` | The requested post could not be found. |
| `POST_TYPE_NOT_SUPPORTED` | The post type is not supported for boosting. |
| `POST_NOT_PUBLIC` | The post is not public and cannot be boosted. |
| `ALREADY_BOOSTED` | The post is already boosted. |
| `INSUFFICIENT_PERMISSIONS` | The caller does not have sufficient permissions to boost the post in the specified organization context. |
| `UNKNOWN` | The reason is unknown or not yet mapped from the backend. |

### Sample request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationBoostStatus?q=boostStatus&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890,urn%3Ali%3Ashare%3A9876543210)&organization=urn%3Ali%3Aorganization%3A2414183
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationBoostStatus?q=boostStatus&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890,urn%3Ali%3Ashare%3A9876543210)&organization=urn%3Ali%3Aorganization%3A2414183' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json'
```

---

### Sample response

```json
{
  "elements": [
    {
      "targetPost": "urn:li:ugcPost:1234567890",
      "status": "ELIGIBLE"
    },
    {
      "targetPost": "urn:li:share:9876543210",
      "status": "INELIGIBLE",
      "ineligibleReason": "INSUFFICIENT_PERMISSIONS"
    }
  ],
  "paging": {
    "count": 10,
    "start": 0,
    "links": []
  }
}
```

### API error details

| HTTP status code | Error message | Error description | Resolution |
| --- | --- | --- | --- |
| 400 | targetPosts must contain at least 1 post URN | The request provided an empty `targetPosts` list. | Include at least one target post URN. |
| 400 | targetPosts exceeds maximum allowed size of 50 | The request included more than 50 target post URNs. | Reduce the list to 50 or fewer target posts. |
| 400 | Unsupported URN entity type for boost status: {entityType} | One or more `targetPosts` values were not `ugcPost` or `share` URNs. | Send only `ugcPost` or `share` URNs. |
| 400 | Expected organization URN but received: {entityType} | The `organization` parameter was not an `organization` URN. | Pass a valid `urn:li:organization:{id}` value. |
| 401 | Unauthorized | The access token is missing, expired, or invalid. | Generate a valid access token and retry the request. |
| 403 | Forbidden | The caller is not authorized to retrieve boost status for the specified organization context. | Ensure the caller has the required `r_organization_boost` (or `rw_organization_boost`) permission and is allowed to act on behalf of the organization. |
| 429 | Too Many Requests | The caller exceeded the `organizationBoostStatus` rate limit. | Back off and retry the request later. |
| 500 | Internal Server Error | LinkedIn could not retrieve boost status from the backend service. | Retry the request. If the problem persists, contact LinkedIn support. |

## Initialize a boost

The `organizationBoostInit` API initializes boost setup for a Company Page post. It returns the post's boost eligibility and lifecycle state, the sponsored account that will be billed, whether billing is already configured for that account, and an optional maximum total budget. This action can create a sponsored account or billing configuration as a side effect when one does not already exist.

Note

This endpoint resolves Company Page boost context from the `organization` URN. Use authenticated member access token who can manage the specified organization.

```http
POST /organizationBoostInit?action=init

{
  "targetPost": "{ugcPostURN/shareURN}",
  "organization": "{organizationURN}"
}
```

### Request body schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `targetPost` | URN | The Company Page post to initialize. Supported URN types are `urn:li:ugcPost:{id}` and `urn:li:share:{id}`. | Yes |
| `organization` | URN | The sponsoring organization for the boost. The URN format is `urn:li:organization:{id}`. | Yes |
| `accountUrn` | URN | Optional sponsored account URN. Used with `campaignUrn` in the manage-ad flow. | No |
| `campaignUrn` | URN | Optional sponsored campaign URN. When provided, the request loads the existing boost campaign instead of initializing a new boost (manage-ad flow). | No |

### Response schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `value.targetPost` | URN | The post this boost setup applies to. | Yes |
| `value.status` | string | Boost eligibility or lifecycle state. Returned only in the manage-ad flow, when the request includes `campaignUrn`. Values: `ELIGIBLE`, `INELIGIBLE`, `IN_REVIEW`, `CURRENTLY_BOOSTED`, `PREVIOUSLY_BOOSTED`, `SCHEDULED`. | No |
| `value.account` | URN | The sponsored account billed for the boost. If no eligible account already exists, the API creates one and returns it. The URN format is `urn:li:sponsoredAccount:{id}`. | Yes |
| `value.billingConfigured` | boolean | Whether the sponsored account is ready for billing. Accounts on billing hold return `false`. Otherwise, invoice billing qualifies, or business information and a bound supported card are required. A payment-method URN or credit balance alone isn't sufficient. | Yes |
| `value.maxTotalBudget` | object | The maximum total budget allowed for the boost, when available. | No |
| `value.maxTotalBudget.amount` | decimal string | The budget amount. | Yes, when `maxTotalBudget` is present |
| `value.maxTotalBudget.currencyCode` | string | ISO 4217 currency code for `maxTotalBudget.amount`. | Yes, when `maxTotalBudget` is present |
| `value.campaignUrn` | URN | The sponsored campaign URN, when the boost backend returns one. | No |
| `value.currencyCode` | string | ISO 4217 currency code for the sponsored account. Omitted when unavailable. | No |
| `value.availableObjectiveTypes` | array[string] | Boost objectives available for the post and boost context. Possible values are `LEAD_GENERATION`, `VIDEO_VIEW`, `BRAND_AWARENESS`, `WEBSITE_VISIT`, and `ENGAGEMENT`. Available objectives vary by post type. | No |
| `value.defaultObjectiveType` | string | The initially selected objective. This value can fall outside `availableObjectiveTypes`. | No |
| `value.defaultRunSchedule` | object | The default campaign schedule. Pass this value as `runSchedule` when you call hydrate and post. | No |
| `value.defaultRunSchedule.start` | long | Default start time, in epoch milliseconds. Omitted when unavailable. | No |
| `value.defaultRunSchedule.end` | long | Default end time, in epoch milliseconds. Omitted when unavailable. | No |

::: moniker range="li-lms-2026-10"

### Sample request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostInit?action=init
```

```json
{
  "targetPost": "urn:li:ugcPost:1234567890",
  "organization": "urn:li:organization:2414183"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostInit?action=init' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "targetPost": "urn:li:ugcPost:1234567890",
  "organization": "urn:li:organization:2414183"
}'
```

---

### Sample response

```json
{
  "value": {
    "targetPost": "urn:li:ugcPost:1234567890",
    "account": "urn:li:sponsoredAccount:987654321",
    "billingConfigured": false,
    "currencyCode": "USD",
    "defaultObjectiveType": "ENGAGEMENT",
    "defaultRunSchedule": {
      "start": 1791111100002,
      "end": 1791543100002
    },
    "availableObjectiveTypes": [
      "ENGAGEMENT",
      "BRAND_AWARENESS"
    ],
    "maxTotalBudget": {
      "amount": "500.00",
      "currencyCode": "USD"
    }
  }
}
```

Note

When `billingConfigured` is `false`, billing setup is incomplete and boostPost fails until billing is set up. This API version doesn't return a billing URL. Billing is set up directly on LinkedIn; your application never collects payment details.

1. Redirect the organization's admin to `https://www.linkedin.com/campaignmanager/boost/billing/{account_id}?origin=partner`. Replace `{account_id}` with the numeric ID at the end of the `value.account` URN that init returned. For example, for `urn:li:sponsoredAccount:525337437`, use `525337437`.
2. After billing setup, call init again with the same request.
3. Continue to hydrate and post only after the new response returns `billingConfigured: true`.

::: moniker-end

::: moniker range="li-lms-2026-11"

### November initialization and billing

| Additional field | Description |
| --- | --- |
| Request `locale` | The optional object with `language`, `country`, and optional `variant`. Both the language and country/region values must be nonblank; otherwise the backend uses `en_US`. |
| Response `value.billingUrl` | The LinkedIn-hosted billing URL, returned regardless of `billingConfigured`. Earlier versions omit this field. |
| Response `value.targetingEntities` | The optional [targeting discovery](boost-targeting-and-audiences#discover-targeting-options) response. |

Supply `locale` to request supported localized audience names. Discovery labels and options aren't guaranteed to be localized.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostInit?action=init
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
Content-Type: application/json

{"targetPost":"urn:li:ugcPost:1234567890","organization":"urn:li:organization:2414183","locale":{"language":"en","country":"US"}}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostInit?action=init' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{"targetPost":"urn:li:ugcPost:1234567890","organization":"urn:li:organization:2414183","locale":{"language":"en","country":"US"}}'
```

---

Init returns `billingUrl` whether `billingConfigured` is `true` or `false`. The hosted billing page remains usable after setup. For example, a configured account can return:

```json
{
  "value": {
    "targetPost": "urn:li:ugcPost:1234567890",
    "account": "urn:li:sponsoredAccount:987654321",
    "billingConfigured": true,
    "billingUrl": "https://www.linkedin.com/campaignmanager/boost/billing/987654321?origin=partner&partnerAppId=12345"
  }
}
```

Open the returned `billingUrl` without reconstructing it or dropping attribution query parameters. The URL uses the account returned by Init, which can differ from a supplied account. If `billingConfigured` is `false`, complete billing setup or resolve the billing hold, then call Init again and continue only when `billingConfigured` is `true`. The presence of `billingUrl` doesn't indicate whether billing is configured.

The advertiser can change the account currency during initial billing setup. Call Init again afterward to get the current `currencyCode` and use it for all budget amounts. Once billing is configured, the account currency is fixed.

The default Company Page Boost run schedule is 14 days. Use the `defaultRunSchedule` returned by Init rather than constructing a schedule from this default.

Invoice billing doesn't require a card wallet. Other accounts need business information and a bound supported card; unsupported wallet types and credit balances don't satisfy billing readiness. Init can create a default billing configuration, but `false` doesn't mean a new configuration was created. Your application never collects payment details.

::: moniker-end

### API error details

| HTTP status code | Error message | Description | Resolution |
| --- | --- | --- | --- |
| 400 | BAD\_REQUEST | The `targetPost` or `organization` value is missing, malformed, or uses an unsupported URN entity type. `targetPost` must be a `ugcPost` or `share` URN. `organization` must be an organization URN. | Send a valid `targetPost` and `organization` value. |
| 401 | EMPTY\_ACCESS\_TOKEN | The request is missing an access token or uses an expired token. | Use a valid member access token. |
| 403 | ACCESS\_DENIED | The caller does not have the required `rw_organization_boost` permission or cannot act for the specified organization. | Request the `rw_organization_boost` scope and use a token for a member who can manage the organization. |
| 404 | Service-provided message | The boost setup request references an entity the service couldn't find. | Check the supplied post, organization, account, and campaign identifiers. |
| 422 | Service-provided message | A boost setup precondition isn't met, or a conflicting entity already exists. | Correct the condition described in the response before retrying. |
| 429 | TOO\_MANY\_REQUESTS | The caller exceeded the `organizationBoostInit` rate limit. | Back off and retry the request later. |
| 500 | INTERNAL\_SERVER\_ERROR | The upstream boost service failed, or it returned an invalid response such as no sponsored account. | Retry later. If the issue persists, contact LinkedIn Developer Support with the request details. |

## Preview a boost

The `organizationBoostHydrate` action previews targeting, forecast, and pricing for a hypothetical boost campaign in the Company Page Boost context. This is a read-only preview endpoint: it does not create sponsored entities, and it returns the echoed request inputs together with any available targeting, forecast, budget suggestion, and pricing data.

Note

This endpoint runs in Company Page Boost context. Include the `organization` URN in the request body and call the API as a member who can manage the specified organization and its promoted post. Internally, the resource uses the presence of `organization` to route the request through the organization boost context.

```http
POST /organizationBoostHydrate?action=hydrate
```

### Request body schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `account` | URN | Sponsored account URN to bill for the hypothetical boost. Must be a `urn:li:sponsoredAccount:{id}` value. | Yes |
| `goal` | object | Advertiser objective for the hypothetical boost, sent as `{"value":"BRAND_AWARENESS"}`. Set `value` to `LEAD_GENERATION`, `VIDEO_VIEW`, `BRAND_AWARENESS`, `WEBSITE_VISIT`, or `ENGAGEMENT`. A bare enum string isn't accepted. | Yes |
| `totalBudget` | Object | Total budget to preview. Omit it to receive suggested budgets only. | No |
| `totalBudget.amount` | String | Decimal budget amount. | Yes, when `totalBudget` is present |
| `totalBudget.currencyCode` | String | Three-letter ISO 4217 currency code for the budget. | Yes, when `totalBudget` is present |
| `runSchedule` | Object | Campaign schedule to preview. Use the `defaultRunSchedule` returned by init. | Yes |
| `runSchedule.start` | Long | Start time, in epoch milliseconds. | Yes |
| `runSchedule.end` | Long | End time, in epoch milliseconds. Must be after `runSchedule.start`. | Yes |
| `targetingCriteria` | Object | Audience to preview. Omit it for a suggested audience. On `202610`, pass the suggested criteria back unchanged. Starting with `202611`, use the custom or saved audience model described below. | No |
| `productDescription` | String | Description of the post or product being boosted. When requesting a suggested audience, fewer than 50 characters skips AI inference and falls back to the default United States, English-language audience. | Yes |
| `organization` | URN | Organization URN for the sponsoring Company Page Boost context. Use `urn:li:organization:{id}`. | Yes |
| `locale` | object | Optional `language`, `country`, and optional `variant` for supported audience and criteria names. If language or country/region is blank or missing, the backend uses `en_US`. Available starting with version `202611`. | No |

Omit `totalBudget` on the first Hydrate request to receive budget limits and suggestions. When the limits are returned, compare `totalBudget.amount` with `minDailyBudget.amount` multiplied by the number of UTC run days and with `maxTotalBudget.amount`. Use the account currency returned by Init. If a minimum or maximum limit is absent, skip that comparison rather than inventing a value; absence doesn't mean zero or an unlimited budget. Hydrate returns the limits rather than rejecting an out-of-range budget; Post enforces the limits when creating the boost and can reject a budget even when a preview limit was absent.

### Response schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `value.account` | URN | Echoed sponsored account URN for the preview. | Yes |
| `value.totalBudget` | Object | Echoed total budget. Returned only when the request includes `totalBudget`. | No |
| `value.totalBudget.amount` | String | Echoed decimal budget amount. | No |
| `value.totalBudget.currencyCode` | String | Echoed ISO 4217 currency code. | No |
| `value.productDescription` | String | Echoed product description. | Yes |
| `value.organization` | URN | Echoed organization URN for the Company Page Boost context. | Yes |
| `value.targetingCriteria` | Object | Audience resolved for the preview, such as an AI-generated suggested audience, when available. See Targeting criteria object. | No |
| `value.audienceCount` | Long | Estimated audience size for the preview, when available. | No |
| `value.forecast` | Object | Forecasted delivery estimates, when available. | No |
| `value.forecast.spend` | Object | Forecasted spend range. | No |
| `value.forecast.videoViews` | Object | Forecasted video views range, when applicable to the selected goal. | No |
| `value.forecast.impressions` | Object | Forecasted impressions range. | No |
| `value.forecast.clicks` | Object | Forecasted clicks range, when applicable to the selected goal. | No |
| `value.forecast.*.lowEnd` | Long | Lower bound of a forecast range. | No |
| `value.forecast.*.highEnd` | Long | Upper bound of a forecast range. | No |
| `value.suggestedTotalBudgets` | Array | Suggested total budget options, when available. | No |
| `value.suggestedTotalBudgets[].amount` | Object | Suggested budget amount. | No |
| `value.suggestedTotalBudgets[].amount.amount` | String | Suggested decimal amount. | No |
| `value.suggestedTotalBudgets[].amount.currencyCode` | String | Suggested amount currency code. | No |
| `value.suggestedTotalBudgets[].isRecommendedBudget` | Boolean | Whether the suggestion is the recommended budget option. | No |
| `value.consumerPrice` | Object | Simplified consumer-facing pricing summary, when available. | No |
| `value.consumerPrice.campaignTotalBudget` | Object | Requested campaign total budget. | No |
| `value.consumerPrice.totalConsumerPrice` | Object | Total consumer price after applicable credits. | No |
| `value.consumerPrice.totalApplicableCredit` | Object | The optional credit as a MoneyAmount (`amount`, `currencyCode`). Omitted when no credit applies. Available in both `202610` and `202611`. | No |
| `value.maxTotalBudget` | Object | Maximum total budget allowed for the preview, when available. | No |
| `value.maxTotalBudget.amount` | String | Maximum allowed decimal amount. | No |
| `value.maxTotalBudget.currencyCode` | String | Maximum budget currency code. | No |
| `value.minDailyBudget` | Object | Minimum daily budget for the preview, when available. | No |
| `value.minDailyBudget.amount` | String | Decimal minimum daily budget amount. | Yes, when `minDailyBudget` is present |
| `value.minDailyBudget.currencyCode` | String | Three-letter ISO 4217 currency code for the minimum daily budget. | Yes, when `minDailyBudget` is present |
| `value.politicalDeclarationRequired` | boolean | Whether the previewed audience requires a political declaration. Preserve `true`, `false`, and absence as distinct states. Available starting with version `202611`. | No |

### Targeting criteria object

::: moniker range="li-lms-2026-10"

`targetingCriteria` is a named audience that LinkedIn generates. Don't build or modify it. Pass the object returned by your first hydrate call back unchanged in every later hydrate call and in the create boost call.

| Field | Description |
| --- | --- |
| `name` | Human-readable audience name, for example `Suggested audience`. |
| `type` | How the audience was created. For Boost, this is `SUGGESTED_AUDIENCE`. |
| `audienceCount` | Estimated number of LinkedIn members the audience could reach. |
| `include` | Match rules. Members must meet these rules to be targeted. |
| `exclude` | Optional rules. Members who match these rules are excluded. |

Each facet in `include` or `exclude` contains `urn` and `name`. Each segment contains `urn` and `name`.

Note

Custom targeting isn't supported. Members can change only the objective, run schedule, and budget.

### Sample request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostHydrate?action=hydrate
```

```json
{
  "account": "urn:li:sponsoredAccount:123456789",
  "goal": {"value": "BRAND_AWARENESS"},
  "totalBudget": {
    "amount": "75.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a company announcement post",
  "organization": "urn:li:organization:123456"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostHydrate?action=hydrate' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "account": "urn:li:sponsoredAccount:123456789",
  "goal": {"value": "BRAND_AWARENESS"},
  "totalBudget": {
    "amount": "75.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a company announcement post",
  "organization": "urn:li:organization:123456"
}'
```

---

### Sample response

```json
{
  "value": {
    "account": "urn:li:sponsoredAccount:123456789",
    "totalBudget": {
      "amount": "75.00",
      "currencyCode": "USD"
    },
    "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a company announcement post",
    "organization": "urn:li:organization:123456",
    "targetingCriteria": {
      "name": "Suggested audience",
      "type": "SUGGESTED_AUDIENCE",
      "audienceCount": 125000,
      "include": {
        "and": [
          {
            "or": [
              {
                "facet": {
                  "urn": "urn:li:adTargetingFacet:interfaceLocales",
                  "name": "Interface Locales"
                },
                "segments": [
                  {
                    "urn": "urn:li:locale:en_US",
                    "name": "English"
                  }
                ]
              }
            ]
          },
          {
            "or": [
              {
                "facet": {
                  "urn": "urn:li:adTargetingFacet:locations",
                  "name": "Locations"
                },
                "segments": [
                  {
                    "urn": "urn:li:geo:103644278",
                    "name": "United States"
                  }
                ]
              }
            ]
          }
        ]
      }
    },
    "audienceCount": 342000,
    "forecast": {
      "spend": {
        "lowEnd": 7000,
        "highEnd": 7500
      },
      "impressions": {
        "lowEnd": 52000,
        "highEnd": 118000
      },
      "clicks": {
        "lowEnd": 140,
        "highEnd": 410
      }
    },
    "suggestedTotalBudgets": [
      {
        "amount": {
          "amount": "50.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": false
      },
      {
        "amount": {
          "amount": "75.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": true
      },
      {
        "amount": {
          "amount": "100.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": false
      }
    ],
    "consumerPrice": {
      "campaignTotalBudget": {
        "amount": "75.00",
        "currencyCode": "USD"
      },
      "totalConsumerPrice": {
        "amount": "75.00",
        "currencyCode": "USD"
      }
    },
    "maxTotalBudget": {
      "amount": "750.00",
      "currencyCode": "USD"
    }
  }
}
```

::: moniker-end

::: moniker range="li-lms-2026-11"

Use `includeAll`, `excludeAny`, and `anyOf` for custom or [saved audiences](boost-targeting-and-audiences). These replace October's `include` and `exclude` structure. Preview the selected criteria before sending them to Post.

For a suggested audience, advertisers can edit only locations and interface locales. Preserve all other facets when passing the criteria to Hydrate and Post. See [Audience editing rules](boost-targeting-and-audiences#audience-editing-rules) for saved-audience restrictions.

### November preview request

Use the account and schedule returned by Init; the timestamps below are illustrative. Company Page Boost supports future starts.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostHydrate?action=hydrate
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
Content-Type: application/json

{
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:2414183",
  "goal": {"value": "BRAND_AWARENESS"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "productDescription": "Promoting a company announcement",
  "locale": {"language": "en", "country": "US"},
  "targetingCriteria": {
    "includeAll": [
      {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:101282230"}]},
      {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
    ]
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostHydrate?action=hydrate' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:2414183",
  "goal": {"value": "BRAND_AWARENESS"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "productDescription": "Promoting a company announcement",
  "locale": {"language": "en", "country": "US"},
  "targetingCriteria": {
    "includeAll": [
      {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:101282230"}]},
      {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
    ]
  }
}'
```

---

Hydrate returns a `value` wrapper with the resolved criteria and available preview fields. If `politicalDeclarationRequired` is `true`, collect an explicit declaration before Post. Absence isn't a confirmed `false`; don't use an absent flag to waive an otherwise required EU-targeting declaration. The flag's availability depends on rollout. Evaluate declaration requirements for the audience you actually submit, not an earlier suggested audience. LinkedIn prohibits political advertising.

::: moniker-end

### Pricing credits

Both `202610` and `202611` can return `consumerPrice.totalApplicableCredit`. For a preview with a selected budget, the pricing portion can contain:

```json
{
  "consumerPrice": {
    "campaignTotalBudget": {"amount": "50.00", "currencyCode": "USD"},
    "totalApplicableCredit": {"amount": "10.00", "currencyCode": "USD"},
    "totalConsumerPrice": {"amount": "40.00", "currencyCode": "USD"}
  }
}
```

This is a fragment of `value`, not a complete response. When no credit applies, `totalApplicableCredit` is omitted. Don't assume an absent credit is available to fund the boost.

### API error details

| HTTP status | Scenario | Details |
| --- | --- | --- |
| 400 | Invalid `account` URN | The service rejects non-sponsored-account URNs with `account must be a sponsoredAccount URN: {value}`. |
| 400 | Unsupported `goal` value | The service rejects unsupported objectives with `Unsupported goal: {goal}`. |
| 400 | Missing or malformed required input | REST.li rejects requests that omit required action parameters or provide malformed body shapes. |
| 400 | Invalid `runSchedule` | Both `runSchedule.start` and `runSchedule.end` are required, and `end` must be after `start`. The schedule must cover at least 2 UTC days, counted inclusively. Company Page Boost allows future starts. |
| 401 | Invalid or missing access token | The caller is not authenticated. |
| 403 | Missing permission scope or organization management access | The caller does not have the required `rw_organization_boost` permission or cannot act on behalf of the specified organization. |
| 404 | Referenced entity not found | Check the account, organization, and other identifiers described in the response message. |
| 422 | Preview precondition or conflict | Correct the condition described in the response before retrying the preview. |
| 429 | Rate limit exceeded | The caller exceeded the `organizationBoostHydrate` rate limit. Back off and retry later. |
| 500 | Internal server error | LinkedIn could not complete the preview request. |

## Create a boost

The `organizationBoostPost` API creates a boost for an eligible Company Page UGC post or share on behalf of an organization. This write action creates a sponsored campaign group, sponsored campaign, and sponsored creative, and returns the URNs of the newly created ads entities.

Note

This endpoint is organization-scoped. The authenticated member must call it for an organization they can manage, and the `account` parameter must identify a sponsored account that is valid for that organization.

```http
POST /organizationBoostPost?action=post
```

Use the `account` returned by a prior boost initialization call for the same post. This endpoint externalizes the target post, organization, sponsored account, objective, total budget, targeting, run schedule, and, for `LEAD_GENERATION` boosts, call-to-action settings; other campaign settings rely on server-side defaults.

### Request body schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `targetPost` | URN string | Target post to boost. Supported URN types are `urn:li:ugcPost:{id}` and `urn:li:share:{id}`. | Yes |
| `account` | URN string | Sponsored account that funds the boost. This must be a `urn:li:sponsoredAccount:{id}` URN. | Yes |
| `organization` | URN string | Organization that owns the Company Page boost context. Use the format `urn:li:organization:{id}`. | Yes |
| `goal.value` | enum string | Boost objective. Supported values: `LEAD_GENERATION`, `VIDEO_VIEW`, `BRAND_AWARENESS`, `WEBSITE_VISIT`, `ENGAGEMENT`. | Yes |
| `totalBudget.amount` | string | Decimal budget amount, for example `50.00`. | Yes |
| `totalBudget.currencyCode` | string | ISO currency code for the budget, for example `USD`. | Yes |
| `runSchedule.start` | long | Campaign start time, in epoch milliseconds. Use the `defaultRunSchedule` returned by init. | Yes |
| `runSchedule.end` | long | Campaign end time, in epoch milliseconds. Must be after `runSchedule.start`. | Yes |
| `targetingCriteria` | object | Audience for the boost. On `202610`, pass the suggested criteria back unchanged. On `202611`, use the selected criteria previewed by Hydrate. See Targeting criteria object. | Yes |
| `callToActionLabel.value` | enum string | Call-to-action label for the creative. Set this field only when `goal.value` is `LEAD_GENERATION`; omit it for all other goals. Supported values: `APPLY`, `DOWNLOAD`, `VIEW_QUOTE`, `LEARN_MORE`, `SIGN_UP`, `SUBSCRIBE`, `REGISTER`, `JOIN`, `ATTEND`, `REQUEST_DEMO`, `SEE_MORE`, `UNLOCK_FULL_DOCUMENT`, `BUY_NOW`, `SHOP_NOW`. | No |
| `callToActionTarget` | string | Destination URL for the call to action. Set this field only when `goal.value` is `LEAD_GENERATION`, together with `callToActionLabel`. | No |

### Response schema

| Field | Format | Description | Returned |
| --- | --- | --- | --- |
| `targetPost` | URN string | Post that was boosted. | Always |
| `account` | URN string | Sponsored account used for billing. | Always |
| `goal` | enum string | Objective used to create the boost. | Always |
| `totalBudget.amount` | string | Decimal budget amount applied to the boost. | Always |
| `totalBudget.currencyCode` | string | ISO currency code for the budget. | Always |
| `callToActionLabel` | enum string | Call-to-action label applied to the creative. | When provided in the request (`LEAD_GENERATION` goal only) |
| `callToActionTarget` | string | Call-to-action destination URL. | When provided in the request (`LEAD_GENERATION` goal only) |
| `campaignGroup` | URN string | Newly created sponsored campaign group URN. | Always |
| `campaign` | URN string | Newly created sponsored campaign URN. | Always |
| `creative` | URN string | Newly created sponsored creative URN. | Always |

::: moniker range="li-lms-2026-10"

### Sample request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostPost?action=post
```

```json
{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:123456",
  "goal": {
    "value": "BRAND_AWARENESS"
  },
  "totalBudget": {
    "amount": "50.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "targetingCriteria": {
    "name": "Suggested audience",
    "type": "SUGGESTED_AUDIENCE",
    "audienceCount": 150000,
    "include": {
      "and": [
        {
          "or": [
            {
              "facet": {
                "urn": "urn:li:adTargetingFacet:interfaceLocales",
                "name": "Interface Locales"
              },
              "segments": [
                {
                  "urn": "urn:li:locale:en_US",
                  "name": "English"
                }
              ]
            }
          ]
        },
        {
          "or": [
            {
              "facet": {
                "urn": "urn:li:adTargetingFacet:locations",
                "name": "Locations"
              },
              "segments": [
                {
                  "urn": "urn:li:geo:103644278",
                  "name": "United States"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostPost?action=post' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
-d '{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:123456",
  "goal": {
    "value": "BRAND_AWARENESS"
  },
  "totalBudget": {
    "amount": "50.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "targetingCriteria": {
    "name": "Suggested audience",
    "type": "SUGGESTED_AUDIENCE",
    "audienceCount": 150000,
    "include": {
      "and": [
        {
          "or": [
            {
              "facet": {
                "urn": "urn:li:adTargetingFacet:interfaceLocales",
                "name": "Interface Locales"
              },
              "segments": [
                {
                  "urn": "urn:li:locale:en_US",
                  "name": "English"
                }
              ]
            }
          ]
        },
        {
          "or": [
            {
              "facet": {
                "urn": "urn:li:adTargetingFacet:locations",
                "name": "Locations"
              },
              "segments": [
                {
                  "urn": "urn:li:geo:103644278",
                  "name": "United States"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}'
```

---

::: moniker-end

::: moniker range="li-lms-2026-11"

### November create request

Post adds the `politicalIntent.value` enum string for a required declaration. For a nonpolitical ad, use `NOT_POLITICAL` after collecting that declaration.

Important

Political intent declaration is a legal requirement when targeting EU countries. For more information, see [Political advertising in the European Union](https://www.linkedin.com/help/lms/answer/a8013156).

Omitting a required political declaration returns `400 Bad Request`. Declaring `POLITICAL` doesn't itself end the boost or prevent managing and updating the campaign. This API behavior doesn't override LinkedIn's prohibition on political advertising or imply approval to serve the ad.

For EU targeting, display the mandatory consent using the [required wording and presentation](../../integrations/ads/account-structure/create-and-manage-campaigns#campaign-schema), clearly presented and checked by default before submitting or activating the boost. Sending `NOT_POLITICAL` alone doesn't satisfy the consent requirement.

After previewing the chosen configuration and collecting any required declaration, submit it to Post. This example uses Germany targeting and a nonpolitical declaration; use the actual account, budget, schedule, and criteria from your flow.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/organizationBoostPost?action=post
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
Content-Type: application/json

{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:2414183",
  "goal": {"value": "BRAND_AWARENESS"},
  "totalBudget": {"amount": "50.00", "currencyCode": "USD"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "targetingCriteria": {
    "includeAll": [
      {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:101282230"}]},
      {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
    ]
  },
  "politicalIntent": {"value": "NOT_POLITICAL"}
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/organizationBoostPost?action=post' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
  "organization": "urn:li:organization:2414183",
  "goal": {"value": "BRAND_AWARENESS"},
  "totalBudget": {"amount": "50.00", "currencyCode": "USD"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "targetingCriteria": {
    "includeAll": [
      {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:101282230"}]},
      {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
    ]
  },
  "politicalIntent": {"value": "NOT_POLITICAL"}
}'
```

---

Unlike this action parameter, [Manage boosts](manage-boosts#update-a-boost) uses a direct enum string for `politicalIntent`.

::: moniker-end

### Sample response

```json
{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
  "goal": "BRAND_AWARENESS",
  "totalBudget": {
    "amount": "50.00",
    "currencyCode": "USD"
  },
  "campaignGroup": "urn:li:sponsoredCampaignGroup:111111111",
  "campaign": "urn:li:sponsoredCampaign:222222222",
  "creative": "urn:li:sponsoredCreative:333333333"
}
```

### API error details

| HTTP status code | Error message | Description | Resolution |
| --- | --- | --- | --- |
| 400 | organization is required | The organization-scoped action was called without an `organization` parameter. | Provide a `urn:li:organization:{id}` value for `organization`. |
| 400 | account must be a sponsoredAccount URN: {account} | The `account` parameter is not a sponsored account URN. | Pass a `urn:li:sponsoredAccount:{id}` value that is valid for the specified organization. |
| 400 | Unsupported goal: {goal} | The supplied objective is not one of the supported objective values. | Use one of the documented `goal.value` enum values. |
| 400 | Unsupported callToActionLabel: {callToActionLabel} | The supplied call-to-action label is not supported. | Use one of the documented `callToActionLabel.value` enum values. |
| 400 | BAD\_REQUEST | The `runSchedule` is missing a start or end, `end` is not after `start`, or the schedule covers fewer than 2 UTC days (counted inclusively). Company Page Boost allows future starts. | Send a valid `runSchedule`, for example the `defaultRunSchedule` returned by init. |
| 400 | BAD\_REQUEST | Starting with version `202611`, a required political declaration is missing. | Collect the advertiser's declaration and send it in `politicalIntent.value`. |
| 400 | BAD\_REQUEST | The total budget is below the minimum daily budget multiplied by the number of UTC run days, exceeds the maximum total budget, or uses a different currency from the ad account. | Use the limits returned by Hydrate and the account currency returned by Init. |
| 401 | EMPTY\_ACCESS\_TOKEN | The access token is missing, invalid, or expired. | Generate a valid member access token and resend the request. |
| 403 | ACCESS\_DENIED | The application or member does not have permission to create Company Page Boost campaigns. | Verify that your application has `rw_organization_boost`, that the member can manage the specified organization, and that the target post can be boosted in that organization context. |
| 404 | Service-provided message | The create request references an entity the service couldn't find. | Verify the post, organization, and account identifiers. |
| 422 | Service-provided message | A create precondition isn't met, or a conflicting entity already exists. | Resolve the condition described in the response; don't retry unchanged. |
| 429 | TOO\_MANY\_REQUESTS | The caller exceeded the `organizationBoostPost` rate limit. | Back off and retry the request later. |
| 500 | INTERNAL\_SERVER\_ERROR | LinkedIn could not complete the boost creation request. | Retry the request. If the issue persists, contact LinkedIn support with the request details. |

## Delete a boost campaign

::: moniker range="li-lms-2026-11"

The `organizationBoostCampaign` delete resource is deprecated but remains available in versions `202610` and `202611`. Use [Manage boosts](manage-boosts) to retrieve, edit targeting and declarations, or delete an existing boost. For deletion, use `DELETE /rest/organizationBoostManage/{campaignId}?account={encodedAccountURN}`.

::: moniker-end

The `organizationBoostCampaign` resource deletes an existing Company Page Boost campaign. This action deletes the campaign; it doesn't pause it. Campaign authorization and deletion restrictions are enforced by the boost service.

Requires the `rw_organization_boost` permission.

```http
DELETE /organizationBoostCampaign/{campaignId}?account={encodedAccountURN}
```

### Request parameters

| Name | Description | Format | Required |
| --- | --- | --- | --- |
| `campaignId` | The ID of the boost campaign to delete, passed in the resource path. | Long | Yes |
| `account` | The sponsored account URN associated with the campaign. | URL-encoded URN.For example, `urn%3Ali%3AsponsoredAccount%3A987654321` | Yes |

### Sample request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/organizationBoostCampaign/123456789?account=urn%3Ali%3AsponsoredAccount%3A987654321
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/organizationBoostCampaign/123456789?account=urn%3Ali%3AsponsoredAccount%3A987654321' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Sample response

A successful request returns `204 No Content` with no response body.

### API error details

| HTTP status code | Error message | Description | Resolution |
| --- | --- | --- | --- |
| 400 | account must be a sponsoredAccount URN: {account} | The `account` parameter isn't a sponsored account URN. | Pass a `urn:li:sponsoredAccount:{id}` value. |
| 403 | Service-provided message | The caller isn't authorized to delete the boost. | Check the member's campaign access and `rw_organization_boost` permission. |
| 404 | Service-provided message | The referenced campaign or account can't be found. | Verify the identifiers. |
| 422 | Service-provided message | A deletion precondition isn't met. | Resolve the condition described in the response before retrying. |
| 500 | INTERNAL\_SERVER\_ERROR | The service couldn't complete deletion. | Retry later; contact Developer Support if it persists. |