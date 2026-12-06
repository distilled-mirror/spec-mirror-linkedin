# Ad Segments - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

An Ad segment is a collection of entities (such as members or companies) to which ads can be targeted. Ad Segments are created automatically after [DMP Segments](matched-audiences) are matched with LinkedIn members.

## Permissions

There are two conditions for successful requests:

- Scope permission accessibility for:

    - `rw_ads` (read/write)
    - `r_ads` (read-only)
- The authenticated Ad Account user that provides consent has one of the following roles on the Ad Account:

    - `ACCOUNT_BILLING_ADMIN`
    - `ACCOUNT_MANAGER`
    - `CAMPAIGN_MANAGER`
    - `CREATIVE_MANAGER`
    - `VIEWER` (read-only, even with `rw_ads` scope)

For more information on Ad Account roles and permissions:

- [Ad Account User Role Definitions](../integrations/ads/account-structure/account-access-controls#ad-account-user-role-definitions)
- [Create and Manage Ad Account Users](../integrations/ads/account-structure/create-and-manage-account-users)

## Supported Methods

Update Ad Segment | Find Ad Segments by Ad Account | Get Ad Segment

## Schema

| Field Name | Type | Description |
| --- | --- | --- |
| account | optional SponsoredAccountUrn | URN identifying the advertising account associated with the segment. This field is immutable. |
| approximateMemberCount | optional long | Approximate number of members in the segment. Please note that because of member privacy protection mechanisms we have in place, this metric is approximate. (Read only) |
| created | AuditStamp | An auditStamp object containing actor and time corresponding to the creation of this resource. (Read only) |
| lastModified | AuditStamp | An auditStamp object containing actor and time corresponding to the last modification of this resource. If no modification has happened since creation, lastModified should be the same as created. (Read only) |
| description | optional string | The detailed description of the ad segment. |
| id | long | The ad segment's ID. (Read only) |
| name | string | The display name of the ad segment. |
| status | AdSegmentStatus | Status on readiness of use |
| type | AdSegmentType | Type of the ad segment. |

Note

The audience size of an ad campaign could be very different from the field approximateMemberCount of the segment due to other targeting facets applied. To get audience size of an ad campaign, please use audienceCounts API instead.

![DMP Segment State Transition](../../media/dmp-segment-state-transition.png)

### AdSegmentStatus

| Enum | Description |
| --- | --- |
| BUILDING | A status representing that this segment is being built by the Audience pipeline and not ready to be used yet. |
| CREATION\_PENDING | The segment is being created. |
| UPDATING | A status representing that a segment is being updated and is being built by the backend again to pick up the updates. |
| READY | A status representing that all information about this segment is ready and that campaigns using this segment can start to serve. |
| FAILED | A status representing that some failure happened during the backend processing of this segment. For DMPSegments, failure specifics can be found in the 'failure' field under DMPDestinationSegmentInfo. |
| ARCHIVED | A status representing that the segment hasn't been used in any active campaign for more than 30 days. The segment can still be used in a campaign before it gets expired in 90 days. |
| EXPIRED | A status representing that a segment audience has been purged from our system due to data retention policy. Segments that haven't been used in any campaign for 90 days will become expired. |

### AdSegmentType

| Enum | Description |
| --- | --- |
| BULK | A segment defined by advertiser by uploading a file containing companies or members to be targeted. This type of segment can be used in 'audience matching' target facet in ad campaign |
| RETARGETING | A 'retargeting' segment is used to target the visitors to all or part of an advertiser's website. This type of segment is populated based on the rules defined in an adPageSet. It can be used in the 'dynamic' targeting facet of an ad campaign. |
| MARKET\_AUTOMATION | Marketing automation segments are created and managed by selected third party vendors. |
| BUSINESS\_OBJECTIVE\_BASED\_AUDIENCE | The segment originates from business objective based audiences - a generated segment whose audience is likely to convert on the advertiser's business objective. |

## Get Ad Segment

Fetch an existing ad segment by its ID.

### Parameters

| Field Name | Type | Description |
| --- | --- | --- |
| id | long | The ad segment's ID |

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adSegments/{id}
```

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/adSegments/{id}\
--header 'X-Restli-Protocol-Version: 2.0.0'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

#### Sample Response

```json
{
   "created": {
       "actor": "urn:li:unknown:0",
       "time": 1678259032000
   },
   "name": "Bulk AdSegment created by self service, and go through state transitions",
   "description": "description for AdSegment Bulk",
   "versionTag": "108105253952",
   "lastModified": {
       "actor": "urn:li:unknown:0",
       "time": 1678259032000
   },
   "id": 16182906,
   "type": "RETARGETING",
   "account": "urn:li:sponsoredAccount:509090297",
   "status": "READY"
}
```

## Update Ad Segment

Partial update fields such as name on the existing ad segment by its ID.

### Parameters

| Field Name | Type | Description |
| --- | --- | --- |
| id | long | The ad segment's ID |
| name | string | The display name of the ad segment. |
| status | AdSegmentStatus, default="ACTIVE" | Status of the segment. |

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adSegments/{id}
```

```json
{
   "patch": {
       "$set": {
           "name": "Retargeting AdSegment",
           "status": "ARCHIVED"
       }
   }
}
```

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/adSegments/{id} \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'\
-H 'X-Restli-Method: PARTIAL_UPDATE'\
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Content-Type: application/json'\
--data '{
   "patch": {
       "$set": {
           "name": "Retargeting AdSegment",
           "status": "ARCHIVED"
       }
   }
}'
```

---

#### Sample Response

A successful response returns a `204 No Content` HTTP status.

## Find Ad Segments by Ad Account

Query ad segments by advertiser account:

### Parameters

| Field Name | Type | Description |
| --- | --- | --- |
| accounts | SponsoredAccountUrn[] | Filter result by 'accounts' field of the object |
| statuses | optional AdSegmentStatusArrayRecord | Filter result by 'status' field of the object |
| types | optional AdSegmentTypeArrayRecord | filter result by 'type' field of the object |

#### Sample Request

# [http](#tab/http)
```http
https://api.linkedin.com/rest/adSegments?q=accounts&accounts=List(urn%3Ali%3AsponsoredAccount%3A{{sponsoredaccount_id}})&start=0&count=5
```

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/adSegments?q=accounts&start=0&count=5&accounts=List(urn%253Ali%253AsponsoredAccount%253A509090297)&types=(value:List(BULK))&statuses=(value:List(EXPIRED))'\
-H 'X-Restli-Protocol-Version: 2.0.0'\
-H 'Linkedin-Version: {version number in the format YYYYMM}'\
-H 'Authorization: Bearer {INSERT_TOKEN}' 
```

---

#### Sample Response

```json
{
   "elements": [
       {
           "approximateMemberCount": 230000,
           "created": {
               "actor": "urn:li:unknown:0",
               "time": 1651129031000
           },
           "name": "DMP Segment 1",
           "versionTag": "81433811311",
           "id": 11422166,
           "lastModified": {
               "actor": "urn:li:unknown:0",
               "time": 1654271097000
           },
           "type": "MARKET_AUTOMATION",
           "account": "urn:li:sponsoredAccount:509090297",
           "status": "ARCHIVED"
       },
       {
           "approximateMemberCount": 0,
           "created": {
               "actor": "urn:li:unknown:0",
               "time": 1651486505000
           },
           "name": "DMP segment for CSV uploads",
           "versionTag": "78913777069",
           "id": 11462646,
           "lastModified": {
               "actor": "urn:li:unknown:0",
               "time": 1651972148000
           },
           "type": "BULK",
           "account": "urn:li:sponsoredAccount:509090297",
           "status": "READY"
       },
       {
           "approximateMemberCount": 0,
           "created": {
               "actor": "urn:li:unknown:0",
               "time": 1657199237000
           },
           "name": "Bulk AdSegment created by self service, and go through state transitions",
           "description": "description for AdSegment Bulk",
           "versionTag": "84646462865",
           "id": 12554466,
           "lastModified": {
               "actor": "urn:li:unknown:0",
               "time": 1657238293000
           },
           "type": "RETARGETING",
           "account": "urn:li:sponsoredAccount:509090297",
           "status": "READY"
       }
   ]
}
```