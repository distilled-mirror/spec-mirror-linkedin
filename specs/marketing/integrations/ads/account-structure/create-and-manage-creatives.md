# Create and Manage Creatives - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

The Creatives API provides all the data and information to visually render an ad. There are several types of Ad Creatives that you can associate with campaigns including:

- [Text Ads](../advertising-targeting/version/text-ads-integrations)
- Sponsored Content ([images](../advertising-targeting/version/image-ads-integrations), [videos](../advertising-targeting/create-and-manage-video), [carousels](../advertising-targeting/version/carousel-ads-integrations), [articles](../advertising-targeting/version/article-ads-integrations), [text](../advertising-targeting/version/text-ads-integrations), etc.).
- [Message Ads](../advertising-targeting/version/message-ads-integrations)
- [Conversation Ads](../advertising-targeting/version/conversation-ads-integrations)
- Dynamic Ads ([Spotlight](../advertising-targeting/version/spotlight-ads), [Follower](../advertising-targeting/version/follower-ads), [Jobs](../advertising-targeting/version/jobs-ads-integrations)).
- [Event Ads](../advertising-targeting/version/event-ads-integrations)
- [VAST Tag Video Ads](../advertising-targeting/version/vast-tag-video-ads-api)

The following conditions apply when using the Creatives API:

- An Ad Account can have a maximum of 15,000 creatives.
- A campaign can have a maximum of 100 creatives.
- Creative types must match the source campaign ad format. If the campaign has no ad format set, it's set by the first creative developed under that campaign. Dynamic, carousel, and video ad campaigns must have their format set upon creation.

Note

The Creatives API replaces the adCreativesV2 API. See [Migration Guide](../../../community-management/contentapi-migration-guide) for more details.

## Key Benefits

This endpoint:

- Provides a simplified schema with consistent fields for retrieval.
- Enables creation of a sponsored video post with one API call for an uploaded video and an available video campaign.

## Permissions

There are two conditions for successful calls:

- Scope permissions for `rw_ads` and/or `r_ads`.
- The user assigning permission holds an administrative roles in the Ad Account itself.

Scope permissions:

- `rw_ads` (Read/Write).
- `r_ads` (Read-Only).

Ad Account Roles:

- `ACCOUNT_BILLING_ADMIN`
- `ACCOUNT_MANAGER`
- `CAMPAIGN_MANAGER`
- `CREATIVE_MANAGER`
- `VIEWER` (read-only, even with the `rw_ads` scope).

For more information on Ad Account roles and permissions:

- [Ad Account User Role Definitions](account-access-controls#ad-account-user-role-definitions)
- [Create and Manage Ad Account Users](create-and-manage-account-users)

## Schema

Note

All APIs require the request headers `Linkedin-Version: {Version in YYYYMM format}` and `X-Restli-Protocol-Version: 2.0.0`

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| account | No | Sponsored Account URN | URN identifying the advertising account associated with the creative. This field is read-only. |
| campaign | Yes | Sponsored Campaign URN | URN identifying the campaign associated with the creative |
| content | No | Underlying content URN | Content sponsored in the creative. On creation, it can be dynamic Ad content ([follower](../advertising-targeting/version/follower-ads), [job](../advertising-targeting/version/jobs-ads-integrations), [spotlight](../advertising-targeting/version/spotlight-ads)), [text](../advertising-targeting/version/text-ads-integrations), [document](../advertising-targeting/version/document-ads), or a reference to [InMail Content](../advertising-targeting/version/message-ads-integrations) or post ([image](../advertising-targeting/version/image-ads-integrations), [video](../advertising-targeting/create-and-manage-video), [article](../advertising-targeting/version/article-ads-integrations), [carousel](../advertising-targeting/version/carousel-ads-integrations)). Content can also be extended and specified as inline content instead of an URN. A reference must be a adInMailContent{id}, share{id}, or ugcPost{id}. `Note`: For API Versions starting from 202505 and later, the content may also be an EventAd, an advertisement of an [event](../../../event-management/events) on LinkedIn. `Note`: For API Versions starting from 202507 and later, the content may also be an [ThirdPartyVastTagVideoAd](../advertising-targeting/version/vast-tag-video-ads-api). `Note`: Starting with API version 202610, Creative read responses can also return the read-only StandardUpdateAd or VideoAd content members described below. Clients should continue supporting `content.reference`, which remains the response shape for earlier API versions and may still be returned when enriched content is unavailable. |
| createdAt | No | Time | Creation time |
| createdBy | No | Person URN | Entity (e.g., a person URN) that developed the creative |
| id | No | Sponsored creative URN | Unique ID for a creative (e.g.,SponsoredCreativeUrn). Read-only |
| inlineContent | Required if action is createInline | Post | Inline content sponsored in the creative such as ugcPost in order to reduce the number of user calls. |
| intendedStatus | No | ENUM | Creative user intended status. The creative intended status is set independently from parent entity status, but parent entity status overrides creative intended status in effect. For example, parent entity status may be PAUSED while creative status is ACTIVE, in which case the creative's effective status is PAUSED, and not served.- ACTIVE - Creative development is complete and the creative is available for review and can be served.<br>- PAUSED - Creative development is complete and the creative is current, but should temporarily not be served.<br>- DRAFT - Creative development is incomplete and may still be edited.<br>- ARCHIVED - Creative development is complete, but creative shouldn't be served and should be separated from non-archived creatives in any UI.<br>- CANCELED - The creative will be hidden when querying all creatives under a campaign and canceled creatives will be retrievable if the underlying posts are still valid/available.<br>- PENDING\_DELETION - Denotes that the creative has been requested to be deleted that's currently pending.<br>- REMOVED - Denotes that the creative was deleted, but must remain fetchable due to the existence of performance data. |
| isServing | No | boolean | This indicates whether the creative is currently being served or not. This field is read-only. |
| lastModifiedAt | No | Time | Time at which the creative was last modified in milliseconds since epoch. |
| lastModifiedBy | No | Person URN | The entity (e.g., person URN) who modified the creative |
| leadgenCallToAction | Required if campaign objective is `LEAD_GENERATION` | LeadgenCreativeCallToAction | The field is needed for call to action. This currently only applies if the campaign objective is LEAD\_GENERATION. |
| metadata | No | CreativeMetadata | Derived, ad format-specific descriptive metadata for the creative, computed on read from the creative's underlying content. It's returned only when explicitly requested using the `fields` query parameter, and only when retrieving a single creative. Refer to Retrieve creative metadata. This field is read-only. `Note`: Available for API Versions starting from 202610 and later. Requesting it on a single-creative GET on an earlier version returns a `400` error. |
| review | No | CreativeReview | Creative review status. The review status can't be set/updated via the API but is started when the creative is activated (i.e., moves from draft state to active state). Hence, the review is absent (null) when the creative is in DRAFT state. Read-only. |
| servingHoldReasons | No | servingHoldReasons | Array that contains all the reasons why the creative is not serving. In the case a creative is being served, this field will be null and not present in the response. |
| name | No | string | The name of the creative that can be set by advertiser; primarily used to make it easier to reference a Creative and to recall its purpose. |

### StandardUpdateAd

Starting with API version `202610`, Creative read responses can return `standardUpdateAd` for creatives associated with the `STANDARD_UPDATE` campaign format. This member is read-only.

| Field Name | Required | Read Only | Type | Description |
| --- | --- | --- | --- | --- |
| reference | Yes | Yes | Share URN or UgcPost URN | URN identifying the sponsored post. |
| contentAuthor | No | Yes | Person URN or Organization URN | Author of the content. |

### VideoAd

Starting with API version `202610`, Creative read responses can return `videoAd` for creatives associated with the `SINGLE_VIDEO` campaign format. This member is read-only.

| Field Name | Required | Read Only | Type | Description |
| --- | --- | --- | --- | --- |
| reference | Yes | Yes | Share URN or UgcPost URN | URN identifying the sponsored video post. |
| contentAuthor | No | Yes | Person URN or Organization URN | Author of the content. |
| preRollMetadata | No | Yes | PreRollMetadata | Pre-roll information returned for an In-Stream video creative. |

### PreRollMetadata

| Field Name | Required | Read Only | Type | Description |
| --- | --- | --- | --- | --- |
| preRollMediaAsset | Yes | Yes | DigitalmediaAssetUrn | URN identifying the pre-roll video media asset. |

### CreativeMetadata

Available in API versions `202610` and later. The `metadata` field is derived on read from the creative's underlying content (such as a UGC post, job posting, event, or InMail) and isn't stored. It's read-only and can't be set or updated. Fields that don't apply to the creative's ad format are omitted from the response. The field is returned only when explicitly requested using the `fields` query parameter on a single-creative `GET`, as described in Retrieve creative metadata.

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| adFormat | No | string | The ad format of the creative, for example `TEXT_AD`, `SPOTLIGHT_V2`, or `SPONSORED_VIDEO`. |
| adHeadline | No | string | Headline of the ad. Depending on the ad format, this is the title, a custom string, or the title of the underlying content. |
| adIntroductionText | No | string | Introductory text of the ad. Depending on the ad format, this is the commentary, forum name, call to action, or company name. |
| adLine | No | string | Supporting body text of the ad. Populated for `TEXT_AD` (body text) and `SPOTLIGHT_V2` (description). |
| assetURL | No | string | URL of the primary visual asset of the ad. |
| landingPage | No | string | The destination URL a member is taken to when they click the ad. |

### CreativeReview

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| status | Yes | ENUM | - PENDING - Creative is pending review and not serving.<br>- APPROVED - Creative is approved for serving. It includes Creative that has been preapproved or auto approved by content model.<br>- REJECTED - Creative is rejected. It includes the Creative that has been auto rejected by content model.<br>- NEEDS\_REVIEW - Creative has been rejected by content model or policy checker or returned by fallback case that auto approval didn't make any decision. |
| rejectionReasons | No | Array[] | An array of reasons for rejecting creatives. For more details, refer to the RejectionReason list. |

### servingHoldReasons

| Name | Description |
| --- | --- |
| STOPPED | Stopped by the advertiser. |
| UNDER\_REVIEW | Creative can't be served because it hasn't been reviewed. |
| REJECTED | Creative can't be served because it was reviewed and rejected. |
| FORM\_HOLD | Creative can't be served because it's associated with a form and is currently not servable. |
| PROCESSING | Creative is being processed. |
| PROCESSING\_FAILED | Creative failed processing. |
| REFERRED\_CONTENT\_QUALITY\_HOLD | Creative can't be served because it's associated with an non-quality entity (e.g., UGC/vector asset). |
| JOB\_POSTING\_ON\_HOLD | Single job ad, job state is in review or suspended or job posting is no longer available to members. The associated creatives should be held for serving. |
| JOB\_POSTING\_INVALID | Single job ad, if job state is closed, deleted, or the member can not apply to the job, the single job ad is not served. |
| CAMPAIGN\_STOPPED | Campaign is currently not servable for reasons other than billing information, budgetary constraints, or termination dates. For example, a campaign is STOPPED if it has been PAUSED by the user. |
| ACCOUNT\_TOTAL\_BUDGET\_HOLD | Parent account total budget has been reached. |
| ACCOUNT\_END\_DATE\_HOLD | Parent account end date has been reached. |
| CAMPAIGN\_START\_DATE\_HOLD | Campaign start date is in the future. |
| CAMPAIGN\_END\_DATE\_HOLD | Campaign end date has been reached. |
| CAMPAIGN\_TOTAL\_BUDGET\_HOLD | Campaign total budget has been reached. |
| CAMPAIGN\_AUDIENCE\_COUNT\_HOLD | Campaign is on hold because it has an audience count lower than the threshold. |
| CAMPAIGN\_GROUP\_START\_DATE\_HOLD | Campaign group start date is in the future. |
| CAMPAIGN\_GROUP\_END\_DATE\_HOLD | Campaign group end date is in the past. |
| CAMPAIGN\_GROUP\_TOTAL\_BUDGET\_HOLD | Campaign group total budget has been reached. |
| CAMPAIGN\_GROUP\_STATUS\_HOLD | Campaign group status is on hold. |
| ACCOUNT\_SERVING\_HOLD | Parent account is on hold and not eligible for serving |

### LeadgenCreativeCallToAction

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| destination | Yes | AdFormUrn | This form is a target destination for the callToAction button. It can only be modified when the creative is in DRAFT status. It is immutable once it's set for a creative once it transition to any non-draft intended status. |
| label | Yes | CallToActionLabel | Label for the CallToAction button. |

#### Call to Action Label Types

| Type | Description |
| --- | --- |
| APPLY | Call To Action button on the creative shows 'Apply now'. |
| DOWNLOAD | Call To Action button on the creative shows 'Download'. |
| VIEW\_QUOTE | Call To Action button on the creative shows 'Get Quote'. |
| LEARN\_MORE | Call To Action button on the creative shows 'Learn More'. |
| SIGN\_UP | Call To Action button on the creative shows 'Sign Up'. |
| SUBSCRIBE | Call To Action button on the creative shows 'Subscribe'. |
| REGISTER | Call To Action button on the creative shows 'Register'. |
| REQUEST\_DEMO | Call To Action button on the creative shows 'Request Demo'. |
| JOIN | Call To Action button on the creative shows 'Join'. |
| ATTEND | Call To Action button on the creative shows 'Attend'. |
| UNLOCK\_FULL\_DOCUMENT | Call To Action button on the creative shows 'Unlock Full Document'. |
| SHOP\_NOW | Call To Action button on the creative shows 'Shop Now'. |
| BUY\_NOW | Call To Action button on the creative shows 'Buy Now'. |
| SEE\_MORE | Call To Action button on the creative shows 'See More'. |

### EventAd

| Field Name | Required on Create | Read Only | Type | Default | Description |
| --- | --- | --- | --- | --- | --- |
| post | Yes | Yes | UserGeneratedContentPostUrn |  | URN identifying the sponsored user generated content post. |
| directSponsoredContent | No | Yes | boolean | false | Indicates whether the creative is direct sponsored content or not. Direct sponsored content allows an advertiser to sponsor content without first publishing the content on the Company Page or the Showcase Page, while non-direct sponsored content publish the content on the Company Page or the Showcase Page before sponsoring the content. |
| event | Yes | Yes | EventUrn |  | The LinkedIn event URN associated with this creative. |
| preEventRegistrationImage | No | Yes | DigitalmediaAssetUrn |  | Image shown to users who haven't registered for event yet. |
| hidePreviewVideo | No | No | boolean | false | This flag will indicate whether the preview should be hidden or not. Applicable only to live video events to which a lead gen form is attached. |
| contentAuthor | No | Yes | PersonUrn or OrganizationUrn](../pages-profiles/organizations.md) |  | Author of the content. |

Note

All API requests are represented in protocol 2.0.0 and require the header `X-Restli-Protocol-Version: 2.0.0`.

## Video File Size Specifications

The following are the high-level specifications for non-connected-television video file sizing. For connected television video specification, refer to [Connected Television Video Ads Specifications](https://www.linkedin.com/help/lms/answer/a6282198/connected-ctv-advertising-specifications?lang=en) for more information.

- Length: Three seconds to 30 minutes.
- File size: Between 75kb and 500MB.
- File format: MP4.

Refer to [Video Ads Advertising Specifications](https://www.linkedin.com/help/lms/answer/a424737/video-ads-advertising-specifications?lang=en) for more information.

### Create a Creative with an EventAd

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H ‘Linkedin-Version: {version number in the format YYYYMM}’ \
-H 'Content-Type: application/json' \
--data '{
  "content": {
    "eventAd": {
      "post": "urn:li:ugcPost:6778045555198214144",
      "event": "urn:li:event:123456789"
    }
  },
  "campaign": "urn:li:sponsoredCampaign:360035215",
  "intendedStatus": "ACTIVE"
}'
```

#### Sample Response

```json
{
  "content": {
    "eventAd": {
      "post": "urn:li:ugcPost:6778045555198214144",
      "event": "urn:li:event:123456789"
    }
  },
  "campaign": "urn:li:sponsoredCampaign:360035215",
  "intendedStatus": "ACTIVE"
}
```

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id` response header. For example, `urn:li:sponsoredCreative:120491345`.

---

### Creatives Inline Schema

The following tables describe the schemas available for `action=createInline`.

Note

Starting from the 202410 version, the new `name` field for creatives will override the legacy `dscName` field when displaying a creative's name in Campaign Manager. However, both names can still be accessed via their respective API endpoints: `/creatives` and `/adDirectSponsoredContents`.

#### inlineContent Schema

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| inlineContent | Required if action=createInline | Post | The inline content (e.g., ugcPost) that's sponsored in the creative. Inline creation reduces the number of user calls. |

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/521124266/creatives?action=createInline
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/521124266/creatives?action=createInline' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--data '{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:521124266",
          "dscStatus": "ACTIVE"
        },
        "author": "urn:li:organization:5803528",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "title": "Title of the video",
            "id": "urn:li:video:C5510AQEdAeAosOmbOw"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:362490515",
    "intendedStatus": "ACTIVE"
  }
}'
```

#### Sample Response

```json
{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:521124266",
          "dscStatus": "ACTIVE",
          "dscName" : "legacy name field"
        },
        "author": "urn:li:organization:5803528",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "title": "Title of the video",
            "id": "urn:li:video:C5510AQEdAeAosOmbOw"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:362490515",
    "intendedStatus": "ACTIVE",
    "name": "new name field"
  }
}
```

---

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id` response header (e.g., `urn:li:sponsoredCreative:120491345`)

#### Sample Request for Campaign Objective Type `website visit`

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/506213394/creatives?action=createInline
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/adAccounts/506213394/creatives?action=createInline' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
--data-raw '{
    "creative": {
        "inlineContent": {
            "post": {
                "adContext": {
                    "dscAdAccount": "urn:li:sponsoredAccount:506213394",
                    "dscStatus": "ACTIVE"
                },
                "author": "urn:li:organization:3798009",
                "commentary": "commentary about the post",
                "visibility": "PUBLIC",
                "lifecycleState": "PUBLISHED",
                "isReshareDisabledByAuthor": false,
                "contentCallToActionLabel": "DOWNLOAD",
                "contentLandingPage": "https://google.com",
                "content": {
                    "media": {
                        "title": "Title of the video",
                        "id": "urn:li:video:C4D10AQEjgImrrO30gQ"
                    }
                }
            }
        },
        "campaign": "urn:li:sponsoredCampaign:175127926",
        "intendedStatus": "ACTIVE"
}
}
```

#### Sample Response

```json
{
    "creative": {
        "inlineContent": {
            "post": {
                "adContext": {
                    "dscAdAccount": "urn:li:sponsoredAccount:506213394",
                    "dscStatus": "ACTIVE"
                },
                "author": "urn:li:organization:3798009",
                "commentary": "commentary about the post",
                "visibility": "PUBLIC",
                "lifecycleState": "PUBLISHED",
                "isReshareDisabledByAuthor": false,
                "contentCallToActionLabel": "DOWNLOAD",
                "contentLandingPage": "https://google.com",
                "content": {
                    "media": {
                        "title": "Title of the video",
                        "id": "urn:li:video:C4D10AQEjgImrrO30gQ"
                    }
                }
            }
        },
        "campaign": "urn:li:sponsoredCampaign:175127926",
        "intendedStatus": "ACTIVE"
}
}
```

---

## Get a Creative

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

To obtain details provide the Creative URN in encoded format as shown in the following example.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/520866471/creatives/urn%3Ali%3AsponsoredCreative%3A120491345
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/520866471/creatives/urn%3Ali%3AsponsoredCreative%3A120491345' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json

{
  "createdAt": 1624249280000,
  "servingHoldReasons": [
    "STOPPED",
    "CAMPAIGN_STOPPED",
    "ACCOUNT_SERVING_HOLD",
    "CAMPAIGN_GROUP_STATUS_HOLD"
  ],
  "lastModifiedAt": 1624249280000,
  "isTest": false,
  "createdBy": "urn:li:person:rboDhL7Xsf",
  "isServing": false,
  "name": "Test Creative 1",
  "lastModifiedBy": "urn:li:person:rboDhL7Xsf",
  "campaign": "urn:li:sponsoredCampaign:360035215",
  "id": "urn:li:sponsoredCreative:119962155",
  "intendedStatus": "DRAFT",
  "account": "urn:li:sponsoredAccount:520866471",
  "content": {
    "reference": "urn:li:ugcPost:6778045555198214144"
  }
}

```

### Retrieve creative metadata

Available in API versions `202610` and later. The metadata field returns human-readable descriptive information about a creative, such as its ad format, headline, introduction text, ad line, landing page, and asset URL. Without it, you have to call a different API depending on the creative's content type to assemble the same information.

`metadata` isn't returned by default. To retrieve it, request it explicitly with the `fields` query parameter on a single-creative `GET`.

On version `202610` and later, `metadata` is returned only by the single-creative `GET`. Batch Get Ad Creatives and the Search For Creatives finders don't return it; requesting it in `fields` on those operations is ignored and the field is omitted from the response without an error.

Note

The top-level `metadata` object in a finder response is the paging envelope that contains `nextPageToken`. It's unrelated to the creative `metadata` field described here.

Important

Don't request `metadata` in `fields` on an API version earlier than `202610`, on any operation. The field doesn't exist in the creative schema for those versions, so it can't be projected. On a single-creative `GET`, the request fails with a `400` error rather than omitting the field. Requests that don't project `metadata` are unaffected and continue to work on every version.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/520866471/creatives/urn%3Ali%3AsponsoredCreative%3A120491345?fields=id,intendedStatus,metadata
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/520866471/creatives/urn%3Ali%3AsponsoredCreative%3A120491345?fields=id,intendedStatus,metadata' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: ******' \
-H 'Linkedin-Version: 202610'
```

---

#### Sample Response

```json

{
  "id": "urn:li:sponsoredCreative:120491345",
  "intendedStatus": "ACTIVE",
  "metadata": {
    "adFormat": "TEXT_AD",
    "adHeadline": "Hire faster with LinkedIn",
    "adLine": "Find qualified candidates in half the time.",
    "landingPage": "https://business.linkedin.com/talent-solutions"
  }
}

```

Fields that don't apply to the creative's ad format are omitted from the `metadata` object. In the preceding `TEXT_AD` example, `adIntroductionText` and `assetURL` aren't returned.

## Search For Creatives

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

Note

From 202401 version and above, we have moved from index based pagination to cursor based pagination for our search APIs.

### Cursor based Pagination for search APIs

The creatives API implements cursor based pagination using the pageSize and pageToken parameters for search method. The max allowed pageSize is 100.

- pageSize governs the number of requested entities
- pageToken is used to get the next set of results.
    - nextPageToken is returned in metadata field of the search response.
    - This should be passed in pageToken query parameter in the request to get the next page of results.

Search for creative content in order to get a collection of creatives matching your search parameters. The Creative API currently supports search by `creative id`, `campaign`, `content reference`, `intendedStatus`, `leadgenCreativeCallToActionDestinations` and test fields. The values within each field are displayed with 'or' (ORed) and values across fields are displayed with 'and' (ANDed).

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?campaigns=List(id1,id2,id3)&contentReferences=List(id1,id2,id3)&creatives=List(id1,id2,id3)&intendedStatuses=List(ARCHIVED,CANCELED)&isTestAccount=true&isTotalIncluded=false&leadgenCreativeCallToActionDestinations=List()&q=criteria&sortOrder=ASCENDING
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?creatives=List(urn%3Ali%3AsponsoredCreative%3A119962155)&q=criteria&intendedStatuses=List(ARCHIVED,CANCELED)&sortOrder=ASCENDING' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: FINDER'
```

---

#### Parameters

| Field Name | Required | Description |
| --- | --- | --- |
| campaigns | sponsoredCampaignUrn[] default=[] | Search values associated with creative sponsored campaign account |
| contentReferences | URN[] default=[] | Search values associated with creative content reference, can be share URN, or ugcPosts URN |
| Creatives | sponsoredCreativeUrn[] default=[] | Search values associated with creative ID |
| intendedStatuses | IntendedStatus[] default=[] | Search values associated with creative intendedStatus |
| isTestAccount | optional boolean | Search values associated with creative isTest flag. True returns creatives only under test accounts. False returns creatives only under non-test accounts. Setting this to null returns creatives regardless of the account being test or non-test |
| leadgenCreativeCallToActionDestinations | adFormUrn[] default=[] | Search values associated with the creative leadgenCallToAction destination |
| sortOrder | SortOrder default=ASCENDING | Sort mode by creative ID for matching records |
| pageSize | no | Specifies the number of entities to be returned. The default is 100. |
| pageToken | no | Unique key representing the last entity of the response. This is to be used to fetch the next set of entities. If less than pageSize entities are returned in the current response, pageToken will be null |

#### Sample Request

The following example describes a search for all creatives associated with a list of creative IDs. The `id` results are in ascending order.

The header X-RestLi-Method must be included in the request and set to `FINDER`.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/520866471/creatives?creatives=List(urn%3Ali%3AsponsoredCreative%3A119962155)&q=criteria&sortOrder=ASCENDING
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/520866471/creatives?creatives=List(urn%3Ali%3AsponsoredCreative%3A119962155)&q=criteria&sortOrder=ASCENDING' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: FINDER'
```

---

#### Sample Response

```json
{
  "metadata": {
    "nextPageToken": "DgGerr1iVQreCJVjZDOW_grcp63nueBDipsS4DJpvJo"
  },
  "elements": [
    {
      "createdAt": 1624249280000,
      "servingHoldReasons": [
        "STOPPED",
        "CAMPAIGN_STOPPED",
        "ACCOUNT_SERVING_HOLD",
        "CAMPAIGN_GROUP_STATUS_HOLD"
      ],
      "lastModifiedAt": 1624249280000,
      "isTest": false,
      "createdBy": "urn:li:person:rboDhL7Xsf",
      "isServing": false,
      "lastModifiedBy": "urn:li:person:rboDhL7Xsf",
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "id": "urn:li:sponsoredCreative:119962155",
      "intendedStatus": "DRAFT",
      "account": "urn:li:sponsoredAccount:520866471",
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      }
    }
  ]
}
```

API Call to get the next set of results would use the nextPageToken passed in the response above.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/520866471/creatives?creatives=List(urn%3Ali%3AsponsoredCreative%3A119962155)&q=criteria&sortOrder=ASCENDING&pageToken=DgGerr1iVQreCJVjZDOW_grcp63nueBDipsS4DJpvJo
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/520866471/creatives?creatives=List(urn%3Ali%3AsponsoredCreative%3A119962155)&q=criteria&sortOrder=ASCENDING&pageToken=DgGerr1iVQreCJVjZDOW_grcp63nueBDipsS4DJpvJo' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: FINDER'
```

---

## Update a Creative

You can change the details of following Creatives fields:

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

- `intendedStatus`:
- `leadgenCallToAction`: field `adFormUrn` - The ad form that's a target destination for the `callToAction` button. It can only be modified when the creative is in DRAFT status. It is read only once it's set for a creative and once it transitions to any non-draft intended status.
- `leadgenCallToAction`: field label `-Label` for the `callToAction` button.
- `name`: The name of the creative that can be set by advertiser.
- `content/eventAd/hidePreviewVideo`: Indicates whether to display a sneak peek of a live video event. `Note`: This field is supported only for API Versions starting from 202505 and later.

#### Sample Request

The following example call is for updating `intendedStatus` to `active`.

The status of a creative determines whether or not the ad is served. See `intendedStatus` under Creative Schema to understand active, paused, archived, and cancelled statuses. Change the `intendedStatus` using the creative ID. You can't pause an ad creative in review. This endpoint returns a `400` error if you attempt to change the status of an in-review ad creative to paused.

The header X-RestLi-Method must be included in the request and set to `PARTIAL_UPDATE`.

A creative ID is the ID returned in the x-restli-id response header on successful create, for example: `urn:li:sponsoredCreative:120491345`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/{creative ID}
```

```json
{
  "patch": {
    "$set": {
      "intendedStatus": "ACTIVE"
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/urn%3Ali%3AsponsoredCreative%3A119962155' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Content-Type: application/json' \
--data '{ 
    "patch": { 
    "$set": { 
      "intendedStatus": "ACTIVE" 
    }
  } 
}'
```

---

A successful response returns a `204` code.

## Delete a Creative

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

A Creative can be deleted. Use DELETE method to delete a creative that meets one of the following conditions. To start the process of deleting other creative, update the status to `PENDING_DELETION`.

- It is in a DRAFT state.
- It is linked to a Campaign in a DRAFT state.
- It is a video ad creative and `processingState` is `PROCESSING_FAILED`.

The header X-RestLi-Method must be included in the request and set to `DELETE`.

#### Sample Request

# [http](#tab/http)
To delete a creative that meets one of the above conditions:

```http
DELETE https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/{creative ID}
```

To delete any other creative:

```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/{creative ID}
{
    "patch": {
        "$set": {
            "intendedStatus": "PENDING_DELETION"
        }
    }
}
```

# [curl](#tab/curl)
To delete creative that meets one of the above conditions:

```curl
curl -X DELETE 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/{creative ID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: DELETE'
```

To delete any other creative:

```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives/{creative ID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{ 
    "patch": { 
        "$set": { 
            "intendedStatus": "PENDING_DELETION" 
        }
    } 
}'
```

---

A successful response returns a 204 code.

## Batch Operations

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

- Batch Create Ads Creatives
- Batch Get Ads Creatives
- Batch Partial Update Ads Creatives
- Batch Delete Ads Creatives

Batch operations may only be performed on entities that belong to the same Ad Account.

### Batch Create Ad Creatives

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

When you perform a batch create, the header X-RestLi-Method must be included in the request and set to `BATCH_CREATE`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives
```

```json
{
  "elements": [
    {
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "intendedStatus": "DRAFT"
    },
    {
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "intendedStatus": "DRAFT"
    }
  ]
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Content-Type: application/json' \
--data '{
"elements": [
    {
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "intendedStatus": "DRAFT"
    },
    {
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "campaign": "urn:li:sponsoredCampaign:360035215",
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
      "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A120493375",
      "status": 201,
      "id": "urn:li:sponsoredCreative:120493375"
    },
    {
      "location": "/partnerApiCreatives/urn%3Ali%3AsponsoredCreative%3A120493385",
      "status": 201,
      "id": "urn:li:sponsoredCreative:120493385"
    }
  ]
}
```

### Batch Get Ad Creatives

Fetch a list of Ad Creatives with associated IDs.

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

When you perform a batch create, the header X-RestLi-Method must be included in the request and set to `BATCH_GET`. Additionally, the request must include a header for `X-Restli-Protocol-Version: 2.0.0`.

Note

The metadata field isn't returned by this operation. On version `202610` and later, requesting it in `fields` is ignored and the field is omitted from each result without an error. On earlier versions the field doesn't exist in the creative schema, so don't project it at all. To retrieve it, use the single-creative `GET` described in Retrieve creative metadata.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/520866471/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120560935,urn%3Ali%3AsponsoredCreative%3A120694175)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/520866471/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120560935,urn%3Ali%3AsponsoredCreative%3A120694175)' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-RestLi-Method: BATCH_GET'
```

---

#### Sample Response

```json
{
  "results": {
    "urn:li:sponsoredCreative:120560935": {
      "servingHoldReasons": [
        "UNDER_REVIEW",
        "CAMPAIGN_STOPPED",
        "ACCOUNT_SERVING_HOLD",
        "CAMPAIGN_GROUP_STATUS_HOLD"
      ],
      "lastModifiedAt": 1633533057000,
      "lastModifiedBy": "urn:li:person:rboDhL7Xsf",
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "createdAt": 1633533057000,
      "isTest": false,
      "createdBy": "urn:li:person:rboDhL7Xsf",
      "review": {
        "status": "PENDING"
      },
      "isServing": false,
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "id": "urn:li:sponsoredCreative:120560935",
      "intendedStatus": "ACTIVE",
      "account": "urn:li:sponsoredAccount:520866471"
    },
    "urn:li:sponsoredCreative:120694175": {
      "servingHoldReasons": [
        "UNDER_REVIEW",
        "CAMPAIGN_STOPPED",
        "ACCOUNT_SERVING_HOLD",
        "CAMPAIGN_GROUP_STATUS_HOLD"
      ],
      "lastModifiedAt": 1634718249000,
      "lastModifiedBy": "urn:li:person:rboDhL7Xsf",
      "content": {
        "reference": "urn:li:share:6778045555198214144"
      },
      "createdAt": 1634718249000,
      "isTest": false,
      "createdBy": "urn:li:person:rboDhL7Xsf",
      "review": {
        "status": "PENDING"
      },
      "isServing": false,
      "campaign": "urn:li:sponsoredCampaign:360035215",
      "id": "urn:li:sponsoredCreative:120694175",
      "intendedStatus": "ACTIVE",
      "account": "urn:li:sponsoredAccount:520866471"
    }
  },
  "statuses": {
    "urn:li:sponsoredCreative:120560935": 200,
    "urn:li:sponsoredCreative:120694175": 200
  },
  "errors": {}
}
```

### Batch Partial Update Ad Creatives

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

When you perform a batch partial update, the header X-RestLi-Method must be included in the request and set to `BATCH_PARTIAL_UPDATE`. Additionally, the request must include a header for `X-Restli-Protocol-Version: 2.0.0`.

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)
```

# [curl](#tab/curl)
```curl
curl -X POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: BATCH_PARTIAL_UPDATE' \
-H 'Content-Type: application/json' \
--data '{
  "entities": {
    "urn:li:sponsoredCreative:120493375": {
      "patch": {
        "$set": {
          "intendedStatus": "CANCELED"
        }
      }
    },
    "urn:li:sponsoredCreative:120493385": {
      "patch": {
        "$set": {
          "intendedStatus": "DRAFT"
        }
      }
    }
  }
}'
```

#### Sample Response

```json
{
  "entities": {
    "urn:li:sponsoredCreative:120493375": {
      "patch": {
        "$set": {
          "intendedStatus": "CANCELED"
        }
      }
    },
    "urn:li:sponsoredCreative:120493385": {
      "patch": {
        "$set": {
          "intendedStatus": "DRAFT"
        }
      }
    }
  }
}
```

---

### Batch Delete Ad Creatives

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

Multiple creatives can be deleted. Use DELETE method to delete creatives that meet one of the following conditions. To start the process of deleting other creatives, update the status to `PENDING_DELETION`.

- Creative is in a DRAFT state.
- Creative is linked to a Campaign in a DRAFT state.
- Creative is a Video Ad creative and `processingState` is `PROCESSING_FAILED`.

#### Sample Request

# [http](#tab/http)
To delete creatives that meets one of the above conditions:

```http
DELETE https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)
```

To delete any creatives that don't meet above conditions:

```http
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)
{
   "entities":{
      "120493375":{
         "patch":{
            "$set":{
               "intendedStatus":"PENDING_DELETION"
            }
         }
      },
      "120493385":{
         "patch":{
            "$set":{
               "intendedStatus":"PENDING_DELETION"
            }
         }
      }
   }
}
```

# [curl](#tab/curl)
To delete creatives that meets one of the above conditions:

```curl
curl -X DELETE 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \ 
-H 'X-RestLi-Method: DELETE'
```

To delete creatives that don't meet one of the above conditions:

```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/creatives?ids=List(urn%3Ali%3AsponsoredCreative%3A120493375,urn%3Ali%3AsponsoredCreative%3A120493385)' \ 
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: BATCH_PARTIAL_UPDATE' \
-H 'Content-Type: application/json' \
--data '{
   "entities":{
      "120493375":{
         "patch":{
            "$set":{
               "intendedStatus":"PENDING_DELETION"
            }
         }
      },
      "120493385":{
         "patch":{
            "$set":{
               "intendedStatus":"PENDING_DELETION"
            }
         }
      }
   }
}'
```

---

A successful response returns a `204` code.

#### Sample Response

The sample request attempted to delete two Ad Creatives. The sample response below shows that only Ad Creatives 1 was successfully updated.

```json
{
    "results": {
      "creative_id_1":{
            "Status":204
      }
    },
    "errors":{
        "creative_id_2":{
            //error detail
        }
    }
}
```

## Ad Creative Rejection Reasons

Ad creatives go through a review process before they can be served. The following table lists the possible reasons an ad could be rejected. The symbol column shows the values that are returned through the API.

| Symbol | Description |
| --- | --- |
| ADULT\_CONTENT | [Adult Content:](https://www.linkedin.com/legal/ads-policy#adult-content) LinkedIn doesn't allow ads related to sexual or adult content, products, or services, including images with nudity, escort services, erotic massage, pornography, sex toys, prostitution, sexual services, strip clubs, erotic dancing, or international bride services. |
| AFFILIATE\_ADVERTISING | [Affiliate Advertising:](https://www.linkedin.com/legal/ads-policy#affiliate-advertising) LinkedIn doesn't allow affiliate ads and related programs. |
| ALCOHOL | [Alcohol:](https://www.linkedin.com/legal/ads-policy#alcohol) Ads for alcoholic beverages such as wine, beer, and spirits are restricted on LinkedIn and may not be placed through our self-service tool. |
| ANIMAL\_OR\_ANIMAL\_PRODUCTS | [Animal or Animal Products:](https://www.linkedin.com/legal/ads-policy#animal-products) LinkedIn doesn't allow ads for live animals or animal products, including sale of animals, furs or products made from furs, hides or body parts of animals included on any government endangered species lists. |
| BACK\_BUTTON\_NOT\_WORKING | [Back button not working:](https://www.linkedin.com/legal/ads-policy#link-behavior) The landing page must allow users to use the browser's 'Back' button to return to the page that the ad was displayed on. |
| CHILD\_EXPLOITATION | [Child Exploitation:](https://www.linkedin.com/legal/ads-policy#professional-community-policies) LinkedIn has zero tolerance for content that depicts the sexual exploitation of children. Ads promoting content that depicts, facilitates, encourages, or engages in the abuse or exploitation of children in violation of LinkedIn's [Professional Community Policies](https://www.linkedin.com/legal/professional-community-policies#be-safe-policy) are prohibited. `Note`: Applicable only from API versions 202504 and later. |
| CHINA\_POLICY\_VIOLATION | Content doesn't comply with China Ads Policy. |
| CONTEST\_AND\_COMPETITION | Ads promoting contests and competitions are restricted. Such ads must comply with LinkedIn’s [guidelines](https://www.linkedin.com/legal/ads-policy#contest-and-competition)`Note`: This field is only supported in API versions starting from 202503. |
| COPYRIGHTED\_CONTENT | [Copyrighted content:](https://www.linkedin.com/legal/ads-policy#copyright-infringement) LinkedIn doesn't allow ads for products and services marketed for the purpose of (or that are primarily used for) the distribution of software, media, and other content in violation of the intellectual property rights of others. |
| COUNTERFEIT\_GOODS | [Counterfeit goods:](https://www.linkedin.com/legal/ads-policy#counterfeit) LinkedIn doesn't allow ads that sell or promote counterfeit goods. |
| CRYPTOCURRENCY | [Cryptocurrency:](https://www.linkedin.com/legal/ads-policy#cryptocurrency) LinkedIn doesn't allow ads related to the buying, selling or trading of cryptocurrencies. |
| CURRENT\_SENSITIVE\_EVENTS | LinkedIn doesn't allow ads that could capitalize from, exploit or sensationalize the currently monitored sensitive event. |
| DATA\_COLLECTION\_AND\_PRIVACY | [Data collection & privacy:](https://www.linkedin.com/legal/ads-policy#https-and-http-support) Do not use an ad to facilitate collection of a member's data. If you collect sensitive information, we ask that you use HTTPs. Sensitive information includes, but is not limited to, financial, identification, medical, and login information. |
| DECEPTIVE\_BEHAVIOR | [Deceptive Behavior:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Behavior like cloaking or unicode manipulation. |
| DIETARY\_SUPPLEMENTS | LinkedIn doesn't allow ads related to dietary supplements with ephedrine group alkaloids targeted to members under the age of 18. |
| DISCRIMINATION | [Discrimination:](https://www.linkedin.com/legal/ads-policy#discrimination) Ads promoting discrimination based on personal attributes such as age, gender, gender identity, disability, religion, ethnicity, race, color, national origin or sexual orientation are prohibited. `Note`: Applicable only from API versions 202504 and later. |
| DRUGS\_AND\_RELATED\_PRODUCTS | 1. [Prescription Drugs:](https://www.linkedin.com/legal/ads-policy#prescription-drugs) Ads promoting prescription drugs are restricted and require prior authorization. Ads may only promote prescription drugs in the following jurisdictions: the United States and Canada. Such ads must not target members under 18 years of age. [Learn more](https://www.linkedin.com/help/lms/answer/a1320991).<br>2. [Over-the-Counter:](https://www.linkedin.com/legal/ads-policy#over-the-counter-drugs) Ads promoting over-the-counter drugs are restricted and require prior authorization. Ads may only promote over-the-counter drugs in jurisdictions where it's legal and must adhere to all applicable laws and regulations. Such ads must not target members under 18 years of age. Ads targeting jurisdictions outside the United States or Canada may target healthcare-related professionals only.<br>3. [Illicit or Recreational Drugs and related products:](https://www.linkedin.com/legal/ads-policy#illicit-or-recreational-drugs) LinkedIn doesn't allow ads related to illicit or recreational drugs or any related products or services. Ads that promote illegal drugs, highs, herbal medicines and treatments, psychoactive effects of substances, or aids to pass drug tests are all prohibited. |
| EXCESSIVE\_CAPITALIZATION | [Excessive capitalization:](https://www.linkedin.com/legal/ads-policy#standard-text-and-contact-information) Do not use excessive capitalization in your ad, with the exception of valid acronyms and trademarks. |
| EXCESSIVE\_CONTACT\_INFORMATION | [Excessive contact information:](https://www.linkedin.com/legal/ads-policy#standard-text-and-contact-information) You may include a single link and either a single email address or phone number in your ad. A QR code is considered an extra link if it’s different from the landing page URL. |
| EXCESSIVE\_NEGATIVE\_RESPONSE | [Excessive negative response:](https://www.linkedin.com/legal/professional-community-policies#spam-content) Ensure that your ad doesn't continue the conversation after the member has declined your offer. |
| FAKE\_DOCUMENT | [Fake document:](https://www.linkedin.com/legal/ads-policy#fake-documents-and-related-services) LinkedIn doesn't allow ads for fake documents that could be used to trick or defraud. Examples include: (1) academic degrees, (2) professional licenses or certifications, (3) national IDs, (4) working permits (immigration status), (5) business licenses, (6) birth certificates, (7) passports, (8) invoices or receipts, (9) medical records, and (10) noble titles/status. |
| GAMBLING\_SWEEPSTAKES\_AND\_VIRTUAL\_CURRENCY | [Gambling and sweepstakes:](https://www.linkedin.com/legal/ads-policy#gambling-and-sweepstakes) LinkedIn doesn't allow ads related to gambling or sweepstakes. Ads related to the following are prohibited: sports betting, bingo, lotteries, gambling tours and tutoring, tools, and software for gambling, scratch games. |
| GENERAL\_TRADEMARK\_ISSUES | [General trademark issues:](https://www.linkedin.com/legal/ads-policy#trademark-infringement) Do not use trademarks that you don't have a legal right to use in your ad. Your ad must not include any text that may be deemed as infringing upon the trademarks of other parties unless permission has been granted by the trademark owner. |
| HACKING\_AND\_CRACKING | [Hacking, cracking, and circumvention:](https://www.linkedin.com/legal/ads-policy#hacking-cracking-circumvention) LinkedIn doesn't allow ads that promote products or services for hacking. This includes: instructions on how to illegally alter electronic equipment, bypass digital content management systems, or otherwise illegally tamper with software, servers, cell phones, or websites, or listen in or record conversations or information without proper consent. LinkedIn also doesn't allow products designed to interfere with the enforcement of traffic laws (radar detectors), surveillance products, encryption products/services, and de-encryption devices and services. |
| HATE\_SPEECH | [Hate speech:](https://www.linkedin.com/legal/ads-policy#professional-community-policies) Ads promoting hateful speech in violation of LinkedIn's [Community Policies](https://www.linkedin.com/legal/professional-community-policies#be-professional-policy) are prohibited. |
| HEALTH\_MATTERS | [Health matters:](https://www.linkedin.com/legal/ads-policy#health-matters) Ads promoting unrealistic or misleading claims about health improvements, including related to diet and weight loss, are prohibited. Ads promoting unhealthy or unsafe behaviors, such as excessive consumption of an item, are also prohibited. LinkedIn reserves the right to restrict advertising related to any health matter. |
| ILLICIT\_OR\_RECREATIONAL\_DRUGS\_AND\_RELATED\_PRODUCTS | [Illicit or Recreational Drugs and Related Products:](https://www.linkedin.com/legal/ads-policy#illicit-or-recreational-drugs) LinkedIn doesn't allow ads promoting the sale or use of illicit or recreational drugs, or any related products or services. Ads promoting illegal drugs, highs, herbal medicines and treatments, psychoactive effects of substances, or aids to pass drug tests are prohibited. |
| IMPLIED\_AFFILIATION | [Implied affiliation:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Do not imply you or your product is affiliated with or endorsed by others without their permission. |
| INAPPROPRIATE\_LANGUAGE\_OR\_IMAGE | [Inappropriate language or image:](https://www.linkedin.com/legal/ads-policy#appropriate-language) Please use appropriate and acceptable language and images in your ad. Do not use language or images that could be considered offensive by any reasonable viewer of your ad. Even if legal in the applicable jurisdiction, LinkedIn doesn't allow ads that are indecent, violent, vulgar, suggestive or that, in the opinion of LinkedIn, may be offensive to good taste. |
| INAPPROPRIATE\_NAME | [Inappropriate name:](https://www.linkedin.com/legal/ads-policy#appropriate-language) For Sponsored InMails, we require the sender's name to be of a natural person. Do not use a fake name, invalid profile name, or company name to send the Sponsored InMail. |
| INCITEMENT\_OF\_VIOLENCE | [Incitement of Violence:](https://www.linkedin.com/legal/ads-policy#professional-community-policies) Ads promoting incitement of violence in violation of LinkedIn's [Professional Community Policies](https://www.linkedin.com/legal/professional-community-policies#be-safe-policy) are prohibited. `Note`: Applicable only from API versions 202504 and later. |
| INCONSISTENT\_DISPLAY\_AND\_LANDING\_PAGE\_URLS | [Inconsistent display and landing page URLs:](https://www.linkedin.com/legal/ads-policy#link-behavior) Your display URL must match your destination URL. All members who click on your ad must be sent to the same destination URL and landing page. |
| JOB\_POSTING\_WITHOUT\_LISTED\_STATE | [Job Posting Inactive:](https://www.linkedin.com/legal/ads-policy#incomplete-ad) This ad promotes a job posting that has been deleted, closed, is in draft, etc. Ensure your ad promotes an active job posting. |
| LEGITSCRIPT\_APPROVAL\_MISSING | [Authorization Required:](https://www.linkedin.com/help/lms/answer/a1320991) Ads promoting pharmacy or telehealth services are restricted and require prior authorization. Requirements for authorization include LegitScript certification and onboarding. |
| LINKEDIN\_MENTIONED\_IN\_AD\_TEXT | [LinkedIn in ad:](https://www.linkedin.com/legal/ads-policy#use-of-LinkedIn-trademark) Do not use LinkedIn in your ad unless it refers to a page or product on our site, such as ‘Find me on LinkedIn.’ Do not imply affiliation with or endorsement by LinkedIn. |
| LOANS\_AND\_FINANCIAL\_SERVICES | [Loans & financial services:](https://www.linkedin.com/legal/ads-policy#short-term-loans-and-financial-services) Ads for loan and financial services must fulfill a specific set of requirements. |
| MALICIOUS\_SOFTWARE\_OR\_BROWSER | [Malicious Software/Browser:](https://www.linkedin.com/legal/ads-policy#malicious-software-browser) Do not use an ad to promote, install or distribute viruses, worms, spyware, malware or other malicious software. Software should only be installed with the permission of the user and should be readily removable by the user. |
| MEDICAL\_DEVICES\_AND\_TREATMENTS | [Medical Devices and Medical Treatments:](https://www.linkedin.com/legal/ads-policy#medical-devices-and-medical-treatments) Ads for medical devices and medical treatments, including clinical trials, are restricted. Such ads must not target members under the age of 18, and can only target healthcare-related professionals. |
| MISINFORMATION | [Misinformation:](https://www.linkedin.com/legal/professional-community-policies#false-or-misleading-content) Ads promoting confirmed false or substantially misleading claims in violation of LinkedIn’s [Professional Community Policies](https://www.linkedin.com/legal/ads-policy#professional-community-policies) are prohibited. |
| MISLEADING\_CLAIMS | [Misleading claims:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Your product or service must accurately match the text of your ad - don't lie, don't exaggerate and don't make false, misleading, or scientifically impossible claims. The claims you make in your ad should have factual support. |
| MISMATCHED\_AD\_TEXT\_AND\_LANDING\_PAGE\_CONTENT | [Mismatched ad text and landing page content:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) The photos and images in your ad should have a reasonable relationship to the product or service being advertised. |
| MISSING\_PRIVACY\_POLICY | [Missing privacy policy:](https://www.linkedin.com/legal/ads-policy#privacy) The landing page associated with the URL for your privacy policy is missing the actual privacy policy statement. Please note a privacy policy is required if using a Lead Gen Form. |
| MISSING\_UK\_FCA\_FINANCIAL | [UK FCA Authorisation:](https://www.linkedin.com/legal/ads-policy#short-term-loans-and-financial-services) Ads promoting financial services or products targeting audiences in the United Kingdom may come from UK Financial Conduct Authority authorised advertisers only. [Learn more.](https://www.linkedin.com/help/lms/answer/a6238495) |
| MISSING\_URL\_FOR\_WEBSITE\_OBJECTIVE | [Missing URL:](https://www.linkedin.com/legal/ads-policy#link-behavior) You must include URL links associated with the ad creative when your campaign objective is website visits or website conversion. |
| NON\_MATCHING\_LANGUAGES | [Non-matching languages:](https://www.linkedin.com/legal/ads-policy#supported-languages) The language of your creative should match the language on the site and the language you're targeting. |
| NON\_STANDARD\_TEXT | [Non-standard text:](https://www.linkedin.com/legal/ads-policy#standard-text-and-contact-information) Use correct spelling and grammar in the text of your ad. Do not use non-standard spelling, grammar, capitalization, and punctuation. Avoid excessive or inappropriate punctuation, or repeated punctuation (e.g. more than one single exclamation point). Do not use symbols (e.g. \*, @) in a manner that differ from their standard meaning. Do not use symbols in place of a letter ("cl!ck"). Avoid repetitive words, text that's difficult to read because of how it's displayed (e.g. upside-down text), excessive or non-standard formatting, unsupported macro. Currently only %FIRSTNAME% and %FULLNAME% are supported in a Message Ad body. |
| NONFUNCTIONAL\_SITE | [Non-functional site:](https://www.linkedin.com/legal/ads-policy#link-behavior) Do not advertise if any of the following scenarios applies: the URL doesn't work; your site is under construction; the domain is for sale; visitors land on an error page (such as 404 or 405 error); the URL leads to an email address or a file that requires an additional application to open. |
| OCCULT\_PURSUITS | [Occult pursuits:](https://www.linkedin.com/legal/ads-policy#occult-pursuits) LinkedIn doesn't allow ads for fortune telling, dream interpretations and individual horoscopes. |
| OFFENSIVE\_LANGUAGE | [Offensive language:](https://www.linkedin.com/legal/ads-policy#appropriate-language) LinkedIn doesn't allow ads that use language that could be considered offensive by any reasonable viewer. |
| OFFENSIVE\_TO\_GOOD\_TASTE | [Offensive to good taste:](https://www.linkedin.com/legal/ads-policy#offensive-to-good-taste) LinkedIn doesn't allow for ads that are indecent, vulgar, suggestive or that, in the opinion of LinkedIn, may be offensive to good taste. Ads that depict violent or degrading behavior are not acceptable. In special circumstances, LinkedIn may determine that an ad that was acceptable, is no longer appropriate given current events. |
| OFFER\_NOT\_FOUND | [Offer not found:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Do not advertise prices or offers that are inaccurate - any advertised discount, offer, or price must be easily discoverable from the URL in your ad. |
| OVER\_THE\_COUNTER\_DRUGS | [Over-the-counter drugs:](https://www.linkedin.com/legal/ads-policy#over-the-counter-drugs) Ads promoting over-the-counter drugs are restricted and require prior authorization. Ads may only promote over-the-counter drugs in jurisdictions where it's legal and must adhere to all applicable laws and regulations. Such ads must not target members under 18 years of age. Ads targeting jurisdictions outside the United States or Canada may target healthcare-related professionals only. |
| PHARMACY\_AND\_TELEHEALTH | [Pharmacy and Telehealth:](https://www.linkedin.com/legal/ads-policy#pharmacy-and-telehealth-services) Ads promoting pharmacy or telehealth services are restricted and require prior authorization. Requirements for authorization include LegitScript certification. Ads may only promote pharmacy and telehealth services in the following jurisdictions: the United States. Such ads must not target members under 18 years of age. [Learn more.](https://www.linkedin.com/help/lms/answer/a1320991) |
| PHISHING | [Phishing:](https://www.linkedin.com/legal/ads-policy#phishing) Do not use ads to promote websites that trick users into providing personal or other information. |
| POP\_UP\_OR\_POP\_UNDER | [Pop-up or pop-under:](https://www.linkedin.com/legal/ads-policy#link-behavior) Do not send members to a landing page that generates a pop-up or pop-under. |
| PRESCRIPTION\_DRUGS | [Prescription drugs:](https://www.linkedin.com/legal/ads-policy#prescription-drugs) Ads promoting prescription drugs are restricted and require prior authorization. Ads may only promote prescription drugs in the following jurisdictions: the United States and Canada. Such ads must not target members under 18 years of age. [Learn more.](https://www.linkedin.com/help/lms/answer/a1320991) |
| PROHIBITED\_DATING\_SERVICES | [Prohibited dating services:](https://www.linkedin.com/legal/ads-policy#dating-services) LinkedIn doesn't allow targeting of dating services to persons who are under 18. The dating services must not be sexually themed or engage in 'escort type' services where any person is compensated to participate in the date. |
| PROHIBITED\_POLITICAL\_CONTENT | [Political:](https://www.linkedin.com/legal/ads-policy#political) LinkedIn doesn't allow political advertisements including those ads advocating for or against a particular candidate, party, or ballot proposition or otherwise intended to influence an election outcome; ads fundraising for or by political candidates, parties, political action committees or similar organizations, or ballot propositions; and or ads exploiting a sensitive political issue even if the advertiser has no explicit political agenda. |
| QUESTIONABLE\_DOWNLOADS | [Questionable downloads:](https://www.linkedin.com/legal/ads-policy#harm-to-LinkedIn-or-members) LinkedIn doesn't allow ads and sites that promote automatic downloads without user consent, or downloads that might harm members. |
| RESALE\_OF\_EVENT\_TICKETS | [Resale of event tickets:](https://www.linkedin.com/legal/ads-policy#illegal-products-services-activities) LinkedIn doesn't allow ads for resale of event tickets. |
| RINGTONES\_AND\_INAPPROPRIATE\_VIDEO\_GAMES | [Ringtones and video games:](https://www.linkedin.com/legal/ads-policy#offensive-to-good-taste) LinkedIn doesn't allow ads for downloadable ring tones and/or video games with inappropriate content, such as violence or adult content. |
| SCAMS | [Fraud and Deception:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Ads must not be fraudulent or deceptive. |
| SOLICITATION\_OF\_FUNDS | [Solicitation of funds:](https://www.linkedin.com/legal/ads-policy#soliciting-funds) Ads that solicit funds are allowed only if they comply with applicable law and would qualify as tax deductible in the applicable jurisdiction. In the U.S., ads soliciting funds and donations must present tax exempt ID on the site. |
| TERRORISM | [Dangerous Organizations and Individuals:](https://www.linkedin.com/legal/ads-policy#professional-community-policies) Ads promoting dangerous organizations or individuals in violation of LinkedIn's [Professional Community Policies](https://www.linkedin.com/legal/professional-community-policies#be-safe-policy) are prohibited. `Note`: Applicable only from API versions 202504 and later. |
| TEST\_ADS | [Incomplete ad:](https://www.linkedin.com/legal/ads-policy#incomplete-ad) Your ad appears to be a test ad. Please resubmit when the ad is final. |
| TEST\_TAKING\_SERVICES | [Test taking services:](https://www.linkedin.com/legal/ads-policy#fake-documents-and-related-services) LinkedIn doesn't allow ads for test-taking services that offer to take tests for others, including but not limited to, academic tests, professional exams, certificates, etc. |
| THREATS\_OF\_VIOLENCE | [Threats of Violence:](https://www.linkedin.com/legal/ads-policy#professional-community-policies) Ads promoting threats of violence in violation of LinkedIn's [Professional Community Policies](https://www.linkedin.com/legal/professional-community-policies#be-safe-policy) are prohibited. `Note`: Applicable only from API versions 202504 and later. |
| TOBACCO | [Tobacco products or cigarettes:](https://www.linkedin.com/legal/ads-policy#tobacco-products) LinkedIn doesn't allow ads related to cigarettes, pipes, cigars, tobacco, e-cigarettes, and related products. |
| UNCLEAR\_BILLING\_PRACTICES | [Unclear billing practices:](https://www.linkedin.com/legal/ads-policy#fair-and-legal-billing-practices) The products and services advertised in your ad should have fair and legal billing practices. Pricing and payment terms should be clear and easily findable and understandable by your customers prior to purchase, including explaining the rights to refunds and termination. |
| UNDISCLOSED | Type for hiding the internal rejection reasons caused by fraud content. |
| UNSUPPORTED\_COMPETITIVE\_CLAIMS | [Unsupported competitive claims:](https://www.linkedin.com/legal/ads-policy#fraud-and-deception) Do not make deceptive or inaccurate claims about competitive products or services. |
| UNSUPPORTED\_LANGUAGE | [Unsupported language:](https://www.linkedin.com/legal/ads-policy#supported-languages) LinkedIn doesn't currently support the language used in your creative. |
| WEAPONS\_AND\_FIREWORKS | [Weapons, firearms, ammunition, fireworks, or any other violent products or services:](https://www.linkedin.com/legal/ads-policy#weapons-fireworks-other-violent-products-services) LinkedIn doesn't allow ads related to weapons, firearms, ammunition, fireworks, stun guns, air rifles, pyrotechnical devices or other violent products or services. |

## API Error Details

| HTTP STATUS CODE | ERROR MESSAGE | ERROR DESCRIPTION |
| --- | --- | --- |
| 400 | ACTION\_CONDITIONALLY\_NOT\_ALLOWED | Action {action} is forbidden if field {field} is not set to {value} |
| 400 | BATCH\_OPERATION\_CANNOT\_HAVE\_MULTI\_AD\_FORMATS | Batch operation for multiple creatives of different formats in a campaign is not allowed |
| 400 | BRAND\_LIFT\_POLL\_INVALID\_SHARE\_MEDIA\_CATEGORY | Share Media Category {value} is invalid as Brand Life Poll must specify URN\_REFERENCE as share media category |
| 400 | BRAND\_LIFT\_POLL\_NON\_DARK\_POST\_CREATIVE | Reference {reference} is invalid as Brand Lift Poll must be a dark post |
| 400 | BUTTON\_LABEL\_REQUIRED\_FOR\_JOBS\_POSTING | Button Label is required but missing for Jobs V2 creatives when included Ad Sizes is non-empty |
| 400 | CAMPAIGN\_EXCEEDING\_CREATIVE\_TYPE\_LIMIT | Creative type {value} is invalid as all creatives within a campaign must be of the same type |
| 400 | CANNOT\_UPDATE\_CANCELED\_CREATIVE | Cannot update a canceled creative |
| 400 | CAROUSEL\_NON\_ACTIVITY\_REFERENCE | Reference {value} is invalid as Sponsored Update Carousel creatives must have URN Relation type as ACTIVITY |
| 400 | CONDITIONAL\_IMMUTABLE\_FIELD | {field1} can't be updated if {field2} is set to {value2} |
| 400 | CPC\_CAMPAIGN\_INVALID\_AD\_TYPE | CPC campaigns should only contain dynamic ads creatives such as follower ads and spotlight ads, Creative type {value} is not allowed |
| 400 | CREATIVE\_CONTENT\_NOT\_ASSOCIATED\_WITH\_LANDING\_PAGE\_URL | Creative content should be associated with a landing page URL |
| 400 | CREATIVE\_CONTENT\_NOT\_ASSOCIATED\_WITH\_VALID\_PIPELINE\_BUILDER\_URL | Creative content should be associated with a valid pipeline builder URL |
| 400 | CREATIVE\_CONTENT\_NOT\_ASSOCIATED\_WITH\_VALID\_PIPELINE\_BUILDER\_URL\_OR\_EVENT\_PAGE\_URL | Creative content should be associated with a valid pipeline builder URL or event page URL |
| 400 | CREATIVE\_NOT\_ALLOWED\_IN\_CAMPAIGN | A creative is not allowed in this campaign |
| 400 | CTA\_REQUIRED\_FOR\_LEAD\_GEN | Call to Action {field} is required but missing for Lead Gen Creative |
| 400 | DATE\_CONDITIONAL\_TOO\_EARLY | {field1} can't be set to {value1}; it must be before {field2} {value2} |
| 400 | DIRECT\_SPONSORED\_CONTENT\_MISMATCH | Direct Sponsored Content is not created by the account |
| 400 | DYNAMIC\_ADS\_MISSING\_AD\_FORMAT | Ad format is required but missing for non Job Dynamic Ad |
| 400 | EMPTY\_FIELD | {field} can't be blank |
| 400 | FAILED\_TO\_EXTRACT\_COMPANY\_ID | Failed to extract company id from company profile info {value} |
| 500 | FAIL\_TO\_RETRIEVE\_DIRECT\_SPONSORED\_CONTENT | Fail to retrieve Direct Sponsored Content. Reference {value} |
| 500 | FAIL\_TO\_RETRIEVE\_UPDATE | Fail to retrieve update. Could be a temporary failure. Reference {value} |
| 400 | FIELD\_CONDITIONALLY\_NOT\_ALLOWED | {field1} is not allowed when field {field2} is set to {value2} |
| 400 | FIELD\_NOT\_ALLOWED\_ON\_CREATION | {field} is not allowed on creation |
| 400 | FIELD\_NOT\_EDITABLE | {field} for {type} is not editable |
| 400 | FIELD\_VALUE\_TOO\_LONG | {field} length {length} can't exceeded maximum {max} length |
| 400 | FOLLOW\_COMPANY\_V2\_NONEMPTY\_CLICK\_URI | Click URI can't be set to {value} and must be empty as the actual destination is determined from landing page |
| 400 | HEADLINE\_REQUIRED\_FOR\_JOBS\_POSTING | Headline is required but missing for Jobs V2 creatives when included Ad Sizes is non-empty |
| 400 | IMAGE\_URN\_EXCLUSIVE\_WITH\_IMAGE\_ID | Image ID and image URN are mutually exclusive |
| 400 | IMMUTABLE\_FIELD | {field} can't be updated |
| 400 | INVALID\_CLICK\_URI | Unsupported click uri - {uri}. The scheme must be one of: {validSchemes} and the URI must be absolute |
| 400 | INVALID\_HREF | Click Uri {value} is invalid as it should be 500 characters or less and formatted with preceding http or https |
| 400 | INVALID\_PARENT\_CAMPAIGN\_TYPE | Invalid parent campaign type {type1} for this creative type {type2} |
| 400 | INVALID\_URN\_TYPE | {field} value {value} must be a {urnType} URN |
| 400 | INVALID\_VALUE\_NOT\_ACTIVE | {field} value {value} is not active |
| 400 | INVALID\_VALUE\_NOT\_EXIST | {field} value {value} doesn't exist |
| 400 | JOBS\_CREATIVE\_INVALID\_AD\_FORMAT | Ad format {value} is invalid as Jobs creative only allows work-with-us and picture-yourself ad formats |
| 500 | JOB\_POSTING\_CANNOT\_BE\_FETCHED | Cannot fetch Job Posting |
| 400 | JOB\_STATE\_NOT\_LISTED\_BUT\_CREATIVE\_IS\_ACTIVE | For a job posting creative to be ACTIVE, it must have a job state of LISTED |
| 400 | MISSING\_FIELD\_IN\_VALUE | {field} is required but missing in {value} |
| 400 | ORGANIC\_STORY\_UGC\_INVALID\_CTA\_LABEL | Organic story landingPageTitle must contain a Call To Action label of type APPLY, DOWNLOAD, VIEW\_QUOTE, LEARN\_MORE, SIGN\_UP, SUBSCRIBE, REGISTER, JOIN, ATTEND, REQUEST\_DEMO, SEE\_MORE for story to be sponsorable, label {value} is not allowed |
| 400 | PARENT\_URN\_KEY\_NOT\_FOUND | Invalid parent URN {URN} not found |
| 400 | POLI\_LINK\_FOLLOW\_TEXT\_MISMATCH | The href poli link can't be set to {hrefValue} because the follow text value is {followTextValue}. The href value should have the format - {hrefTemplate} |
| 400 | POLL\_STICKERS\_NOT\_SUPPORTED\_FOR\_STORIES | Sponsored story can't have poll sticker overlay |
| 400 | REFERENCED\_EVENT\_CANNOT\_HAVE\_CANCELED\_STATUS | The Creative refers to a UGC which references an Event {value} with CANCELED status |
| 400 | REFERENCED\_EVENT\_END\_TIME\_PASSED | The Creative refers to a UGC which references an Event {value} that has already ended |
| 400 | REFERENCED\_EVENT\_ORGANIZER\_MISMATCH | The Author of UGC referenced in the Creative doesn't match with the Organizer of the Event {value} referenced in the UGC |
| 400 | REFERENCE\_MEDIA\_CATEGORY\_AND\_CAMPAIGN\_FORMAT\_MISMATCH | The media category of reference {category} doesn't match the parent campaign format {format} |
| 400 | REFERENCE\_NOT\_ALLOWED\_FOR\_TEXT\_AD\_CREATIVE | Reference is not allowed for text ad creative |
| 400 | SINMAIL\_INVALID\_INMAIL\_CONTENT | InMail content can't be set to {value} for creative {key} because it doesn't exist |
| 400 | SPONSORED\_JOB\_POSTING\_NON\_UGC\_REFERENCE | Reference {value} is invalid as Sponsored job posting can't be assigned with non UGC URN reference |
| 400 | SPONSORED\_UPDATE\_JOB\_POSTING\_NON\_JOB\_REFERENCE | Reference {value} is invalid as Sponsored update job posting can't be assigned with non JOB reference |
| 400 | SPONSORED\_UPDATE\_JOB\_POSTING\_NON\_SHARING\_CONTENT | Sponsored update job posting creative can't be attributed as non-shareable |
| 400 | SPONSORED\_VIDEO\_NON\_SHAREABLE\_CONTENT | Sponsored Video creative can't be attributed as non-shareable |
| 400 | SPONSORED\_VIDEO\_NON\_UGC\_REFERENCE | Reference {value} is invalid as Sponsored Video creatives must have URN Relation type as UGC |
| 400 | SPONSORED\_VIDEO\_NON\_VIDEO\_REFERENCE | Reference {value} is invalid as Sponsored Video creative can't be assigned with non VIDEO reference |
| 400 | SPOTLIGHT\_NOT\_ASSOCIATED\_WITH\_VALID\_PIPELINE\_BUILDER\_URL | Creative {field} should have a valid pipeline builder URL |
| 400 | SSU\_NON\_ACTIVITY\_REFERENCE | Reference {value} is invalid as SSU creatives must have reference type as ACTIVITY except for IMAGE Story Items |
| 400 | TRANSITION\_CONDITIONALLY\_NOT\_ALLOWED | {field1} transition is not allowed from {beforeValue} to {afterValue} if {field2} is not set to {value2} |
| 400 | TRANSITION\_NOT\_ALLOWED | {field} transition is not allowed from {beforeValue} to {afterValue} |
| 400 | UGC\_EXCEEDING\_IMAGE\_LIMIT | Media can't be set to {value} as Image UGCs should have exactly one image to be sponsor |
| 400 | UGC\_INVALID\_FEED\_DISTRIBUTION | Feed distribution {value} is invalid as UGC content should set NONE feed distribution for dark post, MAIN\_FEED for organic posts, and CONTAINER\_ONLY for container posts |
| 400 | UGC\_INVALID\_SHARE\_MEDIA\_CATEGORY | UGC only allows share media category of type ARTICLE, CAROUSEL, IMAGE, RICH, VIDEO, JOB, DOCUMENT, and URN, Share Media Category {value} is not permitted |
| 400 | UGC\_INVALID\_VISIBILITY\_SETTING | This UGC reference {value} ad needs to be public to be sponsored, current visibility is set to {visibility} |
| 400 | UGC\_NON\_SHARING\_CONTENT\_ERROR | Reference {value} is invalid as UGC content can't be attributed as non-shareable |
| 400 | UGC\_RESHARE\_CANNOT\_BE\_SPONSORED | Reference {value} can't be sponsored as sponsoring a reshared UGC post is not allowed |
| 403 | UNAUTHORIZED\_ACCESS\_TO\_CHANGE\_THE\_REVIEW | Unauthorized access to change the review |
| 400 | UNSAFE\_HREF | Click Uri {value} contains either malicious content or poses safety concerns |
| 400 | VIDEO\_INVALID\_HEIGHT | Video height value {value} must be between {minHeight} and {maxHeight} |
| 400 | VIDEO\_LENGTH\_TOO\_LONG | Video length value {value} seconds can't be higher than {maxLength} seconds |
| 400 | VIDEO\_LENGTH\_TOO\_SHORT | Video length value {value} seconds can't be lower than {minLength} seconds |
| 400 | VIDEO\_UNSUPPORTED\_ASPECT | Video must have aspect ratio value {value} between {minRatio} and {maxRatio} |
| 400 | VIDEO\_UNSUPPORTED\_WIDTH | Video width value {value} must be between {minWidth} and {maxWidth} |
| 400 | WHITEPAPER\_DOWNLOAD\_CAMPAIGN\_AD\_FORM\_MISMATCH | Campaign type and ad form type have to be both Whitepaper Download or both |
| 400 | CTV\_VIDEO\_UNSUPPORTED\_BITRATE | CTV video bitrate value {value} must be greater than {minBitRate}. |