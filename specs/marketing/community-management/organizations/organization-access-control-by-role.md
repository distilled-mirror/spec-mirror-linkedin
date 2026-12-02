# Organization Access Control by Role - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

A role defines the privileges that a member has within the organization. You must be an authenticated member with role type `ADMINISTRATOR` for an organization to use many of the Organization APIs.

## Organization Access Control

Search for access control information by member or organizational entity URNs.

```http
host: api.linkedin.com
basePath: /rest
scheme: https
endpoint: /organizationAcls
methods: PUT, roleAssignee FINDER, organization FINDER
```

FINDER requests must include a header for Restli Protocol 2.0.0:

```http
X-Restli-Protocol-Version: 2.0.0
```

## Permissions

| Permission | Description |
| --- | --- |
| rw\_organization\_admin | Manage organizations pages and retrieve reporting data.Restricted to organizations in which the authenticated member has the role type `ADMINISTRATOR` |
| r\_organization\_admin | Retrieve your organization's pages and their reporting data (including follower, visitor, and content analytics). |

## Organization Roles

| Role Type | Description |
| --- | --- |
| `ADMINISTRATOR` | Access to administer an organizational entity.An administrator can post updates, edit the organization's page, add other admins, view analytics, and view notifications. |
| `DIRECT_SPONSORED_CONTENT_POSTER` | Access to read and create direct sponsored content (DSC) for an organizational entity. |
| `RECRUITING_POSTER` | Access to post to an organizational entity. |
| `LEAD_CAPTURE_ADMINISTRATOR` | Access to view and manage landing pages for the company, create new landing pages, and edit existing ones. |
| `LEAD_GEN_FORMS_MANAGER` | Access to retrieve leads that belong to a specific account which is associated with a company page. |
| `ANALYST` | Access to view an organization's private administrative data that relates to its social presence on LinkedIn, access limited to analytics tab to monitor the Page’s performance to help drive goals. Can edit the competitors of a page. |
| `CURATOR` | Access to broadcast content to employees of the organization, view Content Suggestions, create recommended content, and view and export Page analytics. Can edit the competitors of a page. |
| `CONTENT_ADMINISTRATOR` | Access to create and manage Page content, including updates, pinned posts, boosting updates, events, jobs etc. |

## Role State

| Role State | Description |
| --- | --- |
| `APPROVED` | Role is approved. |
| `REJECTED` | Role was requested, but then rejected. |
| `REQUESTED` | Role is requested. |
| `REVOKED` | Role was previously approved, but then revoked. |

### Find a Member's Organization Access Control Information

Tip

All requests must include a header for Restli Protocol 2.0.0 as`X-Restli-Protocol-Version: 2.0.0`

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAcls?q=roleAssignee
Header: X-Restli-Protocol-Version: 2.0.0
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAcls?q=roleAssignee' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'
```

---

#### Parameters

| Field | Description | Format | Required |
| --- | --- | --- | --- |
| role | Limit results to specific roles, such as ADMINISTRATOR or DIRECT\_SPONSORED\_CONTENT\_POSTER | string | No |
| state | Limit results to specific role states, such as APPROVED or REQUESTED. | string | No |

#### Sample Response

```json
{
    "elements": [
        {
            "role": "DIRECT_SPONSORED_CONTENT_POSTER",
            "organization": "urn:li:organization:1234123",
            "roleAssignee": "urn:li:person:abCdEf",
            "state": "REQUESTED"
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

### Find Organization Administrators

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAcls?q=organization&organization={encoded organization URN}&role=ADMINISTRATOR&state=APPROVED
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAcls?q=organization&organization={encoded organization URN}&role=ADMINISTRATOR&state=APPROVED' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'

```

---

A successful response returns a 200 OK HTTP status code.

#### Sample Response

```json
{
    "elements": [
        {
            "role": "ADMINISTRATOR",
            "organization": "urn:li:organization:2414183",
            "roleAssignee": "urn:li:person:abCdEf",
            "state": "APPROVED"
        }
    ],
    "paging": {
        "count": 10,
        "start": 0,
        "links": []
    }
}
```

Note

Fetch the next set of results using the pagination as shown in the following sample:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAcls?q=roleAssignee&role=ADMINISTRATOR&state=APPROVED&count=10&start=0
```

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/organizationAcls?q=roleAssignee&role=ADMINISTRATOR&state=APPROVED&count=10&start=0' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'
```

---

```json
   {
       "paging": {
           "start": 0,
           "count": 10,
           "links": [
               {
                   "type": "application/json",
                   "rel": "next",
                   "href": "/rest/organizationAcls?count=10&q=roleAssignee&role=ADMINISTRATOR&start=10&state=APPROVED"
               }
           ]
       },
       "elements": [       {
         "state": "APPROVED",
         "role": "ADMINISTRATOR",
         "roleAssignee": "urn:li:person:A839rocZ",
         "organizationTarget": "urn:li:organization:2414183"
       },
       {
         "state": "APPROVED",
         "role": "ADMINISTRATOR",
         "roleAssignee": "urn:li:person:pwo82E2v",
         "organizationTarget": "urn:li:organization:2414183"
       },
       {
         "state": "APPROVED",
         "role": "ADMINISTRATOR",
         "roleAssignee": "urn:li:person:vQpe2J8",
         "organizationTarget": "urn:li:organization:2414183"
       },
       {
         "state": "APPROVED",
         "role": "ADMINISTRATOR",
         "roleAssignee": "urn:li:person:J2foLx4",
         "organizationTarget": "urn:li:organization:2414183"
       }
     ]
   }
```

### Find Organization Access Control

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAcls?q=organization&organization={encoded organization URN}
X-Restli-Protocol-Version: 2.0.0

```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAcls?q=organization&organization={encoded organization URN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json'
```

---

#### Sample Response

```json
{
 "paging": {
 "count": 10,
 "start": 0
 },
 "elements": [
 {
 "state": "APPROVED",
 "role": "ADMINISTRATOR",
 "roleAssignee": "urn:li:person:A839rocZ",
 "organizationTarget": "urn:li:organization:2414183"
 },
 {
 "state": "APPROVED",
 "role": "ADMINISTRATOR",
 "roleAssignee": "urn:li:person:pwo82E2v",
 "organizationTarget": "urn:li:organization:2414183"
 },
 {
 "state": "APPROVED",
 "role": "ADMINISTRATOR",
 "roleAssignee": "urn:li:person:vQpe2J8",
 "organizationTarget": "urn:li:organization:2414183"
 },
 {
 "state": "APPROVED",
 "role": "ADMINISTRATOR",
 "roleAssignee": "urn:li:person:J2foLx4",
 "organizationTarget": "urn:li:organization:2414183"
 }
 ]
}
```

#### Parameters

| Field | Description | Format | Required |
| --- | --- | --- | --- |
| role | Limit results to specific roles, such as ADMINISTRATOR or DIRECT\_SPONSORED\_CONTENT\_POSTER | string | No |
| state | Limit results to specific role states, such as APPROVED or REQUESTED. | string | No |

## Request Direct Sponsored Content Poster Role

Request `DIRECT_SPONSORED_CONTENT_POSTER` role to an organization

Note

The `PUT` API works only when the user is requesting the `DIRECT_SPONSORED_CONTENT_POSTER` role to an organization for themselves and not on behalf of others.

#### Sample Request

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/organizationAcls/(organization:{encoded organization URN},role:DIRECT_SPONSORED_CONTENT_POSTER,roleAssignee:{person URN})
Header: X-Restli-Protocol-Version: 2.0.0
```

```json
{
 "state": "REQUESTED",
 "role": "DIRECT_SPONSORED_CONTENT_POSTER",
 "roleAssignee": "urn:li:person:abCdEf",
 "organization": "urn:li:organization:2414183"
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/organizationAcls/(organization:{encoded organization URN},role:DIRECT_SPONSORED_CONTENT_POSTER,roleAssignee:{person URN})' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--data '{
 "state": "REQUESTED",
 "role": "DIRECT_SPONSORED_CONTENT_POSTER",
 "roleAssignee": "urn:li:person:abCdEf",
 "organization": "urn:li:organization:2414183"
}'
```

---

#### Request Body Fields

| Field | Description | Format | Required |
| --- | --- | --- | --- |
| role | The role to add. Only the value DIRECT\_SPONSORED\_CONTENT\_POSTER is supported. | string | Yes |
| state | The role state to add. Only the value REQUESTED is supported. | string | Yes |
| roleAssignee | The person URN of the member being added. Must be in the format urn:li:person{id}. | string | Yes |
| organization | The organizational entity for which access control information is being added.Must either be in the format urn:li:organization:{id} or urn:li:organizationBrand:{id} | string | Yes |

A successful response returns a 204 OK status code.

### Retrieve Organization Details

You can retrieve an organization's information by using [Organization Lookup API](organization-lookup-api#retrieve-organizations).

## API Error Details

A failed response returns one of the following status codes:

| HTTP STATUS CODE | ERROR DESCRIPTION |
| --- | --- |
| 401 | Malformed requests. Typically, the Access Control fields are invalid. |
| 403 | A viewer is not present, or the user is not authorized to modify the Access Control. |
| 404 | The Access Control doesn't exist. |