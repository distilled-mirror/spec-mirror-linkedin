# Verified on LinkedIn – Lite Tier - LinkedIn | Microsoft Learn

The Lite tier provides production access to the Verified on LinkedIn APIs, allowing applications to access verification data for all LinkedIn members.

Warning

**Deprecation Notice:** The Lite tier is no longer available for new developers to request. Developers who currently have access to the Lite tier will continue to have access until further notice. No action is required for existing developers.

## Lite Tier Capabilities

The table below summarizes **what the Lite tier includes and what it does not**—covering access level, API availability, and feature limitations.

| Capability / API Access | Lite Tier | Notes |
| --- | --- | --- |
| Production access | Available | Can be used to serve real end users |
| Access to all LinkedIn members | Available | Not limited to application administrators |
| API: `/identityMe` | Available | Profile and verification-linked identity data |
| API: `/verificationReport` | Available | Verification categories |
| Bulk validation API: `/validationStatus` | Not available | Plus tier only |
| Advanced profile data (education, jobs) | Not available | Plus tier only |
| Detailed verification metadata (timestamps) | Not available | Plus tier only |

### API Access

| Endpoint | Available | Response Data |
| --- | --- | --- |
| [/identityMe](../api-reference/identity-me) | Yes | Basic profile (name, email, photo, profile URL) |
| [/verificationReport](../api-reference/verification-report) | Yes | Verification categories only |
| [/validationStatus](../api-reference/validation-status) | Not available | Plus tier only |

### OAuth Scopes

| Scope | Available | Purpose |
| --- | --- | --- |
| `r_profile_basicinfo` | Yes | Basic profile information |
| `r_verify` | Yes | Verification categories (not detailed metadata) |

For OAuth scopes and rate limits, see the API reference documentation:

- [/identityMe](../api-reference/identity-me)
- [/verificationReport](../api-reference/verification-report)

## Configure Production Settings

If you already have Lite tier access, configure your production environment as follows:

### Verify OAuth Scopes

Ensure these scopes are authorized:

- `r_profile_basicinfo` - Basic profile info
- `r_verify` - Verification status

### Add Production Redirect URIs

1. Go to **Auth** tab
2. Under **Authorized redirect URLs**, add your production URLs:
    - `https://yourdomain.com/auth/linkedin/callback`
    - `https://yourdomain.com/oauth/callback`

Warning

Only HTTPS URLs are allowed. HTTP URLs will be rejected.

### Secure Your Credentials

- ✅ Store Client Secret in environment variables or secret manager
- ✅ Never commit credentials to version control
- ✅ Use different credentials for staging and production
- ✅ Implement token encryption at rest

## Deploy to Production

### OAuth Flow

Use the standard OAuth 2.0 authorization flow with the required scopes:

```javascript
// OAuth flow for accessing LinkedIn member data
const authUrl = `https://www.linkedin.com/oauth/v2/authorization?response_type=code&client_id=${clientId}&redirect_uri=${redirectUri}&scope=r_profile_basicinfo%20r_verify&state=${state}`;
```

### Test with Real Users

1. Have non-admin LinkedIn members test your integration
2. Verify OAuth consent flow works correctly
3. Test API calls return expected data
4. Verify verification badges display correctly

### Monitor API Usage

Track your API usage to stay within rate limits:

- **Application-level:** 5,000 calls/day
- **Member-level:** 500 calls/day per member

Tip

Implement caching and token refresh to optimize API usage. See [Implementation Guide](implementation-guide) for best practices.

## Call the APIs

Use the following APIs to retrieve profile and verification information.

### Get Profile Data

```bash
curl -X GET 'https://api.linkedin.com/rest/identityMe' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

### Get Verification Report

```bash
curl -X GET 'https://api.linkedin.com/rest/verificationReport' \
  -H 'Authorization: Bearer {ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

**Sample Response:**

```json
{
  "id": "abc123",
  "verifications": ["IDENTITY", "WORKPLACE"]
}
```

Quickly validate your integration using the Verified on LinkedIn Postman collection.

[![Try with Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-consumer-solutions/collection/3uh4135/verified-on-linkedin)

## Production Best Practices

### Security

- ✅ Encrypt tokens at rest
- ✅ Use HTTPS only
- ✅ Implement CSRF protection (state parameter)
- ✅ Rotate secrets regularly

### Performance

- ✅ Cache API responses appropriately
- ✅ Implement token refresh before expiry
- ✅ Use exponential backoff for retries
- ✅ Monitor rate limits

### User Experience

- ✅ Follow [branding guidelines](../branding-ux-guidelines)
- ✅ Handle unverified members gracefully
- ✅ Provide clear consent messaging
- ✅ Test mobile responsiveness

Tip

For comprehensive production guidelines, see [Implementation Guide](implementation-guide).

## When You Need Additional Capabilities

### Consider Plus Tier When:

✅ Need detailed verification metadata (timestamps, methods) ✅ Need education and job title data ✅ Need bulk validation API (`/validationStatus`) ✅ Enterprise-scale requirements

### How to Get Plus Tier Access

Plus tier requires partnership discussions with LinkedIn. Contact your LinkedIn representative or visit the [Plus Tier Guide](plus-tier/certification) for more information.