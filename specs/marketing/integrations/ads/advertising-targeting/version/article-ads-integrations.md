# Article Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Article Ads are Sponsored Content posts that appear in the LinkedIn feed. Deliver your message to a targeted audience beyond your organization's LinkedIn Page with these native ads.

Advertisers can create Sponsored Content Article Ads in two different ways:

- Post articles on a Company Page as organic content and then sponsor the article post to reach more than just Company Page followers.
- Create article posts that don't appear to Company Page followers but can be directly sponsored to target LinkedIn members' news feed. These types of posts are known as Direct Sponsored Content (DSC) or Dark Shares.

## Create an Article Ad

### Prerequisite (Optional)

Upload your image by following the steps provided [here](../../../../community-management/shares/images-api).

two ways to create an Article Ad:

### Create an Article Ad with a new Post

1. Create an Article Post by providing the Image Urn from your uploaded image as a thumbnail in the post `content` field (thumbnail is optional when creating an Article Post) by following the steps in [Create Article](article-ads-integrations#create-article-content) content.
2. Create an Article Creative with the new post. See [creatives](../../account-structure/create-and-manage-creatives).

### Create an Article Ad with an Inline Post

Create an Article Creative with inlineContent.

## Article Post API

Linkedin is introducing its next generation of APIs to create and manage Article organic (non-sponsored) posts and Article Ads. These APIs allow advertisers to create ads with content ingested from the web, including web pages, images, videos, and other formats, also known as articles. It also allows API partners to create non-sponsored article posts.

Article Post API doesn't support URL scraping for article post creation as it introduces level of unpredictability in how a post is going to look when API partners create it. Instead, API partners need to set article fields such as thumbnail, title, and description within the post when creating an article post.

### Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (Restricted) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a restricted permission. |

See [Account Access Controls](../../account-structure/account-access-controls) for more information on company page roles.

### Prerequisites

Any assets (e.g. images) must be uploaded via [Images API](../../../../community-management/shares/images-api).

## Workflow

1. Upload Article image assets via [Images API](../../../../community-management/shares/images-api).

Note

This step only applies for optional thumbnail content 2. Create Article content. 3. Get Article content. 4. Batch Get Article content.

## Schema

| Field | Type | Details/Notes/Values | Required |
| --- | --- | --- | --- |
| description | string | Custom or saved description of the article. If empty, there's none. The length must be less than 4,086 characters. | optional |
| source | URL | A URL of the article. Typically the URL that was ingested to maintain URL parameters. Please note that this field maps to "Destination URL " field in Campaign Manager UI. | required |
| thumbnail | ImageUrn | Custom or saved thumbnail for the article. If empty, there's none. To retrieve the download URL , an additional request must be made to the [Images API](../../../../community-management/shares/images-api) using this URN. | optional |
| thumbnailAltText | string | Alt text for the custom thumbnail. If empty, there's none. The length must be less than 4,086 characters. | optional |
| title | string | Custom or saved title of the article. The length must be less than 400 characters. | required |

## Managing Article Content

### Create Article Content

Note that to include a thumbnail, the image must be fetched and uploaded if it's to be included. See Workflow for more details.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts
```

```json
{
 "author": "urn:li:organization:5515715",
 "commentary": "test strings",
 "visibility": "PUBLIC",
 "distribution": {
   "feedDistribution": "MAIN_FEED",
   "targetEntities": [],
   "thirdPartyDistributionChannels": []
 },
 "content": {
     "article": {
         "source": "https://lnkd.in/eabXpqi",
         "thumbnail": "urn:li:image:C49klciosC89",
         "title": "prod test title two",
         "description": "test description"
     }
 },
 "lifecycleState": "PUBLISHED",
 "isReshareDisabledByAuthor": false
}
```

# [curl](#tab/curl)
```curl
curl  --location --request POST 'https://api.linkedin.com/rest/posts' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data-raw '{
 "author": "urn:li:organization:5515715",
 "commentary": "test strings",
 "visibility": "PUBLIC",
 "distribution": {
   "feedDistribution": "MAIN_FEED",
   "targetEntities": [],
   "thirdPartyDistributionChannels": []
 },
 "content": {
     "article": {
         "source": "https://lnkd.in/eabXpqi",
         "thumbnail": "urn:li:image:C49klciosC89",
         "title": "prod test title two",
         "description": "test description"
     }
 },
 "lifecycleState": "PUBLISHED",
 "isReshareDisabledByAuthor": false
}'
```

---

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id` response header.

### Get Article Content

Retrieve Article content associated with a Post by performing a GET operation. The operation must be performed to the Posts API on a post that was created with Article content. Example post ID: `urn:li:share:6894794184403075072`

Note

To retrieve the download URL for a thumbnail, an additional request must be made to the [Images API](../../../../community-management/shares/images-api) which returns the highest resolution version of the thumbnail.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/posts/{postId}
```

# [curl](#tab/curl)
```curl
curl  --location --request GET 'https://api.linkedin.com/rest/posts/urn:li:share:6894794184403075072 \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' 

```

---

#### Sample Response

```json
{
    "isReshareDisabledByAuthor": false,
    "createdAt": 1643847032795,
    "lifecycleState": "PUBLISHED",
    "lastModifiedAt": 1643847032891,
    "visibility": "PUBLIC",
    "publishedAt": 1643847032795,
    "author": "urn:li:organization:5515715",
    "id": "urn:li:share:6894794184403075072",
    "distribution": {
        "feedDistribution": "MAIN_FEED",
        "thirdPartyDistributionChannels": []
    },
    "content": {
        "article": {
            "title": "test title_2",
            "source": "https://lnkd.in/eabXpqi"
        }
    },
    "commentary": "Test String",
    "lifecycleStateInfo": {
        "isEditedByAuthor": false
    }
}
```

### Batch Get Article Content

Fetch multiple posts with different types of content by providing multiple post IDs.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts?ids={encoded postId}&ids={encoded postId}
```

# [curl](#tab/curl)
```curl
curl  --location --request GET 'https://api.linkedin.com/rest/posts?ids=List(urn%3Ali%3Ashare%3A6927417443392843776,urn%3Ali%3Ashare%3A6927417320021585920)' \
-H 'X-RestLi-Method: batch_get' \
-H 'X-Restli-Protocol-version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
   "results": {
       "urn:li:share:6927417443392843776": {
           "isReshareDisabledByAuthor": false,
           "createdAt": 1651625023833,
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1651625023833,
           "visibility": "PUBLIC",
           "publishedAt": 1651625023833,
           "author": "urn:li:organization:5515715",
           "id": "urn:li:share:6927417443392843776",
           "distribution": {
               "feedDistribution": "MAIN_FEED",
               "thirdPartyDistributionChannels": []
           },
           "content": {
               "article": {
                   "title": "prod test title one",
                   "description": "test description",
                   "source": "https://lnkd.in/eabXpqi"
               }
           },
           "commentary": "test strings2",
           "lifecycleStateInfo": {
               "isEditedByAuthor": false
           }
       },
       "urn:li:share:6927417320021585920": {
           "isReshareDisabledByAuthor": false,
           "createdAt": 1651624994433,
           "lifecycleState": "PUBLISHED",
           "lastModifiedAt": 1651624994433,
           "visibility": "PUBLIC",
           "publishedAt": 1651624994433,
           "author": "urn:li:organization:5515715",
           "id": "urn:li:share:6927417320021585920",
           "distribution": {
               "feedDistribution": "MAIN_FEED",
               "thirdPartyDistributionChannels": []
           },
           "content": {
               "article": {
                   "title": "prod test title two",
                   "description": "test description",
                   "source": "https://lnkd.in/eabXpqi"
               }
           },
           "commentary": "test strings1",
           "lifecycleStateInfo": {
               "isEditedByAuthor": false
           }
       }
   },
   "statuses": {
       "urn:li:share:6927417443392843776": 200,
       "urn:li:share:6927417320021585920": 200
   },
   "errors": {}
}
```

### Inline Create Article creative

This is for creating sponsored article creative only. If you only want to create organic (non-sponsored) article posts, please skip this section.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/creatives?action=createInline
```

```json
{
"creative": {
"inlineContent": {
"post": {
"adContext": {
"dscAdAccount": "urn:li:sponsoredAccount:{{adAccountId}}",
"dscStatus": "ACTIVE"
},
"author": "urn:li:organization:{{linkedInCompanyId}}",
"commentary": "Test",
"visibility": "PUBLIC",
"lifecycleState": "PUBLISHED",
"isReshareDisabledByAuthor": false,
"content": {
"media": {
"title": "Automate your ad stack with our integrations",
"id": "{{linkedInImageURN}}"
}
}
}
},
"campaign": "urn:li:sponsoredCampaign:{{linkedInCampaignId}}",
"intendedStatus": "ACTIVE",
"variables": {
"data": {
"com.linkedin.ads.SponsoredImageCreativeVariables": {
"clickUri": "https://www.example.com/landing-page",
"headline": {
"text": "Boost Your Ad Performance"
},
"description": {
"text": "Discover how our integrations can streamline your advertising workflow and drive better results."
},
"callToAction": {
"type": "LEARN_MORE"
}
}
}
}
}
}'
```

# [curl](#tab/curl)
```curl
curl  --location --request POST 'https://api.linkedin.com/rest/creatives?action=createInline' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' 

--data-raw '{
    "creative": {
        "inlineContent": {
            "post": {
                "adContext": {
                  "isDsc": true,
                  "dscAdAccount": "urn:li:sponsoredAccount:520866471",
                  "dscStatus": "ACTIVE"
                },
                "author": "urn:li:organization:5515715",
                "commentary": "This is an ad.",
                "visibility": "PUBLIC",
                "lifecycleState": "PUBLISHED",
                "isReshareDisabledByAuthor": true,
                "content": {
                    "article": {"source": "http://www.ddrfreak.com", "title": "test title"}
                },
                "contentLandingPage": "http://www.ddrfreak.com/contentLandingPage"
              }
        },
        "campaign": "urn:li:sponsoredCampaign:360035215",
        "intendedStatus": "ACTIVE"
    }
}'
```

---

A successful response returns a `201 Created HTTP` status code and the ID in the `x-restli-id`response header. For example, `urn:li:sponsoredCreative:121609175`

### References

- [Posts API](../../../../community-management/shares/posts-api)