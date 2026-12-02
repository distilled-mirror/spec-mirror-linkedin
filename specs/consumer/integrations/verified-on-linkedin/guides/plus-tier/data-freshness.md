# Data Freshness - LinkedIn | Microsoft Learn

Learn how to keep member profile and verification data up-to-date using polling or push notifications.

Note

This guide focuses on refresh strategies for keeping data current and is **only available for Plus tier**. For initial data retrieval, call [`/verificationReport`](../../api-reference/verification-report) and [`/identityMe`](../../api-reference/identity-me) directly when the member authorizes your app.

## Choose Your Refresh Method

| **Method** | **Best For** | **When to Use** |
| --- | --- | --- |
| **`verifiedWithinDays` (`/verificationReport`)** | On-demand freshness | Interactive user flows that require periodic re-verification |
| **Validation Status API** | Bulk checks | Daily background jobs to check many members |
| **Push Notifications** | Real-time updates | Event-driven notifications |

Important

**Critical:** Regardless of how you detect data changes (polling via `/validationStatus` or push notifications), you **must call the actual endpoints** ([`/verificationReport`](../../api-reference/verification-report) and [`/identityMe`](../../api-reference/identity-me)) with the member's 3-legged OAuth access token to retrieve updated data. Status checks and notifications only indicate that changes exist—they don't contain the actual data.

- Use the optional `verifiedWithinDays` query parameter on `/verificationReport` for **interactive, on-demand freshness checks** during member sign-in or other user-driven flows.

## Method 1: Validation Status API (Polling)

### When to Use

- Performing bulk validation checks (up to 500 members)
- Running scheduled background jobs
- Checking if member data has been updated without member interaction
- Monitoring validation status across your entire user base

### How It Works

1. **Check status** (2-legged OAuth, no member consent needed):

    - Call [`/validationStatus`](../../api-reference/validation-status) with up to 500 member `id`s
    - Get status: `VALID`, `INVALID`, or `VALID_WITH_UPDATES`
2. **Refresh data** (3-legged OAuth, member consent required):

    - For members with `VALID_WITH_UPDATES` or `INVALID` status
    - Call [`/verificationReport`](../../api-reference/verification-report) and [`/identityMe`](../../api-reference/identity-me) with member's access token
    - Store updated data

Tip

Make sure you've stored the required fields listed in Critical Fields to Persist before implementing this method.

### Recommended Polling Interval

**Poll once per day (every 24 hours)**

- Run during off-peak hours to minimize impact
- Batch requests (up to 500 members per call) to stay within rate limits
- Only call actual endpoints [`/verificationReport`](../../api-reference/verification-report) and [`/identityMe`](../../api-reference/identity-me) for members with status changes

### Best Practices

- ✅ Run polling during off-peak hours
- ✅ Batch requests (up to 500 members per call)
- ✅ Only call actual endpoints for members with `VALID_WITH_UPDATES` or `INVALID`
- ✅ Implement exponential backoff for rate limit errors

## Method 2: Push Notifications

Push notifications provide real-time updates when member data changes, eliminating the need for constant polling.

Note

To set up webhooks and enable push notifications for your application, please work with the Verified on LinkedIn Support team (voli-support@linkedin.com).

### When to Use

- You need immediate notification when member data changes
- Event-driven architecture where you want to react to changes as they occur
- Reducing API calls compared to frequent polling

### How It Works

1. **Register a webhook** to receive push notifications
2. **Receive notifications** when member verification or profile data changes
3. **Refresh data** by calling [`/verificationReport`](../../api-reference/verification-report) and [`/identityMe`](../../api-reference/identity-me) with the member's 3-legged OAuth access token

Important

Push notifications indicate that changes exist—they do **not** contain the actual updated data. You must call the actual endpoints to retrieve the new data.

### How to Register a Webhook?

Webhooks allow your application to receive **real-time HTTP notifications** when subscribed events occur. Only applications with **approved webhook use cases** can register and receive these notifications. LinkedIn sends notifications only to webhook endpoints that are properly registered and successfully validated.

#### 1. Register Your Webhook URL

- Open your application in the [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps).
- **Navigate to the Webhooks tab**.
- **Click Create Webhook**.

![create webhook](../../../../../media/voli-basic/create-webhook.png)

Note

The Webhooks tab is visible only for applications that have been approved for webhook usage. Applications with the Verified on LinkedIn product will see the Webhooks tab in the Developer Portal. To learn more, refer to our [LinkedIn Webhooks Setup guide](../../../../../shared/api-guide/webhook-validation).

#### 2. Enter and Test Your Webhook Endpoint

When configuring your webhook in the LinkedIn Developer Portal, enter the HTTPS endpoint where your application will receive LinkedIn push notifications.

Click Test to validate the webhook URL.

#### 3. Choose Event Types

Select the events your application should be notified about. For Verified on LinkedIn integrations, choose:

- **Notifications of member verification or profile status change**.

This ensures your webhook receives updates whenever a member’s verification or profile data changes.

![save a webhook](../../../../../media/voli-basic/save-webhook.png)

#### 4. Validating the Webhook Endpoint

LinkedIn validates the ownership of a webhook URL before it can be registered by an application. The validation flow leverages the application's clientSecret as the secret key along with the universally-known HMACSHA256 algorithm to generate and validate the application's response to a challenge code.

Once you save the URL and events, the webhook will appear with validation status and notification status along with last validation time.

![validated webhooks](../../../../../media/voli-basic/available-webhook.png)

### Event Payload

When member data changes, you'll receive a `FEDERATED_MEMBER_DATA_STATUS_CHANGE` event with the following structure:

#### Example: Access Revoked

When a member revokes your application's access, verification and profile status fields are not included:

```json
{
  "id": "H6slYd_dso",
  "type": "FEDERATED_MEMBER_DATA_STATUS_CHANGE",
  "developerApplicationId": 220828831,
  "eventTimestamp": 1762378846790,
  "statusUpdate": {
    "isAccessRevoked": true
  }
}
```

#### Example: Data Status Change

When member data changes but access is not revoked, the payload includes current status values:

```json
{
  "id": "K9mtZe_ftq",
  "type": "FEDERATED_MEMBER_DATA_STATUS_CHANGE",
  "developerApplicationId": 220828832,
  "eventTimestamp": 1762378856790,
  "statusUpdate": {
    "isAccessRevoked": false,
    "verificationStatus": {
      "identity": "INVALID",
      "workplace": "VALID_WITH_UPDATES"
    },
    "profileInformationStatus": "VALID"
  }
}
```

### Payload Fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | The member's unique identifier for your application |
| `type` | string | Event type: `FEDERATED_MEMBER_DATA_STATUS_CHANGE` |
| `developerApplicationId` | number | Your application's ID |
| `eventTimestamp` | number | Unix timestamp (milliseconds) when the change occurred |
| `statusUpdate` | object | Contains the status change details |

### Status Update Fields

| Field | Type | Description |
| --- | --- | --- |
| `isAccessRevoked` | boolean | `true` if the member revoked access to your application |
| `verificationStatus` | object | Contains `identity` and/or `workplace` status (only present when `isAccessRevoked` is `false`) |
| `profileInformationStatus` | string | Status of profile data: `VALID` or `INVALID` (only present when `isAccessRevoked` is `false`) |

### Status Values

**For `verificationStatus.identity` and `verificationStatus.workplace`:**

| Status | Meaning | Action Required |
| --- | --- | --- |
| `VALID` | Data is current and accurate | No action needed |
| `INVALID` | Data should be removed | Call [`/verificationReport`](../../api-reference/verification-report) to refresh |
| `VALID_WITH_UPDATES` | Data is valid but has newer verification timestamp (Member re-verified) | Optionally call [`/verificationReport`](../../api-reference/verification-report) to get latest |

**For `profileInformationStatus`:**

| Status | Meaning | Action Required |
| --- | --- | --- |
| `VALID` | Profile data is current | No action needed |
| `INVALID` | Profile data should be refreshed | Call [`/identityMe`](../../api-reference/identity-me) to refresh |

Note

- If the member has no identity verification, `verificationStatus.identity` will not be present
- If the member has no workplace verification, `verificationStatus.workplace` will not be present
- If neither verification type exists, the entire `verificationStatus` object will not be present
- Similarly, `profileInformationStatus` is only included when profile data status is known

### Handling Notifications

1. Receive notification
2. Check `isAccessRevoked`:
    - If `true` → Remove member's data from your system
    - If `false` → Continue to step 3
3. Check each status field present in the payload:
    - `INVALID` → Must refresh data
    - `VALID_WITH_UPDATES` → Consider refreshing data
    - `VALID` → No action needed
4. Call `/verificationReport` and/or `/identityMe` with member's access token
5. Update your stored data

### Best Practices

- ✅ Validate the `developerApplicationId` matches your application
- ✅ Use `eventTimestamp` to ignore out-of-order or duplicate notifications
- ✅ Compare `eventTimestamp` with your stored `lastRefreshedAt` to avoid processing stale notifications
- ✅ Implement idempotent processing to handle potential duplicate deliveries
- ✅ When `isAccessRevoked` is `true`, delete or invalidate the member's stored data and tokens

## Critical Fields to Persist

To effectively manage data freshness, you must persist these fields from the API response:

| Field | Source | Why It's Critical |
| --- | --- | --- |
| **`id`** | [`/verificationReport`](../../api-reference/verification-report), [`/identityMe`](../../api-reference/identity-me) | Required for `/validationStatus` checks and push notifications. Uniquely identifies the member for your application. |
| **`refresh_token`** | OAuth token response | Required to obtain new access tokens without member re-authorization. Essential for refreshing data when member is not actively using your app. |
| **`lastRefreshedAt`** | [`/verificationReport`](../../api-reference/verification-report), [`/identityMe`](../../api-reference/identity-me) | Timestamp of when data was last updated. Use to ignore stale push notifications and avoid unnecessary API calls. |

Warning

The `userId` field will be deprecated in future API versions. Use the `id` field as the standard identifier (available since version 202510). Only persist `userId` if you are migrating from an older API version and need temporary backward compatibility.

### Storage Best Practices

- ✅ Encrypt and store tokens
- ✅ Store in secure backend database with proper access controls
- ✅ Index the `id` field for fast lookups
- ✅ Implement token rotation and secure deletion policies
- ✅ Never store tokens in client-side storage (cookies, localStorage)

## Related Resources

- **[/identityMe API](../../api-reference/identity-me)** – Profile details endpoint
- **[/verificationReport API](../../api-reference/verification-report)** – Verification details endpoint
- **[/validationStatus API](../../api-reference/validation-status)** – Bulk validation endpoint
- **[Webhooks Guide](../../../../../shared/api-guide/webhook-validation)** – Learn how to register and validate webhook endpoints for receiving real-time notifications
- **[Quickstart Guide](../quickstart)** – Get started in 5 minutes
- **[FAQ](../../faq)** – Troubleshooting and answers