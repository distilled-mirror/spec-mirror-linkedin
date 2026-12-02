# Ad Preview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

The `Ad Preview` API offers an organised way to preview a creative using a creative URN. The two types of previews supported are:

- Accurate Preview - Preview an existing creative.
- Live Preview - Preview before creating a creative.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles: - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (Restricted) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a private permission. |

See [Account Access Controls](account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

#### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| creative | SponsoredCreativeUrn | URN of the creative that corresponds to the ad preview. |
| placement | Placement | Placement on LinkedIn for which the preview is rendered such as Desktop and Mobile. |
| preview | String | HTML when rendered will point to the actual ad preview. This has an iFrame for Sponsored Content Ads where iFrame parameters will embed the information needed for preview. |

Note

- `X-Restli-Protocol-Version: 2.0.0` must be passed as the header in your API requests
- `Linkedin-Version: {yyyymm}` must be passed as the header in your API requests as this API is released with [Versioning](../../../versioning)

## Accurate Preview

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

Preview an existing creative. The formats supported are:

- Single image ad
- Carousel ad
- Video ad
- Single job ad
- Event ad

### Get Accurate Preview

Get an accurate preview of the creative by calling the `/adPreviews` GET API. Partners can embed the iFrame tag returned in the response on their websites and render the preview for both Desktop and Mobile placements.

Note

iFrames returned by the API are valid upto 3 hours. When the iFrame expires, partners can fetch another iFrame by calling `/adPreviews` API.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adPreviews?q=creative&creative={sponsoredCreativeUrn}&account={sponsoredAccountUrn}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adPreviews?q=creative&creative={sponsoredCreativeUrn}&account={sponsoredAccountUrn}
' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
```

---

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adPreviews?q=creative&creative=urn%3Ali%3AsponsoredCreative%3A123456789&account=urn%3Ali%3AsponsoredAccount%3A123456789
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adPreviews?q=creative&creative=urn%3Ali%3AsponsoredCreative%3A123456789&account=urn%3Ali%3AsponsoredAccount%3A123456789
' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
```

---

#### Sample Response

```json
{
  "elements": [
    {
      "preview": "<iframe src='https://www.linkedin.com/ads/ad-preview/?d=AgG8IZKRWCDwsgAAAYSBxhWaXM9Xs4hh2Njhw1ekfm2Eyr05mBTNWzdzfSylfS1cDaqWUQ_YAabYbHv732izWxTnvFoA0K-mn9TcNvxgv3vLzOE7y8rMypk-bjC8Dxt9FvJeTnCqCVox33jWMcT0ZfoJRIjn-gMOz0qpjNG3Q7d1dXkTTqlFpNHYLIFPru90DClj5pcJ4WrHFSEp4vYMhpxZPRDoBuwUMOHblRBUWT-uUW3cujvgWKPnQmm00f4lak-cMdqRthM6cRxvEwUEUHMQxzG-TOs8Fr_V53E9mLOQWsUV3KRlCOrjjULns5-bVgRC7IjeuudmVqc5MrtTJXZ0mIaF-c7ZmSFVugScKCdU8Tu3xIFEiKiG3aMu_do92weqD9iKj6gKcCjZ3oicSlD3wuw2IthbTPNTum2xnbnBZokpsuSLWPAAuRfwWajFtC_0IBdh-dlSfm2SUyQXESaZgCJFTjSlGztPizAWfYxXYWgwV6PH6tEokQg5PPubGieG-vdMHCq6ydYstezmQSBTEf5oYXo3Qpg9JTTLPdtJOYcbUFrSG93tZBalw-D8Y1uvYJoTZ06lRWxeSu5HjAqqiJcs1qeFXSyinVfE41Jehz_cVjF3w2OxBjowZQ2roWQfVZQnELzqLfoamRVMujIPqJGnQ_-wnG_tZH_aHqq4csFpsIq6AsKVdqGoZr_qAcbp4Q' height=580 width=650></iframe>",
      "creative": "urn:li:sponsoredCreative:123456789",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "DESKTOP_WEBSITE"
        }
      }      
    },
    {
      "preview": "<iframe src='https://www.linkedin.com/mwlite/ads/ad-preview?d=AgG8IZKRWCDwsgAAAYSBxhWaXM9Xs4hh2Njhw1ekfm2Eyr05mBTNWzdzfSylfS1cDaqWUQ_YAabYbHv732izWxTnvFoA0K-mn9TcNvxgv3vLzOE7y8rMypk-bjC8Dxt9FvJeTnCqCVox33jWMcT0ZfoJRIjn-gMOz0qpjNG3Q7d1dXkTTqlFpNHYLIFPru90DClj5pcJ4WrHFSEp4vYMhpxZPRDoBuwUMOHblRBUWT-uUW3cujvgWKPnQmm00f4lak-cMdqRthM6cRxvEwUEUHMQxzG-TOs8Fr_V53E9mLOQWsUV3KRlCOrjjULns5-bVgRC7IjeuudmVqc5MrtTJXZ0mIaF-c7ZmSFVugScKCdU8Tu3xIFEiKiG3aMu_do92weqD9iKj6gKcCjZ3oicSlD3wuw2IthbTPNTum2xnbnBZokpsuSLWPAAuRfwWajFtC_0IBdh-dlSfm2SUyQXESaZgCJFTjSlGztPizAWfYxXYWgwV6PH6tEokQg5PPubGieG-vdMHCq6ydYstezmQSBTEf5oYXo3Qpg9JTTLPdtJOYcbUFrSG93tZBalw-D8Y1uvYJoTZ06lRWxeSu5HjAqqiJcs1qeFXSyinVfE41Jehz_cVjF3w2OxBjowZQ2roWQfVZQnELzqLfoamRVMujIPqJGnQ_-wnG_tZH_aHqq4csFpsIq6AsKVdqGoZr_qAcbp4Q' height=375 width=700></iframe>",
      "creative": "urn:li:sponsoredCreative:123456789",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "MOBILE_WEBSITE"
        }
      }      
    }
  ],
  "paging": {
    "count": 10,
    "start": 0,
    "total": 2,
    "links": []
  }
}
```

## Live Preview

Preview the content of a creative before it's completely developed. The formats supported are:

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/mcb3iqo/creative-management)

- Single image ad.
- Text ad
- Article ad

### Live Preview Creative Action

View the Live Preview of a creative by calling the `/adPreviews``action=livePreviewForCreative` API.

#### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| creative | [Creatives Schema](create-and-manage-creatives#schema) | Creative for which preview is to be rendered. Supports preview for creatives referring existing organic post. |

Embed the iFrame tag returned in the response on your websites to render live preview for both Desktop and Mobile placements. Additionally, you can fetch another iFrame live when the creative content is updated by calling above method.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreative
```

```json
{
  "creative": {
    "content": {
      "reference": "urn:li:share:7217750428568932352"
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreative' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
  "creative": {
    "content": {
      "reference": "urn:li:share:7217750428568932352"
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}'
```

---

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreative
```

```json
{
  "creative": {
    "content": {
      "reference": "urn:li:share:7217750428568932352"
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreative' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
  "creative": {
    "content": {
      "reference": "urn:li:share:7217750428568932352"
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}'
```

---

#### Sample Response

```json
{
  "value": [
    {
      "preview": "<iframe srcdoc='<html>Desktop Preview</html>' height=580 width=650></iframe>",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "DESKTOP_WEBSITE"
        }
      } 
    },
    {
      "preview": "<iframe srcdoc='<html>Mobile Preview</html>' height=375 width=700></iframe>",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "MOBILE_WEBSITE"
        }
      } 
    }
  ]
}
```

### Live Preview CreativeInline Action

View the Live Preview of a creative inline content by calling the `/adPreviews``action=livePreviewForCreativeInline` API.

#### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| inlineContent | Creatives Inline Schema | Creative Inline content for which the preview is to be rendered. |

Partners can embed the iFrame tag returned in the response on their websites to render live preview for both Desktop and Mobile placements. Partners can fetch another iFrame live when creative inline content is updated by calling above method.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreativeInline
```

```json
{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:520866471",
          "dscStatus": "ACTIVE"
        },
        "author": "urn:li:organization:5515715",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "id": "urn:li:image:D5510AQEPajp6XqYx3w",
            "title":"Vaibhav_Example_Image"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreativeInline' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:520866471",
          "dscStatus": "ACTIVE"
        },
        "author": "urn:li:organization:5515715",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "id": "urn:li:image:D5510AQEPajp6XqYx3w",
            "title":"Vaibhav_Example_Image"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}'
```

---

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreativeInline
```

```json
{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:520866471",
          "dscStatus": "ACTIVE"
        },
        "author": "urn:li:organization:5515715",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "id": "urn:li:image:D5510AQEPajp6XqYx3w",
            "title":"Vaibhav_Example_Image"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPreviews?action=livePreviewForCreativeInline' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version:2.0.0' \
-H 'Linkedin-Version: {yyyymm}' \
--data '{
  "creative": {
    "inlineContent": {
      "post": {
        "adContext": {
          "dscAdAccount": "urn:li:sponsoredAccount:520866471",
          "dscStatus": "ACTIVE"
        },
        "author": "urn:li:organization:5515715",
        "commentary": "commentary about the post",
        "visibility": "PUBLIC",
        "lifecycleState": "PUBLISHED",
        "isReshareDisabledByAuthor": false,
        "content": {
          "media": {
            "id": "urn:li:image:D5510AQEPajp6XqYx3w",
            "title":"Vaibhav_Example_Image"
          }
        }
      }
    },
    "campaign": "urn:li:sponsoredCampaign:371585095",
    "intendedStatus": "ACTIVE"
  }
}'
```

---

#### Sample Response

```json
{
  "value": [
    {
      "preview": "<iframe srcdoc='<html>Desktop Preview</html>' height=580 width=650></iframe>",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "DESKTOP_WEBSITE"
        }
      }
    },
    {
      "preview": "<iframe srcdoc='<html>Mobile Preview</html>' height=375 width=700></iframe>",
      "placement": {
        "linkedin": {
            "placementName": "FEED",
            "contentPresentationType": "MOBILE_WEBSITE"
        }
      } 
    }
  ]
}
```