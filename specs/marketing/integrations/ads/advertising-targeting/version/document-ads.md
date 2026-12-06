# Document Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

LinkedIn Document Ads are a type of Sponsored Content that allow advertisers to promote documents directly in the LinkedIn feed. Members can read and download the document content without leaving LinkedIn.

Create and manage Document Ads with the external Creatives API.

Note

If the creative is associated with a Campaign with the Lead Generation objective, we don't allow the reuse of the same underlying post or document for multiple creatives. If the same asset needs to be used in multiple creatives, it needs to be uploaded multiple times. Sponsoring existing document posts is only supported for brand awareness & engagement objectives.

[![Try in Postman](../../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/overview)

## Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles: - `ADMINISTRATOR`<br>- `DIRECT_SPONSORED_CONTENT_POSTER`<br>- `CONTENT_ADMIN` |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (Restricted) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a restricted permission. |

See [Account Access Controls](../../account-structure/account-access-controls) for more information on company page roles.

## Prerequisites

Any assets (e.g. documents) must be uploaded via [Documents API](../../../../community-management/shares/documents-api).

## Workflow

1. Upload Document assets via [Documents API](../../../../community-management/shares/documents-api).
2. Create a new Post content.
3. Create a new Creative referencing the Post content (alternatively, a post can be created inline with the creative).

Note

Ensure you include the request header `"Content-Type": "application/json"`

### API Schema

Document Ads are similar to existing Article, Image, and Video ads as they require a UGC post to be created. The only difference is that for Article, Image, and Video ads we set the `reference` to the UGC post inside the `content` field. For Document Ads, the `content` field requires a `documentAd` object with the following field.

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| reference | String | URN identifying the content which will be sponsored in this creative. It can be a `share` or `ugcPost` URN. | Yes |
| gatedLeadgenPreviewPageCount | Int | The number of pages to include in the gated preview. The preview will begin at page 1. This field is only applicable to LeadGen content. | No |

Note

Make sure you include the request header `"Content-Type": "application/json"`.

### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/posts
```

```json
{
   "adContext": {
       "dscAdAccount": "urn:li:sponsoredAccount:508915158",
       "dscStatus": "ACTIVE"
   },
  "author": "urn:li:organization:5515715",
  "commentary": "Sample Document Post",
  "visibility": "PUBLIC",
  "distribution": {
    "feedDistribution": "NONE",
    "thirdPartyDistributionChannels": []
  },
  "content":{
    "media":{
      "title":"title of the document",
      "id": "urn:li:document:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/posts' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Content-Type: application/json' \
--data-raw '{
   "adContext": {
       "dscAdAccount": "urn:li:sponsoredAccount:508915158",
       "dscStatus": "ACTIVE"
   },
  "author": "urn:li:organization:5515715",
  "commentary": "Sample Document Post",
  "visibility": "PUBLIC",
  "distribution": {
    "feedDistribution": "NONE",
    "thirdPartyDistributionChannels": []
  },
  "content":{
    "media":{
      "title":"title of the document",
      "id": "urn:li:document:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}'
```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id` response header.

## Create a Document Ad with an Inline Post

Directly create a sponsored document post that won't show to Company Page followers but will be directly sponsored to target LinkedIn members' news feeds.

1. Create a Document campaign. For more information, see [Create a Campaign](../../account-structure/create-and-manage-campaigns#create-a-campaign).
2. Create a Document Creative with inlineContent. Pass the `gatedLeadgenPreviewPageCount` to the `content.documentAd` object if needed.