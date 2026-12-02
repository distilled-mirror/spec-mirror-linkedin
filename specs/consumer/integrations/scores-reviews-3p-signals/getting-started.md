# Scores, Reviews and 3P Signals – Getting Started - LinkedIn | Microsoft Learn

This guide walks through configuring your application, obtaining OAuth credentials, and generating the tokens required to call the Credibility Signal V2 API.

## Prerequisites

Before you begin:

- Your developer application must be enrolled in the Scores, Reviews and 3P Signals Closed Beta. Provide your **Client ID** to your LinkedIn Business Development contact.
- Review the [data storage guidelines](https://www.linkedin.com/legal/l/api-terms-of-use) – profile data may only be stored for **24 hours**.
- Review the [API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use).

## Authentication

The Credibility Signal V2 API uses the standard **3-legged OAuth Authorization Code flow**. Member consent is required to write signals on their behalf.

### Permissions

The Connected Apps APIs require a single OAuth scope to read and manage connected app data on behalf of the member:

| Permission | Consent Text |
| --- | --- |
| `rw_credibilitySignals` | Update scores, reviews, achievements, and supporting media on your profile, company, and product pages |

### Scope → Endpoint Mapping

The `rw_credibilitySignals` scope covers all four Connected Apps endpoints:

| Scope | Endpoint | API |
| --- | --- | --- |
| `rw_credibilitySignals` | `https://api.linkedin.com/rest/credibilitySignalV2` | [Credibility Signal V2 API](api-reference/credibility-signal-v2) |
| `rw_credibilitySignals` | `https://api.linkedin.com/rest/profileComponents` | [Profile Components API](api-reference/profile-components) |
| `rw_credibilitySignals` | `https://api.linkedin.com/rest/profileImages` | [Images API](api-reference/images) |
| `rw_credibilitySignals` | `https://api.linkedin.com/rest/profileDocuments` | [Documents API](api-reference/documents) |

Important

New onboarding partners must start with the `credibilitySignalV2` endpoint and the `rw_credibilitySignals` scope. The same scope also authorizes the Profile Components, Images, and Documents endpoints listed above once a partner is onboarded.

## Generating Access Tokens

You can generate tokens using the [Token Generator Tool](https://www.linkedin.com/developers/tools/oauth/token-generator) in the Developer Portal, or manually via the steps below.

### Step 1 – Configure Your Application

1. Go to the [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps) and select your app.
2. Open the **Auth** tab.
3. Under **Authorized redirect URLs**, add your callback URL (for example, `https://your-companys-redirect.com/redirect`).

### Step 2 – Request an Authorization Code

Open the following URL in a browser, replacing `<CLIENT_ID>` and `<REDIRECT_URI>` with your application's values:

```
https://www.linkedin.com/oauth/v2/authorization?response_type=code&client_id=<CLIENT_ID>&redirect_uri=<REDIRECT_URI>&state=<STATE_VALUE>&scope=rw_credibilitySignals
```

Note

The `<REDIRECT_URI>` must exactly match a URL registered in your app's **Auth** tab (for example, `https://your-companys-redirect.com/redirect`). Additional scopes such as `openid`, `profile`, and `w_member_social` may be added if your integration requires them, but only request scopes that your application actively uses.

After signing in and granting consent, LinkedIn redirects to your callback URL with a `code` parameter in the URL. Copy this value.

### Step 3 – Exchange the Authorization Code for an Access Token

Replace `<CODE>`, `<CLIENT_ID>`, `<CLIENT_SECRET>`, and `<REDIRECT_URI>` with the appropriate values and run the following command:

```bash
curl --location --request POST 'https://www.linkedin.com/oauth/v2/accessToken' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=authorization_code' \
  --data-urlencode 'code=<CODE>' \
  --data-urlencode 'client_id=<CLIENT_ID>' \
  --data-urlencode 'client_secret=<CLIENT_SECRET>' \
  --data-urlencode 'redirect_uri=<REDIRECT_URI>'
```

**Sample Response:**

```json
{
  "access_token": "ABCABCABC...",
  "expires_in": 5183999,
  "refresh_token": "PQRPQRPQR...",
  "refresh_token_expires_in": 31536059,
  "scope": "rw_credibilitySignals"
}
```

| Field | Description |
| --- | --- |
| `access_token` | Bearer token used in all API requests. Keep this secure. |
| `expires_in` | Seconds until the access token expires. |
| `refresh_token` | Long-lived token used to obtain new access tokens. |
| `refresh_token_expires_in` | Seconds until the refresh token expires. |
| `scope` | Scopes granted by the member. |

### Step 4 – Use Refresh Tokens

Long-lasting access to the Credibility Signal V2 API is granted via **long-lived refresh tokens**. Use the refresh token to obtain new access tokens without requiring the member to re-authorize.

```bash
curl -X POST 'https://www.linkedin.com/oauth/v2/accessToken' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'refresh_token=<REFRESH_TOKEN>' \
  --data-urlencode 'client_id=<CLIENT_ID>' \
  --data-urlencode 'client_secret=<CLIENT_SECRET>'
```

Note

Your LinkedIn technical contact will inform you of the specific access grant, access token, and refresh token lifetimes configured for your integration.

For full details, see the [Refresh Tokens Guide](../../../shared/authentication/programmatic-refresh-tokens?context=linkedin/consumer/context).

## Making Your First API Call

Once you have an access token, you can create a credibility signal. See the [Credibility Signal V2 API Reference](api-reference/credibility-signal-v2) for the full endpoint specification.

**Minimal POST example:**

```bash
curl -X POST 'https://api.linkedin.com/rest/credibilitySignalV2' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'LinkedIn-Version: 202604' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  --data '{
    "entityType": "APP",
    "issuer": "YOURPARTNERNAME",
    "metadata": "{\"productVanityName\":\"<partnerproductvanityname>\",\"externalId\":\"<member_id_on_your_platform>\"}"
  }'
```

A successful response returns `HTTP 201 Created` with the new signal's URN in the `Location` header.

## Best Practices

✅ **Store tokens securely** – Encrypt at rest, never expose in client-side code ✅ **Use refresh tokens** – Avoid prompting members to re-authorize on every session ✅ **Request minimum scopes** – Only request `rw_credibilitySignals` and scopes actively used ✅ **Handle token expiry gracefully** – Implement automatic refresh logic ✅ **Validate redirect URIs** – Must match exactly with Developer Portal settings

## Related Resources

- **[Credibility Signal V2 API Reference](api-reference/credibility-signal-v2)** – Full endpoint documentation
- **[Authorization Code Flow Guide](../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – Complete 3-legged OAuth walkthrough
- **[Refresh Tokens Guide](../../../shared/authentication/programmatic-refresh-tokens?context=linkedin/consumer/context)** – Token refresh implementation
- **[Developer Portal Tools](../../../shared/authentication/developer-portal-tools?context=linkedin/consumer/context)** – Token generator and app management
- **[FAQ](faq)** – Common integration questions