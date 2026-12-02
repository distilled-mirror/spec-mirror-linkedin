# MultiImage API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Create and manage MultiImage content inline using the [Posts API](posts-api). A MultiImage post is a post containing multiple images (minimum of 2 images and maximum of 20 images). Please ensure that all images being used are owned by the author or organization.

API partners can only create non-sponsored multiImage posts.

## Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: - ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles:- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (**Restricted**) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a private permission. |

See [Organization Access Control](../organizations/organization-access-control-by-role) for more information on company page roles.

Note

All APIs require the request header Linkedin-Version: {Version in YYYYMM format} All APIs require the request header `X-Restli-Protocol-Version: 2.0.0`

## Prerequisites for the API

Please check the [Posts API](posts-api) for more information.

## Schema

### MultiImage

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| images | Array of [Media](post-api-schema#media) | The array of images in the MultiImage content. Only supports images (type urn:li:image:{id}). Minimum of 2 images and maximum of 20 images. | Required |
| altText | String | The alternate text of this thumbnail. Used for screen reader accessibility. Maximum length is 4,086 characters, recommended length is less than 120 characters. | Optional |

The MultiImage API supports the following image pixel count and formats:

- Images with less than 36,152,320 pixels.
- JPG, GIF, and PNG formats
- GIF format supports up to 250 frames

## Create MultiImage content

Creating posts with multiple images requires uploading multiple image assets to obtain an Image URN (urn:li:image:{id}) for creating the post. See the [Images API](images-api) for instructions on how to do this.

### Sample Request

Note

Make sure you include the request header `"Content-Type": "application/json"`

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts
```

```json
{
    "author": "urn:li:organization:2414183",
    "commentary": "test multiimage post",
    "visibility": "PUBLIC",
    "distribution": {
        "feedDistribution": "MAIN_FEED",
        "targetEntities": [],
        "thirdPartyDistributionChannels": []
    },
    "lifecycleState": "PUBLISHED",
    "isReshareDisabledByAuthor": false,
    "content": {
        "multiImage": {
            "images": [
                {
                    "id": "urn:li:image:C4D22AQFttWMAaIqHaa",
                    "altText": "testing for alt tags1"
                },
                {
                    "id": "urn:li:image:C4D22AQG7uz0yPJh588",
                    "altText": "testing for alt tags2"
                }
            ]
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/posts' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "author": "urn:li:organization:2414183",
    "commentary": "test multiimage post",
    "visibility": "PUBLIC",
    "distribution": {
        "feedDistribution": "MAIN_FEED",
        "targetEntities": [],
        "thirdPartyDistributionChannels": []
    },
    "lifecycleState": "PUBLISHED",
    "isReshareDisabledByAuthor": false,
    "content": {
        "multiImage": {
            "images": [
                {
                    "id": "urn:li:image:C4D22AQFttWMAaIqHaa",
                    "altText": "testing for alt tags1"
                },
                {
                    "id": "urn:li:image:C4D22AQG7uz0yPJh588",
                    "altText": "testing for alt tags2"
                }
            ]
        }
    }
}'
```

---

A successful response returns a 201 Created HTTP status code and the ID in the x-restli-id response header.

## Get MultiImage content

### Sample Request

Note

Make sure you include the request header `"Content-Type": "application/json"`

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts/urn:li:ugcPost:6918335007103016960 \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
```

---

A successful response returns a 200 HTTP status code and payload.

### Sample Response

```json
{
   "isReshareDisabledByAuthor": false,
   "createdAt": 1649459602344,
   "lifecycleState": "PUBLISHED",
   "lastModifiedAt": 1649459602436,
   "visibility": "PUBLIC",
   "publishedAt": 1649459602344,
   "author": "urn:li:organization:2414183",
   "id": "urn:li:ugcPost:6918335007103016960",
   "distribution": {
       "feedDistribution": "MAIN_FEED",
       "thirdPartyDistributionChannels": []
   },
   "content": {
       "multiImage": {
           "images": [
               {
                   "taggedEntities": [],
                   "id": "urn:li:image:C4E22AQGX_uq7mQBfAA"
               },
               {
                   "taggedEntities": [],
                   "id": "urn:li:image:C5522AQHGz_XcBZz95Q"
               }
           ]
       }
   },
   "commentary": "test multiimage post",
   "lifecycleStateInfo": {
       "isEditedByAuthor": false
   }
}
```

## Batch Get MultiImage content

Also fetch multiple posts with different types of content by providing multiple post IDs. The example response shows a Batch Get response for two posts, one with MultiImage content and the other with Carousel content.

### Sample Request

Note

Make sure you include the request header `"Content-Type": "application/json"`

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts?ids={encoded postId}&ids={encoded postId}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts?ids=List(urn%3Ali%3AugcPost%3A6914373086788128769,urn%3Ali%3AugcPost%3A6914374851449270272)' \
--header 'X-RestLi-Method: batch_get' \
--header 'X-Restli-Protocol-version: 2.0.0' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}'
```

A successful response returns a list of posts containing HTTP status code and its content.

---

### Sample Response

```json
{
     "results": {
       "urn:li:ugcPost:6924414938606112768": {
           "isReshareDisabledByAuthor": false,
           "createdAt": 1649459602344,
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1649459602436,
           "visibility": "PUBLIC",
           "publishedAt": 1649459602344,
           "author": "urn:li:organization:2414183",
           "id": "urn:li:ugcPost:6918335007103016960",
           "distribution": {
               "feedDistribution": "MAIN_FEED",
               "thirdPartyDistributionChannels": []
           },
           "content": {
               "multiImage": {
                   "images": [
                       {
                           "taggedEntities": [],
                           "id": "urn:li:image:C4E22AQGX_uq7mQBfAA"
                       },
                       {
                           "taggedEntities": [],
                           "id": "urn:li:image:C5522AQHGz_XcBZz95Q"
                       }
                   ]
               }
           },
           "commentary": "test multiimage post",
           "lifecycleStateInfo": {
               "isEditedByAuthor": false
           }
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
                           "landingPage": "http://www.ddrfreak.com/",
                           "media": {
                               "title": "first card",
                               "taggedEntities": [],
                               "id": "urn:li:image:C4E22AQGX_uq7mQBfAA"
                           }
                       },
                       {
                           "landingPage": "http://www.ddrfreak.com/",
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
           "contentLandingPage": "http://www.ddrfreak.com/contentLandingPage",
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
       "urn:li:ugcPost:6924414938606112768": 200,
       "urn:li:ugcPost:6914373086788128769": 200
   },
   "errors": {}
}
```

## References

- [Posts API](posts-api)