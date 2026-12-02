# Organic Posts - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Posts API offers an easy method for creating organic posts. For posts that include images or videos, you'll need to upload the media asset first to retrieve an Image or Video URN, which is then used to create the UGC post. Refer to the Images and Videos API for detailed instructions on uploading media files.

## Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social | Post, comment, and like posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles:- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- CONTENT\_ADMIN |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles:- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER |
| w\_member\_social | Post, comment, and like posts on behalf of an authenticated member. |
| r\_member\_social | (Restricted) Retrieve posts, comments, and likes on behalf of an authenticated member. This is a private permission. |

The Posts API allows you create several different types of organic post content.

## Create Organic Posts

1. To create an organic post, follow these [steps](../../community-management/shares/posts-api).

## Create Targeted Organic Posts

1. To create a targeted organic post, follow these [steps](../../community-management/shares/posts-api).

## Create Dark Posts

1. To create a dark post, follow these [steps](../../community-management/shares/posts-api).