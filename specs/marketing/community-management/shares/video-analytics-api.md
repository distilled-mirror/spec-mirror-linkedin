# Video Analytics API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The `videoAnalytics` API lets you gather analytics about a video entity. The API provides the following metrics:

- Watch time
- Video views
- Video viewers

This is a unified resource to return all video related analytics. Likes and comment counts are not returned through the Video Analytics API. Pull these counts from the [Social Actions API](network-update-social-actions).

Note

All API requests are represented in protocol 2.0.0 and require the header `X-Restli-Protocol-Version: 2.0.0`.

### Permissions

| Permission | Description |
| --- | --- |
| r\_organization\_social | Retrieve organizations' posts, comments, and likes. Restricted to organizations in which the authenticated member has one of the following company page roles. <br>- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER |

See [Organization Access Control](../organizations/organization-access-control-by-role) for more information on company page roles.

#### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| entity | URN | URN for the video entity with type `ugcPost` and includes the video. |
| type | string | Type of analytics returned: <br>- `VIDEO_VIEW` Video views with play-pause cycles for at least 3 seconds. Auto-looping videos are counted as one when loaded. Each subsequent auto-looped play doesn't increase this metric. Analytics data for this metric won't be available after six months.<br>- VIEWER: Unique viewers who made engaged plays on the video. Auto-looping videos are counted as one when loaded. Each subsequent auto-looped play doesn't increase this metric. Analytics data for this metric won't be available after six months.<br>- TIME\_WATCHED: The time the video was watched in milliseconds. Video auto-looping will continue to increase this metric for each subsequent play.<br>- TIME\_WATCHED\_FOR\_VIDEO\_VIEWS: The time watched in milliseconds for video play-pause cycles that are at least 3 seconds. Video auto-looping will continue to increase this metric for each subsequent play. Analytics data for this metric will be available for six months. |
| aggregation | string | Type of aggregation. One of the following: <br>- `DAY`: Aggregate data on a daily basis<br>- `WEEK`: Aggregate data on a weekly basis. The week starts on Sunday and ends on Saturday<br>- `ALL` (default): Aggregate all the data together |
| timeRange | object | The time range that the analytics will be fetched for. If missing, it will return analytics for the lifetime of the video. This parameter is optional. It is an object with fields start and end holding start and end timestamp. The time range is inclusive of the start and exclusive on the end. The start and end fields are both optional. Timestamps are in epoch format. See the sample below for how to pass this field through the API.  If the video has more than ten days/weeks records, and no `timeRange` being passed into the API call, the `aggregate_DAY` and `aggregate_WEEK` calls will return the default 10 results. |

#### Retrieve Analytics Data for a Video Entity

Retrieve analytics data for the VIEWER and VIDEO\_VIEW metrics for a video entity for six months. Requests on posts older than six months don't return results.

An exception is in an instance when a video receives viral views a certain amount of time after the initial post. In this instance you can retrieve views of the video for six months after the video received the viral view.

For example, if the video received viral views two months after the initial post, results will display eight months after the post (six months after the viral view in addition to the two months after the initial post).

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/videoAnalytics?q=entity&entity=urn%3Ali%3AugcPost%3A6422171828579602432&type=TIME_WATCHED&timeRange=(start:1531165717442,end:1531770742335)&aggregation=DAY
```

# [curl](#tab/curl)
```curl
curl -X GET https://api.linkedin.com/rest/videoAnalytics?q=entity&entity=urn%3Ali%3AugcPost%3A6422171828579602432&type=TIME_WATCHED&timeRange=(start:1531165717442,end:1531770742335)&aggregation=DAY \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {INSERT_VERSION}' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

#### Parameters

| Name | Description | Format | Optional |
| --- | --- | --- | --- |
| q | Finder name | Value must be `entity` | No |
| entity | URN for the video entity whose type should be ugcPost | URN. For example `urn:li:ugcPost:6443156446455693312` | No |
| type | The type of the analytics that will be returned | One of the following: <br>- `VIDEO_VIEW`<br>- `VIEWER`<br>- `TIME_WATCHED`<br>- `TIME_WATCHED_FOR_VIDEO_VIEWS`<br><br>**Note:** The field **Watch Time** on UI is equal to the **TIME\_WATCHED\_FOR\_VIDEO\_VIEWS** type in the API. | No |
| aggregation | The way to aggregate the analytics. Defaults to `ALL`, meaning aggregate all the data together. Analytics data for this metric will be available for six months. | One of the following: <br>- `DAY`<br>- `WEEK`<br>- `ALL` (default) | Yes. Defaults to `ALL` if missing. |
| timeRange | The time range that the analytics will be fetched for. If missing, it will return analytics for the lifetime of the video. | It is an object with fields start and end holding start and end timestamp. The time range is inclusive at the start and exclusive on the end. The start and end fields are both optional. Timestamps are in epoch format.  If the video has more than ten days/weeks records, and no `timeRange` being passed into the API call, the `aggregate_DAY` and `aggregate_WEEK` calls will return the default 10 results. | Yes |

On success, a `200 OK` response returns with a list of `videoAnalytics` objects.

On failure, a `400 Bad Request` response is returned if request parameters are not valid.

Except for `value`, all other fields are defined in the same way as input parameters.

`timeRange` is an optional field. If it's missing, it means the data is for the lifetime of the video.

- If aggregation is DAY/WEEK, `timeRange` will be start and end of the day/week (even if the data of the day is not complete).
- If aggregation is `ALL`, timeRange will be the timeRange from input parameter.
- If input `timeRange` is missing, `timeRange` in output is ignored.

#### Sample Response

```json
{
    "elements": [
        {
            "entity": "urn:li:ugcPost:6426130460119830528",
            "statisticsType": "VIEWER",
            "timeRange": {
                "end": 1535500800000,
                "start": 1535414400000
            },
            "value": 1
        },
        {
            "entity": "urn:li:ugcPost:6426130460119830528",
            "statisticsType": "VIEWER",
            "timeRange": {
                "end": 1532563200000,
                "start": 1532476800000
            },
            "value": 1
        },
        {
            "entity": "urn:li:ugcPost:6426130460119830528",
            "statisticsType": "VIEWER",
            "timeRange": {
                "end": 1532131200000,
                "start": 1532044800000
            },
            "value": 1
        },
        {
            "entity": "urn:li:ugcPost:6426130460119830528",
            "statisticsType": "VIEWER",
            "timeRange": {
                "end": 1535760000000,
                "start": 1535673600000
            },
            "value": 1
        }
    ],
    "paging": {
        "count": 10,
        "links": [],
        "start": 0,
        "total": 4
    }
}
```

#### Response Body Fields

| Field Name | Type | Description | Guaranteed in Response? |
| --- | --- | --- | --- |
| entity | URN for the video entity whose type can be digitalmediaAsset or ugcPost which includes the video | URN string: urn:li:ugcPost:6443156446455693312 | Yes |
| type | The type of analytics that will be returned | One of the following: <br>- VIDEO\_VIEW<br>- VIEWER<br>- TIME\_WATCHED<br>- TIME\_WATCHED\_FOR\_VIDEO\_VIEWS<br><br>**Note:** The field **Watch Time** on UI is equal to the **TIME\_WATCHED\_FOR\_VIDEO\_VIEWS** type in the API. | Yes |
| value | long | Data is best effort accurate and shouldn't be used for billing purposes | Yes |
| timeRange | The time range that the analytics will be fetched for. If missing, it will return analytics for the lifetime of the video | This parameter is optional. It is an object with fields start and end holding start and end timestamp. The time range is inclusive on the start and exclusive on the end. The start and end fields are both optional. Timestamps are in epoch format. Analytics data for this metric will be available for six months.  If the video has more than ten days/weeks records, and no `timeRange` being passed into the API call, the `aggregate_DAY` and `aggregate_WEEK` calls will return the default 10 results. | No |

#### API Error Details

The Video Analytics API uses standard LinkedIn API error responses. Below is a summary of possible error responses:

| HTTP Status Code | Error Code / Type | Description | Typical Causes |
| --- | --- | --- | --- |
| 400 | INVALID\_REQUEST / BadRequest | The request is invalid. | Missing or invalid parameters, malformed URN, unsupported query values. |
| 401 | UNAUTHORIZED | Authentication failed or user doesn't have permission. | Missing, expired, or invalid access token; insufficient permissions or scopes. |
| 403 | FORBIDDEN | Access to the resource is forbidden. | The authenticated user doesn't have the required role or permission for the organization or video entity. |
| 404 | NOT\_FOUND | The requested resource couldn't be found. | The video entity doesn't exist or is not accessible by the user. |
| 409 | CONFLICT | The request couldn't be completed due to a conflict with the current state of the resource. | Duplicate requests or conflicting updates. |
| 422 | UNPROCESSABLE\_ENTITY | The request was well-formed but couldn't be processed due to semantic errors. | Invalid field values or business logic errors. |
| 429 | TOO\_MANY\_REQUESTS | Rate limit for the API has been exceeded. | Too many requests in a short period; wait and retry later. |
| 500 | INTERNAL\_ERROR | An unexpected error occurred on the server. | Temporary server issue; try again later. |
| 503 | SERVICE\_UNAVAILABLE | The service is temporarily unavailable. | LinkedIn service is down or under maintenance. |