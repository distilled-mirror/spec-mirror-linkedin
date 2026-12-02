# Manage Audience Restrictions - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

When serving Sponsored Content off network, LinkedIn offers a way for advertisers to opt out of serving certain sites and mobile applications. Manage mobile application restrictions using mobile IAB (Interactive Advertising Bureau) categories and desktop and mobile web restrictions by domains.

Additionally you can also create an allowlist of domains and mobile applications and option to serve only on those sites and mobile applications.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

See [Account Access Controls](../account-structure/account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

## Manage IAB Categories

- Create A Campaign With IAB Category Exclusions
- Update IAB Category Exclusions In An Existing Campaign
- Delete IAB Category Exclusions From A Campaign
- Disable Offsite Sponsored Content Delivery

### Request Body Fields

| Field Name | Type | Description |
| --- | --- | --- |
| offsitePreferences | optional iabCategories | The set of IAB categories that this campaign may be excluded from based on where the ad request is from. Mobile Apps, Mobile Web, and Desktop inventory are all classified into one or more of these categories. |
| offsitePreferences.iabCategories.exclude | optional IABCategoryUrn[] | Excluded list of IAB categories. |
| offsiteDeliveryEnabled | boolean | Allow this campaign access to be served on the LinkedIn Advertising Network |

### Create a Campaign with IAB Category Exclusions

To exclude a campaign from certain websites or applications, enter an IAB category URN in the exclusion list of `offsitePreferences`. Generate an IAB category URN using the [`iabCategory` API](../../../../shared/references/v2/standardized-data/iab-categories?context=linkedin/marketing/context), and append it to `urn:li:iabCategory:`.

As these categories don't change often, we recommend that you call the `iabCategory` discovery API, cache the data, and do occasional refreshes.

To add the URN to the excluded list in `offsitePreferences`, the [`offsiteDeliveryEnabled` flag](linkedin-audience-network) must be set to `true`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns
```

```json
{
   //Standard request to create a campaign. See campaign documentation for full samples.
   "offsiteDeliveryEnabled":true,
   "offsitePreferences":{
      "iabCategories":{
         "exclude":[
            "urn:li:iabCategory:IAB5-3",
            "urn:li:iabCategory:IAB1-1"
         ]
      }
   }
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
   //Standard request to create a campaign. See campaign documentation for full samples.
   "offsiteDeliveryEnabled":true,
   "offsitePreferences":{
      "iabCategories":{
         "exclude":[
            "urn:li:iabCategory:IAB5-3",
            "urn:li:iabCategory:IAB1-1"
         ]
      }
   }
}'
```

---

### Update IAB Category Exclusions

Add IAB category exclusions through a partial update to an existing campaign.

To add the URN to the excluded list in `offsitePreferences`, the [`offsiteDeliveryEnabled` flag](linkedin-audience-network) must be set to `true`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}
```

```json
{
    "patch": {
        "$set": {
            "offsiteDeliveryEnabled": true,
            "offsitePreferences": {
                "iabCategories": {
                    "exclude": [
                        "urn:li:iabCategory:IAB5-3",
                        "urn:li:iabCategory:IAB1-1"
                    ]
                }
            }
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
            "offsiteDeliveryEnabled": true,
            "offsitePreferences": {
                "iabCategories": {
                    "exclude": [
                        "urn:li:iabCategory:IAB5-3",
                        "urn:li:iabCategory:IAB1-1"
                    ]
                }
            }
        }
    }
}'
```

---

### Delete IAB Exclusions

To remove any exclusions, clear the `exclude` object.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}
```

```json
{
    "patch": {
        "$set": {
            "offsitePreferences": {
                "iabCategories": {
                    "exclude": []
                }
            }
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
            "offsitePreferences": {
                "iabCategories": {
                    "exclude": []
                }
            }
        }
    }
}'
```

---

### Disable Offsite Sponsored Content Delivery

If you don't want LinkedIn to serve your content off network, set the [offsiteDeliveryEnabled flag](linkedin-audience-network) on your campaign to `false`.

## Viewing Domain Block/Allow Lists

By using [domain block/allow lists](https://www.linkedin.com/help/linkedin/answer/83630), advertisers ensure that their ads are only served to their target audience and excluded/included from certain specific websites. [Learn more](https://www.linkedin.com/help/linkedin/answer/83633) about uploading a block/allow list within Campaign Manager.

Domain block/allow lists can be uploaded through the Campaign Manager UI as [documented here](https://www.linkedin.com/help/linkedin/answer/83633) or through the API as documented below in Creating Domain Publisher Lists.

- Get a Campaign with Domain Restricted List
- Get Publisher Restriction List File Details
- Get All Publisher Restriction List File Details by Advertiser Account
- Get Global Publisher Allow List of Domains and Apps
- Get Publisher List File Download URL
- Get Publisher Restriction Files Details Applied at Advertiser Account

### Get a Campaign with Domain Restricted List

The following example fetches a Sponsored Update campaign that has offsite serving enabled. The offsite audience excludes/includes some domains. For brevity, the campaign response has been limited to the relevant fields using [projection](../../../../shared/api-guide/concepts/projections?context=linkedin/marketing/context).

Note

A block list is named `adPublisherFile` in the API and is listed under `publisherRestrictionFiles`.

#### Request Body Fields

| Field Name | Type | Description |
| --- | --- | --- |
| offsitePreferences.publisherRestrictionFiles.exclude | optional AdPublisherFileUrn[] | Excluded list of domains |
| offsitePreferences.publisherRestrictionFiles.include | optional AdPublisherFileUrn[] | Included list of domains |
| offsiteDeliveryEnabled | boolean | Allow this campaign access to be served on the LinkedIn Advertising Network |

### Sample Request

# [http](#tab/http)
```http
https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}?fields=offsitePreferences,offsiteDeliveryEnabled,type
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}?fields=offsitePreferences,offsiteDeliveryEnabled,type' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

### Sample Response

```json
{
    "offsiteDeliveryEnabled": true,
    "offsitePreferences": {
        "iabCategories": {
            "exclude": []
        },
        "publisherRestrictionFiles": {
            "exclude": [
                "urn:li:adPublisherFile:1603"
            ],
            "include": [
                "urn:li:adPublisherFile:1604"
            ]
        }
    },
    "type": "SPONSORED_UPDATES"
}
```

### Get Publisher Restriction List File Details

To get more details on the `adPublisherFile` URN in the previous sample response, make an additional request.

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adPublisherRestrictions/1603
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adPublisherRestrictions/1603' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

### Sample Response

```json
{
    "fileName": "Test Block List",
    "changeAuditStamps": {
        "created": {
            "actor": "urn:li:unknown:0",
            "time": 1501619504000
        },
        "lastModified": {
            "actor": "urn:li:unknown:0",
            "time": 1501619504000
        }
    },
    "dataId": "urn:li:media:/AAMB_wDxAAUAAQAAAAAAAAydAAAAJDc4MzJkMDk4LThkNTMtNDkzZC05NmY0LTk0MDc5YzA3ODJhNQ.csv",
    "compressionFormat": "NONE",
    "id": 1603,
    "entity": "urn:li:sponsoredAccount:506106200",
    "type": "BLOCKLIST",
    "status": "SUCCESS",
    "surface": "LAN"
}
```

Alternatively when you fetch the campaign, you can resolve the `adPublisherFile` by [decorating](../../../../shared/api-guide/concepts/decoration?context=linkedin/marketing/context) the URN.

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/133066184?projection=(offsitePreferences(publisherRestrictionFiles(exclude*~)),offsiteDeliveryEnabled,type)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/133066184?projection=(offsitePreferences(publisherRestrictionFiles(exclude*~)),offsiteDeliveryEnabled,type)' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

#### Sample Response

```json
{
    "offsitePreferences": {
        "publisherRestrictionFiles": {
            "exclude": [
                "urn:li:adPublisherFile:1603"
            ],
            "exclude~": [
                {
                    "fileName": "Test Block List",
                    "changeAuditStamps": {
                        "created": {
                            "actor": "urn:li:unknown:0",
                            "time": 1501619504000
                        },
                        "lastModified": {
                            "actor": "urn:li:unknown:0",
                            "time": 1501619504000
                        }
                    },
                    "dataId": "urn:li:media:/AAMB_wDxAAUAAQAAAAAAAAydAAAAJDc4MzJkMDk4LThkNTMtNDkzZC05NmY0LTk0MDc5YzA3ODJhNQ.csv",
                    "compressionFormat": "NONE",
                    "id": 1603,
                    "entity": "urn:li:sponsoredAccount:506106200",
                    "type": "BLOCKLIST",
                    "status": "SUCCESS",
                    "surface": "LAN"
                }
            ]
        }
    },
    "offsiteDeliveryEnabled": true,
    "type": "SPONSORED_UPDATES"
}
```

### Get All Publisher List File Details by Advertiser Account

Fetch publisher restriction lists by Ad Account.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adPublisherRestrictions?q=entity&entity=urn:li:sponsoredAccount:506106200
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adPublisherRestrictions?q=entity&entity=urn:li:sponsoredAccount:506106200' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "fileName": "Test Block List",
            "dataId": "urn:li:media:/AAMB_wDxAAUAAQAAAAAAAAydAAAAJDc4MzJkMDk4LThkNTMtNDkzZC05NmY0LTk0MDc5YzA3ODJhNQ.csv",
            "changeAuditStamps": {
                "created": {
                    "actor": "urn:li:unknown:0",
                    "time": 1501619504000
                },
                "lastModified": {
                    "actor": "urn:li:unknown:0",
                    "time": 1501619504000
                }
            },
            "compressionFormat": "NONE",
            "id": 1603,
            "entity": "urn:li:sponsoredAccount:506106200",
            "type": "BLOCKLIST",
            "status": "SUCCESS",
            "surface": "LAN"
        }
    ],
    "paging": {
        "total": 1,
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

In API version `202611` and later, each list also returns `surface`. Legacy lists may be returned as `BOTH` or without a `surface` value. See Publisher List Surfaces.

### Get Global Publisher Allow List of Domains and Apps

The following example retrieves a URL that can be utilized to perform a basic GET request and retrieve a comprehensive list of domains and apps curated by LAN for displaying ads. You can select from a predefined list of categories to specify the type of publisher list you want to download: either CONNECTED\_TELEVISION or WEB\_AND\_APP, with the default option set to WEB\_AND\_APP. This list can serve as a reference to reduce the size of allowlists and blocklists created by advertisers, as it contains the superset of publishers. Publishers outside of this list will not have ads displayed to them.

#### Request Body

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| publisherListType | The global publisher list category specifies the type of publisher list to be downloaded. CONNECTED\_TELEVISION / WEB\_AND\_APP. Default to WEB\_AND\_APP. | ENUM | YES |

#### Request Header

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| Content-Type | Content type for the request, must be: application/json | String | NO |

#### Response Body Fields

| Field Name | Description | Format | Guaranteed in Response |
| --- | --- | --- | --- |
| value | Collection for the response data | collection | YES |
| downloadSignedUrl | URL to download block list content | URL | YES |

### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/globalPublisherList
```

```json
{
  "publisherListType": "WEB_AND_APP"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/globalPublisherList' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0
--data '{
  "publisherListType": "WEB_AND_APP"
}' 
```

---

### Sample Response

```json
{
  "value": {
    "downloadSignedUrl": "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQE_0g8A8UiOFgAAAWaEbHjizKrQZ4dPxDltpmPEHS-wdlXITXHYJp7SHZkbeCdS_Tqo077_EpEB1IO-i-m_LZzmIfHXhtGAJj1f1JZ4HOozhzfjZ_U3U7U-jkRm3nt5VXQp2tiDm2GsQbspN4MKhSRjF_zsmPF_XPU4kT5m09_2qSPlMTT40ICFfInn4H8rCygOlxLEX7kuMbjPjRQoogc-VBZuYIHv8q6r2yzjWqoBLzjKYyN79PpJ18DBu08xYnrNufHcuBX9QPCK8lTX_1bt1Rgl-Ml2Fwi13aslsvvBg9dERu0I0TBboKmSx-O4s_V_AwTGz4FDhyjDwvpftCF1D2uSjtkk-4BV6tdaLpn3nupuRY9sl9MleWd08fJ2UR0EOxHz_PbC5e_iPgw3XXpyDvhjreMofoqQ0DFtLZS-T922Y_m-Jv28Uv1C0x4OOKRmTOvcBQgfRy0So2UnwSl1JMaKa9L-WFlQGPCuksnnc81hoh3zUGjW9D01NxJZ2v7RwJOQtCjeEug1Ktb8AGTE7Purpidh_0P867MtAaCQ0YV-h0o61K2sOx_VK4mcPzdF1GikN2m3prO_b8LHjhNtxxEg"
  }
}
```

### Download Content of Block/Allow List File

The contents of a Publisher list file can be download through the following API.

### Get Publisher List File Download URL

The following API returns a URL where the block/allow list file content can be downloaded.

```http
POST https://api.linkedin.com/rest/adPublisherRestrictions?action=generateRestrictionsDownloadUrl
```

#### Request Body

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| publisherRestrictionId | Id of the publisher restriction record | Numeric | NO |

#### Request Header

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| Content-Type | Content type for the request, must be: application/json | String | NO |

### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions?action=generateRestrictionsDownloadUrl
```

```json
{
  "publisherRestrictionId": {id}
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions?action=generateRestrictionsDownloadUrl' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
  "publisherRestrictionId": {id}
}'
```

---

#### Sample Response

```json
{
  "value": {
    "downloadSignedUrl": "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQE_0g8A8UiOFgAAAWaEbHjizKrQZ4dPxDltpmPEHS-wdlXITXHYJp7SHZkbeCdS_Tqo077_EpEB1IO-i-m_LZzmIfHXhtGAJj1f1JZ4HOozhzfjZ_U3U7U-jkRm3nt5VXQp2tiDm2GsQbspN4MKhSRjF_zsmPF_XPU4kT5m09_2qSPlMTT40ICFfInn4H8rCygOlxLEX7kuMbjPjRQoogc-VBZuYIHv8q6r2yzjWqoBLzjKYyN79PpJ18DBu08xYnrNufHcuBX9QPCK8lTX_1bt1Rgl-Ml2Fwi13aslsvvBg9dERu0I0TBboKmSx-O4s_V_AwTGz4FDhyjDwvpftCF1D2uSjtkk-4BV6tdaLpn3nupuRY9sl9MleWd08fJ2UR0EOxHz_PbC5e_iPgw3XXpyDvhjreMofoqQ0DFtLZS-T922Y_m-Jv28Uv1C0x4OOKRmTOvcBQgfRy0So2UnwSl1JMaKa9L-WFlQGPCuksnnc81hoh3zUGjW9D01NxJZ2v7RwJOQtCjeEug1Ktb8AGTE7Purpidh_0P867MtAaCQ0YV-h0o61K2sOx_VK4mcPzdF1GikN2m3prO_b8LHjhNtxxEg"
  }
}
```

#### Response Body Fields

| Field Name | Description | Format | Guaranteed in Response? |
| --- | --- | --- | --- |
| value | Collection for the response data | collection | YES |
| downloadSignedUrl | URL to download publisher list content | URL | YES |

### Download Content of the Publisher List File

To download the content of the publisher list file, simply invoke `downloadSignedUrl` obtained from the previous GET call. The URL is fully qualified including `www.linkedin.com` part.

```
GET {downloadSignedUrl}
```

### Get Publisher Restriction Files Details Applied at Advertiser Account

Retrieves the `allowlist/blocklist` applied at the ad account level. Allows you to view the current publisher restriction files configured for a specific sponsored account. The response provides include lists (allowlists) and exclude lists (blocklists) of publisher file URNs, along with audit information about when the preferences were created and last modified.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "offsiteAccountPreferences": {
        "publisherRestrictionFiles": {
            "include": [
                "urn:li:adPublisherFile:11",
                "urn:li:adPublisherFile:12"
            ],
            "exclude": [
                "urn:li:adPublisherFile:15",
                "urn:li:adPublisherFile:16"
            ]
        }
    },
    "changeAuditStamps": {
        "created": {
            "time": 1755070193854
        },
        "lastModified": {
            "time": 1755610707430
        }
    }
}

```

#### Response Fields

| Field | Type | Description | Optional |
| --- | --- | --- | --- |
| offsiteAccountPreferences | OffsiteAccountPreferences | Offsite account preferences for this account. | No |
| offsiteAccountPreferences.publisherRestrictionFiles | PublisherRestrictionFiles | Contains allowlist/blocklist file URNs. | No |
| offsiteAccountPreferences.publisherRestrictionFiles.include | AdPublisherFileUrn[] | List of publisher file URNs to allow (allowlist). | No |
| offsiteAccountPreferences.publisherRestrictionFiles.exclude | AdPublisherFileUrn[] | List of publisher file URNs to block (blocklist). | No |
| changeAuditStamps | ChangeAuditStamps | Audit stamps tracking last modification (read-only). | No |
| changeAuditStamps.created | Timestamp | Creation time in epoch milliseconds. | No |
| changeAuditStamps.lastModified | Timestamp | Last modification time in epoch milliseconds. | No |

## Creating Domain Publisher Lists

The Publisher List APIs provide higher control to advertisers by giving them the ability to define where their ads should or shouldn't appear. You have the ability to disable/enable serving their campaigns from certain apps and websites by creating block/allow lists through the API.

### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| uploadSignUrl | URL | URL to upload block list csv file |
| data-binary | file | File details with location that has block list to upload |
| location | string | Location of the uploaded file |
| dataId | media URN | Media URN with details of uploaded file location |
| entity | URN | Sponsored Account URN of the Campaign |
| fileName | string | Description of the uploaded file |
| publisherRestrictionId | numeric | Id of the newly created adPublisherRestrictions record |
| downloadSignedUrl | URL | URL to download the content of uploaded block list file |
| type | ENUM | Type of the uploaded file BLOCKLIST/ALLOWLIST |
| surface | ENUM | Placement the list applies to: `LAN` (LinkedIn Audience Network), `CTV` (Connected TV), or `BOTH` (legacy lists created before surfaces were introduced; read-only). Available in API version `202611` and later. See Publisher List Surfaces. |

### Publisher List Surfaces

Note

The `surface` field is available in API version `202611` (November 2026) and later. Earlier API versions don't accept or return it.

Each publisher list applies to a single surface, and the surface must match the campaigns that use the list.

| Surface | Description |
| --- | --- |
| LAN | The list applies to LinkedIn Audience Network campaigns. |
| CTV | The list applies to Connected TV campaigns. |
| BOTH | Legacy list created before surfaces were introduced. Existing campaign and account associations keep applying to both LAN and CTV, but you can't create new `BOTH` lists or add a legacy list to a new campaign or account-level association. Legacy lists may also be returned without a `surface` value. |

- In version `202611` and later, `surface` is required when you create a list and must be `LAN` or `CTV`.
- `surface` can only be set when the list is created. To use a list on a different surface, create a new list.
- When you associate a list with a campaign, the list's surface must match the campaign. Existing partner API accounts have a migration window that ends on December 15, 2026. After that date, a campaign request that uses a list whose surface doesn't match fails with HTTP `400` on every API version. Lists already attached to campaigns keep working. For the campaign validation rules and a sample `INVALID_VALUE_FOR_FIELD` error response, see [Publisher Restriction Files](../account-structure/create-and-manage-campaigns#publisher-restriction-file-validation) in Create and Manage Campaigns.
- Account-level trust preferences don't have a campaign surface to match. Once surfaces are enabled for the account (enforced for existing partner API accounts on every API version after December 15, 2026), a newly associated list can have either `LAN` or `CTV` as its surface. Adding a legacy list (`BOTH` or unspecified) fails with HTTP `400`; lists already applied to the account keep working. See Apply publisher restriction at ad account level.

### Upload Domain Block Lists And Create Restriction

Uploading of a list with blocked/allowed domains and creating a campaign restriction to use it's a multi-step process.

1. Please review the CSV template and guidelines in this [help center article](https://www.linkedin.com/help/linkedin/answer/83633) to prepare a successful publisher list file.
2. Obtain a URL to upload the content
3. Upload the publisher list file
4. Create the publisher restriction
5. Apply publisher restriction at ad account level

### Obtain a URL to Upload the Content

Use the following API to get the URL where you can upload your publisher restriction list file.

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions?action=generateRestrictionsUploadUrl
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions?action=generateRestrictionsUploadUrl' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

#### Sample Response

```json
{
  "value": {
    "uploadSignUrl": "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQFFC-Geqr_KYwAAAWZpL87yDFipgwXwWnG72OKIeDoTKqBzpXK_xMYgWYJu_A3dnSqPFUjBY9xhhx3z8FVVzKbwyg6A-ZuMkKJs4cUCnbMZJ4Qz3xug9FwVTGnnqWgB5_BLKr-HP-90a6P2drsm459tSOeuOgNqrsL1P2Cpj7MDuHgV9qqnxbEaxbHeMLHrzk8zVJx4yZTzkEUguBX6PPCOss3uSbzntZt7wk9B5ZtVSdwUd4eOe9hkuKEt78dN9u3KAyoJ3oonnt8sl2Gyvq_X2et6PW5GpHGcnM4Zy16iJIjzffTn5Xp1Im1vp7JSYw5J_eDtJE98-6mgYeOIF0oX8m0-BJF1H0u1j0rIt01t3y-DrGR9EyyDtArc9mMrllrR7SyuuYz0T106yjyxd8mrJVJqWDavo-1kpRTLUGKrQjusTfcIDbbkTWQaW13NSUiZkZsEzJuP1-GBbWuebj1GlZLUaijePOvni3lS8DO9SNqBtF4AUK4KwhuqYvJCrCBkZ5JmktEoPsAq6RJBPlFiFgS1VvXPZ2Xb4KjlnyxdM98NQTdfZcs_1kTo68YDZF-1CwTofXdBJtwXH-R_gGMq0Z74Imh7QwAns5osgp96Tm3qXuvYUF9R0ndXtPrd3DGIOgapJ7XYQZtIlEt9DXkEtwTqFiSvq3USYmQSBHDDaCP-Usfik-ILKgQ8UNWQ2lund8tQeO3yqj-hH2ObI7vRANkH4Q1i-25tVAYjEgmV20tqrRSxZZJfiOy6FxzEhmgxw3xLhkAiSmFDT_2Z9PUZ7HXQDguBcsBqguvvjQW56-ud2S9CEk9cfos3zFcuLr2llHFN6pOW5tgkFxY8nHydcJnNkrSvh_DUvqPcuV2vFi7F5kzRoDDNJ2CkUqCEbyJ0C5AnFvTQm9LgndlJjpvdxyIhIRjPzWjhcLRkiifKpwywQID3WQ0mUOieSypKkUflOPY5Ah7_Gvr38uX6F8kqLQAUd7mDnDrvaVKzTNIuMLaEoJLp5Rs"
  }
}
```

#### Response Body Fields

| Field Name | Description | Format | Guaranteed in Response? |
| --- | --- | --- | --- |
| value | Collection for the response data | collection | YES |
| uploadSignUrl | URL to upload publisher list file | URL | YES |

### Upload the Publisher List File

Using the `uploadSignUrl` from the above request, you can upload the block/allow list file stored in your local computer.

- Find the full file path and name for your block/allow list file.
- Use the following API call to upload the block/allow list csv file.

```curl
curl -i {uploadSignUrl} --data-binary @{csv file name}
```

### Sample Request

```curl
curl -i "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQFVRiTireeDqQAAAWcaXRMl2JPZd5aIs9gs70cBHxBxCa_Hg6wMRJEf7BuAtu_Xd_JFxrlqay3cGNxqif64gXA4NvTrDhCluxjDaaKkUG066nGIJm-wglQS2a8JzMdwrvJ7el5ATTjbONRv0xVT-dXF0zbej5RblSnuRmpk66Ar8s_dA9EPOhkX0rQiPnUZ967iFutSX0aBINoXE_fOLx1LHKZtx6AfpYZuQ7CnMxDBS-UDnRrJma--O2-vx1MfGN4GRXikFR37EhRFc4z-OiOPSw2z3M6Qv8XfaBrx7J8bS2fVhy2tS4OhfR5jusDm02e_Byhipn_Zm-iiGF9GUkT3CZXOplI83NLr0Tmy6Lb1M4tegVZGIuAe4EBrYCPEhParwe16GQ0J6TDR430M0HRh0KSOJhNQFwI_jQCRFulK0VNXtIXzPGcL90B3SPrk1xzeT5XXKU264BENYBcqJhAJ38rUc4Z75xaJhBR29QMGWYp4QAX9f15W_F7AKdKRUrZ1HkCH1ssCLiOaffSNt0WpOOqfdDR_tUsXGhbqNszEPpLPhHyOT9G-9iEWDvnfWO6KCgjNiZMX46vBl_Ypm53ScwQBoc9UOeGd_dmqLIzMrUSF69ciQW0U91yqficNcWCMZpexEyIiK1PkfvQn4kI0ig2b3YSKswNJuLbezExB2WKh2U9Yamqqf3t46-XP3YBLnmBS_hBLQJOJIbyDAqpYuTxOonHqOOmjHZWkwmso4mQls8Kxh5eMLIyHyMbIScWwHb7T1ZUaBR91P-SDJww3bXalThbDU1RXThKPtgKwPlUqhSrVtGQx0ccsbfzlRtPkSPnnPx6V9RIRLsrFLe_NcELEBXWjDv0VNEkjriExmxKpSPwp5P8DZXlmEg8KN0CTmFUQi4NETUcZ1LkF9PeT5WAKvhdR_XxmOJ7qnrm3rw" 
-H 'Authorization: Bearer <BEARER_TOKEN>' 
--data-binary @BlockList.csv
```

### Sample Response

From the API response, find the value of the `location` header. This value is used for the media URN while creating the publisher restrictions in the next step.

```json
location: /AAUQBADxAAQAAQAAAAAAABB7AAAAJDBjOTY0ODk5LTMyMTMsfdsBkNS1iMjkyLThmNDJlYjVkNmI4ZQ.csv
```

### Create the Publisher Restriction

Now that the Publisher list file has been uploaded, you can create an `adPublisherRestriction` to be used in an Ad Campaign.

```http
POST https://api.linkedin.com/rest/adPublisherRestrictions
```

#### Request Body Fields

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| dataId | Media URN of the location | URN | NO |
| entity | SponsoredAccount URN | URN | NO |
| fileName | File name | String | NO |
| type | File type BLOCKLIST/ALLOWLIST, BLOCKLIST is default | ENUM | YES |
| surface | Surface the list applies to: `LAN` or `CTV`. `BOTH` isn't accepted. Can't be changed after the list is created. Required in version `202611` and later. Not supported in earlier versions; omit it. | ENUM | Conditional |

#### Request Header

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| Content-Type | Content type for the request, must be: application/json | String | NO |

The following samples use version `202611` and later, so they include `surface`. For earlier versions, omit `surface`.

#### Sample Request for Allowlist

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions 
```

```json
{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "Allowlist.csv",
  "type": "ALLOWLIST",
  "surface": "LAN"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "Allowlist.csv",
  "type": "ALLOWLIST",
  "surface": "LAN"
}'
```

---

#### Sample Request for Blocklist

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions
```

```json
{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "surface": "CTV"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "surface": "CTV"
}'
```

---

#### Sample Response

The ID of the newly created record can be parsed out of the `location` header.

```json
location: /adPublisherRestrictions/28424
```

#### Errors

| HTTP Status | Error Code | Description |
| --- | --- | --- |
| 400 | None | In version `202611` and later, `surface` is missing or isn't `LAN` or `CTV`. |
| 400 | SURFACE\_AWARE\_API\_VERSION\_REQUIRED | A request using an earlier API version tries to create a list for a sponsored account that uses separate LAN and CTV lists. Use version `202611` or later and set `surface` to `LAN` or `CTV`. |
| 422 | None | A partial update tries to change `surface` on an existing list. Create a new list instead. |

#### Sample error: Missing or invalid surface

In version `202611` and later, a create request that omits `surface` or sets it to `BOTH` fails.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions
Linkedin-Version: 202611
```

```json
{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "type": "BLOCKLIST"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions' \
-H 'Authorization: ******' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "type": "BLOCKLIST"
}'
```

---

```json
{
  "message": "surface is required when creating a list and must be LAN or CTV.",
  "status": 400
}
```

#### Sample error: Surface-aware API version required

A create request that uses an API version earlier than `202611` fails when the sponsored account uses separate LAN and CTV lists. Retry with API version `202611` or later and set `surface` to `LAN` or `CTV`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions
Linkedin-Version: 202610
```

```json
{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "type": "BLOCKLIST"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions' \
-H 'Authorization: ******' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: 202610' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
  "dataId": "urn:li:media:/AAUQAQCwAAQAAQAAAAAAAADPAAAAJDIxYTllNzllLTQ0Y2EtNDgdfgfd4i05NTcyLTEwYWVmYTgxNWY4Yg.csv",
  "entity": "urn:li:sponsoredAccount:518306371",
  "fileName": "BlockList.csv",
  "type": "BLOCKLIST"
}'
```

---

```json
{
  "code": "SURFACE_AWARE_API_VERSION_REQUIRED",
  "message": "Separate LAN and CTV publisher lists are enabled for this sponsored account. The requested API version does not support creating these lists. Use a surface-aware API version and specify `surface` as `LAN` or `CTV`.",
  "status": 400
}
```

#### Sample error: Changing surface after creation

`surface` is create-only. A partial update that tries to change it fails with HTTP `422 Unprocessable Entity`. To use the list on a different surface, create a new list.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPublisherRestrictions/28424
X-RestLi-Method: PARTIAL_UPDATE
```

```json
{
  "patch": {
    "$set": {
      "surface": "CTV"
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPublisherRestrictions/28424' \
-H 'Authorization: ******' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
--data '{
  "patch": {
    "$set": {
      "surface": "CTV"
    }
  }
}'
```

---

The request fails with the following status. The response body contains a validation message that identifies `/surface` as a field that can't be changed after creation. The exact message text may vary, so check the status code rather than the message.

```http
HTTP/1.1 422 Unprocessable Entity
```

### Apply Publisher Restriction at Ad Account Level

The `/adAccountTrustPreferences` API is used to manage account-level brand safety controls, specifically allowlists and blocklists for the LinkedIn Audience Network. This API enables you to view and update publisher restrictions (web domains/app store URLs) at the ad account level.

```http
https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}
```

Create or update the allowlist/blocklist for an ad account. This endpoint performs an upsert operation, which means if trust preferences don't exist for the account, they will be created. If they already exist, they will be updated with the new values. You can specify publisher restriction files for both include lists (allowlists) and exclude lists (blocklists).

#### Request Schema

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| offsiteAccountPreferences | OffsiteAccountPreferences | Account-level offsite preferences configuration | Yes |
| offsiteAccountPreferences.publisherRestrictionFiles | PublisherRestrictionFiles | Publisher restriction files configuration | Yes |
| offsiteAccountPreferences.publisherRestrictionFiles.include | AdPublisherFileUrn[] | List of publisher file URNs to allow (allowlist). Only ads on these domains/apps will be served. | No |
| offsiteAccountPreferences.publisherRestrictionFiles.exclude | AdPublisherFileUrn[] | List of publisher file URNs to block (blocklist). Ads will not be served on these domains/apps. | No |

Each list keeps the surface (`LAN`, `CTV`, or legacy `BOTH`) saved when it was created. Every referenced list must exist; otherwise the request fails with HTTP `400` and the message `Invalid publisher list Id(s): [...]`. Once publisher list surfaces are enabled for an ad account (enforced for existing partner API accounts on every API version after December 15, 2026), any list newly added to the account-level allowlist or blocklist must be a `LAN` or `CTV` list; adding a legacy (`BOTH` or unspecified) list fails with HTTP `400`. Lists already applied to the account keep working.

#### Request Header

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| Content-Type | Content type for the request, must be: application/json | String | NO |

#### Sample Request

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}
```

```json
{
  "offsiteAccountPreferences": {
    "publisherRestrictionFiles": {
      "include": [
        "urn:li:adPublisherFile:13"
      ],
      "exclude": [
        "urn:li:adPublisherFile:12"
      ]
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
    "offsiteAccountPreferences": {
        "publisherRestrictionFiles": {
            "include": [
                "urn:li:adPublisherFile:13"
            ],
            "exclude": [
                "urn:li:adPublisherFile:12"
            ]
        }
    }
}'
```

---

### Sample Response

A successful response returns a `204 No Content` HTTP status code.

#### Sample error: Publisher list not found

If any referenced publisher list doesn't exist, the request fails and the response lists the missing IDs.

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}
```

```json
{
  "offsiteAccountPreferences": {
    "publisherRestrictionFiles": {
      "exclude": [
        "urn:li:adPublisherFile:2001"
      ]
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adAccountTrustPreferences/{sponsoredAccountId}' \
-H 'Authorization: ******' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "offsiteAccountPreferences": {
        "publisherRestrictionFiles": {
            "exclude": [
                "urn:li:adPublisherFile:2001"
            ]
        }
    }
}'
```

---

```json
{
  "message": "Invalid publisher list Id(s): [2001]",
  "status": 400
}
```