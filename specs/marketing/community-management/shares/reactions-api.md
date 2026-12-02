# Reactions API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Reactions API replaces the likes functionality provided by the existing `socialActions` endpoint. The new service provides access to "reactions" which are an expansion of likes.

The service currently provides the following methods:

- Get a Reaction
- Batch Get a Collection of Reactions
- Get Reactions on Shares
- Create a Reaction on a Share
- Create a Reaction on a Comment
- Delete a Reaction

For fetching social actions on a share, please visit [Social Metadata API](social-metadata-api). For creating and retrieving a comment, please visit [Comments API](comments-api).

### Permissions

| Permission | Description |
| --- | --- |
| w\_organization\_social\_feed | Post, comment, and react on posts on behalf of an organization. Restricted to organizations in which the authenticated member has one of the following company page roles: <br>- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER<br>- RECRUITING\_POSTER |
| r\_organization\_social\_feed | Retrieve organizations' posts, comments, and reactions. Restricted to organizations in which the authenticated member has one of the following company page roles. <br>- ADMINISTRATOR<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER |
| w\_member\_social\_feed | Post, comment, and react to posts on behalf of an authenticated member. |
| r\_member\_social\_feed | **Restricted** Retrieve posts, reactions, and likes on behalf of an authenticated member. This permission is granted to select developers only. |

For more information about company page roles, refer to [Organization Access Control by role](../organizations/organization-access-control-by-role).

## Reactions

#### Schema

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| reactionType | Enum String | The type of reaction. Possible values are: - **LIKE**: "Like" in the UI<br>- **PRAISE**: "Celebrate" in the UI<br>- **MAYBE**: `DEPRECATED`. Used to be "Curious" in the UI<br>- **EMPATHY**: "Love" in the UI<br>- **INTEREST**: "Insightful" in the UI<br>- **APPRECIATION**: "Support" in the UI<br>- **ENTERTAINMENT**: "Funny" in the UI | Yes |
| root | URN | Thread of this social action. For comments on a share, the root of both nested and top level comments would be the share URN. | Yes |
| created | [AuditStamp](../../../shared/references/v2/object-types?context=linkedin/marketing/context#auditstamp) | An AuditStamp corresponding to the creation of this resource. | Not settable |
| lastModified | [AuditStamp](../../../shared/references/v2/object-types?context=linkedin/marketing/context#auditstamp) | An AuditStamp corresponding to the last modification of this resource. | Not settable |
| deleted | [AuditStamp](../../../shared/references/v2/object-types?context=linkedin/marketing/context#auditstamp) | An AuditStamp corresponding to the deletion of this resource. | Not settable |

Note

The `MAYBE` reactionType (curious in the UI) is deprecated starting from version `202307`. Using `MAYBE` reactionType on `CREATE` and `UPDATE` would return 400.

## Get a Reaction

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/reactions/(actor:{encoded personUrn|encoded organizationUrn},entity:{encoded shareUrn|encoded ugcPostUrn|encoded commentUrn})
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/reactions/(actor:urn%3Ali%3Aorganization%3A123456,entity:urn%3Ali%3Acomment%3A%28activity%3A7019389037459226624%2C7021942390034694144%29)' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "id": "urn:li:reaction:(urn:li:person:rboDhL7Xsf,urn:li:activity:7067167295080394752)",
    "lastModified": {
        "actor": "urn:li:person:rboDhL7Xsf",
        "time": 1686183251857
    },
    "reactionType": "LIKE",
    "created": {
        "actor": "urn:li:person:rboDhL7Xsf",
        "time": 1686183251857
    },
    "root": "urn:li:activity:7067167295080394752"
}
```

## Batch Get a Collection of Reactions

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/reactions?ids=List((actor:{encoded personUrn|encoded organizationUrn},entity:{encoded shareUrn|encoded ugcPostUrn|encoded commentUrn}),(actor:{encoded personUrn|encoded organizationUrn},entity:{encoded shareUrn|encoded ugcPostUrn|encoded commentUrn}))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/reactions?ids=List((actor:urn%3Ali%3Aorganization%3A123456,entity:urn%3Ali%3Acomment%3A%28activity%3A7017259249298792448%2C7017259297759780864%29),(actor:urn%3Ali%3Aperson%3AaVesTeT,entity:urn%3Ali%3Ashare%3A7019389037023006721))' \
--header 'Authorization: Bearer {INSERT_TOKEN}' \
--header 'Linkedin-Version: {version number in the format YYYYMM}' \
--header 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "statuses": {
        "(actor:urn%3Ali%3Aperson%3ArboDhL7Xsf,entity:urn%3Ali%3Aactivity%3A7067167295080394752)": 200
    },
    "results": {
        "(actor:urn%3Ali%3Aperson%3ArboDhL7Xsf,entity:urn%3Ali%3Aactivity%3A7067167295080394752)": {
            "id": "urn:li:reaction:(urn:li:person:rboDhL7Xsf,urn:li:activity:7067167295080394752)",
            "lastModified": {
                "actor": "urn:li:person:rboDhL7Xsf",
                "time": 1686183251857
            },
            "reactionType": "LIKE",
            "created": {
                "actor": "urn:li:person:rboDhL7Xsf",
                "time": 1686183251857
            },
            "root": "urn:li:activity:7067167295080394752"
        }
    },
    "errors": {}
}
```

## Get Reactions on a Share

#### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| sort | String | `(value:CHRONOLOGICAL)`- Sort by created date ascending.`(value:REVERSE_CHRONOLOGICAL)` - Sort by created date descending.`(value:RELEVANCE)` - Sort by relevance to the viewer. By default, it's set to `(value:REVERSE_CHRONOLOGICAL)`. |

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/reactions/(entity:{entityUrn})?q=entity&sort=(value:REVERSE_CHRONOLOGICAL)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/reactions/(entity:{entityUrn})?q=entity&sort=(value:REVERSE_CHRONOLOGICAL)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "id": "urn:li:reaction:(urn:li:person:rboDhL7Xsf,urn:li:activity:7067167295080394752)",
            "lastModified": {
                "actor": "urn:li:person:rboDhL7Xsf",
                "time": 1686257332832
            },
            "reactionType": "LIKE",
            "created": {
                "actor": "urn:li:person:rboDhL7Xsf",
                "time": 1686257332832
            },
            "root": "urn:li:activity:7067167295080394752"
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "total": 1,
        "links": []
    }
}
```

## Create a Reaction on a Share

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/reactions?actor={encoded organizationUrn|encoded personUrn}
```

```json
{
    "root": "{unencoded activityURN for a share|unencoded shareURN|unencoded ugcPostURN}",
    "reactionType": "{REACTION_TYPE}"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/reactions?actor=urn%3Ali%3Aorganization%3A12345' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--header 'X-Restli-Protocol-Version: 2.0.0'
--data '{
    "root": "urn:li:activity:6666",
    "reactionType": "{REACTION_TYPE}"
}'
```

---

#### Sample Response

```json
{
    "id": "urn:li:reaction:(urn:li:person:A8xe03Qt10,urn:li:activity:6666)",
    "reactionType": "LIKE",
    "created": {
        "actor": "urn:li:person:A8xe03Qt10",
        "time": 1555543895726
    },
    "root": "urn:li:activity:6666",
    "lastModified": {
        "actor": "urn:li:person:A8xe03Qt10",
        "time": 1555543895726
    }
}
```

A successful response returns a 201 Created.

## Create a Reaction on a Comment

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/reactions?actor={encoded organizationUrn|encoded personUrn}
```

```json
{
    "root": "urn:li:comment:(urn:li:activity:6666,120381273128)",
    "reactionType": "{REACTION_TYPE}"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/reactions?actor=urn%3Ali%3Aperson%3AaeXtErs' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0'
--data '{
    "root": "urn:li:activity:6666",
    "reactionType": "{REACTION_TYPE}"
}'
```

---

#### Sample Response

```json
{
    "id": "urn:li:reaction:(urn:li:person:A8xe03Qt10,urn:li:comment:(urn:li:activity:6666,120381273128)",
    "reactionType": "LIKE",
    "created": {
        "actor": "urn:li:person:A8xe03Qt10",
        "time": 1555543895730
    },
    "root": "urn:li:comment:(urn:li:activity:6666,120381273128)",
    "lastModified": {
        "actor": "urn:li:person:A8xe03Qt10",
        "time": 1555543895730
    }
}
```

A successful response returns a 201 Created.

## Delete a Reaction

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/reactions/(actor:{encoded personUrn|encoded organizationUrn},entity:{encoded shareUrn|encoded ugcPostUrn|encoded commentUrn})
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/reactions/(actor:urn%3Ali%3Aperson%3AaeXtErs,entity:urn%3Ali%3Ashare%3A7021942390034694144)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

A successful response returns a 204 No Content status code.