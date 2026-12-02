# Ad Account Users - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

The Ad Account Users API enables advertisers to manage ad account user access. Ad account users are members who have ad account permissions in Campaign Manager. Partners can manage user roles to more precisely control access.

## Permissions

There are two conditions for successful Ad Account Users API calls:

- Scope permission accessibility for:
- `rw_ads` (read/write)
- `r_ads` (read-only)
- The Ad Account user assigning permission holding one of the following Ad Account roles:

    - `ACCOUNT_BILLING_ADMIN`
    - `ACCOUNT_MANAGER`
    - `CAMPAIGN_MANAGER`
    - `CREATIVE_MANAGER`
    - `VIEWER` (read-only, even with `rw_ads` scope)

## Ad Account User Role Definitions

The following table describes in detail what each role provides:

| Control Name | Description |
| --- | --- |
| VIEWER | View campaign data and reports for the account. No ability to create or edit campaigns or ads. |
| CREATIVE\_MANAGER | View campaign data and reports for the account. Ability to create and edit ads. |
| CAMPAIGN\_MANAGER | View campaign data and reports for the account. Ability to create and edit campaigns and ads. |
| ACCOUNT\_MANAGER | View campaign data and reports for the account. Ability to create and edit campaigns and ads. Edit account data and manage user access for the account. |
| ACCOUNT\_BILLING\_ADMIN | View campaign data and reports for the account. Ability to create and edit campaigns and ads. Edit account data and manage user access for the account. Can also access billing data and is billed for this account. |

Note

There should be **ONLY ONE USER** with the `ACCOUNT_BILLING_ADMIN` role in an account.

## Schema

| Field Name | Type | Description |
| --- | --- | --- |
| account | SponsoredAccountUrn | Associated advertiser account URN |
| createdAt | long | Timestamp corresponding to the creation of this record. Number of milliseconds since midnight, January 1, 1970 UTC. |
| lastModifiedAt | long | Timestamp corresponding to the last modification of the record. If no modification has happened since creation, `lastModifiedAt` should be the same as `createdAt`. Number of milliseconds since midnight, January 1, 1970 UTC. |
| role | AccountUserRole | Enum of user's role in this account. See the Account User Roles table above for the possible values. |
| user | PersonUrn | Associated user URN for your developer app in the format `urn:li:person:{PersonID}`. Retrieve PersonID by sending a `GET /me` request for the authenticated member from your developer application. |

## Create Ad Account User

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

```http
PUT https://api.linkedin.com/rest/adAccountUsers/(account:{sponsoredAccountURN},user:{personURN})
```

### Sample Request

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)
```

```json
{
    "account": "urn:li:sponsoredAccount:516986977",
    "role": "VIEWER",
    "user": "urn:li:person:_mVMF2Kp8p"
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
    "account": "urn:li:sponsoredAccount:516986977",
    "role": "VIEWER",
    "user": "urn:li:person:_mVMF2Kp8p"
}'
```

---

A successful response returns a `204 No Content` HTTP status code.

Note

A failure can occur if:

- The `account` and `user` URL params don't match the values in the request body.
- Either the specified `account` or `user` doesn't exist.

## Update Existing Ad Account User

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

### Sample Request

The following example updates a user's role to `CREATIVE_MANAGER`:

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)
```

```json
{
    "patch": {
        "$set": {
            "account": "urn:li:sponsoredAccount:516986977",
            "role": "CREATIVE_MANAGER",
            "user": "urn:li:person:_mVMF2Kp8p"
        }
    }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Content-Type: application/json' \
--data '{
    "patch": {
        "$set": {
            "account": "urn:li:sponsoredAccount:516986977",
            "role": "CREATIVE_MANAGER",
            "user": "urn:li:person:_mVMF2Kp8p"
        }
    }
}'
```

---

A successful response returns a `200 OK` HTTP status code.

A failure can occur when you update a member role that has no access to the specified account. In this case, use the create (`PUT`) endpoint to grant the member access to the ad account.

## Get Ad Account User

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

Fetching an ad account user requires both the `account` and `user` keys to look up an existing ad account user.

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)

```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Sample Response

```json
{
    "account": "urn:li:sponsoredAccount:516986977", 
    "changeAuditStamps": {
        "created": {
            "actor": "urn:li:unknown:0", 
            "time": 1509484800000
        }, 
        "lastModified": {
            "actor": "urn:li:unknown:0", 
            "time": 1509484800000
        }
    }, 
    "role": "CAMPAIGN_MANAGER", 
    "user": "urn:li:person:_mVMF2Kp8p", 
    "version": {
        "versionTag": "1"
    }
}
```

## Find Ad Accounts by Authenticated User

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

All ad accounts that an authenticated user has access to can be retrieved with the following Find Ad Account endpoint. The only required parameter is `q=authenticatedUser`. This returns all ad accounts associated with the member whose access token is being used in the call.

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers?q=authenticatedUser
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers?q=authenticatedUser' \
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
            "account": "urn:li:sponsoredAccount:516413367",
            "changeAuditStamps": {
                "created": {
                    "actor": "urn:li:unknown:0",
                    "time": 1500331577000
                },
                "lastModified": {
                    "actor": "urn:li:unknown:0",
                    "time": 1505328748000
                }
            },
            "role": "ACCOUNT_BILLING_ADMIN",
            "user": "urn:li:person:K1RwyVNukt",
            "version": {
                "versionTag": "89"
            }
        },
        {
            "account": "urn:li:sponsoredAccount:516880883",
            "changeAuditStamps": {
                "created": {
                    "actor": "urn:li:unknown:0",
                    "time": 1505326590000
                },
                "lastModified": {
                    "actor": "urn:li:unknown:0",
                    "time": 1505326615000
                }
            },
            "role": "ACCOUNT_BILLING_ADMIN",
            "user": "urn:li:person:K1RwyVNukt",
            "version": {
                "versionTag": "3"
            }
        }
    ],
    "paging": {
        "count": 2,
        "links": [],
        "start": 0,
        "total": 2
    }
}
```

## Find Ad Account Users by Accounts

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

The inverse of the previous endpoint is to fetch all users associated with a specific ad account. This endpoint requires the `q=accounts` parameter and supports searching users by only a single ad account. It only returns matching results of the first account ID in the `accounts` query parameter even if there are multiple account IDs in the `accounts` query parameter.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers?q=accounts&accounts={sponsoredAccountUrn}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers?q=accounts&accounts={sponsoredAccountUrn}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers?q=accounts&accounts=urn:li:sponsoredAccount:516986977
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers?q=accounts&accounts=urn:li:sponsoredAccount:516986977' \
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
            "account": "urn:li:sponsoredAccount:516986977",
            "changeAuditStamps": {
                "created": {
                    "time": 1509484815000
                },
                "lastModified": {
                    "time": 1509484815000
                }
            },
            "role": "CAMPAIGN_MANAGER",
            "user": "urn:li:person:AeioYvX34u"
        },
        {
            "account": "urn:li:sponsoredAccount:516986977",
            "changeAuditStamps": {
                "created": {
                    "time": 1505858342000
                },
                "lastModified": {
                    "time": 1509750585000
                }
            },
            "role": "ACCOUNT_BILLING_ADMIN",
            "user": "urn:li:person:K1RwyVNukt"
        }
    ],
    "paging": {
        "count": 2,
        "links": [],
        "start": 0,
        "total": 2
    }
}
```

## Delete an Ad Account User

Remove a member's access to an ad account by using the DELETE Ad Account User endpoint. Deletion requires both the `account` and `user` keys to identify the ad account user.

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

### Sample Request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:516986977,user=urn:li:person:_mVMF2Kp8p)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

## API Error Details

The following table details potential errors that may occur when working with test Ad Account Users.

| Scenario | Message | Reason | Type |
| --- | --- | --- | --- |
| Updating Ad Account User | The account ID `account` in the query parameters doesn't match the account ID `account` in the body. | ACCOUNT\_ID\_MISMATCH\_IN\_PARAM\_AND\_BODY | INVALID\_VALUE |
| Creating Ad Account User | A confirmed primary email is required but is not present for account `account`. Please set a primary email and make sure it's confirmed. | MEMBER\_HAD\_UNCONFIRMED\_EMAIL | INVALID\_VALUE |
| Updating Ad Account User | This request has multiple accounts associated with it, but batch request only supports operations on a single account. Separate the requests by account URN. | MULTIPLE\_ACCOUNTS\_UNSUPPORTED | INVALID\_VALUE |
| Updating Ad Account User | The user ID `user` in the query parameters doesn't match the user ID `user` in the body. | USER\_MISMATCH\_IN\_PARAM\_AND\_BODY | INVALID\_VALUE |