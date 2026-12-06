# DMP Segment Destinations - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/6yc1z1m/audiences)

DMP Segment Destinations is a sub-resource of DMP segments and lets you add destinations (ad exchanges) to a DMP Segment.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_dmp\_segments | Access an authenticated member's DMP Segments. Can manage and read audience DMP segments. |

## Create DMP Segment Destination

A destination can be defined either while [creating the segment](create-and-manage-segments) or added to an existing segment later.

### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| destination | String | The ad exchange or platform where the content of this segment will be on-boarded. Possible values are LINKEDIN. |

### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments/11134/destinations
```

```json
{
    "destination": "LINKEDIN"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments/11134/destinations' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "destination": "LINKEDIN"
}'
```

---

A successful response returns a `201 Created` HTTP status code and the type of destination created in the `x-restli-id` header.

## Fetch DMP Segment Destination

Fetch status and other metadata about the destination. Note that `matchedCount` only returns matches for the last seven days. `audienceSize` should be used for available audience for targeting.

### DMP Segment Statuses

| Enum | Description |
| --- | --- |
| BUILDING | A status representing that this segment is being built by the Audience pipeline and not ready to be used yet. |
| UPDATING | A status representing that a segment is being updated and is being built by the backend again to pick up the updates. |
| READY | A status representing that all information about this segment is ready and that campaigns using this segment can start to serve. |
| FAILED | A status representing that some failure happened during the backend processing of this segment. |
| ARCHIVED | A status representing that the segment hasn't been used in any active campaign for more than 30 days. The segment can still be used in a campaign before it gets expired in 90 days. |
| EXPIRED | A status representing that a segment audience has been purged from our system due to data retention policy. Segments that haven't been used in any campaign for 90 days will become expired. |

### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| audienceSize | long | The approximate number of output entities that will be sent to this destination. |
| matchedCount | long | The approximate number of input entities that were successfully mapped to this destination segment. |

### Differences Between Audience Size and Matched Count Fields

It's important to understand the subtle difference between `audienceSize` and `matchedCount` values. If any change occurs on the segment, matched count and input count are calculated based on data collected from the past seven days (rolling seven-day window). Audience size is based on all input data.

In addition audience count takes opt-out instances into account whereas match count doesn't. The relationships between matched input and actual audience can be one-to-many in either direction (one source profile can either match to one, many, or no profiles in the destination ad exchange).

For example, in an instance where a segment contains 2,000 user profiles from the source platform, 1,400 profiles were successfully matched to the destination ad-exchange. This value corresponds to matchedCount.

Out of these 1,400 matches, some profiles were matched to more than one profile in the destination, for example, 100, bringing the total audience size to 1,500. It is also possible that some profiles were matched to the same profile in the destination, for example, 200, bringing the total audience size to 1,300.

In summary, match count and input count indicate how well matching occurs for the past seven days. The match count doesn't necessarily have a correlation with the audience size.

### Sample Request

# [http](#tab/http)
```https
GET https://api.linkedin.com/rest/dmpSegments/11134/destinations/LINKEDIN
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/dmpSegments/11134/destinations/LINKEDIN' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Sample Response

```json
{
    "created": 1505349172000,
    "destination": "LINKEDIN",
    "destinationSegmentId": "urn:li:adSegment:10001",
    "dmpSegmentId": 11134,
    "lastModified": 1505349172000,
    "status": "BUILDING"
}
```

Note

It is important to track whether the `status` field is `BUILDING` or `READY`. When the destination `status` is `READY`, `audienceSize` and `matchedCount` are also returned. Note that for member privacy protection, these metrics are approximate.

The following response is returned when `status` is READY:

```json
{
    "audienceSize": 1500,
    "created": 1505349172000,
    "destination": "LINKEDIN",
    "destinationSegmentId": "urn:li:adSegment:10001",
    "dmpSegmentId": 11134,
    "lastModified": 1506349172000,
    "matchedCount": 1400,
    "status": "READY"
}
```

## Fetch All DMP Segment Destinations

Retrieve information on all destinations configured for a segment.

### Sample Request

# [http](#tab/http)
```https
GET https://api.linkedin.com/rest/dmpSegments/11134/destinations
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/dmpSegments/11134/destinations' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Sample Response

```json
{
    "elements": [
        {
            "audienceSize": 152,
            "created": 1505349172000,
            "destination": "LINKEDIN",
            "destinationSegmentId": "urn:li:adSegment:10002",
            "dmpSegmentId": 11134,
            "lastModified": 1506349172000,
            "matchedCount": 135,
            "status": "READY"
        }
    ],
    "paging": {
        "count": 10,
        "links": [],
        "start": 0
    }
}
```