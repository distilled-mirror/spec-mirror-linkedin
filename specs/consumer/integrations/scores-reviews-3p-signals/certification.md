# Scores, Reviews and 3P Signals – Partner Certification - LinkedIn | Microsoft Learn

All partners must complete this certification process to support GTM launch efforts. API access is provided during the development phase with no restrictions. Each test case must be demonstrated during an end-to-end review with your LinkedIn Business Development and technical contact.

You must demonstrate and document completion of each requirement with screenshots, logs, or product flow explanations as appropriate.

## Certification Test Cases

| Test Case | Requirement | Expected Results |
| --- | --- | --- |
| `AI-1` | **Authorization Flow** – Demonstrate a user going through the authorization flow to enable the credibility signals integration. | The LinkedIn member successfully completes the authorization flow. Refresh tokens are utilized for long-term access. |
| `AI-2` | **Signal Creation** – Demonstrate a credibility signal being sent to LinkedIn on behalf of a user after enablement. | The LinkedIn member's profile displays the credibility signal. |
| `AI-3` | **Signal Update** – Demonstrate a credibility signal update and explain the conditions under which an update occurs. | The LinkedIn member's profile displays the updated signal. The conditions under which a signal can be updated are understood and documented. |
| `AI-4` | **Signal Deletion / Disabling** – Demonstrate how a user disables the credibility signal integration and how signals are removed from LinkedIn. | The credibility signal is removed from the LinkedIn member's profile. The conditions under which a signal is deleted are understood and documented. |
| `AI-5` | **Bottom Sheet Content** – Demonstrate that the bottom sheet contains the partner's specified content. | Bottom sheet content has been submitted to LinkedIn. LinkedIn has received the content and the UX reflects the partner's submitted content. |

## Integration Requirements

In addition to the test cases above, ensure your integration meets the following requirements before certification:

| ID | Requirement | Expectations |
| --- | --- | --- |
| `CS-001` | **OAuth 2.0 Integration with Correct Scopes** | Implement 3-legged OAuth using the `rw_credibilitySignals` scope. Only request scopes required for your integration. |
| `CS-002` | **Token Expiration & Management** | Reuse valid access tokens when available. Use refresh tokens to obtain new access tokens on expiry. Re-trigger OAuth if the refresh token has also expired. |
| `CS-003` | **Breaking Change Policy** | Confirm you have read and agreed to LinkedIn's [breaking change policy](../../../shared/breaking-change-policy?context=linkedin/consumer/context). |
| `CS-004` | **API Version Header** | Include the `LinkedIn-Version` header in all requests. Handle `426 Upgrade Required` responses by updating to the latest supported version. |
| `CS-005` | **Stable External IDs** | Use a permanent, immutable user ID for the `externalId` field. Do not use mutable values such as usernames or email addresses. |
| `CS-006` | **Error Logging** | Demonstrate error logging with request and response headers. Track the `x-li-uuid` header for support escalations. |

## Compliance Requirements

| ID | Requirement | Expectations |
| --- | --- | --- |
| `CS-007` | **Data Storage Compliance** | Profile data retrieved via LinkedIn APIs must not be stored beyond **24 hours**. Confirm your platform enforces this limit. |
| `CS-008` | **Developer App Admin Management** | Ensure your developer application has current and accurate admin contacts listed in the Developer Portal. |
| `CS-009` | **Business Email DL Setup** | Create a distribution list with correct owners and register it as the business email in the LinkedIn Developer Portal. |
| `CS-010` | **Subscribe to API Status Page** | Subscribe to the [LinkedIn API Status Page](https://www.linkedin-apistatus.com/) for real-time incident updates. |

## Resources

### API Guides

- [Credibility Signal V2 API Reference](api-reference/credibility-signal-v2)
- [Getting Started Guide](getting-started)
- [Authorization Code Flow Guide](../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)
- [Refresh Tokens Guide](../../../shared/authentication/programmatic-refresh-tokens?context=linkedin/consumer/context)

### Developer Resources

- [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps)
- [LinkedIn API Status Page](https://www.linkedin-apistatus.com/)
- [API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use)