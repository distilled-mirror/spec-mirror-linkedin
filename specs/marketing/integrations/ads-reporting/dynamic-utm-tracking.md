# Dynamic UTM Tracking - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Seamless tracking across multiple campaigns and platforms is a core part of enabling advertisers to prove ROI. UTM codes are parameters added to the end of a URL to track the success of marketing efforts in driving traffic to a web page.

This feature provides a way to add dynamic tracking parameters to the landing page URLs of ad creatives.

Note

- Tracking parameters can be set at the `Campaign` level, or at the ad account (`sponsoredAccount`) level starting with version `202608`.
- Tracking parameters set on `Campaign` will affect the landing page URLs of ad creatives under that `Campaign`.
- Tracking parameters set on an ad account will affect the landing page URLs of ad creatives across all campaigns under that ad account. For more information, refer to **Ad account-level tracking parameters**.
- Existing tracking parameters of a `Campaign` will be applied to all new creatives created under it.
- An update to the tracking parameters of a `Campaign` with running ads will have the updated tracking parameters applied to all creatives under the `Campaign`.
- A `Creative` can be tracked across multiple campaigns if dynamic tracking parameters are configured on these campaigns.
- If static [**UTM Tracking**](utm-tracking) was configured on the creative, for example `utm_abc=123` and dynamic UTM parameters were configured at the `CAMPAIGN` level as `campaign=CAMPAIGN_ID`, then the effective served URL will have the assignment: `utm_abc=123&campaign=1234567`. You must ensure uniqueness of the dynamic UTM parameters, and if a static UTM key was already present using the UTM Parameters (legacy) api, you should change from the UGC Posts and Shares API. Additionally, remove that static assignment to avoid multiple duplicate UTM parameters in the URL.
- The ad won't require review again.
- Existing shortened URLs will be appended with dynamic tracking parameters before the ad is rendered. If the shortened URL has existing static UTM parameters, those will be appended with dynamic tracking parameters too.
- The following creative formats are currently unsupported:
    - Conversation Ads
    - Message Ads

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

See [Account Access Controls](../ads/account-structure/account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

## Campaign-level tracking parameters

### Create Tracking Parameters For a Campaign

Note

- `X-Restli-Protocol-Version: 2.0.0` must be passed as the header in your API requests.
- `Linkedin-Version: {yyyymm}` must be passed as the header in your API requests as this API is released with [**Versioning**](../../versioning).

Creating Tracking parameters on an existing Campaign can be done by calling the `/adTrackingParameters` API as below:

- Two types of tracking parameters can be set: `dynamicTrackingParameters` and `customTrackingParameters`.
- `dynamicTrackingParameters` are of the format: `any_string_key` -&gt; `AdDynamicTrackingParameterValue`. The value of `dynamicTrackingParameters` needs to be of type `AdDynamicTrackingParameterValue`. These values are resolved and the actual values will be substituted before appending the parameters to the landing page URL.
- `customTrackingParameters` are of the format: `any_string_key` -&gt; `any_string_value`. These parameters are appended as it's to the landing page URL.
- `AdDynamicTrackingParameterValue`currently supports the following enum:
    - `ACCOUNT_ID`
    - `ACCOUNT_NAME`
    - `CAMPAIGN_GROUP_ID`
    - `CAMPAIGN_GROUP_NAME`
    - `CAMPAIGN_ID`
    - `CAMPAIGN_NAME`
    - `CREATIVE_ID`
    - `CREATIVE_NAME` (available starting version `202606`)

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))
```

```json
{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom":"any_value", 
        "source":"LinkedIn"
    }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom":"any_value", 
        "source":"LinkedIn"
    }
}'
```

---

A successful request returns `201 CREATED`. If `sponsoredCampaignUrn` is malformed, then a error `400 Bad Request` status code is returned.

#### Sample Request

```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:urn%3Ali%3AsponsoredCampaign%3A12345))
```

```json
{
    "dynamicValueParameters": {
        "utm_campaign": "CAMPAIGN_NAME", 
        "utm_campaign_id": "CAMPAIGN_ID",
        "utm_campaign_group_id": "CAMPAIGN_GROUP_ID",
        "utm_creative_id": "CREATIVE_ID"
    },
    "customValueParameters": {
        "utm_source":"linkedin",
        "utm_medium":"social"
    }
}
```

### Get Tracking Parameters of a Campaign

To retrieve existing tracking parameters of a campaign:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

```json
{ 
    "dynamicValueParameters": { 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID", 
        "account_id": "ACCOUNT_ID" 
    }, 
    "idempotencyToken": "1653526665978", 
    "changeTimeStamps": { 
        "created": 1653526665978, 
        "lastModified": 1653526665978 
    }, 
    "customValueParameters": { 
        "any_custom": "value_1", 
        "source": "LinkedIn"
    }, 
    "adEntity": { 
        "sponsoredCampaign": "urn:li:sponsoredCampaign:366948955"
    }
}
```

### Update Tracking Parameters For a Campaign

Update the Tracking parameters on a Campaign with existing parameters by performing the following steps:

1. Retrieve an existing tracking parameters by Campaign URN.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

```json
{ 
    "dynamicValueParameters": { 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID", 
        "account_id": "ACCOUNT_ID" 
    }, 
    "idempotencyToken": "1653526665978", 
    "changeTimeStamps": { 
        "created": 1653526665978, 
        "lastModified": 1653526665978 
    }, 
    "customValueParameters": { 
        "any_custom": "value_1", 
        "source": "LinkedIn"
    }, 
    "adEntity": { 
        "sponsoredCampaign": "urn:li:sponsoredCampaign:366948955"
    }
}
```

1. Extract `idempotencyToken` from the response. This must be passed in a query parameter for update.
2. Use the new parameter mapping to be set on the `Campaign` and call the Update API as below.

Note

A successful request returns `200 OK`. If the `idempotencyToken` doesn't match, a `409 CONFLICT` error is returned. This means the tracking parameter mapping has been updated after your GET call. Perform the GET operation again and use the new `idempotencyToken`.

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))?idempotencyToken=1653526665978
```

```json
{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "cg": "CAMPAIGN_ID", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom_new":"any_value_new" },
        "adEntity": {"sponsoredCampaign": "urn:li:sponsoredCampaign:123444678" }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))?idempotencyToken=1653526665978' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "cg": "CAMPAIGN_ID", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom_new":"any_value_new" },
        "adEntity": {"sponsoredCampaign": "urn:li:sponsoredCampaign:123444678" }
}'
```

---

### Delete Tracking Parameters of a Campaign

To delete existing tracking parameters of a campaign:

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredCampaign:{sponsoredCampaignURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

A successful request returns `204 NO CONTENT`.

## Ad account-level tracking parameters

Note

- Ad account-level tracking parameters are available starting with version `202608`. On earlier versions, only campaign-level (`sponsoredCampaign`) tracking parameters are supported.
- `X-Restli-Protocol-Version: 2.0.0` must be passed as the header in your API requests.
- `Linkedin-Version: {yyyymm}` must be passed as the header in your API requests, where `{yyyymm}` is `202608` or later.

The same create, get, update, and delete operations are available keyed by an ad account. Use the `sponsoredAccount` member of the `adEntity` key in place of `sponsoredCampaign`. Account-level tracking parameters apply to the landing page URLs of ad creatives across all campaigns under that ad account. The request and response bodies use the same `dynamicValueParameters` and `customValueParameters` fields as the campaign-level operations.

### Create Tracking Parameters For an Ad Account

Creating tracking parameters on an ad account can be done by calling the `/adTrackingParameters` API as below.

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))
```

```json
{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom":"any_value", 
        "source":"LinkedIn"
    }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom":"any_value", 
        "source":"LinkedIn"
    }
}'
```

---

A successful request returns `201 CREATED`. If the sponsored account URN is malformed, the request returns a `400 Bad Request` error.

#### Sample Request

```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:urn%3Ali%3AsponsoredAccount%3A507165814))
```

```json
{
    "dynamicValueParameters": {
        "utm_campaign": "CAMPAIGN_NAME", 
        "utm_campaign_id": "CAMPAIGN_ID",
        "utm_campaign_group_id": "CAMPAIGN_GROUP_ID",
        "utm_creative_id": "CREATIVE_ID"
    },
    "customValueParameters": {
        "utm_source":"linkedin",
        "utm_medium":"social"
    }
}
```

### Get Tracking Parameters of an Ad Account

To retrieve existing tracking parameters of an ad account:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

```json
{ 
    "dynamicValueParameters": { 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID", 
        "account_id": "ACCOUNT_ID" 
    }, 
    "idempotencyToken": "1653526665978", 
    "changeTimeStamps": { 
        "created": 1653526665978, 
        "lastModified": 1653526665978 
    }, 
    "customValueParameters": { 
        "any_custom": "value_1", 
        "source": "LinkedIn"
    }, 
    "adEntity": { 
        "sponsoredAccount": "urn:li:sponsoredAccount:507165814"
    }
}
```

### Update Tracking Parameters For an Ad Account

Update the tracking parameters on an ad account with existing parameters by performing the following steps:

1. Retrieve the existing tracking parameters by ad account URN.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

```json
{ 
    "dynamicValueParameters": { 
        "campaign_name": "CAMPAIGN_NAME", 
        "cg_id": "CAMPAIGN_GROUP_ID", 
        "account_id": "ACCOUNT_ID" 
    }, 
    "idempotencyToken": "1653526665978", 
    "changeTimeStamps": { 
        "created": 1653526665978, 
        "lastModified": 1653526665978 
    }, 
    "customValueParameters": { 
        "any_custom": "value_1", 
        "source": "LinkedIn"
    }, 
    "adEntity": { 
        "sponsoredAccount": "urn:li:sponsoredAccount:507165814"
    }
}
```

1. Extract `idempotencyToken` from the response. This must be passed in a query parameter for update.
2. Use the new parameter mapping to be set on the ad account and call the Update API as below.

Note

A successful request returns `200 OK`. If the `idempotencyToken` doesn't match, a `409 CONFLICT` error is returned. This means the tracking parameter mapping has been updated after your GET call. Perform the GET operation again and use the new `idempotencyToken`.

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))?idempotencyToken=1653526665978
```

```json
{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "cg": "CAMPAIGN_ID", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom_new":"any_value_new"
    },
    "adEntity": {"sponsoredAccount": "urn:li:sponsoredAccount:507165814" }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))?idempotencyToken=1653526665978' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
    "dynamicValueParameters": {
        "accountId":"ACCOUNT_ID", 
        "cg": "CAMPAIGN_ID", 
        "cg_id": "CAMPAIGN_GROUP_ID"
    },
    "customValueParameters": {
        "any_custom_new":"any_value_new"
    },
    "adEntity": {"sponsoredAccount": "urn:li:sponsoredAccount:507165814" }
}'
```

---

### Delete Tracking Parameters of an Ad Account

To delete existing tracking parameters of an ad account:

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/adTrackingParameters/(adEntity:(sponsoredAccount:{sponsoredAccountURN}))' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}'
```

---

#### Sample Response

A successful request returns `204 NO CONTENT`.