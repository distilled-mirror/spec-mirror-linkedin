# Carousel Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Create and manage Carousel Ad content inline while publishing a creative using the [Posts API](../../../../community-management/shares/posts-api) with images assets uploaded via the [Images API](../../../../community-management/shares/images-api). Also create a Carousel Ad using the [Creatives API](../../account-structure/create-and-manage-creatives) and using a Post with Carousel content inline.

## Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: - ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| r\_organization\_socialads | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles:- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (Restricted) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a restricted permission. |

See [Account Access Controls](../../account-structure/account-access-controls) for more information on company page roles.

### Prerequisite

Any assets (for example, images) must be uploaded via [Images API](../../../../community-management/shares/images-api).

## Workflow

1. Upload Carousel image assets via [Images API](../../../../community-management/shares/images-api).
2. Create Carousel content.
3. Get Carousel content.
4. Batch Get Carousel content.

### Schema

#### Carousel

| Field | Type | Details | Required |
| --- | --- | --- | --- |
| id | CarouselUrn | (Read-Only) The URN of the carousel content | read-only |
| cards | CarouselCard | The array of cards in the carousel | required |

#### Cards

| Field | Type | Details/Notes/Values | Required |
| --- | --- | --- | --- |
| landingPage | URL | The web page that can be associated with the content and is opened when the member clicks on the content. For example, if the content is an image and the landing page is a web page then clicking on the image will take the member to the web page. If empty, then there's no landing page associated with the content. | required |
| media | MediaContent | The media contained in the card. Only supports images. | required |

#### Media

| Field | Type | Details | Required |
| --- | --- | --- | --- |
| id | ImageUrn | The id of the media | required |
| altText | string | The alternative text for the media. None if empty. Must be less than 4,086 characters in length. | optional |
| title | string | The title for media. None if empty. Must be less than 400 characters in length. | required |

## Create Carousel Content

Carousel posts must be sponsored and are not intended to be a regular post.

### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts
```

```json
{
 "author": "urn:li:organization:2414183",
   "adContext": {
       "dscAdAccount": "urn:li:sponsoredAccount:508915158",
       "dscStatus": "ACTIVE"
   },
 "commentary": "sample commentary",
 "visibility": "PUBLIC",
 "distribution": {
   "feedDistribution": "NONE",
   "targetEntities": [],
   "thirdPartyDistributionChannels": []
 },
 "lifecycleState": "PUBLISHED",
 "isReshareDisabledByAuthor": false,
 "content": {
     "carousel": {
         "cards": [
             {"media": {
                 "id": "urn:li:image:C4E22AQGX_uq7mQBfAA",
                 "title": "first card"
             },
             "landingPage": "http://www.linkedin.com/"
             },
             {"media": {
                 "id": "urn:li:image:C4E22AQGX_uq7mQBfAA",
                 "title": "second card"
             },
             "landingPage": "http://www.linkedin.com/"
             }
         ]
     }
 },  
"contentLandingPage": "http://www.linkedin.com/contentLandingPage"
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/posts' \

--header 'X-Restli-Protocol-version: 2.0.0' \

--header 'Linkedin-Version: \{version number in the format YYYYMM}' \

--header 'Authorization: Bearer \{INSERT_TOKEN}' \
--header 'Content-Type: application/json' \
--data '{
"author": "urn:li:organization:2414183",
"adContext": {
"dscAdAccount": "urn:li:sponsoredAccount:508915158",
"dscStatus": "ACTIVE"
},
"commentary": "sample commentary",
"visibility": "PUBLIC",
"distribution": {
"feedDistribution": "NONE",
"targetEntities": [],
"thirdPartyDistributionChannels": []
},
"lifecycleState": "PUBLISHED",
"isReshareDisabledByAuthor": false,
"content": {
"carousel": {
"cards": [
{"media": {
"id": "urn:li:image:C4E22AQGX_uq7mQBfAA",
"title": "first card"
},
"landingPage": "http://www.linkedin.com/"
},
{"media": {
"id": "urn:li:image:C4E22AQGX_uq7mQBfAA",
"title": "second card"
},
"landingPage": "http://www.linkedin.com/"
}
]
}
},
"contentLandingPage": "http://www.linkedin.com/contentLandingPage"
}'
```

---

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id` response header.

## Get Carousel Content

Retrieve carousel content associated with a Post by performing a GET operation to the Posts API on a post that was created with carousel content. Example post ID: `urn:li:ugcPost:6914373086788128769`

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts/{postId}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts/urn:li:ugcPost:6914373086788128769' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
```

---

#### Sample Response

```json
{
   "lifecycleState": "PUBLISHED",
   "lastModifiedAt": 1648516563685,
   "visibility": "PUBLIC",
   "publishedAt": 1648515006906,
   "author": "urn:li:organization:1234567",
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
   "commentary": "sample commentary",
   "adContext": {
       "dscStatus": "ACTIVE",
       "dscAdType": "CAROUSEL",
       "isDsc": true,
       "dscAdAccount": "urn:li:sponsoredAccount:508915158"
   }
}
```

## Batch Get Carousel Content

Fetch multiple posts with carousel content by providing multiple post IDs.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts?ids=List({encoded postId},{encoded postId})
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/posts?ids=List(urn%3Ali%3AugcPost%3A6914373086788128769,urn%3Ali%3AugcPost%3A6914374851449270272)' \
--header 'X-RestLi-Method: batch_get' \
--header 'X-Restli-Protocol-version: 2.0.0' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
   "results": {
       "urn:li:ugcPost:6914374851449270272": {
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1648515427782,
           "visibility": "PUBLIC",
           "publishedAt": 1648515427701,
           "author": "urn:li:organization:1234567",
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
           "createdAt": 1648515427701,
           "id": "urn:li:ugcPost:6914374851449270272",
           "commentary": "sample commentary",
           "adContext": {
               "dscStatus": "ACTIVE",
               "dscAdType": "CAROUSEL",
               "isDsc": true,
               "dscAdAccount": "urn:li:sponsoredAccount:508915158"
           }
       },
       "urn:li:ugcPost:6914373086788128769": {
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1648516563685,
           "visibility": "PUBLIC",
           "publishedAt": 1648515006906,
           "author": "urn:li:organization:1234567",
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
           "commentary": "sample commentary",
           "adContext": {
               "dscStatus": "ACTIVE",
               "dscAdType": "CAROUSEL",
               "isDsc": true,
               "dscAdAccount": "urn:li:sponsoredAccount:508915158"
           }
       }
   },
   "statuses": {
       "urn:li:ugcPost:6914374851449270272": 200,
       "urn:li:ugcPost:6914373086788128769": 200
   },
   "errors": {}
}
```

#### References

- [Posts API](../../../../community-management/shares/posts-api)