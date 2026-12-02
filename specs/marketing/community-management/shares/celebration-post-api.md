# Celebration API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The LinkedIn Celebration post API helps you fetch celebration content type post.

Note

Currently, Celebration post can't be created through external apis and instead, it will throw 400. Only fetching celebration post is allowed.

## Permissions

| Permission | Description |
| --- | --- |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles:- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| r\_member\_social | (**Restricted**) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a private permission. |

See [Organization Access Control](../organizations/organization-access-control-by-role) for more information on company page roles.

## Prerequisites

Please check the [Posts API](posts-api) for more information.

## Schema

### Celebration

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| recipients | array of URN | Recipient(s) of the celebration. Only certain celebration types can have recipients | create-only optional |
| taggedEntities | array of URN | Tagged entity(s) of the celebration. Only certain celebration types can have taggedEntities. | create-only optional |
| type | - CELEBRATE\_WELCOME - Welcome a new member to the team<br>- CELEBRATE\_ANNIVERSARY - Celebrate a job anniversary<br>- CELEBRATE\_AWARD - Celebrate an award or honor<br>- CELEBRATE\_EVENT-Celebrate a team event, such as an offsite or dinner<br>- CELEBRATE\_GRADUATION - Celebrate a graduation<br>- CELEBRATE\_JOB\_CHANGE - Celebrate a job change<br>- CELEBRATE\_KUDOS - Celebrate appreciation by giving kudos<br>- CELEBRATE\_LAUNCH - Celebrate a product or project launch<br>- CELEBRATE\_CAREER\_BREAK - Celebrate a career break<br>- CELEBRATE\_CERTIFICATE - Celebrate a certificate<br>- CELEBRATE\_EDUCATION - Celebrate an education<br>- CELEBRATE\_MILESTONE - Celebrate a milestone or achievement | Type of celebration created. | required |
| text | string in [little format](little-text-format) | any associated strings on Celebration content (eg. mentions/tags on celebration objects itself) | optional |
| media | URN (either `urn:li:image` or `urn:li:celebrationTemplate`). `urn:li:image` means that users provided their own image. `urn:li:celebrationTemplate` means that users used LI provided celebration template image | The URN of the template or user-provided image this Celebration was created with. User needs to specify either user-provided image (image) or LinkedIn provided celebration templates. Only certain templates are available for each celebrationType. | required |

## Get Celebration Content

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts/urn:li:ugcPost:7117591584669327360' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'X-Restli-Protocol-Version: 2.0.0' \
--header 'Content-Type: application/json'
```

---

A successful response returns a 200 HTTP status code and payload.

### Sample Response

```json
{
    "lifecycleState": "PUBLISHED",
    "lastModifiedAt": 1696966499120,
    "visibility": "PUBLIC",
    "publishedAt": 1696966072646,
    "author": "urn:li:organization:2414183",
    "distribution": {
        "feedDistribution": "MAIN_FEED",
        "thirdPartyDistributionChannels": []
    },
    "content": {
        "celebration": {
            "media": "urn:li:celebrationTemplate:PLANES",
            "type": "CELEBRATE_CERTIFICATE"
        }
    },
    "lifecycleStateInfo": {
        "isEditedByAuthor": false
    },
    "isReshareDisabledByAuthor": false,
    "createdAt": 1696966072646,
    "id": "urn:li:ugcPost:7117591584669327360",
    "commentary": "Celebrating my new certification!"
}
```

## Batch Get Celebration Content

### Sample Request

Also fetch multiple posts with different types of content by providing multiple post IDs. The example response shows a Batch Get response for two posts, one with Celebration content and the other with Carousel content.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts?ids={encoded postId}&ids={encoded postId}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts?ids=List(urn%3Ali%3AugcPost%3A6914373086788128769,urn%3Ali%3AugcPost%3A7117591584669327360)' \
--header 'X-RestLi-Method: BATCH_GET' \
--header 'X-Restli-Protocol-Version: 2.0.0' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Content-Type: application/json'
```

A successful response returns a list of posts containing HTTP status code and its content.

---

### Sample Response

```json
{
   "results": {
       "urn:li:ugcPost:7117591584669327360": {
            "lifecycleState": "PUBLISHED",
            "lastModifiedAt": 1696966499120,
            "visibility": "PUBLIC",
            "publishedAt": 1696966072646,
            "author": "urn:li:organization:2414183",
            "distribution": {
                "feedDistribution": "MAIN_FEED",
                "thirdPartyDistributionChannels": []
            },
            "content": {
                "celebration": {
                    "media": "urn:li:celebrationTemplate:PLANES",
                    "type": "CELEBRATE_CERTIFICATE"
                }
            },
            "lifecycleStateInfo": {
                "isEditedByAuthor": false
            },
            "isReshareDisabledByAuthor": false,
            "createdAt": 1696966072646,
            "id": "urn:li:ugcPost:7117591584669327360",
            "commentary": "Celebrating my new certification!"
        },
       "urn:li:ugcPost:6914373086788128769": {
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1648516563685,
           "visibility": "PUBLIC",
           "publishedAt": 1648515006906,
           "author": "urn:li:organization:2414183",
           "distribution": {
               "feedDistribution": "NONE",
               "thirdPartyDistributionChannels": []
           },
           "content": {
               "carousel": {
                   "cards": [
                       {
                           "landingPage": "http://www.linkedin.com/",
                           "media": {
                               "title": "first card",
                               "taggedEntities": [],
                               "id": "urn:li:image:C4E22AQGX_uq7mQBfAA"
                           }
                       },
                       {
                           "landingPage": "http://www.linkedin.com/",
                           "media": {
                               "title": "second card",
                               "taggedEntities": [],
                               "id": "urn:li:image:C4E22AQGX_uq7mQBfAA"
                           }
                       }
                   ]
               }
           },
           "lifecycleStateInfo": {
               "isEditedByAuthor": false
           },
           "contentLandingPage": "http://www.linkedin.com/contentLandingPage",
           "isReshareDisabledByAuthor": false,
           "createdAt": 1648515006906,
           "id": "urn:li:ugcPost:6914373086788128769",
           "commentary": "test strings",
           "adContext": {
               "dscStatus": "ACTIVE",
               "dscAdType": "CAROUSEL",
               "isDsc": true,
               "dscAdAccount": "urn:li:sponsoredAccount:508915158"
           }
       }
   },
   "statuses": {
       "urn:li:ugcPost:7117591584669327360": 200,
       "urn:li:ugcPost:6914373086788128769": 200
   },
   "errors": {}
}
```

## API Error Details

| HTTP Status Code | Error Message | Description | Error Resolution |
| --- | --- | --- | --- |
| 401 | `EMPTY_ACCESS_TOKEN` | Empty or expired OAuth2 access token | Make sure you provide valid OAuth2 access token |
| 403 | `ACCESS_DENIED` | Not enough permissions to access this endpoint | Make sure your developer application is provisioned with this endpoint |
| 404 | `NOT_FOUND` | Content not found | Verify the provided id is correct |
| 500 | `INTERNAL_SERVER_ERROR` | Internal server side error | N/A |

## References

- [Posts API](posts-api)