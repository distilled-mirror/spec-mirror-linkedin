# Verified on LinkedIn – Release Notes - LinkedIn | Microsoft Learn

The **Verified on LinkedIn API** enables developers and partners to display LinkedIn-trusted verification signals—confirming a member's **identity**, **workplace**, and other professional attributes—within their own platforms.

This page summarizes release updates, key features, and known limitations of the **Verified on LinkedIn API**.

## Current API Versions

Use the latest versions in the `LinkedIn-Version` header for all API requests:

| **API Endpoint** | **Current Version** | **Description** |
| --- | --- | --- |
| `/identityMe` | `202510.03` | Retrieve member profile details (name, email, education, position) |
| `/verificationReport` | `202607` | Retrieve verification status and metadata |
| `/validationStatus` | `202510` | Bulk validation checks (Plus tier only) |

Important

Always use the latest versions listed above in all API requests.

## What’s New in the Latest Release

### Release Highlights – Latest Version

#### /identityMe — Version 202510.03 (Latest)

What changed vs. 202507.03:

- Removed `basicInfo.headline`
- Added `basicInfo.primaryEmailAddress`
- All other fields in `mostRecentEducation` and `primaryCurrentPosition` remain unchanged

#### /verificationReport — Version 202607 (Latest)

What changed vs. 202510:

- Added optional `verifiedWithinDays` query parameter.
- Partners can now request freshness validation for existing verifications.
- Existing verification data, including `verifiedDetails`, continues to be returned and is never removed or invalidated.
- `verificationUrl` is returned when an existing verification is older than the requested freshness window, allowing eligible members to re-verify.

#### /validationStatus — Version 202510 (Latest)

No schema or behavior changes compared to 202507. The API continues to:

- Return `verificationStatus.workplace`
- Return `verificationStatus.identity`
- Return `profileInformationStatus`
- Use 2-legged application authorization (`r_validation_status`)
- Support bulk and single-member validation checks

## Version History

| Version | Endpoint | Summary | Details |
| --- | --- | --- | --- |
| 202607 | `/verificationReport` | Added `verifiedWithinDays` parameter | Introduced the optional `verifiedWithinDays` query parameter to support freshness validation of existing verifications. Existing verification data continues to be returned, while `verificationUrl` is returned when a completed verification is older than the requested freshness window. |
| 202510.03 | `/identityMe` | Removed headline, added primaryEmailAddress | In version 202510.03, `/identityMe` responses no longer include `basicInfo.headline` and instead include `basicInfo.primaryEmailAddress`. All other fields remain unchanged from 202507.03. |
| 202510 | `/verificationReport` | Added `verifications` field | A new top-level `verifications` field summarizes a member’s verified categories (e.g., `WORKPLACE`, `IDENTITY`), alongside existing `verifiedDetails`. |
| 202510 | `/validationStatus` | No change vs 202507 | Supports up to 500 queries per request. Requires the `id` from `/identityMe` or `/verificationReport` responses. The response structure and semantics remain identical to 202507. |
| 202507.03 | `/identityMe` | Added `lastRefreshedAt` | Includes everything from 202507, plus `lastRefreshedAt`. |
| 202507 | `/identityMe` | Added `companyPageUrl` | Includes everything from 202501, plus company page URL in `primaryCurrentPosition`. |

## Key Features

| **Feature** | **Description** |
| --- | --- |
| **Consistent OAuth 2.0 Authorization Code Flow** | Used across all tiers for secure Member consent. |
| **Standardized Member ID field** | Consistent ID handling for member identification. |
| **Unified verification categories** | Common taxonomy across Identity and Workplace. |
| **Simplified redirect flow** | LinkedIn automatically redirects Members to the registered redirect URI after completing verifications. |
| **Verification freshness validation** | Partners can optionally require members to re-verify using the `verifiedWithinDays` query parameter without invalidating existing verification data. |