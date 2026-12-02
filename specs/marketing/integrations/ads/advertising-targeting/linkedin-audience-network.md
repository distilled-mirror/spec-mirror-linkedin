# LinkedIn Audience Network - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

In addition to appearing in the LinkedIn feed, Sponsored Content can appear on LinkedIn's partner sites. Only `SPONSORED_UPDATES` campaigns with `CPC` bidding can serve Sponsored Content beyond the LinkedIn feed. `CPM` bidding is not supported.

To learn more about how Sponsored Content can be delivered beyond the LinkedIn network, see the [LinkedIn Audience Network FAQs](https://www.linkedin.com/help/linkedin/answer/61029).

### Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

See [Account Access Controls](../account-structure/account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

## Enable Offsite Sponsored Content Delivery

The `offsiteDeliveryEnabled` flag on a campaign indicates whether or not it can be delivered off network.

Campaigns can also be excluded from certain websites or applications. This can be done by excluding IAB categories or individually specified websites/apps. See [Manage Audience Restrictions](manage-audience-restrictions) for more information.

## Create a Campaign with Offsite Delivery Enabled

When you create a campaign, `offsiteDeliveryEnabled` is set to `false` by default. Set it to `true` if the campaign should be served off network.

#### Sample Request

See [Create a Campaign](../account-structure/create-and-manage-campaigns#create-a-campaign) for a full sample request.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns
```

```json
{
   // See link above for examples of full campaign creation request bodies.
   "offsiteDeliveryEnabled":true
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
   // See link above for examples of full campaign creation request bodies.
   "offsiteDeliveryEnabled":true
}'
```

---

## Enable Offsite Delivery for an Existing Campaign

Existing campaigns can be updated to set `offsiteDeliveryEnabled` to `true` to enable offsite delivery. It uses the same update method as any other campaign update.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}
```

```json
{
    "patch": {
        "$set": {
            "offsiteDeliveryEnabled": true
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
    "patch": {
        "$set": {
            "offsiteDeliveryEnabled": true
        }
    }
}'
```

---

## Disable Offsite Delivery

Campaigns can be disabled for off network delivery by using the same update endpoint while setting`offsiteDeliveryEnabled` to `false`.

Note that if `offsiteDeliveryEnabled` is set to `false`, the `offsitePreferences` field on the campaign managing exclusions can't be modified.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}
```

```json
{
    "patch": {
        "$set": {
            "offsiteDeliveryEnabled": false
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
    "patch": {
        "$set": {
            "offsiteDeliveryEnabled": false
        }
    }
}'
```

---