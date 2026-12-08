# Verified on LinkedIn - FAQ - LinkedIn | Microsoft Learn

This comprehensive FAQ provides answers to common questions about integrating and using the **Verified on LinkedIn API**, including access, authentication, data returned, policy guidelines, and developer support.

## Getting Started

#### What is the Verified on LinkedIn API?

The **Verified on LinkedIn API** enables you to retrieve LinkedIn members' verified **identity** and **workplace** information after they grant explicit consent through OAuth 2.0. You can display the **"Verified on LinkedIn"** badge within your app to build trust and authenticity into your platform.

More than **80 million LinkedIn members** have confirmed their identity with a government-issued ID or verified their workplace using a company email. [Read more about LinkedIn verifications](https://www.linkedin.com/help/linkedin/answer/a1359065).

#### What are the different tiers?

LinkedIn offers three tiers of the Verified on LinkedIn API:

| Tier | Best For | Access | Cost | Rate Limits |
| --- | --- | --- | --- | --- |
| **Development** | Testing & prototyping | Developer app admins only | Free | 5,000/day |
| **Lite** | SMBs & startups | All LinkedIn members | Free | 5,000/day |
| **Plus** | Enterprise partners | All LinkedIn members + enhanced data | Contact us | Custom |

See [Overview](overview) for detailed tier comparison.

#### How do I choose which tier to use?

- **Development:** Start here to test the API with your admin account. Perfect for prototyping and learning.
- **Lite:** Ready for production with basic verification data. No cost, suitable for SMBs and startups.
- **Plus:** Enterprise-grade with detailed verification metadata, organization details, and bulk validation API. Requires business partnership.

#### What data does each tier return?

- **All Tiers:** Completed verification categories (`IDENTITY`, `WORKPLACE`), and a `verificationUrl` for members eligible to complete missing verifications.
- **Plus Tier Only:** Organization names, verification methods, verification timestamps, education data, and basic profile details.

Note

For extended metadata (organization details, verification methods, timestamps), use **Verified on LinkedIn Plus**. See [Overview](overview) for tier comparison.

#### What Member consent is required?

Members must **explicitly grant consent** via LinkedIn's OAuth 2.0 authorization flow before your app can access their verification data. Without consent, no data can be retrieved. Consent is required once unless you add new scopes.

#### Does the API share unverified or pending data?

No. The API only returns completed verification categories. Members who are not yet verified will receive a `verificationUrl` to complete the process on LinkedIn.

#### Can Members revoke access?

Yes. Members can revoke access anytime from their LinkedIn account settings at https://www.linkedin.com/mypreferences/d/data-sharing-for-permitted-services. After revocation, all subsequent API requests return `401 Unauthorized` until the member re-consents.

## OAuth & Authentication

#### Which OAuth scopes are required?

**Development & Lite Tiers:**

- `r_profile_basicinfo` – Basic profile information (name, email, profile URL, picture)
- `r_verify` – Verification categories only

**Plus Tier:**

- `r_verify_details` – Detailed verification status and metadata
- `r_profile_basicinfo` – Basic profile information
- `r_most_recent_education` – Most recent education details
- `r_primary_current_experience` – Current workplace information

Important

**Key Difference:**`r_verify` returns only verification categories (e.g., `["IDENTITY", "WORKPLACE"]`), while `r_verify_details` returns full metadata including verified names, timestamps, methods, and organization details.

#### How do I obtain access tokens?

Use the **OAuth 2.0 Authorization Code flow** to exchange an authorization code for an access token and refresh token.

**Token Characteristics:**

- **Access tokens** are valid for **60 days**
- **Refresh tokens** remain valid for **1 year** and can be used to obtain new access tokens without requiring member re-consent
- Member consent is required once (unless you add new scopes)

For detailed implementation, see [Authorization Code Flow Guide](api-reference/authentication).

#### Should I request all scopes at once?

**Yes.** Request all required scopes in a single authorization request to provide the best user experience and avoid multiple authorization prompts. This gives you:

- ✅ Single consent flow - Member authorizes once instead of multiple times
- ✅ Complete data access - Get all profile and verification data in one session
- ✅ Better UX - Avoid interrupting member with additional authorization requests
- ✅ Simplified implementation - No need to manage partial authorization states

#### What happens when my access token expires?

When an access token expires, API calls return `401 Unauthorized`. Use your refresh token to obtain a new access token without requiring the member to re-authorize. If the refresh token has also expired (after 1 year), the member must complete the OAuth flow again.

See [Authentication Guide](api-reference/authentication) for implementation details.

#### Do tokens work across tier upgrades?

Yes! When you upgrade from Development to Lite or Lite to Plus:

- Existing access tokens remain valid
- Members don't need to re-authorize (unless you add new scopes)
- Only request new consent if adding scopes

#### How do I add more scopes?

If you need additional OAuth scopes (e.g., upgrading to Plus tier):

1. Update your authorization URL with new scopes
2. Ask member to re-authorize
3. New tokens will include additional scopes

## API Integration

#### What endpoints should I use?

| **API** | **Purpose** | **Development** | **Lite** | **Plus** |
| --- | --- | --- | --- | --- |
| **[/identityMe](api-reference/identity-me)** | Profile data | Basic profile | Basic profile | Basic profile + job + education |
| **[/verificationReport](api-reference/verification-report)** | Verification status | Categories only | Categories only | Categories + Verification details |
| **[/validationStatus](api-reference/validation-status)** | Bulk validation | ❌ | ❌ | ✅ Validation statuses |

See [Release Notes](release-notes#current-api-versions) for the current version of each API endpoint.

#### What is the correct API request format?

```http
GET https://api.linkedin.com/rest/verificationReport
```

Use headers:

```http
LinkedIn-Version: {LATEST_VERSION}
Authorization: Bearer {ACCESS_TOKEN}
```

#### What should I do if the API returns a `verificationUrl`?

Display a **"Verify on LinkedIn"** button and redirect the member to the returned URL. After the member completes verification on LinkedIn, call `/verificationReport` again to refresh the updated verification categories.

Always re-query `/verificationReport` to obtain a **fresh**`verificationUrl` instead of reusing older links, as they may expire.

#### How can I require members to periodically re-verify?

Use the optional `verifiedWithinDays` query parameter when calling `/verificationReport`.

For example:

```http
GET /verificationReport?verifiedWithinDays=365
```

If an existing verification is older than the requested freshness window and the member is still eligible to re-verify the existing verification, the response includes a `verificationUrl` so the member can re-verify.

- Existing verification data continues to be returned and is not removed or invalidated.
- The `verifiedWithinDays` parameter only affects whether a `verificationUrl` is returned.
- No verification data is removed or invalidated.
- If the existing verification satisfies the requested freshness window, no re-verification is requested.

See the [/verificationReport API](api-reference/verification-report) for complete details.

#### Does Verified on LinkedIn support OAuth state?

Yes. The `state` parameter is the only supported dynamic query parameter in redirect URLs. It is excluded from redirect URL validation and preserved in the final redirect URL after verification. Partners can use `state` for CSRF protection, session continuity, and request tracking.

#### Can I store verification results?

You may **cache verification results temporarily** for performance optimization, but you must:

- Refresh them periodically to ensure accuracy
- Comply with LinkedIn's API Terms
- **Not store verification data indefinitely**

For Plus tier, see [Data Freshness Guide](guides/plus-tier/data-freshness) for best practices on keeping member data up-to-date.

#### Can I show badges for all users?

Only display the **"Verified on LinkedIn"** badge for users who have completed one or more verification categories, as indicated by the API response. Follow the [Branding & UX Guidelines](branding-ux-guidelines) for correct badge usage.

#### What are the rate limits?

| **Type** | **Limit** |
| --- | --- |
| **Per Application** | 5,000 requests per day |
| **Per member** | 500 requests per day |

If you exceed these limits, the API returns a **429 Too Many Requests** response.

#### What timeout should I use?

- **Standard endpoints** (`/identityMe`, `/verificationReport`): **5 seconds**
- **Bulk validation** (`/validationStatus`): **30 seconds**

#### How do I handle missing optional fields?

Some fields may be missing from API responses (e.g., email address, profile picture). Your implementation should:

- ✅ Handle missing optional fields gracefully
- ✅ Display fallback content when data is unavailable
- ✅ Log missing fields for debugging

#### How do I validate member ID uniqueness?

**This is critical for security.** You must validate that each `id` is unique in your system to prevent a single LinkedIn account from verifying multiple accounts on your platform.

**Best Practices:**

- ✅ Enforce uniqueness at the database level (UNIQUE constraint)
- ✅ Check for existing LinkedIn ID before saving new verification
- ✅ Log security alerts when duplicate attempts are detected
- ✅ Display clear error messages to members
- ✅ Provide support contact for legitimate edge cases

Note

Always use the `id` field (available since version 202510). The `userId` field will be deprecated in future versions and should only be used for temporary backward compatibility during migration from older API versions.

## Data Freshness & Push Notifications

#### How do I keep member data up-to-date?

**Plus tier only.** You have two options:

1. **Polling with `/validationStatus`** – Call the bulk validation API daily to check if member data has changed
2. **Push Notifications** – Receive real-time webhooks when member data changes

See [Data Freshness Guide](guides/plus-tier/data-freshness) for detailed implementation strategies.

#### What is the `/validationStatus` API?

The `/validationStatus` API (Plus tier only) allows you to bulk-check up to 500 members at once to see if their verification or profile data has changed. It returns status values:

- **`VALID`** – Data is current, no action needed
- **`INVALID`** – Data should be refreshed by calling `/verificationReport` and `/identityMe`
- **`VALID_WITH_UPDATES`** – Data is valid but member re-verified (optional refresh)

This reduces unnecessary API calls compared to polling individual members.

#### How do push notifications work?

Push notifications provide real-time updates when member data changes. To use them:

1. **Contact LinkedIn API Support** to set up webhooks for your application
2. **Receive `FEDERATED_MEMBER_DATA_STATUS_CHANGE` events** when member data changes
3. **Refresh data** by calling `/verificationReport` and `/identityMe` with the member's access token

Important

Push notifications indicate that changes exist—they do **not** contain the actual updated data. You must call the actual endpoints to retrieve the new data.

#### What should I do when I receive a push notification?

1. Check if `isAccessRevoked` is `true`:
    - If yes → Remove the member's data from your system
    - If no → Continue to step 2
2. Check the status fields in the notification:
    - **`INVALID`** → Must refresh data by calling `/verificationReport` and/or `/identityMe`
    - **`VALID_WITH_UPDATES`** → Optionally refresh to get latest data
    - **`VALID`** → No action needed
3. Call the appropriate endpoints with the member's access token
4. Update your stored data

#### What fields should I persist for data freshness?

To implement data freshness strategies, you must store:

| Field | Why It's Critical |
| --- | --- |
| **`id`** | Required for `/validationStatus` checks and push notifications |
| **`refresh_token`** | Needed to obtain new access tokens without member re-authorization |
| **`lastRefreshedAt`** | Timestamp to ignore stale notifications and avoid unnecessary API calls |

#### How do I implement polling with `/validationStatus`?

Polling involves two steps:

**Step 1: Check Status (2-legged OAuth, no member consent needed)**

- Call `/validationStatus` with up to 500 member `id`s in a single request
- Receive status for each member: `VALID`, `INVALID`, or `VALID_WITH_UPDATES`

**Step 2: Refresh Data (3-legged OAuth, member consent required)**

- For members with `INVALID` or `VALID_WITH_UPDATES` status only
- Call `/verificationReport` and `/identityMe` with the member's access token
- Store the updated data

This two-step approach minimizes API calls by only refreshing data for members who have changes.

#### How often should I poll for data changes?

**Recommended:** Once per day during off-peak hours.

**Best Practices:**

- ✅ Run polling during off-peak hours to minimize impact
- ✅ Batch requests (up to 500 members per call) to stay within rate limits
- ✅ Only call actual endpoints for members with `VALID_WITH_UPDATES` or `INVALID` status
- ✅ Implement exponential backoff for rate limit errors
- ✅ Store critical fields (`id`, `refresh_token`, `lastRefreshedAt`) before implementing polling

#### Is data freshness available for all tiers?

No. Data freshness strategies (polling and push notifications) are **Plus tier only**. Development and Lite tiers do not have access to `/validationStatus` or push notifications.

## Security & Data Handling

#### How should I store OAuth tokens?

**This is critical for security.** You must securely store OAuth access tokens and refresh tokens with encryption.

**Best Practices:**

- ✅ **Encrypt tokens** using AES-256-GCM or equivalent
- ✅ **Store in secure backend database** with proper access controls
- ✅ **Implement token rotation** and secure deletion policies
- ✅ **Never store tokens in client-side storage** (cookies, localStorage, sessionStorage)
- ✅ **Log access to tokens** for audit purposes

#### Why do I need to store refresh tokens?

Storing refresh tokens is necessary to generate new access tokens when needed to refresh member data without requiring the member to re-authorize. This enables you to keep member profile and verification information up-to-date through background processes.

#### What are the general security best practices?

- ✅ **Store tokens securely** – Encrypt at rest, never expose in client-side code
- ✅ **Use refresh tokens** – Don't make users re-authenticate every 60 days
- ✅ **Request minimum scopes** – Only request what you need
- ✅ **Handle token expiry gracefully** – Implement automatic refresh logic
- ✅ **Validate redirect URIs** – Must match exactly with Developer Portal settings
- ✅ **Implement CSRF protection** – Use state parameter in OAuth flow
- ✅ **Use HTTPS only** for all API calls

## Policy & Compliance

#### What are the approved use cases?

The API is designed for **trust enhancement**, not **regulatory compliance** or **eligibility decisions**. Approved use cases include:

| Category | Examples |
| --- | --- |
| **Trust & Safety** | Professional communities, networking platforms, online marketplaces, peer-to-peer exchanges |
| **Communities & Networks** | Event registration, professional conferences, community moderation, alumni groups |
| **Marketplaces** | Buyer/seller verification, freelance platforms, service-sharing, resale platforms |

#### What are the restricted use cases?

The API **cannot** be used for:

| Restricted Use Case | Reason |
| --- | --- |
| **Hiring or employment decisions** | Not an employment screening tool. Do not use to rank or approve candidates. |
| **Background checks** | Does not include criminal, financial, or government background data. |
| **Credit, loans, or insurance** | Not related to creditworthiness or insurability. |
| **Housing eligibility** | Cannot be used for rental or housing determinations. |
| **Fintech or banking KYC** | Not a regulated KYC/AML service. |
| **Government or regulated identity checks** | Not a substitute for official ID verification systems. |
| **Platform safety or risk scoring** | Should complement — not replace your platform's trust and risk systems. |

#### Can I use this API for background checks or credit decisions?

No. The API cannot be used for employment eligibility, credit scoring, housing, or any similar decision-making purposes.

#### Can I aggregate or resell LinkedIn verification data?

No. You may only use verification data **within your own app** for the member who granted consent. Aggregation, resale, or redistribution is **strictly prohibited**.

#### Is there a review process?

Yes. Verified on LinkedIn applications undergo automated and manual reviews. LinkedIn may request clarifications or revoke access for policy violations.

## Branding & UX

#### How should I display the "Verify on LinkedIn" button?

- **Purpose:** Routes members to LinkedIn to complete identity or workplace verification
- **Placement:** Display in contexts where verification is required
- **State:** Render only when the API response includes a valid `verificationUrl`
- **Label:** Button text must remain **"Verify on LinkedIn"**. No modifications such as "LinkedIn Verify" or "Verify via LinkedIn"
- **Do not cache:** Always use the latest `verificationUrl` from each API response

See [Branding & UX Guidelines](branding-ux-guidelines) for design specifications and asset downloads.

#### When should I display the "Verified on LinkedIn" badge?

Display the badge when:

- ✅ At least one verification type (Identity or Workplace) is completed
- ✅ After verification completes (no `verificationUrl` returned)

Do **not** display the badge when:

- ❌ Member is unverified or verification data is missing
- ❌ Data is from cached or manually entered sources

#### What design assets are available?

Official assets for the **"Verify on LinkedIn"** button and **"Verified on LinkedIn"** badge are available for partner use. [Download Asset Kit (.zip)](https://microsoft-my.sharepoint.com/:f:/g/personal/akvenkat_linkedin_biz/IgDcR3h0uU1BQYx2bdTMwz1nARGawuRnXX-fWGDPwC3eIps?e=wM3fTP)

#### What are the branding rules?

**Do's:**

- ✅ Use official assets from LinkedIn's API documentation
- ✅ Maintain proportional spacing and readable font sizes

**Don'ts:**

- ❌ Change text to "LinkedIn Verified", "LinkedIn Trusted", or any other non-approved language
- ❌ Alter badge colors or replace icons
- ❌ Show the badge before confirmation from API response
- ❌ Combine with other third-party verification marks

## Troubleshooting

#### Where can I get technical help?

For technical issues or troubleshooting, please **submit a [support ticket](https://www.linkedin.com/help/linkedin/ask/dsapi)** and include:

- App name and Client ID
- API endpoint and version
- Timestamp and sample request/response

#### What do I do if I get a `401 Unauthorized` error?

This typically means:

- Your access token has expired – Use your refresh token to get a new one
- Your refresh token has expired – Ask the member to re-authorize
- The member revoked access – Ask them to re-authorize from your app

#### What do I do if I get a `403 Forbidden` error?

Ensure your access token includes the required scopes:

- **Development/Lite:**`r_verify` and `r_profile_basicinfo`
- **Plus:**`r_verify_details`, `r_profile_basicinfo`, `r_most_recent_education`, `r_primary_current_experience`

#### What do I do if I get a `429 Too Many Requests` error?

You've exceeded rate limits. Check:

- **Per Application:** 5,000 requests per day
- **Per member:** 500 requests per day

Implement request throttling and caching to reduce API calls.

#### My redirect URI isn't working. What should I check?

Ensure your redirect URI exactly matches the one configured in your app settings in the Developer Portal. The match is case-sensitive and must include the protocol (http/https).

#### The `verificationUrl` returned is expired or invalid. What should I do?

Always re-query `/verificationReport` to obtain a **fresh**`verificationUrl` instead of reusing older links. URLs expire after a period of time.

#### How long does verification remain valid?

Verification categories reflect LinkedIn's **current record** for the member. If the member updates or removes their verification, the API response will reflect the change accordingly. This is why you should refresh verification data periodically.

#### How do I test my integration?

Follow these test scenarios:

- ✅ Test successful OAuth authorization
- ✅ Test member denies authorization (handle gracefully)
- ✅ Test token expiry and refresh
- ✅ Call `/identityMe` with valid token
- ✅ Call `/verificationReport` with valid token
- ✅ Test with fully verified members (IDENTITY + WORKPLACE)
- ✅ Test with partially verified members (IDENTITY only or WORKPLACE only)
- ✅ Test with unverified members
- ✅ Test error handling (invalid token, insufficient scopes, rate limits)

See [Implementation Guide](guides/implementation-guide) for detailed testing strategies.

## Tier-Specific Questions

#### How do I get started with Development tier?

Follow the [Development Tier Quickstart](guides/quickstart) (10 minutes). You can test with your admin account immediately.

#### How do I upgrade to Lite tier?

Follow the [Lite Tier Quickstart](guides/upgrade-to-lite-tier) (10 minutes). Your app will undergo application review before production access is granted.

#### How do I get access to Plus tier?

To request access to **Verified on LinkedIn Plus**, **[submit a partnership request](https://www.linkedin.com/help/linkedin/ask/VERIFIED_REQUEST?src=direct%2Fnone&amp;veh=direct%2Fnone)**. A member of **LinkedIn's Business Development team** will review and respond.

Plus tier includes:

- Enterprise-grade verification metadata
- Organization details and verification methods
- Timestamps for all verification events
- Bulk validation API (`/validationStatus`)
- Custom rate limits
- Dedicated support

#### What is the Plus tier certification process?

Enterprise partners integrating **Verified on LinkedIn Plus** complete a guided certification process with LinkedIn's **Partner Solutions Engineering (PSE)** team. During certification, you validate:

- OAuth integration and token handling
- Verification workflows and redirect flows
- UI display of verification badges
- Error handling and fallback behavior

See [Certification Requirements](guides/plus-tier/certification) for detailed guidance.

#### For technical issues, where do I go?

Continue to use the [Developer Support portal](https://www.linkedin.com/help/linkedin/ask/dsapi) for technical issues and troubleshooting.

## Related Resources

- [Overview](overview) - Product overview and tier comparison
- [API Reference](api-reference/authentication) - Complete API documentation
- [Implementation Guide](guides/implementation-guide) - Integration best practices
- [Branding & UX Guidelines](branding-ux-guidelines) - Button and badge usage
- [Release Notes](release-notes) - Version history and updates