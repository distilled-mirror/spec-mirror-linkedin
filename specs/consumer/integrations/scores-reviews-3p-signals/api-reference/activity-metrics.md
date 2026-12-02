# Activity Metrics - LinkedIn | Microsoft Learn

Activity metrics enable authenticated partner applications to provide recent, partner-validated statistics about a member's use of a connected app or engagement with a Project deliverable.

Activity metrics are supported through the [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context) for connected apps and through the [Profile Components API](profile-components?context=linkedin/consumer/context) for Projects.

Partners provide activity metrics through the strongly typed, top-level `activityMetrics` field. Activity metrics must not be encoded inside the Credibility Signal `metadata` field.

Each Activity metric contains:

- An `activityLabelKey` approved by LinkedIn during partner onboarding. The `activityLabelKey` denotes the type of activity metric data (for example, `followers`).
- A display-ready `displayValue`. For example, if the `activityLabelKey` is `followers`, the `displayValue` would be the number of followers.

A partner may have up to four activity metric keys for connected apps and four activity metric keys for Projects. These represent the possible activity metric keys the partner can use when issuing activity metrics for a member. These key sets are configured and ranked separately.

Each connected app or Project may contain zero, one, or two Activity metrics. Partners submit only the metrics selected for that member or Project. Request array order does not determine display order — LinkedIn orders metrics using the ranking configured during partner onboarding. The partner works with LinkedIn's Business Development team to agree on the approved metric keys and their priority order. This ranking is stored in LinkedIn's Product configuration and applies consistently across all members and Projects for that partner. This ensures each metric appears in a stable and predictable position across members and Projects, regardless of request order.

LinkedIn displays `displayValue` exactly as supplied. LinkedIn does not parse, reformat, compact, or localize this value.

When one or more valid metrics are present, LinkedIn may display the Activity section on the connected app or Project.

Important

This API is currently in **Closed Beta**. Access is by invite-only from the LinkedIn Business Development team. See [Getting Started](../getting-started) for enrollment details.

## Methods

- POST – Add Activity Metrics to a Connected App
- POST – Add Activity Metrics to a Project

Note

Activity metrics are provided as a field on the `credibilitySignalV2` and `profileComponents` resources — there is no dedicated `activityMetrics` endpoint. Updates follow the same PUT and partial-update conventions as those resources.

## Required Headers

All requests must include the following headers:

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `******` | OAuth 2.0 access token with `rw_credibilitySignals` scope |
| `LinkedIn-Version` | `202608` | API version |
| `X-Restli-Protocol-Version` | `2.0.0` | Rest.li protocol version |

## Schema

### Credibility Signal Schema Addition

The following field is added to the existing [CredibilitySignal](credibility-signal-v2?context=linkedin/consumer/context) schema:

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `activityMetrics` | array[ActivityMetric] | Latest approved Activity metrics for the connected app. The array may contain at most two metrics. | No |

### Project Schema Addition

The following field is added to the existing [Project](profile-components?context=linkedin/consumer/context#project-object) schema:

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `activityMetrics` | array[ActivityMetric] | Latest approved Activity metrics associated with the Project. The array may contain at most two metrics. | No |

### ActivityMetric Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `activityLabelKey` | string | LinkedIn-approved identifier for the Activity metric. LinkedIn uses the key to retrieve the localized label and determine display order. | Yes |
| `displayValue` | string | Display-ready value supplied by the partner. LinkedIn displays the value exactly as supplied without parsing, reformatting, or localizing it. | Yes |

## POST – Add Activity Metrics to a Connected App

Activity metrics are provided through the `activityMetrics` field when creating or updating a Credibility Signal V2 entity with an `entityType` of `APP`.

```http
POST https://api.linkedin.com/rest/credibilitySignalV2
```

### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/credibilitySignalV2' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "issuer": "CHESS-COM",
    "metadata": "{\"externalId\":\"user1\",\"productVanityName\":\"chess-com\"}",
    "activityMetrics": [
      {
        "activityLabelKey": "chessScore",
        "displayValue": "1,825"
      },
      {
        "activityLabelKey": "gamesPlayed",
        "displayValue": "4,100"
      }
    ]
  }'
```

### Sample Response

```http
HTTP/1.1 201 Created
Location: /credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29
x-restli-id: urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)
```

## POST – Add Activity Metrics to a Project

Activity metrics are provided through the `activityMetrics` field directly on the Project entity when creating or updating a Profile Component.

```http
POST https://api.linkedin.com/rest/profileComponents
```

### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "elements": [
      {
        "entity": {
          "project": {
            "title": {
              "localized": {
                "en_US": "Open Source Project"
              }
            },
            "connectedApplicationAttributes": {
              "profileCredibilitySignalUrn": "urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)"
            },
            "activityMetrics": [
              {
                "activityLabelKey": "numLikes",
                "displayValue": "2.3k"
              },
              {
                "activityLabelKey": "numForks",
                "displayValue": "187"
              }
            ]
          }
        }
      }
    ]
  }'
```

### Sample Response

```http
HTTP/1.1 200 OK
```

```json
{
  "elements": [
    {
      "status": 201,
      "id": "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))"
    }
  ]
}
```

## Updating Activity Metrics

Supplying `activityMetrics` replaces the complete existing Activity metric list.

When performing a partial update:

- Omitting `activityMetrics` preserves the existing metrics.
- Supplying an empty array clears all existing metrics.
- Supplying one or two metrics replaces the existing list with those metrics.

Only the latest values are retained. Historical values and time-series data are not stored.

The request is rejected if:

- More than two metrics are supplied.
- A metric key or display value is blank.
- The same metric key appears more than once.
- A metric key is not currently approved for the partner and entity type.

If an approved metric key is removed, LinkedIn stops accepting new values for that key and stops displaying previously stored values. Ranking changes apply immediately.

### Activity Metrics Update Examples

The `activityMetrics` field uses complete-list replacement semantics. Individual array elements cannot be patched by index or `activityLabelKey`. For every update, submit exactly the zero, one, or two metrics that should remain after the request. Omitting `activityMetrics` preserves the existing list; supplying an empty array clears the list. Request array order does not determine display order.

#### Connected App examples

##### Update an existing metric

To change the `displayValue` of `chessScore` while preserving `gamesPlayed`, submit both metrics with the new `chessScore` value.

```bash
curl -X PUT 'https://api.linkedin.com/rest/credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "activityMetrics": [
      {
        "activityLabelKey": "chessScore",
        "displayValue": "1,900"
      },
      {
        "activityLabelKey": "gamesPlayed",
        "displayValue": "4,100"
      }
    ]
  }'
```

##### Add a new metric

To add `gamesPlayed` when `chessScore` already exists, submit the existing metric and the new metric together.

```bash
curl -X PUT 'https://api.linkedin.com/rest/credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "activityMetrics": [
      {
        "activityLabelKey": "chessScore",
        "displayValue": "1,825"
      },
      {
        "activityLabelKey": "gamesPlayed",
        "displayValue": "4,100"
      }
    ]
  }'
```

##### Remove one metric

To remove `gamesPlayed` while preserving `chessScore`, submit only `chessScore`. Do not send a delete operation for the individual key.

```bash
curl -X PUT 'https://api.linkedin.com/rest/credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "activityMetrics": [
      {
        "activityLabelKey": "chessScore",
        "displayValue": "1,825"
      }
    ]
  }'
```

##### Clear all metrics

To remove every Activity metric while preserving the connected app, submit an empty `activityMetrics` array.

```bash
curl -X PUT 'https://api.linkedin.com/rest/credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "activityMetrics": []
  }'
```

##### Successful Connected App update response

```http
HTTP/1.1 204 No Content
```

#### Project examples

##### Update an existing metric

To change `numLikes` while preserving `numForks`, set `activityMetrics` to the complete desired list.

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$set": {
            "activityMetrics": [
              {
                "activityLabelKey": "numLikes",
                "displayValue": "2.5k"
              },
              {
                "activityLabelKey": "numForks",
                "displayValue": "187"
              }
            ]
          }
        }
      }
    }
  }'
```

##### Add a new metric

To add `numForks` when `numLikes` already exists, set `activityMetrics` to the existing metric plus the new metric.

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$set": {
            "activityMetrics": [
              {
                "activityLabelKey": "numLikes",
                "displayValue": "2.3k"
              },
              {
                "activityLabelKey": "numForks",
                "displayValue": "187"
              }
            ]
          }
        }
      }
    }
  }'
```

##### Remove one metric

To remove `numForks` while preserving `numLikes`, set `activityMetrics` to a list containing only `numLikes`.

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$set": {
            "activityMetrics": [
              {
                "activityLabelKey": "numLikes",
                "displayValue": "2.3k"
              }
            ]
          }
        }
      }
    }
  }'
```

##### Clear all metrics

To remove every Activity metric while preserving the Project, set `activityMetrics` to an empty array.

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: {version number in the format YYYYMM}' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$set": {
            "activityMetrics": []
          }
        }
      }
    }
  }'
```

##### Successful Project update response

```http
HTTP/1.1 204 No Content
```

Important

To preserve existing metrics, omit `activityMetrics` from the update. To change, add, remove, or clear metrics, always send the complete desired list. Do not submit duplicate `activityLabelKey` values, and do not rely on request array order for display order.

## Error Codes

| HTTP Status | Description | Resolution |
| --- | --- | --- |
| `400` | Bad request. More than two metrics were supplied, a metric key or `displayValue` was blank, the same key appeared more than once, or a metric key is not approved for the partner and entity type. | Verify the `activityMetrics` array contains at most two entries, each with a non-blank, unique, and approved `activityLabelKey`. |
| `401` | Unauthorized. The access token is invalid or expired. | Refresh the access token using the refresh token flow. |
| `403` | Forbidden. The application does not have the required `rw_credibilitySignals` scope. | Ensure the member has granted consent and the scope is present in the token. |
| `404` | The specified credibility signal or profile component URN was not found. | Verify the URN returned from the corresponding create response. |
| `426` | Upgrade Required. The specified `LinkedIn-Version` is deprecated or expired. | Update the request to use a currently supported `LinkedIn-Version` value. |
| `429` | Too many requests. The application has exceeded its daily rate limit. | Reduce request frequency. Contact your LinkedIn technical contact to review rate limit allocations. |
| `500` | Unhandled service error. | Retry with exponential backoff. Contact LinkedIn API support if the issue persists. |

For general API error handling guidance, see the [LinkedIn API Error Handling Guide](../../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context).

## Related Resources

- **[Overview](../overview)** – Product overview and use cases
- **[Getting Started](../getting-started)** – OAuth setup and token generation
- **[Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context)** – Create and manage a member's connected apps
- **[Profile Components API](profile-components?context=linkedin/consumer/context)** – Create and manage deliverables associated with a connected app
- **[FAQ](../faq)** – Rate limits, data storage, and integration questions
- **[Certification](../certification)** – Required test cases for production access
- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – 3-legged OAuth implementation