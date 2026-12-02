# Create and Manage Video Ads - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Video ads help you engage business decision-makers on LinkedIn's mobile and desktop news feed.

Create video ads in two ways:

- Post videos to your Company Page and sponsor the post to reach more than just followers. With a Company Page Video, your organization can share a first-hand look into your company culture, products, news, and events to drive further engagement and conversation.
- Create video ads that bypass Company Page followers and go directly to your news feed.

Video ads must meet the requirements described in [Advertising Specifications for Video Ads](https://www.linkedin.com/help/lms/answer/85306?query=video&amp;hcppcid=search).

## Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to the company admin, DSC poster, or content admin. |
| w\_member\_social | Post, comment, and like posts on behalf of authenticated member. |
| rw\_ads | Create ads and creatives for a sponsored account |
| r\_ads | Read an authenticated member's Ad Account. Restricted to Ad Accounts in which the authenticated member has one of the following Ad Account roles. - ACCOUNT\_BILLING\_ADMIN<br>- ACCOUNT\_MANAGER<br>- CAMPAIGN\_MANAGER<br>- CREATIVE\_MANAGER<br>- VIEWER |

See [Organization Access Control](../../../../compliance/integrations/organizations/organization-access-control) for more information on company page roles.

Note: There are additional permission checks performed when retrieving or editing a video asset, please see Video API [Permissions](../../../community-management/shares/videos-api#permissions).

### Schemas

Familiarize yourself with the following APIs required to create a `Video Ad`:

- [Videos](../../../community-management/shares/videos-api) - upload videos (replaces [Assets API](../../../community-management/shares/vector-asset-api)).
- [Posts](../../../community-management/shares/posts-api) - create posts (User Generated Content) on behalf of an organization or a member.
- [Creatives](../account-structure/create-and-manage-creatives) - design creative content for an Ad Campaign.

### Create a Video Ad with a New Post

1. Create an Video campaign. See [Video Campaign](../account-structure/create-and-manage-campaigns#video-ad-campaigns).
2. Create a Post using the Video URN in the content field.
3. Create an Video Creative with the video post. See creatives.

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
  "commentary": "Sample Video Post",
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
      "title":"title of the video",
      "id": "urn:li:video:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/posts/' \
–header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Content-Type: application/json' \
--data-raw '{
   "adContext": {
       "dscAdAccount": "urn:li:sponsoredAccount:508915158",
       "dscStatus": "ACTIVE"
   },
  "author": "urn:li:organization:5515715",
  "commentary": "Sample Video Post",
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
      "title":"title of the video",
      "id": "urn:li:video:C5F10AQGKQg_6y2a4sQ"
      }
    },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": true
}'
```

---

#### Sample Response

A successful response returns a 201 Created HTTP status code and the ID in the `x-restli-id` response header.

### Create a Video Ad with an Inline Post

Directly create a sponsored video post that won't show to Company Page followers but will be directly sponsored to target LinkedIn members' news feeds.

1. Create a Video Campaign. See [Video Campaign](../account-structure/create-and-manage-campaigns#video-ad-campaigns).
2. Create an Video Creative with inlineContent. See [Video Ad Creative with inlineContent](../account-structure/create-and-manage-creatives).

### Help Articles

- [LinkedIn Marketing Solutions](https://www.linkedin.com/help/lms)
- [LinkedIn Video Ads](https://www.linkedin.com/help/lms/topics/8272/8285)
- [Campaign Manager User Roles for Video Ads](https://www.linkedin.com/help/lms/topics/8272/8285/90733)
- [Advertising Specifications for Video Ads](https://www.linkedin.com/help/lms/topics/8272/8285/85306)