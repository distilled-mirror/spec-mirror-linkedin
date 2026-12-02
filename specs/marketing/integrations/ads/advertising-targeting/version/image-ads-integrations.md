# Image Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Image ads help you engage business decision-makers on LinkedIn's mobile and desktop news feed. Create image ads in two ways:

- Post images to your Company Page and sponsor the post to reach more than just followers. Your organization can share a first-hand look into your company culture, products, news, and events with a company page image to drive further engagement and conversation.
- Create image ads that bypass Company Page followers and go directly to your news feed.

### Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Restricted to organizations in which the authenticated member has one of the following company page roles: - ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| w\_member\_social | Post, comment, and like posts on behalf of authenticated member. |
| rw\_ads | Create ads and creatives for a sponsored account |
| r\_ads | Read an authenticated member's Ad Account. Restricted to Ad Accounts in which the authenticated member has one of the following Ad Account roles. - ACCOUNT\_BILLING\_ADMIN<br>- ACCOUNT\_MANAGER<br>- CAMPAIGN\_MANAGER<br>- CREATIVE\_MANAGER<br>- VIEWER |

See [Account Access Controls](../../account-structure/account-access-controls) for more information on company page roles.

Note

There are additional permission checks performed when retrieving or editing an image asset, see Images API [Permissions](../../../../community-management/shares/images-api#permissions).

## Create Image Ad with a new Image

1. Create an Image campaign. For more information, see [Create a Campaign](../../account-structure/create-and-manage-campaigns#create-a-campaign).
2. Create a Post using the Image URN in the content field.
3. Create an Image Creative with the image post. For more information, see [creatives](../../account-structure/create-and-manage-creatives).

Note

Ensure you include the request header `"Content-Type": "application/json"`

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
  "commentary": "Sample Image Post",
  "visibility": "PUBLIC",
  "distribution": {
    "feedDistribution": "NONE",
    "thirdPartyDistributionChannels": []
  },
  "content":{
    "media":{
      "title":"title of the image",
      "id": "urn:li:image:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/posts/' \
–H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data-raw '{
   "adContext": {
       "dscAdAccount": "urn:li:sponsoredAccount:508915158",
       "dscStatus": "ACTIVE"
   },
  "author": "urn:li:organization:5515715",
  "commentary": "Sample Image Post",
  "visibility": "PUBLIC",
  "distribution": {
    "feedDistribution": "NONE",
    "targetEntities": [{
                "geoLocations": [
                    "urn:li:geo:103644278"
                ],
                "seniorities": [
                    "urn:li:seniority:3"
                ]
            }],
    "thirdPartyDistributionChannels": []
  },
  "content":{
    "media":{
      "title":"title of the image",
      "id": "urn:li:image:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}'

```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id` response header.

## Create an Image Ad with an Inline Post

Directly create a sponsored image post that won't show to Company Page followers but will be directly sponsored to target LinkedIn members' news feeds.

1. Create an Image campaign. For more information, see [Create a Campaign](../../account-structure/create-and-manage-campaigns#create-a-campaign).
2. Create an Image Creative with inlineContent.