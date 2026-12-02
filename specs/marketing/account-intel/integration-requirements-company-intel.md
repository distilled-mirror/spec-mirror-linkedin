# Integration Requirements for Company Intelligence - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/p0vwtmy/company-intelligence-api)

LinkedIn is in the process of rolling out a Technical Sign Off process for the Company Intelligence program. This ensures that our members get the best experience whether using LinkedIn's native UI or a partner product. The technical review and sign off also ensures that there are no gaps in integrations and that partner products keep up with the latest features and updates released by LinkedIn.

As an API partner, please go through the requirements listed below. These are the capabilities that an integrating partner is expected to build in their product. We request you to plan and incorporate these features early in your design. When you're nearing completion, you must initiate a Technical Sign Off request by contacting your LinkedIn POC on the Business Development team.

A Demo will be scheduled during which you'll be asked to showcase all your product capabilities. During this evaluation, LinkedIn may suggest modifications which will need to be completed for the sign off. If all criteria are met (as per the envisioned scope), the technical sign-off is awarded.

## Requirements

| Rule | API capabilities to be demonstrated in Demo |
| --- | --- |
| **Basics** |  |
| CI-001 | Demonstrate OAuth 2.0 integration with right scopes and consent screen. |
| CI-002 | Demonstrate ability to periodically verify that an access token is valid (heartbeat /me). |
| CI-003 | Demonstrate ability to detect access token expiry. |
| CI-004 | Demonstrate ability to re-trigger OAuth Flow in case token has expired or been invalidated. |
| CI-005 | Demonstrate ability to use refresh tokens to mint new access tokens. |
| CI-006 | Demonstrate ability to detect refresh token expiry and re-trigger OAuth Flow. |
| **Core** |  |
| CI-101 | Demonstrate ability to retrieve all Sponsored Accounts (ad accounts) with status for the logged in user. |
| CI-102 | Demonstrate ability to read company intelligence data for companies engaged through LinkedIn. |
| CI-103 | Demonstrate ability to read engagement metrics such as engagement score, paid impressions, paid clicks, leads, organic impressions, and organic engagements. |
| CI-104 | Demonstrate ability to display company-level data accurately for attribution purposes. |