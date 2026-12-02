# Create and Manage Ad Accounts - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

LinkedIn enables you to create Ad Accounts for your organization's advertising campaigns.

An Ad Account can have a maximum of 5,000 campaigns and 15,000 creatives.

To create and manage ad campaigns, you must have an *Enterprise* or *Business* Ad Account with one authenticated user assigned as the account administrator.

## Permissions

There are two conditions for successful Ad Account Users API calls:

- Scope permission accessibility for:

    - `rw_ads` (read/write).
    - `r_ads` (read-only)
- The ad account user assigning permission holding one of the following ad account roles:

    - `ACCOUNT_BILLING_ADMIN`
    - `ACCOUNT_MANAGER`
    - `CAMPAIGN_MANAGER`
    - `CREATIVE_MANAGER`
    - `VIEWER` (read-only, even with `rw_ads` scope)

For more information on Ad Account roles and permissions, refer to the following:

- [Ad Account User Role Definitions](account-access-controls#ad-account-user-role-definitions)
- [Create and Manage Ad Account Users](create-and-manage-account-users)

### Pagination

The `adAccounts` API implements cursor-based pagination using the `pageSize` and `pageToken` parameters. The max allowed `pageSize` is 1,000.

For more information, see [Pagination](../../../../shared/api-guide/concepts/pagination).

### Schema

Note

Starting 202211, response decoration is no longer supported and has been replaced by Additional Info Fields. These new field(s) provide additional information for a field that's present in a schema. Learn more about the Additional Info Fields [here](../../../additional-info-field).

| Field Name | Type | Description | Required | Additional Info Field |
| --- | --- | --- | --- | --- |
| billingReference | optional URN | A reference to the billing object associated with this account, such as a Salesforce contract line item (for example, `urn:li:salesforceContractLineItem:{id}`). This field applies to ENTERPRISE accounts only. It can be set when the account is created and updated with a partial update; updates are restricted to approved applications. **Note:** This field is only supported starting from API version 202611. | False | False |
| currency | string, default="USD" | The 3 character standard currency code such as USD for United States Dollar. Refer to the [list of supported currencies](../../../../shared/references/v2/ads/supported-currencies) for the full list. **Note:** Advertisers selecting Brazilian Real (BRL) as a currency see their account budget, advertising bids, and spend in BRL, but their account is billed in USD. We recommend communicating this to stakeholders in your application if they opt for BRL. [Learn more](https://www.linkedin.com/help/linkedin/answer/41250) | False | False |
| id | long | Unique internal ID representing the account | False | False |
| name | string | A label for the account | True | False |
| notifiedOnCampaignOptimization | boolean, default="false" | Indicates if the campaign contact is notified about campaign optimization opportunities | False | False |
| notifiedOnCreativeApproval | boolean, default="false" | Indicates if the creative contact is notified when a creative has been reviewed and approved | False | False |
| notifiedOnCreativeRejection | boolean, default="false" | Indicates if the creative contact is notified when a creative has been rejected due to content | False | False |
| notifiedOnEndOfCampaign | boolean, default="false" | Indicates if the campaign contact is notified when an associated campaign has been completed | False | False |
| notifiedOnNewFeaturesEnabled | boolean, default="false" | Indicates if the account owner is notified about new Campaign Manager features | False | False |
| originatingCustomer | optional URN | The URN of the LinkedIn customer entity (an organization or an individual) that originated the order associated with this account, in the format urn:li:customer:{id}. This field applies to ENTERPRISE accounts only and is set when the account is created. It's an immutable field. **Note:** This field is only supported starting from API version 202608. | False | False |
| productType | optional string | Source product type of all campaigns under this account. If set, all campaigns under the account inherit this product type. This field applies to ENTERPRISE accounts only and is set when the account is created. It's an immutable field. Possible values are: - MARKETING\_SOLUTIONS - The account is created for LinkedIn Marketing Solutions (LMS) products.<br>- TALENT\_SOLUTIONS - The account is created for LinkedIn Talent Solutions (LTS) products.<br>- LINKEDIN\_ON\_LINKEDIN - The account is created for LinkedIn On LinkedIn (LOL) products. **Note:** This field is only supported starting from API version 202608. | False | False |
| reference | optional URN | The entity on whose behalf the account is advertised. Must either be in the format urn:li:person:{id} or urn:li:organization:{id} | False | False |
| referenceInfo | Union | Information about the entity associated with the reference. If the entity is an organization, an Organizationinfo object is returned. If the entity is a person, a Personinfo object is returned. For all other entity types an empty record will be returned. This is a read only field. Please refer to [Additional Info Fields](../../../additional-info-field) to learn how to access this field. | False | True |
| servingStatuses | string[], default="[]" | An array of enums with information about the account's system serving statuses. If an account is eligible for serving, then the array has a single element: - RUNNABLE Otherwise, the array contains one or more reasons why the account is not servable:<br>- STOPPED<br>- BILLING\_HOLD<br>- ACCOUNT\_TOTAL\_BUDGET\_HOLD<br>- ACCOUNT\_END\_DATE\_HOLD<br>- RESTRICTED\_HOLD<br>- INTERNAL\_HOLD | False | False |
| status | string, default="ACTIVE" | - ACTIVE - Account is active; this is the default state<br>- CANCELED - Account has been permanently canceled<br>- DRAFT - Account is in draft status, meaning it's not yet fully set up and it's not serving<br>- PENDING\_DELETION - Denotes that the account has been requested to be deleted that's currently pending<br>- REMOVED - Denotes that the account was deleted, but must remain fetchable due to the existence of performance data. | False | False |
| type | string | - BUSINESS – This is the only value allowed when creating accounts through the API.<br>- ENTERPRISE – This value can't be used to create accounts through the API and is reserved for accounts created by LinkedIn's internal ad operations systems. | True | False |
| test | boolean, default="false" | Flag showing whether this account is marked as a test account. An account can be marked as test only during creation. This is an immutable field. | False | False |

### OrganizationInfo

| Field Name | Type | Description |
| --- | --- | --- |
| id | long | Unique ID representing the organization. |
| name | [MultiLocaleString](../../../../shared/references/v2/object-types#multilocalestring) | Name of the organization. |
| vanityName | string | Name of the organization present in the URLs. |
| localizedName | string | Locale specific name of the organization. |
| logo | [CroppedImage](../../../../shared/references/v2/object-types#croppedimage) | The organization’s logo. The sizes may vary greatly, i.e., 50x50, 100x60, 400x400, so clients should handle the given height and width accordingly. |

### PersonInfo

| Field Name | Type | Description |
| --- | --- | --- |
| id | URN | Unique ID representing the member |
| vanityName | String | Name of the member present in the URLs. |

## Create Ad Account

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

LinkedIn Ad Accounts can be created via the LinkedIn API.

Note

The `type` field must be set to `BUSINESS` when creating Ad Accounts.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts
```

```json
{
    "currency": "USD", 
    "name": "Company A", 
    "notifiedOnCampaignOptimization": true, 
    "notifiedOnCreativeApproval": true, 
    "notifiedOnCreativeRejection": true, 
    "notifiedOnEndOfCampaign": true, 
    "reference": "urn:li:organization:2414183", 
    "type": "BUSINESS"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
    "currency": "USD", 
    "name": "Company A", 
    "notifiedOnCampaignOptimization": true, 
    "notifiedOnCreativeApproval": true, 
    "notifiedOnCreativeRejection": true, 
    "notifiedOnEndOfCampaign": true, 
    "reference": "urn:li:organization:2414183", 
    "type": "BUSINESS"
}'
```

---

The Ad Account ID is returned back in the `x-restli-id` response header if creation is successful.

## Fetch Ad Account

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

Individual Ad Accounts can be fetched with the following endpoint taking in an `adAccount` ID.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountID}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
```

---

#### Sample Response

```json
{
    "test": false,
    "changeAuditStamps": {
        "created": {
            "actor": "urn:li:person:fGcyYDdglZ", 
            "time": 1449768717000
        }, 
        "lastModified": {
            "actor": "urn:li:unknown:0", 
            "time": 1477941718075
        }
    }, 
    "currency": "USD", 
    "id": 123456, 
    "name": "Company A", 
    "notifiedOnCampaignOptimization": true, 
    "notifiedOnCreativeApproval": true, 
    "notifiedOnCreativeRejection": true, 
    "notifiedOnEndOfCampaign": true, 
    "reference": "urn:li:organization:2414183", 
    "servingStatuses": [
        "RUNNABLE"
    ], 
    "status": "ACTIVE",
    "type": "BUSINESS", 
    "version": {
        "versionTag": "10"
    }
}
```

## Update Ad Account

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

Ad Accounts can be updated through a partial update by patching the fields you want to change. A successful response returns a `204 No Content` HTTP status code.

The following example changes the `name` field only.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountID}
X-RestLi-Method: PARTIAL_UPDATE
```

```json
{
    "patch": {
        "$set": {
            "name": "This is a new account name."
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Content-Type: application/json' \
--data '{
    "patch": {
        "$set": {
            "name": "This is a new account name."
        }
    }
}'
```

---

## Delete Ad Account

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

Ad Account can be deleted. Use DELETE method to delete a `DRAFT` account. To start the process of deleting non DRAFT account, update the status to `PENDING_DELETION`.

# [http](#tab/http)
```http
To delete DRAFT account: 
DELETE https://api.linkedin.com/rest/adAccounts/{adAccountID}

To delete non DRAFT account:
POST https://api.linkedin.com/rest/adAccounts/{adAccountID}
{
    "patch": {
        "$set": {
            "status": "PENDING_DELETION"
        }
    }
}

```

# [curl](#tab/curl)
```curl
To delete DRAFT account:
curl -X DELETE 'https://api.linkedin.com/rest/adAccounts/{adAccountID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \

To delete non DRAFT account:
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
    "patch": {
        "$set": {
            "status": "PENDING_DELETION"
        }
    }
}'

```

---

Note

Only the billing admin can delete the Ad Accounts.

## Search for Accounts

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

Note

From 202401 version and above, we have moved from index based pagination to cursor based pagination for our search APIs.

### Cursor based Pagination for search APIs

The adAccounts API implements cursor based pagination using the pageSize and pageToken parameters for search method. The max allowed pageSize is 1,000.

- pageSize governs the number of requested entities
- pageToken is used to get the next set of results.
- nextPageToken is returned in metadata field of the search response.
- This should be passed in pageToken query parameter in the request to get the next page of results.

Use the `q=search` parameter with `adAccounts` to search for accounts by ID, name, reference, type, and status fields. Search criteria can be chained together for increased granularity. If a search query is omitted, all accounts the caller has access to are returned in the response.

Caution

The Rest.li 2.0.0 syntax is required for most calls to `/adAccounts`. Include the header `X-Restli-Protocol-Version: 2.0.0` in your request.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts?q=search&search=(field:(values:List(value1,value2,...)))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts?q=search&search=(field:(values:List(value1,value2,...)))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

### Search Parameters

| Field Name | Required | Description |
| --- | --- | --- |
| status | no | Searches for accounts with the provided status. The possible values include: - DRAFT<br>- CANCELED<br>- PENDING\_DELETION<br>- REMOVED<br>- ACTIVE As with most of the other parameters, this field is associated with a document containing a list field named values, so that multiple values may be specified |
| reference | no | Searches for accounts by reference. |
| name | no | Searches for an account by name. |
| id | no | Searches for an account by ID. |
| type | no | Searches for accounts by type. Possible values include: - BUSINESS<br>- ENTERPRISE |
| test | no | Searches for accounts based on test or non-test. - true: for test account<br>- false: for non-test account If not specified, searches for both test and non-test accounts. Note that this parameter is unique in being associated with a single scalar boolean (true or false) rather than a document containing a list field named values |

These parameters are encoded within the `search` parameter as `(field1:(values:List(value1,value2,...))`, `field2:(values:List(value1,value2,...)))` -- all as the value of the parameter `search`. Substitute the appropriate field name (`status``type`) for `field1`, `field2`, and so forth.

One exception to the above: the `test` field. This is associated with a scalar value of either `true` or `false`, rather than a list within a sub-document. For this, `test:true` or `test:false` would be appropriate -- don't use `test:(values:List((true)))`.

#### Sort Parameters

Use the `sortOrder` parameter to sort results. Accepted values: `ASCENDING` (default) or `DESCENDING`.

It's optional to specify a sort for the account finder.

#### Sample Request

The following sample request searches for Ad Accounts where `type` is `BUSINESS` and `status` is either `ACTIVE` or `CANCELED`. It also sorts by ID in descending order.

Note

The following call may return both *test* and *non-test* accounts.To search only non-test accounts, filter test accounts by specifying `search.test=false`.To search only test accounts, specify `search.test=true`.

# [http](#tab/http)
Include request header: `X-Restli-Protocol-Version: 2.0.0`

```http
GET https://api.linkedin.com/rest/adAccounts?q=search&search=(type:(values:List(BUSINESS)),status:(values:List(ACTIVE,CANCELED)))&sortOrder=DESCENDING
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts?q=search&search=(type:(values:List(BUSINESS)),status:(values:List(ACTIVE,CANCELED)))&sortOrder=DESCENDING' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "test": false,
            "changeAuditStamps": {
                "created": {
                    "time": 1479402003000
                }, 
                "lastModified": {
                    "time": 1479402004534
                }
            }, 
            "currency": "USD", 
            "id": 507404993, 
            "name": "Dunder Mifflin Account", 
            "notifiedOnCampaignOptimization": true, 
            "notifiedOnCreativeApproval": true, 
            "notifiedOnCreativeRejection": true, 
            "notifiedOnEndOfCampaign": true, 
            "reference": "urn:li:organization:2414183", 
            "servingStatuses": [
                "BILLING_HOLD"
            ], 
            "status": "ACTIVE",
            "type": "BUSINESS", 
            "version": {
                "versionTag": "4"
            }
        }
    ],
    "metadata": {
      "nextPageToken": "DgGerr1iVQreCJVjZDOW_grcp63nueBDipsS4DJpvJo"
    }
}
```

API Call to get the next set of results would use the nextPageToken passed in the response above.

## Batch Create Ad Accounts

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/48oliw9/account-management)

Multiple Ad Accounts can be created in a single API call. The endpoint request body requires an `elements` array that contains each Ad Account you would like to create.

Note that the `X-RestLi-Method` header must be included in the request and set to `BATCH_CREATE`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts
```

```json
{
    "elements": [
        {
            "currency": "USD", 
            "name": "MyTestAccount 1", 
            "notifiedOnCampaignOptimization": true, 
            "notifiedOnCreativeApproval": true, 
            "notifiedOnCreativeRejection": true, 
            "notifiedOnEndOfCampaign": true, 
            "type": "BUSINESS"
        }, 
        {
            "currency": "USD", 
            "name": "MyTestAccount2", 
            "notifiedOnCampaignOptimization": true, 
            "notifiedOnCreativeApproval": true, 
            "notifiedOnCreativeRejection": true, 
            "notifiedOnEndOfCampaign": true, 
            "type": "BUSINESS"
        }
    ]
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
    "elements": [
        {
            "currency": "USD", 
            "name": "MyTestAccount 1", 
            "notifiedOnCampaignOptimization": true, 
            "notifiedOnCreativeApproval": true, 
            "notifiedOnCreativeRejection": true, 
            "notifiedOnEndOfCampaign": true, 
            "type": "BUSINESS"
        }, 
        {
            "currency": "USD", 
            "name": "MyTestAccount2", 
            "notifiedOnCampaignOptimization": true, 
            "notifiedOnCreativeApproval": true, 
            "notifiedOnCreativeRejection": true, 
            "notifiedOnEndOfCampaign": true, 
            "type": "BUSINESS"
        }
    ]
}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "location": "/adAccounts/123456",
            "status": 201,
            "id": "123456"
        },
        {
            "location": "/adAccounts/987654",
            "status": 201,
            "id": "987654"
        }
    ]
}
```

## Working with Test Ad Accounts

LinkedIn enables you to create a test Ad Account so you can develop and demo your integration. A test Ad Account provides several benefits, including the ability to create test ads via the API which are not served and not billed.

Use a test Ad Account to:

- Integrate with new ads API features (e.g., new formats).
- Test or demo your integration with the LinkedIn marketing platform.

Follow these steps to set up your test Ad Account:

- Create a test Ad Account using the `/adAccounts` endpoint. Include an additional boolean parameter `test` to indicate this is a test Ad Account. Note that you can only create one test Ad Account per developer application.
- Using the test Ad Account, perform other actions like creating and updating ads and creatives as you normally would.
- Note these behaviors in test Ad Accounts:
- All creatives created under a test Ad Account are never served in production.
- Creatives under the test Ad Account are auto-rejected in the review process.
- Test campaigns don't require billing details or incur any costs.
- No reporting data is available from `/adAnalytics` for test campaigns as they don't get served.
- Reporting data is not available because impressions don't occur under a test account and no social actions can be measured.
- Test accounts don't support Audience segment upload.
- Only business accounts support test Ad Accounts. Test enterprise Ad Accounts are not available.
- You can't create a test Ad Account in Campaign Manager. You must create a test Ad Account using an API endpoint.

### Other Test Ad Account Attributes

The following list details other attributes for test Ad Accounts:

- You can't change the status of an existing Ad Account to be a test account. The only way an Ad Account can be a test Ad Account is if you establish it as a test account when you initially create it.
- Any object you create in a test Ad Account has the `test` flag enabled, indicating the test status of the account is true. All child objects within the test account inherit the `test` flag.
- When you set up a test account, the account doesn't require any credit card or payment information.
- Campaigns set up under a test account are not available publicly.
- You can't duplicate a campaign within a test account under a production account.

## Creating a Test Ad Account

Create a test Ad Account using the `adAccounts` API by including an additional boolean `test` flag to `true` on the payload.

### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts 
```

```json
{
        "currency": "USD",
        "name": "NAME_OF_T_ACCOUNT",
        "notifiedOnCampaignOptimization": true,
        "notifiedOnCreativeApproval": true,
        "notifiedOnCreativeRejection": true,
        "notifiedOnEndOfCampaign": true,
        "reference": "urn:li:organization:2414183",
        "type": "BUSINESS",
        "test": true
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts ' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
        "currency": "USD",
        "name": "NAME_OF_T_ACCOUNT",
        "notifiedOnCampaignOptimization": true,
        "notifiedOnCreativeApproval": true,
        "notifiedOnCreativeRejection": true,
        "notifiedOnEndOfCampaign": true,
        "reference": "urn:li:organization:2414183",
        "type": "BUSINESS",
        "test": true
}'
```

---

### Retrieving a Test Ad Account

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountID}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

Note

`/test` can't be set to true if `/type` is set to ENTERPRISE

```json
{
        "currency": "USD",
        "name": "bizTestAccount",
        "notifiedOnCampaignOptimization": true,
        "notifiedOnCreativeApproval": true,
        "notifiedOnCreativeRejection": true,
        "notifiedOnEndOfCampaign": true,
        "reference": "urn:li:organization:2414183",
        "type": "BUSINESS",
        "test": true
}
```

### Creating a Campaign Under the Test Ad Account

The approach to creating campaigns, campaign groups, and creatives under a test Ad Account each require the same steps. As an example of creating a test account entity, the following request creates a campaign under test Ad Account "XXX213".

#### Sample Request

The following example methods create a test ad campaign under test Ad Account "XXX213", and a retrieval shows that the `test` flag has been set.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns
```

```json
{
    "locale": {...},
    "targetingCriteria": {...},
    "dailyBudget": { "amount": "25", "currencyCode": "USD" }, 
    "audienceExpansionEnabled": true, 
    "type": "TEXT_AD", 
    "status": "ACTIVE", 
    "associatedEntity": "urn:li:organization:2414183",
    "account": "urn:li:sponsoredAccount:XXX213",
    "name": "sample campaign data", 
    "costType": "CPC", ...
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--data '{
    "locale": {...},
    "targetingCriteria": {...},
    "dailyBudget": { "amount": "25", "currencyCode": "USD" }, 
    "audienceExpansionEnabled": true, 
    "type": "TEXT_AD", 
    "status": "ACTIVE", 
    "associatedEntity": "urn:li:organization:2414183",
    "account": "urn:li:sponsoredAccount:XXX213",
    "name": "sample campaign data", 
    "costType": "CPC", ...
}'
```

---

### Retrieving a Test Campaign

Every campaign under a Test Ad Account is a Test Campaign and hence, you'll find "test" to be true.

#### Sample Request

The following request is a retrieval of a campaign under test Ad Account "XXX213".

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{adCampaignID}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{adCampaignID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "sponsoringLandingPage": false,
    "targetingCriteria": {...},  
    "type": "TEXT_AD",  "locale": {...}, 
    "costType": "CPC", 
    "id": YYY695,
    "activationTime": 0,
    "audienceExpansionEnabled": true,
    "test": true, 
    "associatedEntity": "urn:li:organization:2414183",
    "dailyBudget": { "currencyCode": "USD", "amount": "25" },    
    "name": "sample campaign data",
    "account": "urn:li:sponsoredAccount:XXX213", ...
}
```

### Finder Support

The finder for each entity must be able to filter out the test and non-test ones. The finder calls for account, campaign group, campaign, and creative returns test entities (e.g., test accounts, test campaign group, test campaign and test creative) unless test entities are being explicitly filtered out.

The only change needed to search a test entity is the following: `search.test=true`

#### AccountSearch

Search for all test accounts in DRAFT status by using `search.test=true` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts?q=search&search.status.values[0]=DRAFT&search.test=true
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts?q=search&search.status.values[0]=DRAFT&search.test=true' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

Search for all non-test accounts in DRAFT status by using `search.test=false` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts?q=search&search.status.values[0]=DRAFT&search.test=false
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts?q=search&search.status.values[0]=DRAFT&search.test=false' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
```

---

Similarly, `CampaignGroupSearch`, `CampaignSearch`, `CreativeSearch` have been modified to enable search based on test account or not.

#### Campaign Group Search

Find ACTIVE Test Campaign Groups by using `search.test=true` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaignGroups?q=search&search.status.values[0]=ACTIVE&search.test=true
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaignGroups?q=search&search.status.values[0]=ACTIVE&search.test=true' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

To search for non-test campaign groups, specify `search.test=false` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaignGroups?q=search&search.status.values[0]=ACTIVE&search.test=false
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaignGroups?q=search&search.status.values[0]=ACTIVE&search.test=false' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Campaign Search

Find Five ACTIVE Test Campaigns by using `search.test=true` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns?q=search&search.status.values[0]=ACTIVE&search.test=true&count=5
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns?q=search&search.status.values[0]=ACTIVE&search.test=true&count=5' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

To search for non-test campaign, specify `search.test=false`

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns?q=search&search.status.values[0]=ACTIVE&search.test=false&count=5
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns?q=search&search.status.values[0]=ACTIVE&search.test=false&count=5' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Creative Search

To search for test creatives, specify `search.test=true` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCreatives?q=search&search.status.values[0]=ACTIVE&search.test=true&count=5
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCreatives?q=search&search.status.values[0]=ACTIVE&search.test=true&count=5' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

To search for non-test creatives, specify `search.test=false` in finder calls.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCreatives?q=search&search.status.values[0]=ACTIVE&search.test=false&count=5
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCreatives?q=search&search.status.values[0]=ACTIVE&search.test=false&count=5' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

### API Error Details

The following table details potential errors that may generate when working with test Ad Accounts.

| Scenario | Message | Reason | Type |
| --- | --- | --- | --- |
| Create a test account | Syntax exception in path variables | Remove `X-Restli-Protocol-Version: 2.0.0` from the request header |  |
| Creating Test Enterprise Account | `/test` cannot be set to true if `/type` is set to ENTERPRISE | CONDITIONAL\_INVALID\_VALUE | INVALID\_VALUE |
| Creating More Than One Test Account Per App | Cannot create another test account. Each developer application may have a maximum of 1 test account(s) associated with it | TEST\_ACCOUNT\_LIMIT\_REACHED | INVALID\_VALUE |
| Batch Create More Than One Test Account Per App | Batch create request of 2 test accounts failed. Each developer application may have a maximum of 1 test account(s) associated with it | BATCH\_CREATION\_TEST\_ACCOUNTS\_CROSSING\_LIMIT | ACTION\_NOT\_ALLOWED |
| Uploading Audience Under a Test Account | Segment creation is not supported for test accounts | SEGMENT\_CREATION\_NOT\_ALLOWED\_FOR\_TEST\_ACCOUNTS | ACTION\_NOT\_ALLOWED |
| Converting Existing Account to Test | Attempted to change the value of an un-editable field. | -- | FIELD\_NOT\_EDITABLE |
| Creating Test Campaign Providing Flag | Field is not allowed on creation. | -- | FIELD\_NOT\_ALLOWED |