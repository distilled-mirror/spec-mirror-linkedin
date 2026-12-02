# Shares Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

LinkedIn offers a Shares and Social Stream API Platform through which members can share content and insights with their professional network. Shared content can be personal shares or organization shares and is distributed to members through the network updates stream.

The network updates stream is a rich and engaging real-time feed of content and changes in a member’s first and second-degree network. Viral interactions and activities in the stream create additional distribution opportunities across the larger network of professionals on LinkedIn.

### Posts API

The [Posts API](shares/posts-api) is a new API that will eventually replace the UGC Post API and Shares API. Create and retrieve various types of posts such as image post, video post, article post, poll post and multiImage post using the [Posts API](shares/posts-api). More functionality will soon be added to the Posts API.

### Guides

- Access Control for Social Data.
- UGC Post API
- Share API
- [Poll API](shares/poll-post-api)
- [MultiImage API](shares/multiimage-post-api)
- [Posts API](shares/posts-api)
- [Little Text Format](shares/little-text-format)
- [Social Actions API](shares/network-update-social-actions)
- [Image API](shares/images-api)
- [Video API](shares/videos-api)
- [Assets API](shares/vector-asset-api)
- Articles API
- [Video Analytics API](shares/video-analytics-api)
- [Share Targeting API](shares/share-targeting)
- [Bing Geo Migration for Organic Company Post Targeting](shares/binggeo-migration-organic-targeting)

### Constructing Permalinks

Permalinks are permanent URLs to your posts, pages, or other content. To share threads and comments from an application, construct a permalink URL by prepending `https://www.linkedin.com` to the value in the path column below.

| Type | Dynamic Segment(s) | Permalink Path |
| --- | --- | --- |
| Profile | person.vanityName | `/in/<person.vanityName>/` |
| Thread | activityUrn | `/feed/update/<activityUrn>` |
| Comment | activityUrn, commentUrn | /feed/update/`<activityUrn>?commentUrn=<commentUrn>` |

Important

Notwithstanding anything to the contrary in the Microsoft Terms of Use and Microsoft Privacy Statement (please find the relevant links in the footer below), your use of the LinkedIn programmatic web APIs, software, and other functionality and their associated tools and documentation that LinkedIn makes available to developers are governed by the [LinkedIn API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use) unless you have executed a separate signed partnership agreement, in which case that agreement shall apply.