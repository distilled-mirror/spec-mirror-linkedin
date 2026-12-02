# Verification URL - LinkedIn | Microsoft Learn

## Overview

The `verificationUrl` is a dynamic link that directs members to complete identity or workplace verification on LinkedIn before returning to your application. It serves as the primary mechanism for resolving unverified states and for prompting members to re-verify when existing verifications no longer satisfy a requested freshness requirement.

The `/verificationReport` API may return a `verificationUrl` when:

- A member has not completed all available verifications.
- A member has completed only some available verifications.
- A member has existing verifications that are older than the requested `verifiedWithinDays` freshness window.

Your application should use this URL to redirect the member to LinkedIn so they can complete verification. Once verification is completed, call `/verificationReport` again to retrieve the updated status.

This step is critical to the integration flow, ensuring eligible members are prompted to verify rather than remaining unverified.

## Why the Verification URL Is Important

If your application only reads verification status but never surfaces the verification URL, many eligible members will remain unverified because they are never prompted to start the verification flow.

Using the verification URL enables your platform to:

- Prompt eligible members to complete LinkedIn verification
- Increase verified user coverage

Typical integration pattern:

1. Member signs in to your application
2. Your app calls /verificationReport
3. If `verificationUrl` exists, display a "Verify on LinkedIn" CTA
4. Redirect member to LinkedIn verification flow
5. Member completes verification
6. Your app fetches updated verification data
7. After successful verification, the member is brought back to your app based on the configured redirect URI

## When verificationUrl Appears

The `verificationUrl` is returned when the member is eligible to complete additional verifications or when an existing verification is older than the requested `verifiedWithinDays` freshness window.

More specifically:

- If `verificationCriteria` is provided as a query parameter on the `/verificationReport` GET request: it shows up if a member is eligible for those specific verifications.

    Example:

```http
GET /verificationReport?verificationCriteria=IDENTITY
```

- If no `verificationCriteria` query parameter is provided: it shows up when a member is eligible for any verification type.
- If the optional `verifiedWithinDays` query parameter is provided, the `verificationUrl` is also returned when an existing verification is older than the requested freshness window, allowing the member to re-verify. Existing verification data continues to be returned.

When it's absent:

- Member has completed all requested verifications and satisfies the requested freshness window, OR
- Member is not eligible for any additional verifications.

It may appear in the following situations:

| Member State | Verifications | `verificationUrl`Returned | Action Required |
| --- | --- | --- | --- |
| Fully Verified | All categories present | Not returned | Display verification badges |
| Verified, but verification older than `verifiedWithinDays` | Existing verification(s) present | Returned | Prompt the member to re-verify while continuing to display existing verification data |
| Partially Verified | Some categories present | Returned | Show completed badges + "Complete Verification" button |
| Not Verified | Empty array | Returned | Show "Verify on LinkedIn" button |
| Not Eligible | Empty array | Not returned | Member cannot verify (region/eligibility restrictions) |

Note

Member eligibility depends on factors like region, account status, and verification availability. See [LinkedIn Help Center](https://www.linkedin.com/help/linkedin/answer/a1631613) for eligibility details.

### Example 1: Development/Lite Tier - Fully Verified Member

Member has completed both verifications. No `verificationUrl` in response.

Request:

```bash
curl -X GET 'https://api.linkedin.com/rest/verificationReport' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

Response (Development/Lite Tier):

```json
{
  "verifications": ["IDENTITY", "WORKPLACE"],
  "id": "Yw-zU_kyua"
}
```

Try the `/verificationReport` API in Postman to explore verification states and metadata.

[![Try with Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-consumer-solutions/folder/krvx7mk/verification-report-api)

### Example 2: Development/Lite Tier - Unverified Member

Member has no verifications but is eligible. Response includes `verificationUrl`.

Request:

```bash
curl -X GET 'https://api.linkedin.com/rest/verificationReport?verificationCriteria=IDENTITY&verificationCriteria=WORKPLACE' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

Response (Development/Lite Tier):

```json
{
  "verifications": [],
  "id": "Yw-zU_kyua",
  "verificationUrl": "https://www.linkedin.com/trust/verification?isDeeplinkToCCT=true&verificationUrl=..."
}
```

### Example 3: Previously Verified Member Requiring Re-verification

Member has already completed verification, but the existing verification is older than the requested `verifiedWithinDays` freshness window. The response continues to include existing verification data and returns a `verificationUrl` so the member can re-verify.

Request:

```bash
curl -X GET 'https://api.linkedin.com/rest/verificationReport?verifiedWithinDays=15' \
  -H 'LinkedIn-Version: 202607' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}'
```

Response:

```json
{
  "lastRefreshedAt": 1785874373805,
  "id": "zy5ubopzH4",
  "verificationUrl": "https://www.linkedin.com/trust/verification?isDeeplinkToCCT=true&verificationUrl=https%3A%2F%2Fwww.linkedin.com%2Fverify%3FentryPoint%3Dfederation_external_api%26partnerId%3DAgFWe2YpiL316wAAAZ_OaFytE9qYJ-lSBK5yW%2522%253A%255B%2522WORK_EMAIL_ADDRESS%2522%252C%2522WORK_EMAIL_ADDRESS%2522%255D%257D",
  "verifications": [
    "IDENTITY",
    "WORKPLACE"
  ]
}
```

## How to Retrieve the Verification URL

The `verificationUrl` is returned when the member is eligible to complete additional verifications, or when an existing verification is older than the requested `verifiedWithinDays` freshness window.

Call the Verification Report API:

```http
GET https://api.linkedin.com/rest/verificationReport
```

Required headers:

```http
Authorization: Bearer {ACCESS_TOKEN}
LinkedIn-Version: {LATEST_VERSION}
```

Example response for a member who has not yet verified:

```json
{
  "verifications": [],
  "id": "Yw-zU_kyua",
  "verificationUrl": "https://www.linkedin.com/trust/verification?..."
}
```

Your application should use this URL to redirect the member to LinkedIn.

## Redirecting the Member to LinkedIn

When the member selects "Verify on LinkedIn", redirect them to the `verificationUrl`.

After successfully completing verification on LinkedIn, the member can be automatically redirected back to your application if a valid `redirectUri` is provided.

To enable automatic redirection:

- The `redirectUri` must exactly match one of the Authorized Redirect URLs configured in your LinkedIn Developer Portal
- The `redirectUri` parameter must be URL encoded before appending to the `verificationUrl`

Example:

```http
https://www.linkedin.com/trust/verification?...&redirectUri=https%3A%2F%2Fwww.example.com%2Fredirect
```

If the redirect configuration is invalid or missing, the member will remain on LinkedIn after verification and must manually return to your application.

Flow:

1. Your app redirects the member to the `verificationUrl`
2. Member completes verification on LinkedIn
3. If a valid `redirectUri` is configured correctly, LinkedIn redirects the member back to your application
4. Your app calls `/verificationReport` again to retrieve updated verification data
5. Your app resumes the member's session and displays updated verification state

If you want the member to return to your application after completing verification, append the `redirectUri` parameter to the `verificationUrl`, making sure that the `redirectUri` value is URL-encoded before appending.

Example:

### Example 1: Redirect URI Without State

Original redirect parameter:

```http
&redirectUri=https://www.example.com/redirect
```

URL-encoded redirect parameter:

```http
%26redirectUri%3Dhttps%3A%2F%2Fwww.example.com%2Fredirect
```

Final verification URL:

```http
https://www.linkedin.com/trust/verification?isDeeplinkToCCT=true&verificationUrl=https%3A%2F%2Fwww.linkedin.com%2Fverify%3FentryPoint%3Dfederation_external_api%26partnerId%3D...%26redirectUri%3Dhttps%3A%2F%2Fwww.example.com%2Fredirect
```

### Example 2: Redirect URI With State

Original redirect parameter:

```http
&redirectUri=https://www.example.com/redirect?state=abc123
```

URL-encoded redirect parameter:

```http
%26redirectUri%3Dhttps%3A%2F%2Fwww.example.com%2Fredirect%3Fstate%3Dabc123
```

Final verification URL:

```http
https://www.linkedin.com/trust/verification?isDeeplinkToCCT=true&verificationUrl=https%3A%2F%2Fwww.linkedin.com%2Fverify%3FentryPoint%3Dfederation_external_api%26partnerId%3D...%26redirectUri%3Dhttps%3A%2F%2Fwww.example.com%2Fredirect%3Fstate%3Dabc123
```

Registration Steps:

1. Go to LinkedIn Developer Portal
2. Select your application then navigate to Auth tab
3. Under Authorized redirect URLs, add your redirect URI
4. Save changes

Important

The redirectUri must exactly match a URL registered in your LinkedIn Developer App's Auth tab.

### Redirect URL Validation Requirements

LinkedIn validates the `redirectUri` against the Authorized Redirect URLs configured in your LinkedIn Developer Portal.

Validation requires an exact match of:

- Protocol (for example, `https`)
- Domain
- Path
- Any pre-registered query parameters

Wildcard or prefix matching is not supported.

The only exception is the OAuth 2.0 `state` parameter, which may vary per request and is ignored during validation.

### State Parameter Support

The OAuth 2.0 `state` parameter is the only supported dynamic query parameter.

Partners may append a `state` parameter to their `redirectUri` at runtime:

```http
https://example.com/callback?state=abc123
```

The `state` value:

- Does not need to be pre-registered
- Is ignored during redirect URL validation
- Is preserved and passed through to the final redirect URL after verification

If no `state` parameter is provided, the redirect URL is used as registered.

### Other Query Parameters

Query parameters other than `state` must be included in the registered redirect URL and must match exactly at runtime.

For example:

Registered URL:

```http
https://example.com/callback?source=web
```

Runtime URL:

```http
https://example.com/callback?source=web
```

Valid ✅

Runtime URL:

```http
https://example.com/callback?source=mobile
```

Invalid ❌

Runtime URL:

```http
https://example.com/callback?source=web&foo=bar
```

Invalid ❌

These examples fail because query parameters other than `state` differ from the registered URL.

### Redirection Failure Scenarios

Automatic redirection back to your application will not occur in the following scenarios:

- The provided `redirectUri` does not exactly match a URL registered in the LinkedIn Developer Portal
- The `redirectUri` parameter is missing
- The `redirectUri` parameter is empty
- The `redirectUri` value is not URL encoded correctly
- Additional query parameters (other than `state`) are present and do not match the registered URL

In these cases:

- The member will remain on the LinkedIn verification page after verification
- The member must manually return to your application
- Your application should handle this gracefully and instruct the member to return
- No error message is displayed explaining why the redirect failed

When no verification is present, display a clear call-to-action prompting the member to verify on LinkedIn.

Recommended messaging:

"We didn't find any verifications associated with your LinkedIn profile. Please verify on LinkedIn, then return to [YourAppName] to share the verification."

### Redirect URL Validation Examples

| Registered URL | Runtime URL | Result | Reason |
| --- | --- | --- | --- |
| `https://example.com/callback` | `https://example.com/callback` | ✅ Pass | Exact match |
| `https://example.com/callback` | `https://example.com/callback?state=XYZ123` | ✅ Pass | Exact match after removing `state` |
| `https://example.com/callback?fixed=val` | `https://example.com/callback?fixed=val&state=ABC` | ✅ Pass | Exact match after removing `state` |
| `https://example.com/callback` | `https://example.com/callback?other=val` | ❌ Fail | Non-`state` query parameter not present in the registered URL |
| `https://example.com/callback` | `https://example.com/other-path?state=XYZ` | ❌ Fail | Path mismatch |
| `https://example.com/callback` | `https://other.com/callback?state=XYZ` | ❌ Fail | Domain mismatch |

## After Verification Completes

After the member returns to your application, always call `/verificationReport` again to retrieve the latest verification state.

Do not rely on previously cached responses because:

- verification status may have changed
- verification URLs may expire
- verification URLs may be single-use

Recommended steps:

1. Call `/verificationReport`
2. Retrieve updated verification categories and metadata
3. Update your database
4. Display updated verification badges and timestamps

## Common Issues

| Issue | Cause | Resolution |
| --- | --- | --- |
| Member never verifies | Verification URL not shown | Display a "Verify on LinkedIn" CTA |
| Member stuck on LinkedIn | Missing or improperly encoded `redirectUri` | Append a correctly URL-encoded `redirectUri` parameter to `verificationUrl` |
| `verificationUrl` reused | URL expired | Fetch a new URL from `/verificationReport` |
| Verification not updating | API not re-called | Call `/verificationReport` again |
| Redirect fails | URL mismatch or unsupported query parameters | Use an exact match to the registered URL. Only the `state` parameter may vary at runtime. |

## Best Practices

Always fetch a fresh verification URL. Always call `/verificationReport` before displaying verification UI to ensure you have the latest verification state.

If your application requires members to periodically re-confirm their verification status, call `/verificationReport` with the optional `verifiedWithinDays` query parameter before displaying verification UI.

Do not cache or persist the URL.

Verification URLs:

- may expire
- may be single-use
- should always be retrieved from `/verificationReport`

## Related Resources

### APIs

- **[Profile Details API](../api-reference/identity-me)** – Get member profile information
- **[Verification Report API](../api-reference/verification-report)** – Get detailed verification metadata
- **[Validation Status API](../api-reference/validation-status)** – Bulk validation checks (Plus tier only)

### Guides

- **[Quickstart Guide](quickstart)** – Get started with the API
- **[Upgrade to Lite Tier](upgrade-to-lite-tier)** – Move to production
- **[Implementation Guide](implementation-guide)** – Best practices