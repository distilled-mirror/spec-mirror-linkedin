# Member Post Statistics - LinkedIn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis?tab=workspaces)

The `memberCreatorPostAnalytics` API retrieves both single post or aggregated posts analytics for the authenticated member.

- Single post statistics: To retrieve single post statistics, use the `entity` finder. The API returns statistics for the given post, query type, and aggregation.
- Aggregated post statistics for the member: To retrieve aggregated post statistics for the member, use the `me` finder. The API returns statistics for the given post, query type, and aggregation for all of the member's posts.

## Permissions

| Permission | Description |
| --- | --- |
| r\_member\_postAnalytics | Retrieve your posts and their reporting data. |

## Metrics Definition for Member Post Analytics

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Metric | Definition |
| --- | --- |
| **IMPRESSION** | Number of impressions of the requested entity. |
| **MEMBERS\_REACHED** | Number of members reached, post viewers or unique impressions count metric. |
| **RESHARE** | Number of reshares/reposts of the requested entity. |
| **REACTION** | Number of reactions of the requested entity. |
| **COMMENT** | Number of comments of the requested entity. |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| Metric | Definition |
| --- | --- |
| **IMPRESSION** | Number of impressions of the requested entity. |
| **MEMBERS\_REACHED** | Number of members reached, post viewers or unique impressions count metric. |
| **RESHARE** | Number of reshares/reposts of the requested entity. |
| **REACTION** | Number of reactions of the requested entity. |
| **COMMENT** | Number of comments of the requested entity. |
| **POST\_SAVE** | Number of times the requested entity was saved. |
| **POST\_SEND** | Number of times the requested entity was sent through LinkedIn messaging. |
| **LINK\_CLICKS** | Number of link clicks on the requested entity. |
| **PREMIUM\_CTA\_CLICKS** | Number of premium call-to-action clicks on the requested entity. |
| **FOLLOWER\_GAINED\_FROM\_CONTENT** | Number of followers gained from the requested entity. |
| **PROFILE\_VIEW\_FROM\_CONTENT** | Number of profile views driven by the requested entity. |

::: moniker-end

## Retrieve Single Post Statistics

Call `memberCreatorPostAnalytics` with `entity` query parameter to retrieve single post statistics.

#### Query Parameters

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| **q** | Finder name. Value must be `entity`. | String | No |
| **entity** | URN for the entity whose type should be `ugcPost` or `share`. | URN. For example, `urn:li:ugcPost:6443156446455693312`. | No |
| **queryType** | Type of analytics metrics requested. | String. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`. | No |
| **aggregation** | Type of aggregation. | String. Options: `DAILY`: The query result will be a list of data points with metric counts broken down by day for the content. Note that the combination of MEMBERS\_REACHED + DAILY is not supported. `TOTAL` (default): The query result will be a single data point with the total number of metric counts for the content. | Yes |
| **dateRange** | The time range for fetching analytics. | The time range for which analytics will be fetched. If missing, it returns analytics for the lifetime of the post. It is an object with `start` and `end` fields holding the start and end date/time. The time range is inclusive of the start and exclusive of the end. The start and end fields are both optional. | Yes |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| **q** | Finder name. Value must be `entity`. | String | No |
| **entity** | URN for the entity whose type should be `ugcPost` or `share`. | URN. For example, `urn:li:ugcPost:6443156446455693312`. | No |
| **queryType** | Type of analytics metrics requested. | String. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`, `POST_SAVE`, `POST_SEND`, `LINK_CLICKS`, `PREMIUM_CTA_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT`, `PROFILE_VIEW_FROM_CONTENT`. | No |
| **aggregation** | Type of aggregation. | String. Options: `DAILY`: The query result will be a list of data points with metric counts broken down by day for the content. **Note**: DAILY aggregation is not supported for `MEMBERS_REACHED`, `LINK_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT` or `PROFILE_VIEW_FROM_CONTENT`. `TOTAL` (default): The query result will be a single data point with the total number of metric counts for the content. | Yes |
| **dateRange** | The time range for fetching analytics. | The time range for which analytics will be fetched. If missing, it returns analytics for the lifetime of the post. It is an object with `start` and `end` fields holding the start and end date/time. The time range is inclusive of the start and exclusive of the end. The start and end fields are both optional. | Yes |

::: moniker-end

#### Response Body Fields

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **targetEntity** | URN | URN for the post entity with type `ugcPost` or `share`, e.g., `urn:li:ugcPost:123`. | Yes |
| **metricType** | String | Type of analytics metrics returned. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`. | Yes |
| **count** | Long | The value of analytics returned for all available metrics. Data is best-effort accurate and shouldn't be used for billing purposes. | Yes |
| **dateRange** | Object | The time range for fetching analytics. If missing, returns analytics for the lifetime of the post. | No |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **targetEntity** | URN | URN for the post entity with type `ugcPost` or `share`, e.g., `urn:li:ugcPost:123`. | Yes |
| **metricType** | String | Type of analytics metrics returned. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`, `POST_SAVE`, `POST_SEND`, `LINK_CLICKS`, `PREMIUM_CTA_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT`, `PROFILE_VIEW_FROM_CONTENT`. | Yes |
| **count** | Long | The value of analytics returned for all available metrics. Data is best-effort accurate and shouldn't be used for billing purposes. | Yes |
| **dateRange** | Object | The time range for fetching analytics. If missing, returns analytics for the lifetime of the post. | No |

::: moniker-end

#### DateRange Object Schema

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **dateRange.start** | Object | Inclusive starting date (year, month, day format). | No |
| **dateRange.start.year** | Integer | Inclusive starting year. | Yes, if `dateRange.start` is present. |
| **dateRange.start.month** | Integer | Inclusive starting month. | Yes, if `dateRange.start` is present. |
| **dateRange.start.day** | Integer | Inclusive starting day. | Yes, if `dateRange.start` is present. |
| **dateRange.end** | Object | Exclusive ending date (year, month, day format). Defaults to the current date. | No |
| **dateRange.end.year** | Integer | Exclusive ending year. | Yes, if `dateRange.start` is present. |
| **dateRange.end.month** | Integer | Exclusive ending month. | Yes, if `dateRange.start` is present. |
| **dateRange.end.day** | Integer | Exclusive ending day. | Yes, if `dateRange.start` is present. |

#### Sample Request

To fetch the daily reactions count of a post owned by the current member from 2024/05/04 to 2024/05/06.

Note

- Daily impression metrics are not supported if given entity is post.
- For the `entity` parameter, if the URN is a `ugcPostUrn`, use `entity=(ugc:urn%3Ali%3AugcPost%3A7325786486870552578)`. If the URN is a `shareUrn`, use `entity=(share:urn%3Ali%3Ashare%3A7325786486870552578)`.

Restli 2.0:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/memberCreatorPostAnalytics?q=entity&entity=(share:urn%3Ali%3Ashare%3A7325786486870552578)&queryType=REACTION&aggregation=DAILY&dateRange=(start:(day:4,month:5,year:2024),end:(day:6,month:5,year:2024))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/memberCreatorPostAnalytics?q=entity&entity=(share:urn%3Ali%3Ashare%3A7325786486870552578)&queryType=REACTION&aggregation=DAILY&dateRange=(start:(day:4,month:5,year:2024),end:(day:6,month:5,year:2024))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' 
```

---

#### Sample Response

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03 li-lms-2026-04"

```json
{
    "elements": [
        {
            "count": 10,
            "metricType": {
                "com.linkedin.adsexternalapi.memberanalytics.v1.CreatorPostAnalyticsMetricTypeV1": "REACTION"
            },
            "targetEntity": {
                "share": "urn:li:share:7325786486870552578"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 4,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                }
            }
        },
        {
            "count": 20,
            "metricType": {
                "com.linkedin.adsexternalapi.memberanalytics.v1.CreatorPostAnalyticsMetricTypeV1": "REACTION"
            },
            "targetEntity": {
                "share": "urn:li:share:7325786486870552578"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 6,
                    "year": 2024
                }
            }
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

::: moniker-end

::: moniker range="li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

```json
{
    "elements": [
        {
            "count": 10,
            "metricType": "REACTION",
            "targetEntity": {
                "share": "urn:li:share:7325786486870552578"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 4,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                }
            }
        },
        {
            "count": 20,
            "metricType": "REACTION",
            "targetEntity": {
                "share": "urn:li:share:7325786486870552578"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 6,
                    "year": 2024
                }
            }
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

::: moniker-end

## Retrieve Aggregated Post Statistics

Call `memberCreatorPostAnalytics` with `me` query parameter to retrieve aggregated posts statistics for the current member.

#### Query Parameters

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| **q** | Finder name. Value must be `me`. | String | No |
| **queryType** | Type of analytics requested. | String. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`. **Note**: RESHARE, REACTION, COMMENT are not consistent with UI at the moment. These metrics come from derived, near-real-time (not live) processing, so values can lag behind and may differ from (often be slightly higher than) the live totals shown in the LinkedIn UI, for example because duplicate events aren't removed. Use them for daily trends. For the exact current total of a post's reactions, use the [Reactions API](../shares/reactions-api) or the [Social Metadata API](../shares/social-metadata-api#get-a-summary-of-social-metadata) for reaction counts and the per-type breakdown. Each requires its own permissions. | No |
| **aggregation** | Type of aggregation. | String. Options: `DAILY`: The query result will be a list of data points with metric counts broken down by day for the content. Note that the combination of MEMBERS\_REACHED + DAILY is not supported. `TOTAL` (default): The query result will be a single data point with the total number of metric counts for the content. | Yes |
| **dateRange** | The time range for fetching analytics. | The time range for which analytics will be fetched. If missing, it returns analytics for the lifetime of the video. It is an object with `start` and `end` fields holding the start and end date/time. The time range is inclusive of the start and exclusive of the end. The start and end fields are both optional. | Yes |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| **q** | Finder name. Value must be `me`. | String | No |
| **queryType** | Type of analytics requested. | String. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`, `POST_SAVE`, `POST_SEND`, `LINK_CLICKS`, `PREMIUM_CTA_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT`, `PROFILE_VIEW_FROM_CONTENT`. **Note**: RESHARE, REACTION, COMMENT are not consistent with UI at the moment. These metrics come from derived, near-real-time (not live) processing, so values can lag behind and may differ from (often be slightly higher than) the live totals shown in the LinkedIn UI, for example because duplicate events aren't removed. Use them for daily trends. For the exact current total of a post's reactions, use the [Reactions API](../shares/reactions-api) or the [Social Metadata API](../shares/social-metadata-api#get-a-summary-of-social-metadata) for reaction counts and the per-type breakdown. Each requires its own permissions. | No |
| **aggregation** | Type of aggregation. | String. Options: `DAILY`: The query result will be a list of data points with metric counts broken down by day for the content. **Note**: DAILY aggregation is not supported for `MEMBERS_REACHED`, `LINK_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT` or `PROFILE_VIEW_FROM_CONTENT`. `TOTAL` (default): The query result will be a single data point with the total number of metric counts for the content. | Yes |
| **dateRange** | The time range for fetching analytics. | The time range for which analytics will be fetched. If missing, it returns analytics for the lifetime of the content. It is an object with `start` and `end` fields holding the start and end date/time. The time range is inclusive of the start and exclusive of the end. The start and end fields are both optional. | Yes |

::: moniker-end

#### Response Body Fields

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **count** | Long | The value of analytics returned for all available metrics. Data is best-effort accurate and shouldn't be used for billing purposes. | Yes |
| **metricType** | String | Type of analytics metrics returned. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`. | Yes |
| **dateRange** | Object | The time range for fetching analytics. If missing, returns analytics for the lifetime of the post. | No |

::: moniker-end

::: moniker range="li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **count** | Long | The value of analytics returned for all available metrics. Data is best-effort accurate and shouldn't be used for billing purposes. | Yes |
| **metricType** | String | Type of analytics metrics returned. Options: `IMPRESSION`, `MEMBERS_REACHED`, `RESHARE`, `REACTION`, `COMMENT`, `POST_SAVE`, `POST_SEND`, `LINK_CLICKS`, `PREMIUM_CTA_CLICKS`, `FOLLOWER_GAINED_FROM_CONTENT`, `PROFILE_VIEW_FROM_CONTENT`. | Yes |
| **dateRange** | Object | The time range for fetching analytics. If missing, returns analytics for the lifetime of the post. | No |

::: moniker-end

#### DateRange Object Schema

| Field Name | Type | Description | Required |
| --- | --- | --- | --- |
| **dateRange.start** | Object | Inclusive starting date (year, month, day format). | No |
| **dateRange.start.year** | Integer | Inclusive starting year. | Yes, if `dateRange.start` is present. |
| **dateRange.start.month** | Integer | Inclusive starting month. | Yes, if `dateRange.start` is present. |
| **dateRange.start.day** | Integer | Inclusive starting day. | Yes, if `dateRange.start` is present. |
| **dateRange.end** | Object | Exclusive ending date (year, month, day format). Defaults to the current date. | No |
| **dateRange.end.year** | Integer | Exclusive ending year. | Yes, if `dateRange.start` is present. |
| **dateRange.end.month** | Integer | Exclusive ending month. | Yes, if `dateRange.start` is present. |
| **dateRange.end.day** | Integer | Exclusive ending day. | Yes, if `dateRange.start` is present. |

#### Sample Request

To fetch the daily reactions count of a post owned by the current member from 2024/05/04 to 2024/05/06.

Restli 2.0:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/memberCreatorPostAnalytics?q=me&queryType=REACTION&aggregation=DAILY&dateRange=(start:(day:4,month:5,year:2024),end:(day:6,month:5,year:2024))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/memberCreatorPostAnalytics?q=me&queryType=REACTION&aggregation=DAILY&dateRange=(start:(day:4,month:5,year:2024),end:(day:6,month:5,year:2024))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' 
```

---

#### Sample Response

::: moniker range="li-lms-2026-01 li-lms-2026-02 li-lms-2026-03 li-lms-2026-04"

```json

{
    "elements": [
        {
            "count": 10,
            "metricType": {
                "com.linkedin.adsexternalapi.memberanalytics.v1.CreatorPostAnalyticsMetricTypeV1": "REACTION"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 4,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                }
            }
        },
        {
            "count": 20,
            "metricType": {
                "com.linkedin.adsexternalapi.memberanalytics.v1.CreatorPostAnalyticsMetricTypeV1": "REACTION"
            },
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 6,
                    "year": 2024
                }
            }
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

::: moniker-end

::: moniker range="li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

```json
{
    "elements": [
        {
            "count": 10,
            "metricType": "REACTION",
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 4,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                }
            }
        },
        {
            "count": 20,
            "metricType": "REACTION",
            "dateRange": {
                "start": {
                    "month": 5,
                    "day": 5,
                    "year": 2024
                },
                "end": {
                    "month": 5,
                    "day": 6,
                    "year": 2024
                }
            }
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

::: moniker-end

## API Error Details

| HTTP STATUS CODE | ERROR MESSAGE | ERROR DESCRIPTION | RESOLUTION |
| --- | --- | --- | --- |
| 400 | Unsupported query type TOTAL\_COUNT for metric type MEMBER\_FOLLOWER. | Unsupported query type, and aggregation combination. | Update the query parameter. |
| 500 | Internal server error. | Intermittent LinkedIn server error. | Please try again. |