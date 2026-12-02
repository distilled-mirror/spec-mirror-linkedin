# Scores, Reviews and 3P Signals – FAQ - LinkedIn | Microsoft Learn

This FAQ covers common questions about integrating the Credibility Signal V2 API, including access, authentication, data handling, and rate limits.

## Getting Started

#### What is the Scores, Reviews and 3P Signals API?

The Scores, Reviews and 3P Signals API allows trusted third-party service providers to ingest credibility signals — such as scores, ratings, reviews, and badges — onto LinkedIn member profiles. Signals appear in the **Apps section** of a member's LinkedIn profile, linked to the partner's LinkedIn Product Page.

#### How do I get access?

This API is currently in **Closed Beta** and is available by invite-only from the LinkedIn Business Development and Product team. To request access, provide your **Client ID** or **Application ID** to your LinkedIn Business Development contact.

See [Getting Started](getting-started) for prerequisites and setup steps.

#### What developer products should I request?

In addition to the Scores, Reviews and 3P Signals Beta, you may optionally request access to the following products via the Developer Portal:

| Product | Use Case |
| --- | --- |
| **Sign In with LinkedIn using OpenID Connect** | Pull basic profile details for linking back to the member's LinkedIn profile. |
| **Share on LinkedIn** | Allow members to share a recent score or review as a LinkedIn post. |

## Authentication

#### What OAuth scope is required?

The `rw_credibilitySignals` scope is required. This scope grants permission to update scores, reviews, and achievements on the member's profile, company, and product pages.

#### What OAuth flow does this API use?

The Credibility Signal V2 API uses **3-legged OAuth (Authorization Code flow)**. Member consent is required.

See [Getting Started](getting-started) for step-by-step instructions.

#### How long do tokens last?

Token lifetimes are determined per-integration during the beta. Your LinkedIn technical contact will confirm the access grant, access token, and refresh token durations configured for your application.

#### What are refresh tokens used for?

Long-lived refresh tokens allow your platform to obtain new access tokens without requiring the member to re-authorize. This supports ongoing, background signal updates after the initial member consent.

See the [Refresh Tokens Guide](../../../shared/authentication/programmatic-refresh-tokens?context=linkedin/consumer/context) for implementation details.

## Data Storage

#### How long can I store profile data?

You may store profile data retrieved via LinkedIn APIs for up to **24 hours**. Refer to [LinkedIn's data storage guidelines](https://www.linkedin.com/legal/l/api-terms-of-use) for full requirements.

#### Can I cache credibility signal data?

You may temporarily retain signal data for operational purposes within the 24-hour limit. You must not persist LinkedIn member profile data beyond this window.

## Rate Limits

#### What are the rate limits for this API?

Rate limits are not published for this beta. During the beta phase, LinkedIn will work directly with each partner to establish an appropriate daily rate limit.

Note

Contact your LinkedIn technical contact to discuss rate limit allocations for your integration.

#### What happens if I exceed my rate limit?

The API returns `HTTP 429 Too Many Requests`. Implement request throttling and exponential backoff to stay within your allocated limits.

## API Behavior

#### When should I send a credibility signal?

Send a signal when:

- A member creates or enables the credibility signals integration on your platform.
- A signal's properties change (score, rating, badge status, URL, and so on).

#### What `entityType` values are supported?

Currently only `APP` is supported. Signals with `entityType: APP` render in the **Apps section** of the member's LinkedIn profile.

#### What is the `productVanityName` field?

The `productVanityName` links the credibility signal to a specific LinkedIn Product Page. If your organization does not have a public product listing, LinkedIn engineering can create an unlisted product on your behalf. Contact your LinkedIn technical contact for assistance.

#### What is the `externalId` field?

The `externalId` is the unique, stable identifier for the member on your platform. It must not change over time — use a persistent user ID rather than a mutable username. LinkedIn uses this field to correlate signals with the correct member.

#### What is the `capabilityTemplateId` field?

A pre-defined template agreed upon between your organization and LinkedIn. The template controls the visual layout and field mapping of the signal on the member's profile. Your LinkedIn technical contact will provide the correct `capabilityTemplateId` value during onboarding.

#### What does `isTopUser` do?

When set to `"true"`, LinkedIn displays a visual "Top User" badge on the App component in the member's profile, highlighting the member as a top user of your platform. The default is `"false"`.

#### What does `topUserPercentile` represent?

An integer between `1` and `100` indicating the member's percentile rank relative to all users on your platform. A value of `"10"` means the member is in the top 10%.

#### Can I delete a signal?

Yes. Use the [DELETE endpoint](api-reference/credibility-signal-v2#delete--delete-a-credibility-signal-by-id) with the signal's URN, which is returned in the `Location` header of the original POST response.

## Troubleshooting

#### I received a `401 Unauthorized` error. What should I do?

This typically means the access token is invalid or expired. Use your refresh token to obtain a new access token. If the refresh token has also expired, the member must complete the OAuth flow again.

#### I received a `403 Forbidden` error. What should I do?

Verify that the access token includes the `rw_credibilitySignals` scope. If the scope is missing, the member must re-authorize with the required scope included.

#### I received a `404 Not Found` error on DELETE. What should I do?

Verify that you are using the correct signal URN from the `Location` header returned by the POST response.

## Related Resources

- **[Overview](overview)** – Product overview and use cases
- **[Getting Started](getting-started)** – OAuth setup and token generation
- **[API Reference](api-reference/credibility-signal-v2)** – Full endpoint documentation
- **[Certification](certification)** – Required test cases for production access
- **[LinkedIn API Error Handling](../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context)** – General error handling guidance