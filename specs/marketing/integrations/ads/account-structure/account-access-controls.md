# Account Access Controls - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

The LinkedIn Campaign Management APIs enable business account administrators to assign roles and functions to specific users. This gives admins the flexibility to grant access to campaign and creative data, as well as other associated campaign collateral.

## Permissions

You need the following scope permissions along with **one** of the listed Ad Account roles:

Scope permissions:

- `rw_ads` (Read/Write).
- `r_ads` (Read-Only).

Ad Account Roles:

- `ACCOUNT_BILLING_ADMIN`
- `ACCOUNT_MANAGER`
- `CAMPAIGN_MANAGER`
- `CREATIVE_MANAGER`
- `VIEWER` (Read-Only, even with rw\_ads scope).

For more information on the Ad Account roles and permissions:

- Refer to the Ad Account User Role Definitions.
- See also: [Create and Manage Ad Account Users](create-and-manage-account-users).

## Ad Account User Role Definitions

The following table describes in detail what each role provides:

| Control Name | Description |
| --- | --- |
| VIEWER | View campaign data and reports for the account. No ability to create or edit campaigns or ads. |
| CREATIVE\_MANAGER | View campaign data and reports for the account. Ability to create and edit ads. |
| CAMPAIGN\_MANAGER | View campaign data and reports for the account. Ability to create and edit campaigns and ads. |
| ACCOUNT\_MANAGER | View campaign data and reports for the account. Ability to create and edit campaigns and ads. Edit account data and manage user access for the account. |
| ACCOUNT\_BILLING\_ADMIN | View campaign data and reports for the account. Ability to create and edit campaigns and ads. Edit account data and manage user access for the account. Can also access billing data and is billed for this account. Note: There should be exactly one user with this role in an account. |

## Grant User Access

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

Each user account can be described by the `AccountUser` object. For more details please refer to [Create and Manage Account Users](create-and-manage-account-users).

This object consists of the following field types:

| Field | Type | Description |
| --- | --- | --- |
| account | URN | The Ad Account URN to which access is being granted. |
| user | URN | The user URN that you intend to grant access to. |
| role | AccountUserRole | The access type that's granted to the user. Valid values include: - VIEWER<br>- CREATIVE\_MANAGER<br>- CAMPAIGN\_MANAGER<br>- ACCOUNT\_MANAGER<br>- ACCOUNT\_BILLING\_ADMIN |

Note that a URN type is expected for both user and account. These URNs map to the person IDs and account IDs returned by other APIs. However, when managing users for an Ad account, you must format the subject and object as URNs using the IDs of persons and/or Ad accounts. For example, the account ID 777999 would be formatted as urn:li:sponsoredAccount:777999. Similarly, the person ID 12345 is formatted as urn:li:person:12345. Person ID can be retrieved by sending a `GET /me` request for the authenticated member from your developer application.

Setting up new account users, as well as editing existing account users, can be accomplished via a `PUT` call to the Ad Account Users API. In either case, the account user resource to be created/edited can be identified by a key composed of a combination of both the user and account.

### Sample Request

In the example below, a member is granted read-only access to the Ad account. The body of the `PUT` request is an `adAccountUser` object with `VIEWER` for the role field.

# [http](#tab/http)
```http
PUT https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:123456789,user=urn:li:person:qZXYVUTSR)
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:123456789,user=urn:li:person:qZXYVUTSR)' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
--data '{
    "account": "urn:li:sponsoredAccount:12345",
    "role": "VIEWER",
    "user": "urn:li:person:56789"
}'
```

---

### Sample Response

```json
{
    "account": "urn:li:sponsoredAccount:12345...",
    "role": "VIEWER",
    "user": "urn:li:person:56789..."
}
```

## Remove User Access

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

Use the `DELETE` method to remove an `AdAccountUser` resource.

### Sample Request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:12345,user=urn:li:person:56789)
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:12345,user=urn:li:person:56789)' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
```

---

## Fetch Existing Ad Account Users

When making a `GET` call to fetch existing users on an account, the authenticated user can only view themselves unless they're an account manager.

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers?accounts=urn:li:sponsoredAccount:123456789&q=accounts
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers?accounts=urn:li:sponsoredAccount:123456789&q=accounts' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
```

---

### Sample Response

```json
{
    "paging": {
        "start": 0,
        "count": 2147483647,
        "links": [],
        "total": 1
    },
    "elements": [
        {
            "role": "ACCOUNT_BILLING_ADMIN",
            "changeAuditStamps": {
                "created": {
                    "time": 1619111821000
                },
                "lastModified": {
                    "time": 1619111821000
                }
            },
            "user": "urn:li:person:userId",
            "account": "urn:li:sponsoredAccount:123456789"
        }
    ]
}
```

## Fetch a Specific User

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:123456789,user=urn:li:person:eEM1Em1em)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccountUsers/(account=urn:li:sponsoredAccount:123456789,user=urn:li:person:eEM1Em1em)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
```

---

### Sample Response

```json
{
    "role": "CAMPAIGN_MANAGER",
    "changeAuditStamps": {
    ...
    "user": "urn:li:person:eEM1Em1em",
    "account": "urn:li:sponsoredAccount:123456789"
}
```

## Verify Access to Create a Video Ad

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/v72c09s/user-access)

Use this endpoint to verify if the user has permission to create a Video Ad Dark post. You need `rw_ads` permission to use this resource.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationalEntityCreateShareAuthorizations/owner=urn:li:company:5590506&loggedInMember=urn:li:person:LBSWch4wcA&agent=urn:li:sponsoredAccount:517753843
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationalEntityCreateShareAuthorizations/owner=urn:li:company:5590506&loggedInMember=urn:li:person:LBSWch4wcA&agent=urn:li:sponsoredAccount:517753843' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' 
```

---

Get a response similar to one of the following with status code of 200.

### Denied Response Sample

```json
{
    "status": {
        "com.linkedin.sharingauth.Denied": {}
    }
}
```

### Approved Response Sample

```json
{
    "status": {
        "com.linkedin.sharingauth.Approved": {}
    }
}
```