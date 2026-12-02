# Scores, Reviews and 3P Signals – Overview - LinkedIn | Microsoft Learn

Important

This API is currently in **Closed Beta** and is available to select partners by invite-only from the LinkedIn Business Development and Product team.

The Scores, Reviews and 3P Signals API enables trusted third-party service providers to ingest credibility signals onto LinkedIn member profiles. Signals appear in the **Apps section** of a member's profile and are linked to the partner's LinkedIn Product Page. Partners can surface aggregated and granular data from their own platforms — such as ratings, reviews, scores, and badges — directly within the LinkedIn member experience.

## Capability Statement Guidelines

Review the [Capability Statement Guidelines](capability-statement-guidelines) for standards and requirements for writing, submitting, and maintaining capability statements for your integration.

## Goals

| Goal | Description |
| --- | --- |
| **Profile Completeness** | Ingest and highlight aggregated 3P data (portfolio samples, project price range, projects completed, years of experience) to help service providers' profiles appear more complete and professional. |
| **3P Credibility** | Ingest and highlight granular 3P data (ratings, reviews, badging) to help service providers stand out and attract leads. |

## How It Works

1. **Member Authorizes** – The LinkedIn member grants your application permission to write credibility signals to their profile via OAuth 2.0.
2. **Send Signals** – Your platform calls the `credibilitySignalV2` API to create or update a signal on the member's profile.
3. **Signal Displayed** – The signal appears in the **Apps section** of the member's LinkedIn profile, linked to your product page.
4. **Keep Up to Date** – Update or delete signals whenever the member's data changes on your platform.

## Use Cases

| Category | Examples |
| --- | --- |
| **Scores & Ratings** | Overall platform rating, skill proficiency scores, quality scores |
| **Activity Signals** | Number of projects completed, years of experience, portfolio size |
| **Recognition** | Top user badges, expert status, tier rankings, certifications |
| **Reviews** | Aggregated review counts, summary ratings from clients or employers |

## Where Signals Appear

Credibility signals with `entityType: APP` are displayed in the **Apps section** of a LinkedIn member's profile. Each signal is visually linked to your LinkedIn Product Page.

## Getting Started

### Access Requirements

This API is in Closed Beta. To request access:

1. Create a [LinkedIn Page](https://www.linkedin.com/company/setup/new/) for your organization.
2. Create a developer application in the [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps).
3. Review [restrictions on managing profile data](https://www.linkedin.com/legal/professional-community-policies).
4. Review the [API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use).
5. Provide your **Client ID** or **Application ID** to your LinkedIn Business Development contact to enable the Beta API for your app.

### Complementary Products

You may additionally request access to the following products via the Developer Portal to enhance the member experience:

| Product | Use Case |
| --- | --- |
| **Sign In with LinkedIn using OpenID Connect** | Pull basic profile details and link back to the member's LinkedIn profile page. |
| **Share on LinkedIn** | Allow members to share a recent score or review update as a LinkedIn post. |

## API Reference

| API | Methods | Version |
| --- | --- | --- |
| **[credibilitySignalV2](api-reference/credibility-signal-v2)** | POST, GET, PUT, DELETE | 202604 |
| **[profileComponents](api-reference/profile-components)** | BATCH\_CREATE, GET, BATCH\_GET, PARTIAL\_UPDATE, BATCH\_DELETE | 202608 |
| **[profileImages](api-reference/images)** | POST (initializeUpload), PUT, GET | 202608 |
| **[profileDocuments](api-reference/documents)** | POST (initializeUpload), PUT, GET | 202608 |
| **[Activity Metrics](api-reference/activity-metrics)** | Field on credibilitySignalV2 and profileComponents | 202608 |

[View API Reference →](api-reference/credibility-signal-v2)

## Quick Navigation

### By Role

| Who You Are | Where to Start |
| --- | --- |
| **Developer** | [Getting Started](getting-started) → [API Reference](api-reference/credibility-signal-v2) |
| **Product Manager** | Use Cases → [Getting Started](getting-started) |
| **Partner (BD)** | Access Requirements → [Certification](certification) |

### By Goal

| I Want To... | Go Here |
| --- | --- |
| **Get API access** | Access Requirements |
| **Set up authentication** | [Getting Started](getting-started) |
| **Send my first signal** | [API Reference – POST](api-reference/credibility-signal-v2#post--create-a-credibility-signal) |
| **Update or delete a signal** | [API Reference – DELETE](api-reference/credibility-signal-v2#delete--delete-a-credibility-signal-by-id) |
| **Pass certification** | [Certification](certification) |
| **Check common questions** | [FAQ](faq) |

## Support & Resources

- **[Getting Started](getting-started)** – OAuth setup, scopes, and token generation
- **[API Reference](api-reference/credibility-signal-v2)** – Complete endpoint documentation
- **[FAQ](faq)** – Rate limits, data storage, and integration questions
- **[Certification](certification)** – Required test cases for production access
- **[Developer Portal](https://www.linkedin.com/developers/apps)** – Manage your application
- **[OAuth Token Generator](https://www.linkedin.com/developers/tools/oauth/token-generator)** – Generate test tokens