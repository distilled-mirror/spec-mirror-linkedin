# Follower Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Linkedin is introducing its next generation of APIs for the creation and management of Dynamic Follower Ads.

This ad format replaces the previous /adCreativesV2 ad format for follower ads. Follower Ads allow you to promote your LinkedIn Page or Showcase Page and encourage members to follow your LinkedIn Page. Learn more about [follower ads](https://www.linkedin.com/help/lms/answer/a423314).

## Create a Dynamic Follower Ad

1. Optionally, upload an [image asset](../../../../community-management/shares/images-api) that acts as a Company logo in the Follower ad creative. Skip this step if you want to reuse the Company logo from the Company Page.
2. Create a Dynamic Ads Campaign using the steps described in [Dynamic Ad Campaigns](../../account-structure/create-and-manage-campaigns#dynamic-ad-campaigns).
3. Create a Follower Ad Creative using the steps described in [Create Dynamic Follower Ad](follower-ads).

## Permissions

| Permission | Possible Values |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's Ad Accounts. In addition, authenticated member must have READ access for a Company Page and have one of the following Ad Account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's Ad Account. Restricted to Ad Accounts in which the authenticated member has one of the following Ad Account roles. - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

## Workflow

Note

Starting 202410, a new `name` field is introduced in [Creative](../../account-structure/create-and-manage-creatives) schema. Going forward, this new `name` field is the preferred approach to set and get the creative's name, consistently across all ad formats.

Typical workflow to create dynamic follower ad format is as follows:

1. Upload an image asset. At present, LinkedIn partners are using Assets API to upload images. The new Image API replaces the Assets API, with simplified and consistent schema. Refer to [Images API](../../../../community-management/shares/images-api) for more information.
2. Create a Dynamic Ads Campaign. See [Dynamic Ad Campaigns](../../account-structure/create-and-manage-campaigns#dynamic-ad-campaigns).
3. Design a Creative. The new Creatives API replaces the /adCreativesV2 API, and features dynamic follower ad format fields for easier creative design and development. For more details in schema section below.

### Schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| description | Either a preApproved string or a custom string | The description is text at the top of the ad. It provides more information to people who see the ad. It can follow either of the following formats: <br>1. {"preApproved": "{description}"} Pre-approved and localized follower description text not subject to review process. Standard values:<br>    - GET\_LATEST\_JOBS\_NEWS\_AND\_MORE - Get the latest on jobs, news, and more<br>    - RECEIVE\_DAILY\_OR\_WEEKLY\_ORGANIZATION\_UPDATES - Receive daily or weekly organization updates<br>    - OPPORTUNITIES\_ARE\_KNOCKING\_ON\_YOUR\_DOOR - Opportunities are knocking on your door<br>    - GET\_LATEST\_JOBS\_AND\_INDUSTRY\_NEWS - Get the latest jobs and industry news<br>    - KEEP\_UP\_WITH\_INTERESTING\_RELEVANT\_UPDATES - Keep up with interesting, relevant updates<br>    - VISIT\_CAREERS - Visit the careers page for {organizationName}!<br>    - VISIT\_ORGANIZATION - Visit the organization page for {organizationName}!<br>    - MEMBER\_STAY\_INFORMED\_ON\_INDUSTRY\_NEWS\_AND\_TRENDS {memberName}, stay informed on industry news and trends<br>    - IMAGINE\_YOUR\_NEXT\_CAREER - Imagine your next career move<br>    - READY\_FOR\_NEXT\_OPPORTUNITY - Ready for your next opportunity?<br>    - YOU\_GOT\_SKILLS\_WEVE\_GOT\_OPPORTUNITIES - You've got the skills, we've got the opportunities!<br>    - YOU\_GOT\_SKILLS\_ORGANIZATION\_HAS\_OPPORTUNITIES - You've got the skills, {organizationName} has the opportunities!<br>    - STAY\_INFORMED\_ON\_INDUSTRY\_NEWS\_AND\_TRENDS - Stay informed on industry news and trends<br>    - VISIT\_COMPANY - Visit the company page for {organizationName}<br>    - RECEIVE\_DAILY\_OR\_WEEKLY\_COMPANY\_UPDATES - Receive daily or weekly company updates<br>2. {"custom": "{description}"} Custom description text subject to review process. | Yes |
| showMemberProfilePhoto | boolean | Boolean value that helps decide whether to display profile photo of member in the follower ad or not. Default true. | No |
| headline | Either a preApproved string or a custom string | The headline is bold text displayed right beneath the image or logo. It is the main message seen by the target audience. It can follow either of the following formats: <br>1. {"preApproved": "{headline}"} Pre-approved and localized follower headline text not subject to review process. Standard values:<br>    - MEMBER\_EXPLORE\_RELEVANT\_OPPORTUNITIES - {memberName}, explore relevant opportunities with {organizationName}<br>    - MEMBER\_GROW\_BUSINESS\_NEWS\_INSIGHTS - {memberName}, grow your business with news and insights from {organizationName}<br>    - GROW\_YOUR\_BUSINESS\_INSIGHTS - Grow your business with insights from {organizationName}<br>    - MEMBER\_KEEP\_UP\_WITH\_LATEST\_INSIGHTS - {memberName}, keep up with the latest insights from {organizationName}<br>    - MEMBER\_YOU\_MIGHT\_LIKE\_TO\_FOLLOW - {memberName}, you might like to follow {organizationName}<br>    - MEMBER\_KEEP\_UP\_WITH\_RELEVANT\_OPPORTUNITIES - {memberName}, keep up with relevant opportunities at {organizationName}<br>    - MEMBER\_GROW\_YOUR\_CAREER\_BY\_FOLLOWING - {memberName}, grow your career by following {organizationName}<br>    - MEMBER\_GET\_LATEST\_NEWS\_JOBS\_AND\_MORE - {memberName}, get the latest on {organizationName} news, jobs, and more!<br>    - MEMBER\_CURRENTLY\_RECRUITING\_IN\_YOUR\_SECTOR - {memberName}, currently recruiting in your sector!<br>    - MEMBER\_ORGANIZATION\_IS\_HIRING - {memberName}, {organizationName} is hiring!<br>    - MEMBER\_READY\_FOR\_YOUR\_DREAM\_JOB - {memberName}, ready for your dream job?<br>    - GROW\_YOUR\_BUSINESS\_WITH\_NEWS\_AND\_INSIGHTS - Grow your business with news and insights from {organizationName}<br>    - MEMBER\_GET\_THE\_LATEST\_ON\_ORGANIZATION\_NEW\_JOBS\_AND\_MORE - {memberName}, Get the latest on {organizationName} News, Jobs, and More!<br>2. {"custom": "{headline}"} Custom headline text subject to review process. | Yes |
| logo | ImageUrn | Company logo. This may differ from the logo on the official company page. If not present on create, the logo from company page is used. This is optional on creates, but will always be present on reads. Setting it to null on update would default to the logo from company page. | No |
| organizationName | string | Company name to use in the ad. This may differ from the name on the official company page. If not present on create, the company name from company page is used. This is optional on creates, but will always be present on reads. Setting it to null on update would default to the name from company page. | No |
| callToAction | string | The call-to-action (CTA) is what you want your target audience to do after seeing your ad. Possible values: <br>- VISIT\_ORGANIZATION\_COMPANY\_PAGE - Directs the member to the organization overview page.<br>- VISIT\_ORGANIZATION\_LIFE\_PAGE - Directs the member to the organization life page.<br>- VISIT\_ORGANIZATION\_JOBS\_PAGE - Directs the member to the organization jobs page.<br>- VISIT\_ORGANIZATION\_CAREERS\_PAGE - Direct the member to the organization jobs page, but the text will read 'Visit Careers' instead of 'Visit Jobs' | Yes |

### Prerequisite Values

| Attribute | Possible Values |
| --- | --- |
| Campaign Type | DYNAMIC |
| Campaign Format | FOLLOW\_COMPANY |
| Creative Type | FOLLOW\_COMPANY\_V2 |
| Objective Type | BRAND\_AWARENESS, ENGAGEMENT |

## Create a Dynamic Follower Ad Creative

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
    "content": {
     "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "intendedStatus": "DRAFT"
}
```

# [curl](#tab/curl)
```curl
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
    "content": {
     "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "intendedStatus": "DRAFT"
}'
```

---

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id` response header. For example, `urn:li:sponsoredCreative:164380864`

## Get a Dynamic Follower Ad

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "createdAt": 1646177413000,
    "servingHoldReasons": [
        "STOPPED",
        "CAMPAIGN_STOPPED"
    ],
    "lastModifiedAt": 1646177413000,
    "isTest": false,
    "createdBy": "urn:li:person:B1U4S2MZ-C",
    "isServing": false,
    "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "id": "urn:li:sponsoredCreative:164380864",
    "intendedStatus": "DRAFT",
    "account": "urn:li:sponsoredAccount:508915158",
    "content": {
        "follow": {
            "description": {
                "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
            },
            "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
            "showMemberProfilePhoto": true,
            "organizationName": "Test Company Name",
            "headline": {
                "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
            },
            "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE"
        }
    }
}
```

A successful response returns a `HTTP 200` status code.

## Update a Dynamic Follower Ad

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}
```

```json
{
"patch": {
          "$set": {
            "content": {
              "follow": {
                  "organizationName": "Test Company Name",
                  "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
                  "headline": {
                      "preApproved": "MEMBER_KEEP_UP_WITH_LATEST_INSIGHTS"
                  },
                  "description": {
                      "custom": "custom_description"
                  },
                  "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
                  "showMemberProfilePhoto": true
                 }
              }
            }
         }
      }
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}' \
-H 'X-RestLi-Method: partial_update' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
"patch": {
          "$set": {
            "content": {
              "follow": {
                  "organizationName": "Test Company Name",
                  "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
                  "headline": {
                      "preApproved": "MEMBER_KEEP_UP_WITH_LATEST_INSIGHTS"
                  },
                  "description": {
                      "custom": "custom_description"
                  },
                  "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
                  "showMemberProfilePhoto": true
              }
            }
         }
      }
}'
```

---

A successful response returns a `204 No Content` HTTP status code.

## Delete a Dynamic Follower Ad

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'X-RestLi-Method: DELETE' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

A successful response returns a `204 No Content`.

## Batch Create Dynamic Follower Ads

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
  "elements": [
    {
    "content": {
     "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "intendedStatus": "DRAFT"
    },
    {
    "content": {
     "follow": {
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "custom": "custom description"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "intendedStatus": "DRAFT"
}
]
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
  "elements": [
    {
    "content": {
     "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
    "intendedStatus": "DRAFT"
    },
    {
    "content": {
     "follow": {
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "custom": "custom description"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
    },
    "campaign": "urn:li:sponsoredCampaign:190492324",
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
            "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A164385234",
            "status": 201,
            "id": "urn:li:sponsoredCreative:164385234"
        },
        {
            "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A164385244",
            "status": 201,
            "id": "urn:li:sponsoredCreative:164385244"
        }
    ]
}
```

## Batch Get Dynamic Follower Ads

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: BATCH_GET' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "results": {
        "urn:li:sponsoredCreative:164385244": {
            "createdAt": 1646181778000,
            "servingHoldReasons": [
                "STOPPED",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1646181778000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "isServing": false,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "campaign": "urn:li:sponsoredCampaign:190492324",
            "id": "urn:li:sponsoredCreative:164385244",
            "intendedStatus": "DRAFT",
            "account": "urn:li:sponsoredAccount:508915158",
            "content": {
                "follow": {
                    "description": {
                        "custom": "custom description"
                    },
                    "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
                    "showMemberProfilePhoto": true,
                    "organizationName": "Italian Devtestco..",
                    "headline": {
                        "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
                    },
                    "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE"
                }
            }
        },
        "urn:li:sponsoredCreative:164385234": {
            "createdAt": 1646181778000,
            "servingHoldReasons": [
                "STOPPED",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1646181778000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "isServing": false,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "campaign": "urn:li:sponsoredCampaign:190492324",
            "id": "urn:li:sponsoredCreative:164385234",
            "intendedStatus": "DRAFT",
            "account": "urn:li:sponsoredAccount:508915158",
            "content": {
                "follow": {
                    "description": {
                        "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
                    },
                    "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
                    "showMemberProfilePhoto": true,
                    "organizationName": "Test Company Name",
                    "headline": {
                        "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
                    },
                    "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE"
                }
            }
        }
    },
    "statuses": {
        "urn:li:sponsoredCreative:164385244": 200,
        "urn:li:sponsoredCreative:164385234": 200
    },
    "errors": {}
}
```

## Batch Update Dynamic Follower Ads

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})
```

```json
{
  "entities": {
    "urn:li:sponsoredCreative:{sponsoredCreative-urn1}": {
      "patch": {
        "$set": {
          "content": {
            "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "custom": "custom_headline1"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
          }
        }
      }
    },
    "urn:li:sponsoredCreative:{sponsoredCreative-urn2}": {
      "patch": {
        "$set": {
          "content": {
            "follow": {
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "custom": "custom description2"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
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
curl --location --request POST 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})' \
-H 'X-RestLi-Method: BATCH_PARTIAL_UPDATE' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
--data '{
  "entities": {
    "urn:li:sponsoredCreative:{sponsoredCreative-urn1}": {
      "patch": {
        "$set": {
          "content": {
            "follow": {
      "organizationName": "Test Company Name",
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "custom": "custom_headline1"
      },
      "description": {
          "preApproved": "GET_LATEST_JOBS_AND_INDUSTRY_NEWS"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
     }
          }
        }
      }
    },
    "urn:li:sponsoredCreative:{sponsoredCreative-urn2}": {
      "patch": {
        "$set": {
          "content": {
            "follow": {
      "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
      "headline": {
          "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
      },
      "description": {
          "custom": "custom description2"
      },
      "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE",
      "showMemberProfilePhoto": true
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
        "urn:li:sponsoredCreative:164385244": {
            "status": 204
        },
        "urn:li:sponsoredCreative:164385234": {
            "status": 204
        }
    },
    "errors": {}
}
```

## Batch Delete Dynamic Follower Ads

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_DELETE'
-H 'Authorization: Bearer {INSERT_TOKEN}' \
```

---

#### Sample Response

```json
{
    "results": {
        "urn:li:sponsoredCreative:164385244": {
            "status": 204
        },
        "urn:li:sponsoredCreative:164385234": {
            "status": 204
        }
    },
    "errors": {}
}
```

## Finders for Dynamic Follower Ads

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/creatives?campaigns=List(urn%3Ali%3AsponsoredCampaign%3A164382034)&intendedStatuses=List(ACTIVE)&q=criteria&sortOrder=ASCENDING
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives?campaigns=List(urn%3Ali%3AsponsoredCampaign%3A164382034)&intendedStatuses=List(ACTIVE)&q=criteria&sortOrder=ASCENDING' \
--header 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'X-RestLi-Method: FINDER' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "paging": {
        "start": 0,
        "count": 10,
        "links": [],
        "total": 1
    },
    "elements": [
        {
            "servingHoldReasons": [
                "UNDER_REVIEW",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1646180655000,
            "lastModifiedBy": "urn:li:system:0",
            "content": {
                "follow": {
                    "description": {
                        "custom": "custom description2"
                    },
                    "logo": "urn:li:image:C5522AQEomekaeMS6eQ",
                    "showMemberProfilePhoto": true,
                    "organizationName": "Italian Devtestco..",
                    "headline": {
                        "preApproved": "GROW_YOUR_BUSINESS_INSIGHTS"
                    },
                    "callToAction": "VISIT_ORGANIZATION_COMPANY_PAGE"
                }
            },
            "createdAt": 1646179904000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "review": {
                "status": "NEEDS_REVIEW"
            },
            "isServing": false,
            "campaign": "urn:li:sponsoredCampaign:190492324",
            "id": "urn:li:sponsoredCreative:164382034",
            "intendedStatus": "ACTIVE",
            "account": "urn:li:sponsoredAccount:508915158"
        }
    ]
}
```

### API Error Details

General creative errors are included here - [Creatives](../../account-structure/create-and-manage-creatives#api-error-details) error.