# Credibility Signal V2 API (/credibilitySignalV2) - LinkedIn

The Credibility Signal V2 API allows trusted third-party partners to write credibility signals — such as scores, ratings, reviews, and badges — onto LinkedIn member profiles. Signals appear in the **Apps section** of a member's LinkedIn profile and are linked to the partner's LinkedIn Product Page.

Important

This API is currently in **Closed Beta**. Access is by invite-only from the LinkedIn Business Development team. See [Getting Started](../getting-started) for enrollment details.

## Endpoint

```http
https://api.linkedin.com/rest/credibilitySignalV2
```

## Methods

- POST – Create a Credibility Signal
- GET – Get a Credibility Signal by ID
- DELETE – Delete a Credibility Signal by ID
- PUT – Update a Credibility Signal

## Required Headers

All requests must include the following headers:

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `Bearer <ACCESS_TOKEN>` | OAuth 2.0 access token with `rw_credibilitySignals` scope |
| `LinkedIn-Version` | `202604` (`202609` or later required for `username`/`userAccountUrl`; `202610` or `202611` required for `offLinkedInDeliverables`) | API version |
| `X-Restli-Protocol-Version` | `2.0.0` | Rest.li protocol version |

## Schema

### Request Body Fields

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `entityType` | EntityType enum | The type of profile entity being created. Determines where the signal appears on the member's profile. Currently only `APP` is supported, which renders in the Profile Apps section. | Required |
| `issuer` | String | Unique identifier provided to the credibility signal issuer. Use your partner name as the issuer value (for example, `YOURPARTNERNAME`). | Required |
| `metadata` | JSON String | A JSON-encoded string containing the credential metadata fields. See Metadata Fields for the inner schema. | Required |
| `activityMetrics` | array[ActivityMetric] | Latest approved Activity metrics for the connected app. The array may contain at most two metrics. See [Activity Metrics](activity-metrics?context=linkedin/consumer/context) for the field schema and usage. | Optional |
| `username` | String | The member's username on the partner's platform. `APP` credibility signals only. Available starting `LinkedIn-Version``202609`. | Optional |
| `userAccountUrl` | String | URL of the member's account/profile on the partner's platform. `APP` credibility signals only. Available starting `LinkedIn-Version``202609`. | Optional |
| `offLinkedInDeliverables` | array[OffLinkedInDeliverable] | Partner-selected off-LinkedIn articles (zero to two) for the connected app. `APP` updates (`PUT`) only, for approved partners, with `LinkedIn-Version``202610` or `202611`. See [Articles](articles?context=linkedin/consumer/context) for the schema and usage. | Optional |

Note

`username` and `userAccountUrl` are strongly typed, top-level fields — unlike the other partner-reported attributes, they are not nested inside the `metadata` JSON string.

### Metadata Fields

The `metadata` field contains the following fields serialized as a JSON string, not as a nested JSON object. When constructing a request, serialize the metadata object to a string before assigning it to `metadata`. See the sample requests below for the escaped JSON format.

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `externalId` | String | The unique, immutable identifier for the member on the partner's platform. Must not change over time — use a stable user ID rather than a mutable username. Example: `"12345"`. | Required |
| `productVanityName` | String | The vanity name of the LinkedIn Product Page associated with this credential. Links the signal to a specific product under a company page. See Product Vanity Name Resolution. | Required |
| `capabilityTemplateId` | String | A pre-defined template identifier agreed upon between the partner and LinkedIn. Controls the visual layout and field mapping on the member's profile. Format: `{partner}_{sequence}`. | Optional |
| `isTopUser` | String (`"true"` or `"false"`) | Whether the member should receive a "Top User" badge on the App component in their profile. Default: `"false"`. | Optional |
| `topUserPercentile` | String | The member's percentile ranking compared to other users. Must be an integer between `1` and `100` inclusive. A value of `"10"` indicates the member is in the top 10% of all users. | Optional |

### EntityType

| Enumeration Name | Description |
| --- | --- |
| `APP` | The signal is displayed in the Apps section of the member's LinkedIn profile. This is the only supported entity type for third-party partner integrations. |

### Product Vanity Name Resolution

The `productVanityName` field links the signal to a LinkedIn Product Page. There are two approaches:

| Approach | Description | When to Use |
| --- | --- | --- |
| **Use existing product** | Navigate to the partner's Company Page on LinkedIn, find the product under the **Products** tab, and use the product's vanity name from the URL. | Partner already has a product listed on their LinkedIn Company Page. |
| **Use unlisted product** | LinkedIn engineering creates an unlisted product on behalf of the partner. An unlisted product is not displayed on the Company Page and is not discoverable through LinkedIn Search. | Partner does not want to create or maintain a public product listing. |

## POST – Create a Credibility Signal

Creates a new credibility signal on a LinkedIn member's profile.

```http
POST https://api.linkedin.com/rest/credibilitySignalV2
```

### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/credibilitySignalV2' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'LinkedIn-Version: 202609' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "issuer": "YOURPARTNERNAME",
    "metadata": "{\"productVanityName\":\"<partnerproductvanityname>\",\"capabilityTemplateId\":\"<predefinedcapabilitytemplateid>\",\"isTopUser\":\"false\",\"externalId\":\"<member_id_on_your_platform>\"}",
    "username": "<member_username_on_your_platform>",
    "userAccountUrl": "https://partner.example.com/users/<member_username_on_your_platform>"
  }'
```

### Sample Response

```http
HTTP/1.1 201 Created
Location: /credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}
```

The `{CREDIBILITY_SIGNAL_URN}` in the `Location` header is the ID used for subsequent GET, PUT, and DELETE operations.

## GET – Get a Credibility Signal by ID

Retrieves a credibility signal from a LinkedIn member's profile.

```http
GET https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}
```

### Sample Request

```bash
curl -X GET 'https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'LinkedIn-Version: 202609' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>'
```

### Sample Response

```http
HTTP/1.1 200 OK
```

```json
{
  "entityType": "APP",
  "metadata": "{\"externalId\":\"<member_id_on_your_platform>\",\"productVanityName\":\"<partnerproductvanityname>\",\"capabilityTemplateId\":\"<predefinedcapabilitytemplateid>\",\"isTopUser\":\"true\",\"topUserPercentile\":\"10\"}",
  "username": "<member_username_on_your_platform>",
  "userAccountUrl": "https://partner.example.com/users/<member_username_on_your_platform>"
}
```

## DELETE – Delete a Credibility Signal by ID

Removes a credibility signal from a LinkedIn member's profile.

```http
DELETE https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}
```

### Sample Request

```bash
curl -X DELETE 'https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'LinkedIn-Version: 202609' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>'
```

### Sample Response

```http
HTTP/1.1 204 No Content
```

## PUT – Update a Credibility Signal

Updates an existing credibility signal on a LinkedIn member's profile. Only the fields included in the request body are updated.

```http
PUT https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}
```

### Sample Request

```bash
curl -X PUT 'https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'LinkedIn-Version: 202609' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "issuer": "YOURPARTNERNAME",
    "metadata": "{\"externalId\":\"<member_id_on_your_platform>\",\"productVanityName\":\"<partnerproductvanityname>\",\"isTopUser\":\"true\"}",
    "username": "<member_username_on_your_platform>",
    "userAccountUrl": "https://partner.example.com/users/<member_username_on_your_platform>"
  }'
```

### Sample Response

```http
HTTP/1.1 204 No Content
```

## When to Send Credibility Signals

Send a credibility signal to LinkedIn in the following situations:

- A member creates or enables the credibility signals integration on your platform.
- A credibility signal's properties change (URL, score, rating, badge status, and so on).

Note

Access tokens for this API follow the standard OAuth model described in [Getting Started](../getting-started): they can expire and should be renewed using the refresh token flow as needed to continue updating credibility signals.

## Error Codes

| HTTP Status | Description | Resolution |
| --- | --- | --- |
| `400` | Bad request. A required parameter is missing or malformed. | Verify that `entityType`, `issuer`, and `metadata` are all present and correctly formatted. |
| `401` | Unauthorized. The access token is invalid or expired. | Refresh the access token using the refresh token flow. |
| `403` | Forbidden. The application does not have the required `rw_credibilitySignals` scope. | Ensure the member has granted consent and the scope is present in the token. |
| `404` | The specified credibility signal URN was not found. | Verify the URN returned from the POST response. |
| `426` | Upgrade Required. The specified `LinkedIn-Version` is deprecated or expired. | Update the request to use a currently supported `LinkedIn-Version` value. |
| `429` | Too many requests. The application has exceeded its daily rate limit. | Reduce request frequency. Contact your LinkedIn technical contact to review rate limit allocations. |
| `500` | Unhandled service error. | Retry with exponential backoff. Contact LinkedIn API support if the issue persists. |

For general API error handling guidance, see the [LinkedIn API Error Handling Guide](../../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context).

## Article integration

Articles can be added to existing connected-app (`APP`) signals for approved partners. See [Articles](articles?context=linkedin/consumer/context) for the request shape, supported API versions, and integration checklist. Contact your LinkedIn technical contact to confirm access for your application.

## Related Resources

- **[Overview](../overview)** – Product overview and use cases
- **[Getting Started](../getting-started)** – OAuth setup and token generation
- **[Profile Components API](profile-components)** – Create and manage deliverables associated with a connected app
- **[Activity Metrics](activity-metrics?context=linkedin/consumer/context)** – Add partner-validated activity statistics to a connected app
- **[FAQ](../faq)** – Rate limits, data storage, and integration questions
- **[Certification](../certification)** – Required test cases for production access
- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – 3-legged OAuth implementation
- **[Articles](articles?context=linkedin/consumer/context)** - Integration guidance for partner-selected off-LinkedIn articles.