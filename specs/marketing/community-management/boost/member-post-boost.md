# Member post boost - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Member Boost lets the authenticated member turn one of their own eligible UGC posts or shares into a sponsored ad. This page documents the full Member Boost workflow: checking boost status, initializing boost setup, previewing targeting and pricing, and creating the boost. To retrieve boost analytics, see [Boost Analytics](boost-analytics). For the equivalent Company Page workflow, see [Organization Post Boost](organization-post-boost).

Note

Member Post Boosting is gradually being released. Not all members have access to it at this time, and some functionality might change over time. For more information, see [About boosting posts](https://www.linkedin.com/help/linkedin/answer/a6584635).

All requests use the versioned REST base URL `https://api.linkedin.com/rest/`, require a member access token, and must include the `Linkedin-Version` header set to `202610` or a higher available version, and the `X-Restli-Protocol-Version: 2.0.0` header.

## Permissions

| Permission | Description |
| --- | --- |
| `r_member_boost` | Retrieve boost status and analytics for the authenticated member's posts. |
| `rw_member_boost` | Initialize boost setup, preview a boost, and create boosts for the authenticated member's posts, including retrieving boost status and analytics. |

## Retrieve boost status

The `memberBoostStatus` API returns boost status for up to 50 posts owned by the authenticated member. Use this finder to determine whether each target post can currently be boosted and, when it cannot, why it is ineligible. For a post that already has a boost, it also returns the boost status and the campaign and account URNs that you need to manage the boost.

```http
GET /memberBoostStatus?q=boostStatus&targetPosts=List({ugcPostURN/shareURN})
```

### Query parameters

| Name | Description | Format | Required |
| --- | --- | --- | --- |
| `q` | Finder name. Value must be `boostStatus`. | String | Yes |
| `targetPosts` | The post URNs to evaluate. Supported entity types are `ugcPost` and `share`. Provide between 1 and 50 values. | List of URNs.For example, `List(urn%3Ali%3AugcPost%3A1234567890, urn%3Ali%3Ashare%3A9876543210)` | Yes |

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
| `SCHEDULED` | The boost starts at its scheduled start time. Member Boost can't schedule a future start, so this status applies only to Company Page Boost. |
| `CURRENTLY_BOOSTED` | The boost is running. |
| `PREVIOUSLY_BOOSTED` | The boost has ended or was canceled. |

#### Ineligible reason values

| Value | Description |
| --- | --- |
| `POST_NOT_FOUND` | The requested post could not be found. |
| `POST_TYPE_NOT_SUPPORTED` | The post type is not supported for boosting. |
| `POST_NOT_PUBLIC` | The post is not public and cannot be boosted. |
| `ALREADY_BOOSTED` | The post is already boosted. |
| `INSUFFICIENT_PERMISSIONS` | The caller does not have sufficient permissions to boost the post. |
| `UNKNOWN` | The reason is unknown or not yet mapped from the backend. |

### Sample request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/memberBoostStatus?q=boostStatus&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890,urn%3Ali%3Ashare%3A9876543210)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/memberBoostStatus?q=boostStatus&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890,urn%3Ali%3Ashare%3A9876543210)' \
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
      "ineligibleReason": "ALREADY_BOOSTED"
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
| 401 | Unauthorized | The access token is missing, expired, or invalid. | Generate a valid access token and retry the request. |
| 403 | Forbidden | The caller is not authorized to retrieve boost status for the requested post in this context. | Ensure the caller has the required `r_member_boost` (or `rw_member_boost`) permission and is querying posts they can boost. |
| 429 | Too Many Requests | The caller exceeded the `memberBoostStatus` rate limit. | Back off and retry the request later. |
| 500 | Internal Server Error | LinkedIn could not retrieve boost status from the backend service. | Retry the request. If the problem persists, contact LinkedIn support. |

## Initialize a boost

The `memberBoostInit` API initializes boost setup for a member-owned post. It returns the post's boost eligibility and lifecycle state, the sponsored account that will be billed, whether billing is already configured for that account, and an optional maximum total budget. This action can create a sponsored account or billing configuration as a side effect when one does not already exist.

```http
POST /memberBoostInit?action=init

{
  "targetPost": "{ugcPostURN/shareURN}"
}
```

### Request body schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `targetPost` | URN | The post to initialize. Supported URN types are `urn:li:ugcPost:{id}` and `urn:li:share:{id}`. | Yes |
| `accountUrn` | URN | Optional sponsored account URN. Used with `campaignUrn` in the manage-ad flow. | No |
| `campaignUrn` | URN | Optional sponsored campaign URN. When provided, the request loads the existing boost campaign instead of initializing a new boost (manage-ad flow). | No |
| `locale` | object | Optional object with `language`, `country`, and optional `variant`. Both the language and country/region values must be nonblank; otherwise the backend uses `en_US`. Available from 202611 version and onwards. | No |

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
| `value.billingUrl` | string | The LinkedIn-hosted billing URL, returned regardless of `billingConfigured` starting with version `202611`. Earlier versions omit this field. | No |
| `value.targetingEntities` | array[object] | The optional [targeting discovery](boost-targeting-and-audiences#discover-targeting-options) response. Available from 202611 version and onwards. | No |

### Sample request

::: moniker range="li-lms-2026-10"

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/memberBoostInit?action=init
```

```json
{
  "targetPost": "urn:li:ugcPost:1234567890"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/memberBoostInit?action=init' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "targetPost": "urn:li:ugcPost:1234567890"
}'
```

---

Note

When `billingConfigured` is `false`, billing setup is incomplete and boostPost fails until billing is set up. This API version doesn't return a billing URL. Billing is set up directly on LinkedIn; your application never collects payment details.

1. Redirect the member to `https://www.linkedin.com/campaignmanager/boost/billing/{account_id}?origin=partner`. Replace `{account_id}` with the numeric ID at the end of the `value.account` URN that init returned. For example, for `urn:li:sponsoredAccount:525337437`, use `525337437`.
2. After billing setup, call init again with the same request.
3. Continue to hydrate and post only after the new response returns `billingConfigured: true`.

::: moniker-end

::: moniker range="li-lms-2026-11"

Supply `locale` to request supported localized audience names. Discovery labels and options aren't guaranteed to be localized.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/memberBoostInit?action=init
```

```json
{"targetPost":"urn:li:ugcPost:1234567890","locale":{"language":"en","country":"US"}}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/memberBoostInit?action=init' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{"targetPost":"urn:li:ugcPost:1234567890","locale":{"language":"en","country":"US"}}'
```

---

::: moniker-end

### Sample response

The following example shows fields shared by both versions. Starting with version `202611`, Init also returns `billingUrl`, as shown in the billing example below.

```json
{
  "value": {
    "targetPost": "urn:li:ugcPost:1234567890",
    "account": "urn:li:sponsoredAccount:987654321",
    "billingConfigured": true,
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

::: moniker range="li-lms-2026-11"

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

The default Member Boost run schedule is five days. Use the `defaultRunSchedule` returned by Init rather than constructing a schedule from this default.

Invoice billing doesn't require a card wallet. Other accounts need business information and a bound supported card; unsupported wallet types and credit balances don't satisfy billing readiness. Init can create a default billing configuration, but `false` doesn't mean a new configuration was created. Your application never collects payment details.

::: moniker-end

### API error details

| HTTP status code | Error message | Description | Resolution |
| --- | --- | --- | --- |
| 400 | BAD\_REQUEST | The `targetPost` value is missing, malformed, or uses an unsupported URN entity type. Only `ugcPost` and `share` URNs are accepted. | Send a valid `urn:li:ugcPost:{id}` or `urn:li:share:{id}` value. |
| 401 | EMPTY\_ACCESS\_TOKEN | The request is missing an access token or uses an expired token. | Use a valid member access token. |
| 403 | ACCESS\_DENIED | The caller does not have the required `rw_member_boost` permission. | Request the `rw_member_boost` scope and retry with a properly provisioned application and token. |
| 404 | Service-provided message | The boost setup request references an entity the service couldn't find. | Check the supplied post, account, and campaign identifiers. |
| 422 | Service-provided message | A boost setup precondition isn't met, or a conflicting entity already exists. | Correct the condition described in the response before retrying. |
| 429 | TOO\_MANY\_REQUESTS | The caller exceeded the `memberBoostInit` rate limit. | Back off and retry the request later. |
| 500 | INTERNAL\_SERVER\_ERROR | The upstream boost service failed, or it returned an invalid response such as no sponsored account. | Retry later. If the issue persists, contact LinkedIn Developer Support with the request details. |

## Preview a boost

The `memberBoostHydrate` action previews targeting, forecast, and pricing for a hypothetical boost campaign in the Member Boost context. This is a read-only preview endpoint: it does not create sponsored entities, and it returns the echoed request inputs together with any available targeting, forecast, budget suggestion, and pricing data.

```http
POST /memberBoostHydrate?action=hydrate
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
POST https://api.linkedin.com/rest/memberBoostHydrate?action=hydrate
```

```json
{
  "account": "urn:li:sponsoredAccount:123456789",
  "goal": {"value": "ENGAGEMENT"},
  "totalBudget": {
    "amount": "50.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a product launch update"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/memberBoostHydrate?action=hydrate' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "account": "urn:li:sponsoredAccount:123456789",
  "goal": {"value": "ENGAGEMENT"},
  "totalBudget": {
    "amount": "50.00",
    "currencyCode": "USD"
  },
  "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a product launch update"
}'
```

---

### Sample response

```json
{
  "value": {
    "account": "urn:li:sponsoredAccount:123456789",
    "totalBudget": {
      "amount": "50.00",
      "currencyCode": "USD"
    },
    "runSchedule": {
    "start": 1791111100002,
    "end": 1791543100002
  },
  "productDescription": "Promoting a product launch update",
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
    "audienceCount": 125000,
    "forecast": {
      "spend": {
        "lowEnd": 4500,
        "highEnd": 5000
      },
      "impressions": {
        "lowEnd": 18000,
        "highEnd": 42000
      },
      "clicks": {
        "lowEnd": 110,
        "highEnd": 340
      }
    },
    "suggestedTotalBudgets": [
      {
        "amount": {
          "amount": "30.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": false
      },
      {
        "amount": {
          "amount": "50.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": true
      },
      {
        "amount": {
          "amount": "75.00",
          "currencyCode": "USD"
        },
        "isRecommendedBudget": false
      }
    ],
    "consumerPrice": {
      "campaignTotalBudget": {
        "amount": "50.00",
        "currencyCode": "USD"
      },
      "totalConsumerPrice": {
        "amount": "50.00",
        "currencyCode": "USD"
      }
    },
    "maxTotalBudget": {
      "amount": "500.00",
      "currencyCode": "USD"
    }
  }
}
```

::: moniker-end

::: moniker range="li-lms-2026-11"

`targetingCriteria` represents a suggested, custom, or saved audience. Custom targeting is supported from version `202611` onward.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Human-readable audience name, for example `Suggested audience`. |
| `type` | string | How the audience was created. For Boost, this is `SUGGESTED_AUDIENCE` (generated by LinkedIn) or `USER_AUDIENCE` (built by the advertiser). |
| `audienceCount` | long | Estimated number of LinkedIn members the audience could reach. Read-only. |
| `includeAll` | `Array<TargetingSegment>` | Match rules for inclusion. Members must match every entry to be targeted. Include a location facet with at least one value. Interface locale is optional; Boost adds a default language when omitted. |
| `excludeAny` | `Array<TargetingSegment>` | Optional rules for exclusion. Members who match any entry are excluded. |

Use `includeAll`, `excludeAny`, and `anyOf` for custom or [saved audiences](boost-targeting-and-audiences). These replace `include` and `exclude` structure in previous versions. Preview the selected criteria before sending them to Post.

For a suggested audience, advertisers can edit only locations and interface locales. Preserve all other facets when passing the criteria to Hydrate and Post. See [Audience editing rules](boost-targeting-and-audiences#audience-editing-rules) for saved-audience restrictions.

#### Targeting segment

| Field | Type | Description |
| --- | --- | --- |
| `facetUrn` | Urn | The facet, for example urn:li:adTargetingFacet:locations. Use the facet value from targetingEntities. |
| `facetName` | string | The facet's display name. Returned in responses. |
| `anyOf` | `Array<{urn, name, description}>` | The facet values. A member matches the entry if they match any value. In requests, send only urn. The name and description fields are filled in on responses. |

### Sample request

Use the account and schedule returned by Init; the timestamps below are illustrative. Member Boost doesn't allow a start on a future UTC day.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/memberBoostHydrate?action=hydrate
```

```json
{
  "account": "urn:li:sponsoredAccount:987654321",
  "goal": {"value": "BRAND_AWARENESS"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "productDescription": "Promoting a product launch update",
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
curl -X POST 'https://api.linkedin.com/rest/memberBoostHydrate?action=hydrate' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "account": "urn:li:sponsoredAccount:987654321",
  "goal": {"value": "BRAND_AWARENESS"},
  "runSchedule": {"start": 1794268800000, "end": 1794614400000},
  "productDescription": "Promoting a product launch update",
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

Hydrate returns a `value` wrapper with the resolved criteria and available preview fields. If `politicalDeclarationRequired` is `true`, collect an explicit declaration before Post. Absence isn't a confirmed `false`; don't use an absent flag to waive an otherwise required EU-targeting declaration. Evaluate declaration requirements for the audience you actually submit, not an earlier suggested audience. LinkedIn prohibits political advertising.

::: moniker-end

### Pricing credits

All versions can return `consumerPrice.totalApplicableCredit`. For a preview with a selected budget, the pricing portion can contain:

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
| 400 | Invalid `runSchedule` | Both `runSchedule.start` and `runSchedule.end` are required, and `end` must be after `start`. The schedule must cover at least 2 UTC days, counted inclusively. For Member Boost, `start` can't be later than the current UTC day. |
| 401 | Invalid or missing access token | The caller is not authenticated. |
| 403 | Missing permission scope | The caller does not have the required `rw_member_boost` permission for Member Boost preview access. |
| 404 | Referenced entity not found | Check the account and other identifiers described in the response message. |
| 422 | Preview precondition or conflict | Correct the condition described in the response before retrying the preview. |
| 429 | Rate limit exceeded | The caller exceeded the `memberBoostHydrate` rate limit. Back off and retry later. |
| 500 | Internal server error | LinkedIn could not complete the preview request. |

## Create a boost

The `memberBoostPost` API creates a boost for an eligible member-owned UGC post or share. This write action creates a sponsored campaign group, sponsored campaign, and sponsored creative, and returns the URNs of the newly created ads entities.

Use the `account` returned by a prior boost initialization call for the same post. This endpoint externalizes the target post, sponsored account, objective, total budget, targeting, run schedule, and, for `LEAD_GENERATION` boosts, call-to-action settings; other campaign settings rely on server-side defaults.

```http
POST /memberBoostPost?action=post
```

### Request body schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `targetPost` | URN string | Target post to boost. Supported URN types are `urn:li:ugcPost:{id}` and `urn:li:share:{id}`. | Yes |
| `account` | URN string | Sponsored account that funds the boost. This must be a `urn:li:sponsoredAccount:{id}` URN. | Yes |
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
POST https://api.linkedin.com/rest/memberBoostPost?action=post
```

```json
{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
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
curl -X POST 'https://api.linkedin.com/rest/memberBoostPost?action=post' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
-d '{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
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

For versions 202611 and above, Post adds the `politicalIntent.value` enum string for a required declaration. For a nonpolitical ad, use `NOT_POLITICAL` after collecting that declaration.

Important

Political intent declaration is a legal requirement when targeting EU countries. For more information, see [Political advertising in the European Union](https://www.linkedin.com/help/lms/answer/a8013156).

Omitting a required political declaration returns `400 Bad Request`. Declaring `POLITICAL` doesn't itself end the boost or prevent managing and updating the campaign. This API behavior doesn't override LinkedIn's prohibition on political advertising or imply approval to serve the ad.

For EU targeting, display the mandatory consent using the [required wording and presentation](../../integrations/ads/account-structure/create-and-manage-campaigns#campaign-schema), clearly presented and checked by default before submitting or activating the boost. Sending `NOT_POLITICAL` alone doesn't satisfy the consent requirement.

After previewing the chosen configuration and collecting any required declaration, submit it to Post. This example uses Germany targeting and a nonpolitical declaration; use the actual account, budget, schedule, and criteria from your flow.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/memberBoostPost?action=post
```

```json
{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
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
curl -X POST 'https://api.linkedin.com/rest/memberBoostPost?action=post' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
  "targetPost": "urn:li:ugcPost:1234567890",
  "account": "urn:li:sponsoredAccount:987654321",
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
| 400 | account must be a sponsoredAccount URN: {account} | The `account` parameter is not a sponsored account URN. | Pass a `urn:li:sponsoredAccount:{id}` value, typically from an earlier Boost initialization flow for the same post. |
| 400 | Unsupported goal: {goal} | The supplied objective is not one of the supported objective values. | Use one of the documented `goal.value` enum values. |
| 400 | Unsupported callToActionLabel: {callToActionLabel} | The supplied call-to-action label is not supported. | Use one of the documented `callToActionLabel.value` enum values. |
| 400 | BAD\_REQUEST | The `runSchedule` is missing a start or end, `end` is not after `start`, the schedule covers fewer than 2 UTC days (counted inclusively), or a Member Boost `start` is later than the current UTC day. | Send a valid `runSchedule`, for example the `defaultRunSchedule` returned by init. |
| 400 | BAD\_REQUEST | Starting with version `202611`, a required political declaration is missing. | Collect the advertiser's declaration and send it in `politicalIntent.value`. |
| 400 | BAD\_REQUEST | The total budget is below the minimum daily budget multiplied by the number of UTC run days, exceeds the maximum total budget, or uses a different currency from the ad account. | Use the limits returned by Hydrate and the account currency returned by Init. |
| 401 | EMPTY\_ACCESS\_TOKEN | The access token is missing, invalid, or expired. | Generate a valid member access token and resend the request. |
| 403 | ACCESS\_DENIED | The application or member does not have permission to create Boost campaigns. | Verify that your application has `rw_member_boost` and that the authenticated member can boost the target post. |
| 404 | Service-provided message | The create request references an entity the service couldn't find. | Verify the post and account identifiers. |
| 422 | Service-provided message | A create precondition isn't met, or a conflicting entity already exists. | Resolve the condition described in the response; don't retry unchanged. |
| 429 | TOO\_MANY\_REQUESTS | The caller exceeded the `memberBoostPost` rate limit. | Back off and retry the request later. |
| 500 | INTERNAL\_SERVER\_ERROR | LinkedIn could not complete the boost creation request. | Retry the request. If the issue persists, contact LinkedIn support with the request details. |

## Delete a boost campaign

::: moniker range="li-lms-2026-11"

The `memberBoostCampaign` delete resource is deprecated but remains available in versions `202610` and `202611`. Use [Manage boosts](manage-boosts) to retrieve, edit targeting and declarations, or delete an existing boost. For deletion, use `DELETE /rest/memberBoostManage/{campaignId}?account={encodedAccountURN}`.

::: moniker-end

The `memberBoostCampaign` resource deletes an existing Member Boost campaign. This action deletes the campaign; it doesn't pause it. Campaign authorization and deletion restrictions are enforced by the boost service.

Requires the `rw_member_boost` permission.

```http
DELETE /memberBoostCampaign/{campaignId}?account={encodedAccountURN}
```

### Request parameters

| Name | Description | Format | Required |
| --- | --- | --- | --- |
| `campaignId` | The ID of the boost campaign to delete, passed in the resource path. | Long | Yes |
| `account` | The sponsored account URN associated with the campaign. | URL-encoded URN.For example, `urn%3Ali%3AsponsoredAccount%3A987654321` | Yes |

### Sample request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/memberBoostCampaign/123456789?account=urn%3Ali%3AsponsoredAccount%3A987654321
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/memberBoostCampaign/123456789?account=urn%3Ali%3AsponsoredAccount%3A987654321' \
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
| 403 | Service-provided message | The caller isn't authorized to delete the boost. | Check the member's campaign access and `rw_member_boost` permission. |
| 404 | Service-provided message | The referenced campaign or account can't be found. | Verify the identifiers. |
| 422 | Service-provided message | A deletion precondition isn't met. | Resolve the condition described in the response before retrying. |
| 500 | INTERNAL\_SERVER\_ERROR | The service couldn't complete deletion. | Retry later; contact Developer Support if it persists. |