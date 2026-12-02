# Boost analytics - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

All requests use the versioned REST base URL `https://api.linkedin.com/rest/`, require a member access token, and must include the `Linkedin-Version` header set to `202610` or a higher available version, and the `X-Restli-Protocol-Version: 2.0.0` header. For the full boost workflows, see [Member Post Boost](member-post-boost) and [Organization Post Boost](organization-post-boost).

## Permissions

| Permission | Description |
| --- | --- |
| `r_member_boost` | Retrieve boost status and analytics for the authenticated member's posts. |
| `rw_member_boost` | Initialize boost setup, preview a boost, and create boosts for the authenticated member's posts, including retrieving boost status and analytics. |
| `r_organization_boost` | Retrieve boost status and analytics for posts in the specified sponsoring organization's context. |
| `rw_organization_boost` | Initialize, preview, and create boosts for a sponsoring organization's posts, including retrieving boost status and analytics. |

## Retrieve boost analytics

The `boostAnalytics` API retrieves analytics for boosted posts owned by the authenticated member or by a sponsoring organization. The response externalizes a curated set of sponsored metrics shown on the boosted post: `impressions`, `clicks`, `clickThroughRate`, `reactions`, `comments`, `shares`, `follows`, and `approximateMemberReach`. Version `202610` returns flat post metrics with `spend` in USD. Version `202611` and later returns campaign-level metrics with `spendInLocalCurrency` in each ad account's currency, while `approximateMemberReach` remains at the post level.

Call `boostAnalytics` with `q=boostAnalytics` to retrieve one analytics record per requested target post. The response returns records in the same order as the `targetPosts` request list.

### Query parameters

| Name | Description | Format | Required |
| --- | --- | --- | --- |
| `q` | Finder name. Value must be `boostAnalytics`. | String | Yes |
| `targetPosts` | List of boosted post URNs to retrieve analytics for. The API accepts between 1 and 50 URNs. Supported URN entity types are `ugcPost` and `share`. | REST.li list of URNs.Example: `List(urn%3Ali%3Ashare%3A7325786486870552578, urn%3Ali%3AugcPost%3A7325786486870552579)` | Yes |
| `organization` | The sponsoring organization for Company Page analytics. Omit it for member analytics. An organization permission scope alone doesn't select this context. | URL-encoded organization URN, for example `urn%3Ali%3Aorganization%3A2414183`. | Company Page requests only |

### Response body fields

::: moniker range="li-lms-2026-10"

| Field name | Type | Description | Required |
| --- | --- | --- | --- |
| `elements[].targetPost` | URN | The boosted post URN that these analytics apply to. | Yes |
| `elements[].impressions` | Long | Number of ad impressions the boosted post received. | Yes |
| `elements[].clicks` | Long | Number of chargeable clicks the boosted post received. | Yes |
| `elements[].clickThroughRate` | Double | Click-through rate for the boosted post, calculated as `clicks / impressions`. | Yes |
| `elements[].reactions` | Long | Number of reactions on the boosted post. | Yes |
| `elements[].comments` | Long | Number of comments on the boosted post. | Yes |
| `elements[].shares` | Long | Number of shares (reshares) of the boosted post. | Yes |
| `elements[].follows` | Long | Number of new followers attributed to the boosted post. | Yes |
| `elements[].spend` | Object (MoneyAmount) | Total amount spent on the boost so far. The current response uses `USD`. | Yes |
| `elements[].approximateMemberReach` | Long | Approximate reach over up to the most recent 91 days. For boosts longer than 91 days, this covers only the last 91 days, not the boost's lifetime. Omitted when reach data is unavailable. It uses the maximum per-campaign reach, not a sum or deduplicated union across campaigns. | No |
| `paging` | Object | Pagination metadata for the response, including `count`, `start`, and `links`. | Yes |

::: moniker-end

::: moniker range="li-lms-2026-11"

Warning

Version `202611` and above replaces the flat post metric fields with a `campaigns` array. An empty array doesn't mean zero delivery or spend.

| Field | Type | Description |
| --- | --- | --- |
| `elements[].targetPost` | URN | The requested boosted post. |
| `elements[].approximateMemberReach` | Long, optional | The approximate post-level reach over up to the most recent 91 days. For boosts longer than 91 days, this covers only the last 91 days, not the boost's lifetime. Omitted when reach data is unavailable. It uses the maximum per-campaign reach, not a sum or deduplicated union across campaigns. |
| `elements[].campaigns` | Array | The campaign breakdown, with metrics for each campaign. |
| `campaigns[].campaign`, `campaigns[].account` | URN | The campaign and owning account, when campaign data is available. |
| `campaigns[].metrics` | Object | The campaign metrics: `impressions`, `clicks`, `clickThroughRate`, `reactions`, `comments`, `shares`, `follows`, and `spendInLocalCurrency`. |
| `campaigns[].metrics.spendInLocalCurrency` | MoneyAmount | Spend in the ad account's currency, with decimal-string `amount` and `currencyCode`. |

Don't add reach across campaigns: audiences can overlap. Don't combine monetary amounts with different currencies. The current reach approximation uses the maximum campaign reach, not a deduplicated sum.

Campaign metrics cover up to the past two years. Reach uses a separate reporting period of up to the most recent 91 days, including for boosts that have run longer. The API selects this period; requests don't accept a date range. Don't interpret missing reach as zero or the reported value as lifetime or two-year deduplicated reach.

An unboosted post isn't an error: the API returns `200 OK` with an empty `campaigns` array. Campaign data can also be unavailable, so an empty array alone doesn't establish zero delivery or spend.

::: moniker-end

::: moniker range="li-lms-2026-10"

### MoneyAmount object schema

| Field name | Type | Description | Required |
| --- | --- | --- | --- |
| `amount` | String (decimal) | Decimal string representing the spend amount. | Yes |
| `currencyCode` | String | ISO currency code. The current response value is `USD`. | Yes |

### Sample request for member post analytics

The following request uses member context.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/boostAnalytics?q=boostAnalytics&targetPosts=List(urn%3Ali%3Ashare%3A7325786486870552578,urn%3Ali%3AugcPost%3A7325786486870552579)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/boostAnalytics?q=boostAnalytics&targetPosts=List(urn%3Ali%3Ashare%3A7325786486870552578,urn%3Ali%3AugcPost%3A7325786486870552579)' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202610' \
-H 'Content-Type: application/json'
```

---

```json
{
  "elements": [
    {
      "targetPost": "urn:li:share:7325786486870552578",
      "impressions": 12845,
      "clicks": 326,
      "clickThroughRate": 0.0254,
      "reactions": 41,
      "comments": 9,
      "shares": 7,
      "follows": 12,
      "spend": {
        "amount": "37.42",
        "currencyCode": "USD"
      },
      "approximateMemberReach": 11890
    },
    {
      "targetPost": "urn:li:ugcPost:7325786486870552579",
      "impressions": 7540,
      "clicks": 188,
      "clickThroughRate": 0.0249,
      "reactions": 23,
      "comments": 4,
      "shares": 3,
      "follows": 6,
      "spend": {
        "amount": "21.15",
        "currencyCode": "USD"
      },
      "approximateMemberReach": 7012
    }
  ],
  "paging": {
    "count": 10,
    "start": 0,
    "links": []
  }
}
```

::: moniker-end

::: moniker range="li-lms-2026-11"

### Sample request for organization post analytics

For Company Page analytics, append `&organization=urn%3Ali%3Aorganization%3A2414183`. Omit `organization` for member analytics.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/boostAnalytics?q=boostAnalytics&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890)&organization=urn%3Ali%3Aorganization%3A2414183
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/boostAnalytics?q=boostAnalytics&targetPosts=List(urn%3Ali%3AugcPost%3A1234567890)&organization=urn%3Ali%3Aorganization%3A2414183' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

A response with campaign metrics can have the following shape. This example omits the optional post-level reach:

```json
{
  "elements": [
    {
      "targetPost": "urn:li:ugcPost:1234567890",
      "campaigns": [
        {
          "campaign": "urn:li:sponsoredCampaign:222222222",
          "account": "urn:li:sponsoredAccount:987654321",
          "metrics": {
            "impressions": 10000,
            "clicks": 250,
            "clickThroughRate": 0.025,
            "reactions": 30,
            "comments": 5,
            "shares": 4,
            "follows": 8,
            "spendInLocalCurrency": {
              "amount": "37.42",
              "currencyCode": "USD"
            }
          }
        }
      ]
    }
  ],
  "paging": {"count": 10, "start": 0, "links": []}
}
```

::: moniker-end

## API error details

| HTTP status code | Error message | Description | Resolution |
| --- | --- | --- | --- |
| 400 | BAD\_REQUEST | The request is malformed, contains no `targetPosts`, contains more than 50 `targetPosts`, or includes an unsupported URN entity type. | Provide 1 to 50 boosted post URNs and use only `urn:li:ugcPost:{id}` or `urn:li:share:{id}` values. |
| 401 | EMPTY\_ACCESS\_TOKEN | The request is missing a valid OAuth access token. | Include a valid member access token in the `Authorization` header. |
| 403 | ACCESS\_DENIED | The application or member token does not have the required permission to read Boost analytics. | Request the `r_member_boost` or `rw_member_boost` scope for member posts, or the `r_organization_boost` or `rw_organization_boost` scope for organization posts, and retry with an authorized member token. |
| 429 | TOO\_MANY\_REQUESTS | The caller exceeded the `boostAnalytics` rate limit. | Back off and retry the request later. |
| 500 | INTERNAL\_SERVER\_ERROR | LinkedIn couldn't process the analytics request. | Retry the request. If the issue persists, contact LinkedIn Developer Support. |