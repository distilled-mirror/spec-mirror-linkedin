# Quickstart on Development Tier - LinkedIn | Microsoft Learn

Get started quickly with the **Verified on LinkedIn APIs in 10 minutes** using the Development tier. This tier is designed for rapid prototyping and internal testing using **your own LinkedIn administrator accounts**.

Warning

This version of the API is not available to request. New access and upgrade options will be announced soon. All Developers currently using this tier will continue to have access until further notice.

## Development Tier Capabilities

The table below summarizes **what the Development tier includes and what it does not**—covering access, usage limits, and available APIs.

| Capability / API Access | Development Tier | Notes |
| --- | --- | --- |
| Access to your own admin accounts | Available | Only app administrators can be queried |
| Access to all LinkedIn members | Not available | Requires Lite or Plus tier |
| Use in production | Not allowed | Intended only for testing |
| 3-legged OAuth testing | Yes | Full OAuth flow supported |
| UI badge integration testing | Yes | For development environments only |
| API: `/identityMe` | Available | Basic profile info (name, email, photo, profile URL) |
| API: `/verificationReport` | Available | Verification categories only |
| API: `/validationStatus` | Not available | Plus tier only (bulk validation) |
| Cost | Free | For testing purposes |

For full tier details, see [Overview](../overview).

## Start Building Now

### Prerequisites

Before you begin, you’ll need:

- A [LinkedIn account](https://www.linkedin.com/)
- Add at least one verification (Identity or Workplace) at [linkedin.com/verify](https://www.linkedin.com/verify) to your profile to test the verification APIs with real data.

### Step 1: Create Developer Application (2 minutes)

Create a LinkedIn developer application to get your API credentials and enable the Verified on LinkedIn product in the Developer Portal.

Follow these steps:

1. Go to the [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps)
2. Click **Create app**
3. Fill in the required fields and create your application

##### How to Create a Developer Application and Add an API

Note

**App logo requirement:** The logo must be a **square image**, and **at least one dimension must be 100px or larger**. If you don’t have a logo ready, you can use a temporary demo logo for quick setup.

**Download a sample demo logo:**[Download demo app logo](../../../../media/voli-basic/demo_app_logo.png)

This is the starting point for both Development and Lite tier integrations.

- When to complete: before requesting Development or Lite tier access
- Learn more about [Verified on LinkedIn](https://about.linkedin.com/verified-on-linkedin)
- Related docs: [Overview](../overview), [Upgrade to Lite tier](upgrade-to-lite-tier).

### Step 2: Request Development Tier Access (1 minute)

1. In your new app, go to the **Products** tab
2. Find **Verified on LinkedIn** in the product list
3. Click **Request access**
4. Review and accept **Terms and Conditions**
5. **Automatic approval** - Refresh page after 1-2 minutes to see status change

Note

Development tier is provisioned automatically. No review required!

### Step 3: Get Your Credentials (1 minute)

1. Go to the **Auth** tab in your app
2. Copy these credentials (you'll need them):
    - **Client ID**
    - **Client Secret**

Warning

Keep your **Client Secret** secure. Never expose it in client-side code or public repositories.

### Step 4: Test with Sample App (Optional)

This video walks you through using the sample application to test the Verified on LinkedIn APIs end-to-end — including running the OAuth flow, reviewing verification responses, and seeing how badges appear in UI examples. It’s an easy way to validate your credentials before writing any code.

Try our [Sample App](https://voli-app.dev/) to see your credentials in action:

- Test OAuth flow securely
- View real verification responses
- See verification badge display examples

Note

The sample app does **not** store or share your credentials.

### Step 5: Generate Access Token (3-legged OAuth)

This video explains how LinkedIn OAuth works for Verified on LinkedIn, including scopes, redirects, and token exchange.

To generate a token during development:

#### Option A: Use OAuth Tool (Fastest)

1. Go to [OAuth Tool](https://www.linkedin.com/developers/tools/oauth) and select your developer app
2. Select scopes: `r_profile_basicinfo` and `r_verify`
3. Click **Request access token**
4. Authorize with your LinkedIn account
5. Copy the generated access token

#### Option B: Build OAuth Flow (Production-Ready)

For production use, implement the full 3-legged OAuth flow in your application:

1. Review the [authentication documentation](../api-reference/authentication) for the complete OAuth sequence, including authorization, token exchange, and refresh handling.
2. Follow the [integration best practices guide](implementation-guide) for secure token storage, redirect handling, and recommended architecture.

Note

The `state` parameter is a standard OAuth 2.0 parameter used to pass per-request session data, such as CSRF tokens, session identifiers, or routing context.

Example:

```http
https://example.com/callback?state=abc123
```

When used with Verified on LinkedIn verification flows, the `state` parameter is preserved and returned to your registered `redirectUri` after verification completes.

### Step 6: Call the APIs

#### Try the APIs instantly (Postman)

Use our Postman collection to call `/identityMe` and `/verificationReport` without writing code.

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-consumer-solutions/collection/3uh4135/verified-on-linkedin)

Tip

You can make your **first API call in under 10 minutes** using Development tier with admin-only data.

#### Making an API call

This video demonstrates how to call the Verified on LinkedIn APIs with a valid access token and interpret the response. It complements the `/identityMe` and `/verificationReport` API reference pages.

- When to watch: once OAuth is working and you’re ready to test real API calls.
- Related docs: [Profile Details API (/identityMe)](../api-reference/identity-me), [Verification Report API (/verificationReport)](../api-reference/verification-report).

#### Test Profile API

Get basic profile information:

```bash
curl -X GET 'https://api.linkedin.com/rest/identityMe' \
  -H 'Authorization: Bearer {YOUR_ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

**Sample Response:**

```json
{
  "id": "abc123",
  "lastRefreshedAt": 1760631246905,
  "basicInfo": {
    "firstName": {
      "localized": { "en_US": "John" },
      "preferredLocale": { "country": "US", "language": "en" }
    },
    "lastName": {
      "localized": { "en_US": "Doe" },
      "preferredLocale": { "country": "US", "language": "en" }
    },
    "primaryEmailAddress": "john.doe@example.com",
    "profileUrl": "https://www.linkedin.com/profile-thirdparty-redirect/...",
    "profilePicture": {
      "croppedImage": {
        "downloadUrl": "https://media.licdn.com/dms/image/...",
        "downloadUrlExpiresAt": 1763596800000
      }
    }
  }
}
```

#### Test Verification Report API

Check your verification status:

```bash
curl -X GET 'https://api.linkedin.com/rest/verificationReport' \
  -H 'Authorization: Bearer {YOUR_ACCESS_TOKEN}' \
  -H 'LinkedIn-Version: {LATEST_VERSION}'
```

**Sample Response:**

```json
{
  "id": "abc123",
  "verifications": ["IDENTITY", "WORKPLACE"]
}
```

Note

See [Release Notes](../release-notes#current-api-versions) for current API versions.

Tip

The `/verificationReport` API also supports the optional `verifiedWithinDays` query parameter. Use it when your application requires members to periodically re-confirm their identity or workplace verification. If an existing verification is older than the requested freshness window, the response includes a `verificationUrl` so the member can re-verify.

See the [Verification Report API](../api-reference/verification-report) documentation for details.

## Understanding Your Limitations

| What You Can Do | What You Cannot Do |
| --- | --- |
| Test with application administrators | Access data for other LinkedIn members |
| Build and test integration | Use in production |
| Test OAuth flow end-to-end | Access data for end users |
| Display verification badges | Scale beyond testing |
| Test all API endpoints | Serve production traffic |

Important

**Application Administrator Access Only:** Development tier can only access verification data for LinkedIn members who are administrators of your developer application.

To test with additional LinkedIn accounts, add them as application administrators in Developer Portal → Your App → **Team members** tab.

## When You're Ready to Upgrade

Ready for production access? Upgrading to Lite tier is straightforward. For detailed upgrade instructions, see [Lite Tier Quickstart](upgrade-to-lite-tier).

Note

Your Development tier integration will continue to work on Lite tier with no code changes. Lite tier uses the same APIs and implementation as Development tier, and reviews typically complete **within a week**.

For detailed upgrade instructions, see [Lite Tier Quickstart](upgrade-to-lite-tier).