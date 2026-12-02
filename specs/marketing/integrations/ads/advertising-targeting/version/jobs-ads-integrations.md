# Jobs Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Linkedin is introducing its next generation of APIs for the creation and management of Dynamic Job Ads.

Jobs Ads allow you to personalize ads to top talent, encouraging relevant candidates to apply with your company. Promote one or more job opportunities to qualified LinkedIn members and drive traffic to active job openings based on members’ skills and experience. Learn more about [jobs ads](https://www.linkedin.com/help/lms/answer/a425322).

## Create a Dynamic Job Ad

1. Upload an image asset that acts as Company logo in the Job ad creative. For more information, see [Images API](../../../../community-management/shares/images-api). This step can be skipped if you want to reuse Company logo from the Company Page.
2. Create a Dynamic Ads Campaign. For more information, see [Dynamic Ad Campaigns](../../account-structure/create-and-manage-campaigns).
3. Create a Job Ad Creative. For more information, see [Create a Dynamic Job Ad Creative](jobs-ads-integrations).

## Permissions

| Permission | Possible Values |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's Ad Accounts. In addition, authenticated member must have READ access for a Company Page. Have one of the following Ad Account roles:- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's Ad Account. Restricted to Ad Accounts in which the authenticated member has one of the following Ad Account roles. - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

## Workflow

Note

Starting 202410, a new `name` field is introduced in [Creative](../../account-structure/create-and-manage-creatives) schema. Going forward, this new `name` field is the preferred approach to set and get the creative's name, consistently across all ad formats.

1. Upload an image asset. The `Image API` replaces the `Assets API`, with simplified and consistent schema. Refer to `Images API` for more information.
2. Create a Dynamic Ads Campaign. See [Dynamic Ad Campaigns](../../account-structure/create-and-manage-campaigns#dynamic-ad-campaigns).
3. Design a Creative. The new Creatives API replaces the `adCreativesV2` API, and features dynamic job ad format fields for easier creative design and development. For more details refer to the schema section below.

### Schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| buttonLabel | Either a preApproved string or a custom string | The button label at the bottom of the ad when there are at least three jobs for the member. Not used for mobile job ads. It can follow either of the following formats: <br>1. {"preApproved": "{label}"} Pre-approved and localized follower description text not subject to review process. Standard values:<br>    - SEE\_MORE\_JOBS - See More Jobs<br>    - VIEW\_MORE - View More<br>    - CAREERS\_AT\_COMPANY - Careers at {companyName}<br>2. {"custom": "{label}"} Custom buttonLabel text subject to Ads review process. | Yes |
| showMemberProfilePhoto | boolean | Boolean value that helps decide whether to display profile photo of member in the job ad or not. Defaults to true. | No |
| headline | Either a preApproved string or a custom string | The headline of the ad. It is the main message seen by your target audience. Not used for mobile job ads. It can follow either of the following formats:<br>1. {"preApproved": "{label}"} Pre-approved and localized jobs headline text not subject to Ads review process. Standard values:<br>    - MEMBER\_READY\_FOR\_YOUR\_DREAM\_JOB - {memberName}, ready for your dream job?<br>    - MEMBER\_PICTURE\_YOURSELF\_AT\_COMPANY - {memberName}, picture yourself at {companyName}<br>    - MEMBER\_YOU\_MAY\_BE\_INTERESTED\_IN\_THIS\_INTERNAL\_ROLE - {memberName}, you may be interested in this internal role<br>    - MEMBER\_YOU\_MAY\_BE\_INTERESTED\_IN\_THESE\_INTERNAL\_ROLES - {memberName}, you may be interested in these internal role(s)<br>    - MEMBER\_YOU\_MAY\_BE\_INTERESTED\_IN\_THESE\_INTERNAL\_ROLES\_PLURAL - {memberName}, you may be interested in these internal roles<br>    - MEMBER\_EXPLORE\_INTERNAL\_ROLES\_AT\_COMPANY\_THAT\_MATCH\_YOUR\_SKILLS - {memberName}, explore internal roles at {companyName} that match your skills<br>    - MEMBER\_EXPLORE\_JOBS\_AT\_COMPANY\_THAT\_MATCH\_YOUR\_SKILLS - {memberName}, explore jobs at {companyName} that match your skills<br>    - MEMBER\_NEED\_A\_NEW\_CHALLENGE\_WE\_CAN\_HELP - {memberName}, need a new challenge? We can help!<br>    - MEMBER\_WORK\_WITH\_US\_AT\_COMPANY - {memberName}, work with us at {companyName}<br>2. {"custom": "{label}"} Custom headline text subject to Ads review process. | Yes |
| logo | ImageUrn | Company logo. This may differ from the logo on the official company page. If not present on create, the logo from company page is used.This is optional on creates, but will always be present on reads. Setting it to null on update would default to the logo from company page. | No |
| organizationName | string | Company name to use in the ad. This may differ from the name on the official company page. If not present on create, the company name from company page is used. This is optional on creates, but will always be present on reads. Setting it to null on update would default to the name from company page. | No |

| Attribute | Possible Values |
| --- | --- |
| Campaign Type | DYNAMIC |
| Campaign Format | JOBS |
| Creative Type | JOBS\_V2 |
| Objective Type | JOB\_APPLICANT |

## Create a Dynamic Job Ad Creative

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
    "content": {
        "jobs": {
            "organizationName": "Test Company Name",
            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
            "headline": {
                "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
            },
            "buttonLabel": {
                "preApproved": "CAREERS_AT_COMPANY"
            },
            "showMemberProfilePhoto": true
        }
    },
    "campaign": "urn:li:sponsoredCampaign:190357284",
    "intendedStatus": "ACTIVE"
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
    "content": {
        "jobs": {
            "organizationName": "Test Company Name",
            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
            "headline": {
                "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
            },
            "buttonLabel": {
                "preApproved": "CAREERS_AT_COMPANY"
            },
            "showMemberProfilePhoto": true
        }
    },
    "campaign": "urn:li:sponsoredCampaign:190357284",
    "intendedStatus": "ACTIVE"
}'
```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id` response header. For example, `urn:li:sponsoredCreative:120491345`

## Get a Dynamic Job Ad Creative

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
    "servingHoldReasons": [
        "UNDER_REVIEW",
        "CAMPAIGN_STOPPED"
    ],
    "lastModifiedAt": 1643767858000,
    "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
    "content": {
        "jobs": {
            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
            "showMemberProfilePhoto": true,
            "organizationName": "Test Company Name",
            "headline": {
                "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
            },
            "buttonLabel": {
                "preApproved": "CAREERS_AT_COMPANY"
            }
        }
    },
    "createdAt": 1643767858000,
    "isTest": false,
    "createdBy": "urn:li:person:B1U4S2MZ-C",
    "review": {
        "status": "PENDING"
    },
    "isServing": false,
    "campaign": "urn:li:sponsoredCampaign:190357284",
    "id": "urn:li:sponsoredCreative:160701894",
    "intendedStatus": "ACTIVE",
    "account": "urn:li:sponsoredAccount:506316595"
}
```

## Update a Dynamic Job Ad Creative

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}
```

```json
{
    "patch": {
        "$set": {
            "content": {
                "jobs": {
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": false,
                    "organizationName": "organizationName",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w"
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
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--data '{
    "patch": {
        "$set": {
            "content": {
                "jobs": {
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": false,
                    "organizationName": "organizationName",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w"
                }
            }
        }
    }
}'
```

---

#### Sample Response

A successful response returns a `204 No Content`.

## Delete a Dynamic Job Ad Creative

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives/{sponsoredCreative-urn}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: DELETE' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

A successful response returns a `204 No Content`.

## Batch Create Dynamic Job Ads

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives
```

```json
{
    "elements": [
        {
            "content": {
                "jobs": {
                    "organizationName": "Test Company Name",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": true
                }
            },
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "intendedStatus": "ACTIVE"
        },
        {
            "content": {
                "jobs": {
                    "organizationName": "Test Company Name",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "headline": {
                        "custom": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": true
                }
            },
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "intendedStatus": "ACTIVE"
        }
    ]
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/creatives' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
--data '{
    "elements": [
        {
            "content": {
                "jobs": {
                    "organizationName": "Test Company Name",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": true
                }
            },
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "intendedStatus": "ACTIVE"
        },
        {
            "content": {
                "jobs": {
                    "organizationName": "Test Company Name",
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "headline": {
                        "custom": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    },
                    "showMemberProfilePhoto": true
                }
            },
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "intendedStatus": "ACTIVE"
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
            "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A160731524",
            "status": 201,
            "id": "urn:li:sponsoredCreative:160731524"
        },
        {
            "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A160731534",
            "status": 201,
            "id": "urn:li:sponsoredCreative:160731534"
        }
    ]
}
```

## Batch Get Dynamic Job Ads

# [http](#tab/http)
```http
GET 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})'
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})' \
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
        "urn:li:sponsoredCreative:160731534": {
            "servingHoldReasons": [
                "UNDER_REVIEW",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1643800364000,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "content": {
                "jobs": {
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "showMemberProfilePhoto": true,
                    "organizationName": "Test Company Name",
                    "headline": {
                        "custom": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    }
                }
            },
            "createdAt": 1643800364000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "review": {
                "status": "PENDING"
            },
            "isServing": false,
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "id": "urn:li:sponsoredCreative:160731534",
            "intendedStatus": "ACTIVE",
            "account": "urn:li:sponsoredAccount:506316595"
        },
        "urn:li:sponsoredCreative:160731524": {
            "servingHoldReasons": [
                "UNDER_REVIEW",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1643800364000,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "content": {
                "jobs": {
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "showMemberProfilePhoto": true,
                    "organizationName": "Test Company Name",
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    }
                }
            },
            "createdAt": 1643800364000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "review": {
                "status": "PENDING"
            },
            "isServing": false,
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "id": "urn:li:sponsoredCreative:160731524",
            "intendedStatus": "ACTIVE",
            "account": "urn:li:sponsoredAccount:506316595"
        }
    },
    "statuses": {
        "urn:li:sponsoredCreative:160731534": 200,
        "urn:li:sponsoredCreative:160731524": 200
    },
    "errors": {}
}
```

## Batch Update Dynamic Job Ads

# [http](#tab/http)
```http
POST 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})'
```

```json
{
    "entities": {
        "{sponsoredCreative-urn1}": {
            "patch": {
                "$set": {
                    "content": {
                        "jobs": {
                            "organizationName": "Test Company Name",
                            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                            "headline": {
                                "custom": "CUSTOM"
                            },
                            "buttonLabel": {
                                "custom": "CUSTOM"
                            },
                            "showMemberProfilePhoto": false
                        }
                    }
                }
            }
        },
        "{sponsoredCreative-urn2}": {
            "patch": {
                "$set": {
                    "content": {
                        "jobs": {
                            "organizationName": "Test Company Name",
                            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                            "headline": {
                                "custom": "CUSTOM"
                            },
                            "buttonLabel": {
                                "custom": "CUSTOM"
                            },
                            "showMemberProfilePhoto": false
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
        "urn:li:sponsoredCreative:{sponsoredCreative-id1}": {
            "patch": {
                "$set": {
                    "content": {
                        "jobs": {
                            "organizationName": "Test Company Name",
                            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                            "headline": {
                                "custom": "CUSTOM"
                            },
                            "buttonLabel": {
                                "custom": "CUSTOM"
                            },
                            "showMemberProfilePhoto": false
                        }
                    }
                }
            }
        },
        "urn:li:sponsoredCreative:{sponsoredCreative-id2}": {
            "patch": {
                "$set": {
                    "content": {
                        "jobs": {
                            "organizationName": "Test Company Name",
                            "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                            "headline": {
                                "custom": "CUSTOM"
                            },
                            "buttonLabel": {
                                "custom": "CUSTOM"
                            },
                            "showMemberProfilePhoto": false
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
        "urn:li:sponsoredCreative:160731534": {
            "status": 204
        },
        "urn:li:sponsoredCreative:160731524": {
            "status": 204
        }
    },
    "errors": {}
}
```

## Batch Delete Dynamic Jobs Ads

# [http](#tab/http)
```http
DELETE 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})'
```

# [curl](#tab/curl)
```curl
curl --location --request DELETE 'https://api.linkedin.com/rest/creatives?ids=List({sponsoredCreative-urn1},{sponsoredCreative-urn2})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_DELETE'
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "results": {
        "urn:li:sponsoredCreative:160731884": {
            "status": 204
        },
        "urn:li:sponsoredCreative:160731874": {
            "status": 204
        }
    },
    "errors": {}
}
```

## Finders for Dynamic Job Ads

# [http](#tab/http)
```http
GET 'https://api.linkedin.com/rest/creatives?campaigns=List(urn%3Ali%3AsponsoredCampaign%3A190357284)&intendedStatuses=List(ACTIVE)&q=criteria&sortOrder=ASCENDING'
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/creatives?campaigns=List(urn%3Ali%3AsponsoredCampaign%3A190357284)&intendedStatuses=List(ACTIVE)&q=criteria&sortOrder=ASCENDING' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: FINDER' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
    "paging": {
        "start": 0,
        "count": 2,
        "links": [],
        "total": 2
    },
    "elements": [
        {
            "servingHoldReasons": [
                "UNDER_REVIEW",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1643800073000,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "content": {
                "jobs": {
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "showMemberProfilePhoto": false,
                    "organizationName": "organizationName",
                    "headline": {
                        "preApproved": "MEMBER_NEED_A_NEW_CHALLENGE_WE_CAN_HELP"
                    },
                    "buttonLabel": {
                        "preApproved": "CAREERS_AT_COMPANY"
                    }
                }
            },
            "createdAt": 1643767858000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "review": {
                "status": "PENDING"
            },
            "isServing": false,
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "id": "urn:li:sponsoredCreative:160701894",
            "intendedStatus": "ACTIVE",
            "account": "urn:li:sponsoredAccount:506316595"
        },
        {
            "servingHoldReasons": [
                "UNDER_REVIEW",
                "CAMPAIGN_STOPPED"
            ],
            "lastModifiedAt": 1643791704000,
            "lastModifiedBy": "urn:li:person:B1U4S2MZ-C",
            "content": {
                "jobs": {
                    "logo": "urn:li:image:C4E22AQExxAnf-VY49w",
                    "showMemberProfilePhoto": false,
                    "organizationName": "organizationName",
                    "headline": {
                        "custom": "CUSTOM2"
                    },
                    "buttonLabel": {
                        "custom": "CUSTOM2"
                    }
                }
            },
            "createdAt": 1643791171000,
            "isTest": false,
            "createdBy": "urn:li:person:B1U4S2MZ-C",
            "review": {
                "status": "PENDING"
            },
            "isServing": false,
            "campaign": "urn:li:sponsoredCampaign:190357284",
            "id": "urn:li:sponsoredCreative:160712624",
            "intendedStatus": "ACTIVE",
            "account": "urn:li:sponsoredAccount:506316595"
        }
    ]
}
```

### API Error Details

General creative errors are included here - [Creatives error](../../account-structure/create-and-manage-creatives#api-error-details).