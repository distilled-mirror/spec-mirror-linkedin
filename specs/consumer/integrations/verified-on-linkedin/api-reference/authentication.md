# Authentication for Verified on LinkedIn APIs - LinkedIn | Microsoft Learn

Verified on LinkedIn APIs use OAuth 2.0 for authentication. The authentication method depends on which API you're calling.

## OAuth Flow by API

| API | OAuth Type | Member Consent | Tiers |
| --- | --- | --- | --- |
| `/identityMe` | 3-legged | ✅ Required | All tiers |
| `/verificationReport` | 3-legged | ✅ Required | All tiers |
| `/validationStatus` | 2-legged | ❌ Not required | Plus only |

## 3-Legged OAuth (Authorization Code Flow)

Used for `/identityMe` and `/verificationReport` APIs. Requires member consent and authorization.

### Quick Overview

1. **Redirect member to LinkedIn** for authorization
2. **Member grants permission** to your app
3. **LinkedIn redirects back** with authorization code
4. **Exchange code for access token**
5. **Call APIs** with the access token

Note

Partners may optionally include an OAuth 2.0 `state` parameter in their redirect URI to maintain session context, implement CSRF protection, or track requests. When used with Verified on LinkedIn verification flows, the `state` parameter is preserved and returned to the partner's registered redirect URI after verification completes.

### Required OAuth Scopes by Tier

| Scope | Development | Lite | Plus | Purpose |
| --- | --- | --- | --- | --- |
| `r_profile_basicinfo` | ✅ | ✅ | ✅ | Basic profile info (name, email, photo) |
| `r_verify` | ✅ | ✅ | ❌ | Verification categories only (Dev & Lite) |
| `r_verify_details` | ❌ | ❌ | ✅ | Detailed verification metadata (Plus only) + Verification categories |
| `r_primary_current_experience` | ❌ | ❌ | ✅ | Current job details (Plus only) |
| `r_most_recent_education` | ❌ | ❌ | ✅ | Education info (Plus only) |

Important

**Key Difference:**`r_verify` returns only verification categories (e.g., `["IDENTITY", "WORKPLACE"]`), while `r_verify_details` returns full metadata including verified names, timestamps, methods, and organization details.

### Token Characteristics

- **Access token lifetime:** 60 days
- **Refresh token lifetime:** 1 year
- **Refresh tokens:** Yes, included in response
- **Member consent:** Required once (unless scopes change)

### Complete Guide

For detailed implementation, see:

- **[Authorization Code Flow Guide](../../../../shared/authentication/authorization-code-flow)** – Complete 3-legged OAuth walkthrough
- **[Refresh Tokens Guide](../../../../shared/authentication/programmatic-refresh-tokens)** – Token refresh implementation

## 2-Legged OAuth (Client Credentials Flow)

Used for `/validationStatus` API (Plus tier only). No member consent required.

### Quick Overview

1. **Request access token** using client credentials
2. **Call API** with the access token
3. **Token expires in 30 minutes** – request new token as needed

### Required OAuth Scope

- `r_validation_status` – Bulk validation checks (Plus tier only)

### Token Characteristics

- **Access token lifetime:** 30 minutes
- **Refresh tokens:** No, request new token after expiry
- **Member consent:** Not required

### Complete Guide

For detailed implementation, see:

- **[Client Credentials Flow Guide](../../../../shared/authentication/client-credentials-flow)** – Complete 2-legged OAuth walkthrough

## Getting Started by Tier

### Development Tier

- **Scopes:**`r_profile_basicinfo`, `r_verify`
- Test with admin accounts only
- See [Quickstart Guide](../guides/quickstart) for setup instructions

### Lite Tier

- **Scopes:**`r_profile_basicinfo`, `r_verify` (same as Development)
- Access all member data (with consent)
- See [Upgrade to Lite Tier](../guides/upgrade-to-lite-tier) for setup instructions

### Plus Tier

- **Scopes:**`r_verify_details`, `r_profile_basicinfo`, `r_primary_current_experience`, `r_most_recent_education`
- Access to 2-legged OAuth for bulk validation
- See [Implementation Guide](../guides/implementation-guide) for setup instructions

## Common Questions

### Do tokens work across tier upgrades?

Yes! When you upgrade from Development to Lite or Lite to Plus:

- Existing access tokens remain valid
- Members don't need to re-authorize (unless you add new scopes)
- Only request new consent if adding scopes

### How do I add more scopes?

If you need additional OAuth scopes (e.g., upgrading to Plus tier):

1. Update your authorization URL with new scopes
2. Ask member to re-authorize
3. New tokens will include additional scopes

### What happens when tokens expire?

**3-legged OAuth (access token):**

- Use refresh token to get new access token
- No member interaction required

**Example: Refresh Token Request**

```bash
curl -X POST "https://www.linkedin.com/oauth/v2/accessToken" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'refresh_token=<REFRESH_TOKEN>' \
  --data-urlencode 'client_id=<CLIENT_ID>' \
  --data-urlencode 'client_secret=<CLIENT_SECRET>'
```

- See [Refresh Tokens Guide](../../../../shared/authentication/programmatic-refresh-tokens)

**2-legged OAuth:**

- Request new token using client credentials
- No user interaction involved
- Happens automatically in 30 minutes

## Best Practices

✅ **Store tokens securely** – Encrypt at rest, never expose in client-side code ✅ **Use refresh tokens** – Don't make users re-authenticate every 60 days ✅ **Request minimum scopes** – Only request what you need ✅ **Handle token expiry gracefully** – Implement automatic refresh logic ✅ **Validate redirect URIs** – Redirect URIs must match exactly with Developer Portal settings. The OAuth 2.0 `state` parameter is the only supported dynamic query parameter.

## Related Resources

### Authentication Guides

- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow)** – 3-legged OAuth
- **[Client Credentials Flow](../../../../shared/authentication/client-credentials-flow)** – 2-legged OAuth
- **[Refresh Tokens](../../../../shared/authentication/programmatic-refresh-tokens)** – Token refresh
- **[Developer Portal Tools](../../../../shared/authentication/developer-portal-tools)** – Token management

### API Reference

- **[Profile Details API](identity-me)** – Requires 3-legged OAuth
- **[Verification Report API](verification-report)** – Requires 3-legged OAuth
- **[Validation Status API](validation-status)** – Requires 2-legged OAuth (Plus only)

### Getting Started

- **[Quickstart Guide](../guides/quickstart)** – Get started in 5 minutes
- **[Implementation Guide](../guides/implementation-guide)** – OAuth best practices