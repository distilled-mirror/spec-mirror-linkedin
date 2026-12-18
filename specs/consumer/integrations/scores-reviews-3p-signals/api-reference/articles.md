# Off-LinkedIn Deliverables: Articles - LinkedIn

Important

**Status: available to approved partners.** Article updates are enabled in production. Existing access to the Credibility Signal V2 API does not establish access to Articles; confirm access for your application with your LinkedIn technical contact before you send article requests. Preview presentation in the profile UI is managed separately from accepting an update.

## Description

Articles let partners select up to two externally hosted articles for a member's connected external account. The integration extends the [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context) for `APP` entities; it does not introduce a separate Articles endpoint.

Partners submit article URLs. They do not supply preview titles, descriptions, images, publication dates, or internal content identifiers. Preview presentation is managed by LinkedIn and is separate from accepting an API update.

Articles are associated with a connected app. This integration does not create native LinkedIn articles, Featured entries, or Profile Components projects.

## Permissions and prerequisites

The Credibility Signal V2 API is in Closed Beta. See [Getting Started](../getting-started) for enrollment and authentication. Articles additionally require explicit confirmation from your LinkedIn technical contact.

| Permission | Description |
| --- | --- |
| `rw_credibilitySignals` | Read and manage connected-app data on behalf of the authorized member. The scope alone does not enable Articles. |

Before testing Articles, confirm:

- Your application is approved for the article use case and has the required `rw_credibilitySignals` scope with member authorization.
- The member has a connected `APP` credibility signal created through the Credibility Signal V2 API, and you have its identifier. Articles apply only to these records; they are not supported on legacy connected-account records.
- You are using a supported Articles API version (`202610` or `202611`) and an authorized test environment.
- Your article URLs and expected integration behavior have been reviewed with LinkedIn.

## Identify the member and connected account

An article update identifies the member through OAuth and the connected external account through the request URL. The article body does not select a LinkedIn member.

| Information | Supplied through | Meaning |
| --- | --- | --- |
| LinkedIn member | Member-authorized OAuth access token in the `Authorization` header | The member who granted your application permission to manage their connected-app data. Use that member's token for their requests. |
| Partner application | Application associated with the OAuth token | The authenticated application making the request. Do not send a developer-application identifier in the article body. |
| Partner-side account | `metadata.externalId` when establishing the connected-account signal | A stable account identifier on your platform, not a LinkedIn member ID. |
| Partner product | `metadata.productVanityName` when establishing the signal | The LinkedIn Product Page associated with the connected app. |
| Connected-account signal | Signal identifier in the PUT request URL | The existing connected account whose article list you are updating. Retain the identifier returned by the parent API. |
| Selected articles | `offLinkedInDeliverables` in the request body | The complete desired article list for that connected account. |

Do not send a `memberId`, `memberUrn`, client secret, or internal authorization context in the article request body. Client credentials are used in the server-side OAuth flow described in [Getting Started](../getting-started); resource requests use the resulting member access token.

For example, if a member authorizes your application and their account ID on your platform is `user1`, establish the connected-account signal for `user1` using that member's token. Retain the returned signal identifier with the matching member/account association. Use the same member's authorization when updating that signal; changing an identifier is not a way to act on behalf of another member.

### Example identifier

An illustrative connected-account signal identifier is:

```text
urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)
```

Here, `123` represents a product identifier and `user1` represents the partner-side account. The leading `0` is not the LinkedIn member ID. Use the returned identifier rather than constructing one from these example values.

When used as a path segment, the example identifier is URL-encoded:

```text
urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29
```

Do not double-encode an already encoded identifier.

## Establish the connected-account signal

This section describes the existing parent API setup, not article creation. If your integration already has the correct connected-account signal, reuse its identifier and skip creation.

1. Complete the member-authorized, three-legged OAuth flow with `rw_credibilitySignals`.
2. Create the `APP` signal without articles using the [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context).
3. Retain the returned signal identifier for subsequent updates.
4. Send article updates only after LinkedIn confirms Articles access for your application.

### Create the signal without articles

Replace the placeholders with your approved issuer, product vanity name, member token, and a version supported by the parent API. `user1` is an illustrative partner-side account ID.

```bash
curl -i -X POST 'https://api.linkedin.com/rest/credibilitySignalV2' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <SUPPORTED_PARENT_API_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "issuer": "<APPROVED_ISSUER>",
    "metadata": "{\"externalId\":\"user1\",\"productVanityName\":\"<PRODUCT_VANITY_NAME>\"}"
  }'
```

The parent API documents a `201 Created` response with a `Location` header. An illustrative response is:

```http
HTTP/1.1 201 Created
Location: /credibilitySignalV2/urn%3Ali%3AprofileCredibilitySignal%3A%280%2CAPP%3A%3Aurn%3Ali%3AstandardizedProduct%3A123%3A%3Auser1%29
```

This response describes connected-account creation only. It does not mean that articles were submitted, accepted, or enabled.

### Retrieve the connected-account signal

Use the returned identifier and the matching member's token:

```bash
curl -i -X GET \
  'https://api.linkedin.com/rest/credibilitySignalV2/<URL_ENCODED_CREDIBILITY_SIGNAL_URN>' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <SUPPORTED_PARENT_API_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0'
```

The parent API documents `200 OK` for a successful retrieval. The response describes the connected-account signal; do not use it as proof of article persistence or preview availability. Article fields are currently omitted from partner read responses.

## Update articles

Articles are updated on an existing connected-account signal:

```http
PUT https://api.linkedin.com/rest/credibilitySignalV2/{CREDIBILITY_SIGNAL_URN}
```

Use the existing signal identifier according to the parent API's identifier and URL-encoding conventions.

Do not include articles in a `POST` create request. Establish the connected-account signal using the existing creation flow without articles, then use the update operation after Articles is enabled. Individual article entries cannot be patched by index.

### Required headers

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `Bearer <access-token>` | Member-authorized OAuth 2.0 access token with the required scope. |
| `LinkedIn-Version` | `202610` or `202611` | Supported versions for Articles requests. |
| `X-Restli-Protocol-Version` | `2.0.0` | Rest.li protocol version. |
| `Content-Type` | `application/json` | Request body format. |

Send the article-update examples below only after LinkedIn confirms Articles access for your application. The preceding account-creation and retrieval examples use the existing parent API.

## Schema

### Credibility Signal field

`offLinkedInDeliverables` is an optional, top-level array on the update request. Do not put it inside the JSON-encoded `metadata` field or an `entries` wrapper.

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `offLinkedInDeliverables` | array[OffLinkedInDeliverable] | Complete desired article list for this connected account, containing zero to two entries. | No; omit to preserve existing articles. |

Always send `"entityType": "APP"` on updates to connected-app records, including updates that do not change articles. An update that includes `offLinkedInDeliverables` without `"entityType": "APP"` is rejected with `400`. `issuer` is not required for `APP` updates; it applies only to legacy, non-`APP` entity types, which do not support articles.

### OffLinkedInDeliverable

Each entry selects the `article` variant:

```json
{
  "article": {
    "articleUrl": "https://example.com/article-one"
  }
}
```

| Variant | Type | Description |
| --- | --- | --- |
| `article` | ArticleOffLinkedInDeliverable | The only article-input variant supported by this contract. |

### ArticleOffLinkedInDeliverable

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `articleUrl` | URL string | Absolute HTTP(S) article URL with a host, at most 2,048 characters. | Yes |

## Update rules

List behavior is:

| Request | Effect |
| --- | --- |
| Omit `offLinkedInDeliverables` | Preserve existing articles. |
| Supply one or two entries | Replace the entire article list with the supplied entries. |
| Supply `[]` | Clear the article associations without deleting the connected account. |
| Supply more than two entries | Reject the request; do not truncate the list. |
| Supply an identical URL string twice | Reject the request. |
| Change entry order | Preserve the newly submitted order in the stored list. |

URL strings are not normalized for duplicate detection. Do not rely on different spellings, redirects, or query parameters to represent distinct articles. URL syntax acceptance does not guarantee that content can be retrieved or displayed.

Stored list order does not establish a guarantee about when or how previews appear in the profile UI.

## Request examples

Each example includes the endpoint, headers, and complete request body. They all use the same existing connected-account signal and the matching member's access token. The example URLs are illustrative, not ingestion test fixtures.

| Placeholder | Replace with |
| --- | --- |
| `<MEMBER_ACCESS_TOKEN>` | A valid token for the member whose connected account is being updated. |
| `<URL_ENCODED_CREDIBILITY_SIGNAL_URN>` | The encoded identifier retained from connected-account creation. |
| `<CONFIRMED_ARTICLES_VERSION>` | `202610` or `202611`. Do not substitute a version from another feature. |

The resulting lists below describe the effect of a successful update.

### Add the first article

For a connected account with no article associations, send one entry:

```bash
curl -i -X PUT \
  'https://api.linkedin.com/rest/credibilitySignalV2/<URL_ENCODED_CREDIBILITY_SIGNAL_URN>' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <CONFIRMED_ARTICLES_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "offLinkedInDeliverables": [
      {
        "article": {
          "articleUrl": "https://example.com/article-one"
        }
      }
    ]
  }'
```

Intended resulting list: `article-one`. If articles already existed, this request replaces them; it does not append.

### Replace an article

To change a list that currently contains `article-one` and `article-two` so that it contains `article-one` and `article-three`, submit the complete desired list. The same whole-list rule applies to adding a second article, reordering, and removing one article: always send every article you want to keep, in the order you want.

```bash
curl -i -X PUT \
  'https://api.linkedin.com/rest/credibilitySignalV2/<URL_ENCODED_CREDIBILITY_SIGNAL_URN>' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <CONFIRMED_ARTICLES_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "offLinkedInDeliverables": [
      {
        "article": {
          "articleUrl": "https://example.com/article-one"
        }
      },
      {
        "article": {
          "articleUrl": "https://example.com/article-three"
        }
      }
    ]
  }'
```

Intended resulting list: `article-one`, `article-three`. The association with `article-two` is removed.

### Clear all articles

```bash
curl -i -X PUT \
  'https://api.linkedin.com/rest/credibilitySignalV2/<URL_ENCODED_CREDIBILITY_SIGNAL_URN>' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <CONFIRMED_ARTICLES_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "offLinkedInDeliverables": []
  }'
```

Intended resulting list: empty. This clears article associations only. It is not a request to delete the connected account or the externally hosted content. Use `[]`, not `null`, to express clearing.

### Update account metadata without changing articles

Omit `offLinkedInDeliverables` when the update is unrelated to articles. For example, an approved integration updating a member's Top User designation can send:

```bash
curl -i -X PUT \
  'https://api.linkedin.com/rest/credibilitySignalV2/<URL_ENCODED_CREDIBILITY_SIGNAL_URN>' \
  -H 'Authorization: Bearer <MEMBER_ACCESS_TOKEN>' \
  -H 'LinkedIn-Version: <SUPPORTED_PARENT_API_VERSION>' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "metadata": "{\"externalId\":\"user1\",\"productVanityName\":\"<PRODUCT_VANITY_NAME>\",\"isTopUser\":\"true\"}"
  }'
```

This updates account metadata without selecting the article list. `entityType` is still required. Existing article associations are intended to remain unchanged. The metadata-only operation follows the parent API's version requirements; it does not establish Articles availability.

Do not copy an article list into every unrelated update. See Refresh and retry behavior.

## Responses and error handling

### Availability errors

A request containing `offLinkedInDeliverables`, including an empty array, is rejected with `400 INVALID_ARGUMENT` when articles are not enabled for the member. Do not retry continuously or switch API versions to bypass the restriction. Confirm availability with your LinkedIn technical contact.

### Successful and error responses

A successful article update returns `204 No Content` with no response body, as for other Credibility Signal V2 updates. LinkedIn verified this with a `PUT` containing `entityType` and `offLinkedInDeliverables` using `LinkedIn-Version: 202610` and `202611`. Article-specific HTTP error mappings remain pending integration verification.

Even when an update succeeds, do not interpret its response as confirmation that profile previews are already visible. Preview presentation requires separate verification.

### Reading back articles

A `GET` on the connected-app signal does not return `offLinkedInDeliverables`, so a `204` followed by a `GET` does not show the stored articles. Do not use `GET` to confirm article changes.

### Troubleshooting

| Situation | What to check |
| --- | --- |
| Article request returns `400` with "offLinkedInDeliverables is not enabled for this request" | Confirm Articles enablement for the member. Do not retry continuously or switch API versions to bypass the restriction. |
| Authentication or permission error | Use the correct member's valid token, granted scope, and approved partner application. Your application must be the partner application associated with the product on the connected account; otherwise the update is rejected as not permitted. Changing body fields cannot change the authenticated member. |
| Signal is not found or cannot be accessed | Check the returned signal identifier, member/account association, and URL encoding. The connected account must exist as a Credibility Signal V2 `APP` record before articles are accepted; a missing or legacy-only record is reported as not found. Do not create another account signal automatically in response to an uncertain failure. |
| Invalid article input | Check the direct-array shape, `article` variant, required `articleUrl`, HTTP(S) URL with a host, URL length, two-item cap, and exact duplicates. |
| Timeout or processing error | Treat the outcome as uncertain and follow the agreed retry policy. Do not assume that no downstream work occurred. |
| GET response has no articles | Partner article readback is not currently available; this alone does not prove that stored associations are empty. |

For existing authentication and general API errors, see the [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context). Do not assume that its general retry guidance establishes safe retry behavior for article ingestion.

### Reading articles

Do not rely on article fields being returned by the partner API's GET or batch GET responses. Article readback is not currently available through those responses; verification instructions must be confirmed before partner testing.

## Refresh and retry behavior

The behavior of resending unchanged URLs, refreshing content at the same URL, and retrying an uncertain update is pending confirmation. A non-empty article list selects a full replacement and is processed again on every request, even if the URLs are unchanged, so do not assume that repeated requests are side-effect-free or that resending a URL guarantees a preview refresh. Include `offLinkedInDeliverables` only when you intend to change the article list.

An error or timeout does not establish that no downstream work occurred. Until LinkedIn supplies the article-specific retry policy, avoid automated article retries and coordinate uncertain outcomes with your LinkedIn technical contact. Do not use an article update as a polling mechanism for preview availability.

## Partner integration checklist

- Confirm Articles access, the API version, and the test environment with LinkedIn.
- Complete the parent API's authentication and connected-account setup.
- Prepare one- and two-article payloads using `articleUrl` and the direct array shape.
- Agree on refresh, retry, and error-handling behavior before enabling automated updates.
- In the authorized test environment, verify replacement, removal, clearing, and preservation when the field is omitted.
- Verify agreed error responses for invalid URLs, duplicate URLs, and more than two articles.
- Verify successful updates and profile presentation using the readback and UI checks provided by LinkedIn.
- Complete the applicable certification and launch review before production use.

## Related resources

- [Overview](../overview)
- [Getting Started](../getting-started)
- [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context)
- [Activity Metrics](activity-metrics?context=linkedin/consumer/context)
- [Certification](../certification)