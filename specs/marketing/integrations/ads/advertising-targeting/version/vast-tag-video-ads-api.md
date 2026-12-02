# VAST Tag Video Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

VAST Tag Video Ads enable the use of third-party hosted video content through standardized VAST Tags. This ensures compatibility across the LinkedIn Audience Network and open real-time bidding platforms.

Create and manage VAST Tag Video Ads using the external Creatives API. VAST Tag Video Ads include a VAST Tag URL. Only place them on the Connected TV i.e. LinkedIn Audience Network. You must set `connectedTelevisionOnly` and `offsiteDeliveryEnabled` to `true` in the [campaign schema](../../account-structure/create-and-manage-campaigns#campaign-schema).

### Requirements

To create VAST Tag Video Ads, you must meet the following requirements. For complete specifications, refer to the [VAST Tag Video Ads Specifications](https://www.linkedin.com/help/lms/answer/a6282198).

### Permissions

| Permission | Description |
| --- | --- |
| `rw_ads` | Manage and read an authenticated member's Ad Accounts. To sponsor an image, the authenticated member must meet both of the following conditions: - Be an **ADMINISTRATOR** of a Company Page or a **DIRECT\_SPONSORED\_CONTENT\_POSTER** with access to Campaign Manager.<br>- Have one of the following Ad Account roles: `ACCOUNT_BILLING_ADMIN`,`ACCOUNT_MANAGER`, `CAMPAIGN_MANAGER`, `CREATIVE_MANAGER` |
| `r_ads` | Read an authenticated member's Ad Account. Restricted to Ad Accounts where the authenticated member has one of the following Ad Account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

### Schema

Note

Starting 202410, a new `name` field is introduced in [Creative](../../account-structure/create-and-manage-creatives) schema. Going forward, this new `name` field is the preferred approach to set and get the creative's name, consistently across all ad formats.

Schema for entire creative is similar to [Creatives](../../account-structure/create-and-manage-creatives#schema), only the content field now supports a VAST Tag Video Ad content for the creation and management of VAST Tag Video Ads.

Schema for VAST Tag Video Ad Content is as follows:

| Field | Type | Details | Required |
| --- | --- | --- | --- |
| vastTagUrl | URL | Specifies the URL from the third-party VAST tag vendor that hosts the video content. `Note`: Currently, only Innovid VAST tags are supported. | yes |

## Create a VAST Tag Video Ad

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
    "content": {
      "thirdPartyVastTagVideoAd": {
        "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
      }
    },
    "campaign": "urn:li:sponsoredCampaign:191989474",
    "intendedStatus": "ACTIVE"
}
```

# [curl](#tab/curl)
```curl
curl --location POST -v 'https://api.linkedin.com/rest/creatives' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "content": {
      "thirdPartyVastTagVideoAd": {
        "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
      }
    },
    "campaign": "urn:li:sponsoredCampaign:191989474",
    "intendedStatus": "ACTIVE"
}'
```

---

Note

A successful response returns a `201 Created` HTTP status code and the ID in the `x-linkedin-id` response header. For example, `urn:li:sponsoredCreative:164380864`

## Get a VAST Tag Video Ad

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' 
```

---

Note

Replace the `sponsoredCreativeUrn` parameter with a URL-encoded valid URN, such as `urn%3Ali%3AsponsoredCreative%3A123456`.

#### Sample Response

```json
{
   "servingHoldReasons": [
       "UNDER_REVIEW",
       "ACCOUNT_SERVING_HOLD"
   ],
   "lastModifiedAt": 1650828926000,
   "lastModifiedBy": "urn:li:system:0",
   "content": {
      "thirdPartyVastTagVideoAd": {
        "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
      }
   },
   "createdAt": 1650828923000,
   "isTest": false,
   "createdBy": "urn:li:person:B1U4S2MZ-C",
   "review": {
       "status": "NEEDS_REVIEW"
   },
   "isServing": false,
   "campaign": "urn:li:sponsoredCampaign:191989474",
   "id": "urn:li:sponsoredCreative:123456",
   "intendedStatus": "ACTIVE",
   "account": "urn:li:sponsoredAccount:508915158"
}
```

## Update a VAST Tag Video Ad

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}
```

```json
{
"patch": {
       "$set": {
           "content": {
              "thirdPartyVastTagVideoAd": {
                "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
              }
         }
       }
   }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}' \
-H 'X-RestLi-Method: partial_update' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
"patch": {
       "$set": {
           "content": {
              "thirdPartyVastTagVideoAd": {
                "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
              }
         }
       }
   }
}'
```

---

Note

A successful response returns a `204 No Content`. Replace the `sponsoredCreativeUrn` parameter with an URL encoded valid URN such as `urn%3Ali%3AsponsoredCreative%3A123456`

## Delete a VAST Tag Video Ad

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives/{sponsoredCreativeUrn}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: DELETE' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

Note

A successful response returns a `204 No Content`. Replace the `sponsoredCreativeUrn` parameter with a valid, URL-encoded URN such as `urn%3Ali%3AsponsoredCreative%3A123456`.

## Batch Create VAST Tag Video Ad

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
  "elements": [
   {
       "content": {
          "thirdPartyVastTagVideoAd": {
            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
          }
       },
       "campaign": "urn:li:sponsoredCampaign:192479594",
       "intendedStatus": "DRAFT"
   },
   {
       "content": {
          "thirdPartyVastTagVideoAd": {
            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
          }
       },
       "campaign": "urn:li:sponsoredCampaign:192479594",
       "intendedStatus": "DRAFT"
   }
 ]
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives' \
-H' X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Content-Type: application/json' \
--data '{
  "elements": [
   {
       "content": {
          "thirdPartyVastTagVideoAd": {
            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
          }
       },
       "campaign": "urn:li:sponsoredCampaign:192479594",
       "intendedStatus": "DRAFT"
   },
   {
       "content": {
          "thirdPartyVastTagVideoAd": {
            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
          }
       },
       "campaign": "urn:li:sponsoredCampaign:192479594",
       "intendedStatus": "DRAFT"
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
           "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A170811974",
           "status": 201,
           "id": "urn:li:sponsoredCreative:170811974"
       },
       {
           "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A170811984",
           "status": 201,
           "id": "urn:li:sponsoredCreative:170811984"
       }
   ]
}
```

## Batch Get VAST Tag Video Ad

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_GET' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
   "results": {
       "urn:li:sponsoredCreative:170811974": {
           "servingHoldReasons": [
               "UNDER_REVIEW",
               "ACCOUNT_SERVING_HOLD"
           ],
           "lastModifiedAt": 1650830101000,
           "lastModifiedBy": "urn:li:system:0",
           "content": {
              "thirdPartyVastTagVideoAd": {
                "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
              }
           },
           "createdAt": 1650830099000,
           "isTest": false,
           "createdBy": "urn:li:person:B1U4S2MZ-C",
           "review": {
               "status": "NEEDS_REVIEW"
           },
           "isServing": false,
           "campaign": "urn:li:sponsoredCampaign:191989474",
           "id": "urn:li:sponsoredCreative:170811974",
           "intendedStatus": "ACTIVE",
           "account": "urn:li:sponsoredAccount:508915158"
       },
       "urn:li:sponsoredCreative:170811984": {
           "servingHoldReasons": [
               "UNDER_REVIEW",
               "ACCOUNT_SERVING_HOLD"
           ],
           "lastModifiedAt": 1650830101000,
           "lastModifiedBy": "urn:li:system:0",
           "content": {
              "thirdPartyVastTagVideoAd": {
                "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
              }
           },
           "createdAt": 1650830099000,
           "isTest": false,
           "createdBy": "urn:li:person:B1U4S2MZ-C",
           "review": {
               "status": "NEEDS_REVIEW"
           },
           "isServing": false,
           "campaign": "urn:li:sponsoredCampaign:191989474",
           "id": "urn:li:sponsoredCreative:170811984",
           "intendedStatus": "ACTIVE",
           "account": "urn:li:sponsoredAccount:508915158"
       }
   },
   "statuses": {
       "urn:li:sponsoredCreative:170811974": 200,
       "urn:li:sponsoredCreative:170811984": 200
   },
   "errors": {}
}
```

## Batch Update VAST Tag Video Ad

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})
```

```json
{
    "entities": {
        "sponsoredCreativeUrn1": {
            "patch": {
                "$set": {
                    "content": {
                        "thirdPartyVastTagVideoAd": {
                            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
                        }
                    }
                }
            }
        },
        "sponsoredCreativeUrn2": {
            "patch": {
                "$set": {
                    "content": {
                        "thirdPartyVastTagVideoAd": {
                            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
                        }
                    }
                }
            }
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})' \
-H 'X-RestLi-Method: BATCH_PARTIAL_UPDATE' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
    "entities": {
        "sponsoredCreativeUrn1": {
            "patch": {
                "$set": {
                    "content": {
                        "thirdPartyVastTagVideoAd": {
                            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
                        }
                    }
                }
            }
        },
        "sponsoredCreativeUrn2": {
            "patch": {
                "$set": {
                    "content": {
                        "thirdPartyVastTagVideoAd": {
                            "vastTagUrl": "https://rtr.innovid.com/r1.66f3e735e66ba5.38642747;cb=%5Btimestamp%5D?gdpr=$%7BGDPR%7D&gdpr_consent=$%7BGDPR_CONSENT_452%7D"
                        }
                    }
                }
            }
        }
    }
}'
```

---

#### Sample Response

```json
{
   "results": {
       "urn:li:sponsoredCreative:170811974": {
           "status": 204
       },
       "urn:li:sponsoredCreative:170811984": {
           "status": 204
       }
   },
   "errors": {}
}
```

## Batch Delete VAST Tag Video Ad

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreativeUrn1},{sponsoredCreativeUrn2})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_DELETE' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "results": {
        "urn:li:sponsoredCreative:170811974": {
            "status": 204
        },
        "urn:li:sponsoredCreative:170811984": {
            "status": 204
        }
    },
    "errors": {}
}
```

### API Error Details

General creative errors are included here - [Creatives](../../account-structure/create-and-manage-creatives#api-error-details) error.