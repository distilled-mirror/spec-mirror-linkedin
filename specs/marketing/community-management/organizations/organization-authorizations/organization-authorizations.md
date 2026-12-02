# Organization Authorizations - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Organization Authorizations allow you to access an organization's administrative data and API on its behalf.

Note

All API request examples in this document must include a header for Restli Protocol 2.0.0 as `X-Restli-Protocol-Version: 2.0.0`All URNs must be URL Encoded:A colon should be translated to "%3A", so `urn:li:organization:12345` is encoded to `urn%3Ali%3Aorganization%3A12345`.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_organization\_admin | Manage organizations pages and retrieve reporting data. |

## OrganizationAuthorizationAction

| AuthorizationAction | Description |
| --- | --- |
| OrganizationRoleAuthorizationAction | What type of action a user wants to take on an organization's role holders, such as adding or removing an administrator. Valid enums include:<br>- ADMINISTRATOR\_READ<br>- ADMINISTRATOR\_WRITE<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER\_READ<br>- DIRECT\_SPONSORED\_CONTENT\_POSTER\_WRITE<br>- PIPELINE\_BUILDER\_READ<br>- PIPELINE\_BUILDER\_WRITE<br>- PENDING\_ADMIN\_READ<br>- PENDING\_ADMIN\_WRITE<br>- PENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_READ<br>- PENDING\_DIRECT\_SPONSORED\_CONTENT\_POSTER\_WRITE |
| OrganizationContentAuthorizationAction | What type of action a user wants to take on an organization's content such as editing or reading. Valid enums include:<br>- ORGANIC\_SHARE\_VIEW\_AS\_AUTHOR<br>- ORGANIC\_SHARE\_CREATE<br>- ORGANIC\_SHARE\_EDIT<br>- ORGANIC\_SHARE\_DELETE<br>- DARK\_SHARE\_CREATE<br>- DARK\_SHARE\_EDIT<br>- DARK\_SHARE\_DELETE<br>- DARK\_SHARE\_VIEW\_AS\_AUTHOR |
| OrganizationProfileAuthorizationAction | What type of action a user wants to take on an organization's profile such as creating a showcase or editing the profile. Valid enums include:<br>- ADMINISTRATION\_PAGE\_VIEW |
| OrganizationActivityAuthorizationAction | What type of action a user wants to take on an organization's activity monitoring page such as editing or reading. Valid enums include:<br>- ORGANIZATION\_ACTIVITY\_READ |
| OrganizationAnalyticsAuthorizationAction | What type of action a user wants to take on an organization's analytics page. Valid enums include:<br>- VISITOR\_ANALYTICS\_READ<br>- FOLLOWER\_ANALYTICS\_READ<br>- UPDATE\_ANALYTICS\_READ |
| OrganizationApplicationAuthorizationAction | What type of action a user wants to take on an organization's third party applications such as associating their application to a LinkedIn organization. Valid enums include:<br>- APPLICATION\_ASSOCIATE |

## Fetch Organization Authorization Information

The `/organizationAuthorizations` endpoint supports GET, BATCH\_GET, and BATCH\_FINDER authorizationActionsAndImpersonator&lt;!----and authorizationActionsAndOrganization BatchFinder--&gt;.

Caution

The request must include a header for Restli Protocol 2.0.0 as `X-Restli-Protocol-Version: 2.0.0`

### Get Organization Authorization Information

Use the personUrn, organizationUrn, and OrganizationAuthorizationAction to lookup Organization Authorization information on behalf of authenticated members. API calls with insufficient permissions receive a 403 Forbidden response.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAuthorizations/(impersonator:{PERSON_URN},organization:{ORGANIZATION_URN},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATOR_READ)))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAuthorizations/(impersonator:{PERSON_URN},organization:{ORGANIZATION_URN},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATOR_READ)))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'
```

---

#### Sample Response

```json
{
    "impersonator": "urn:li:person:12345678",
    "action": {
        "OrganizationRoleAuthorizationActionType": {
            "actionType": "ADMINISTRATOR_READ"
        }
    },
    "organization": "urn:li:organization:11111111",
    "status": {
        "com.linkedin.organization.Approved": {}
    }
}
```

### Batch Get Organization Authorization Information

Fetch a list of Organizations Authorizations for authenticated members. API calls with insufficient permissions receive a 403 Forbidden response.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAuthorizations?ids=List((impersonator:{PERSON_URN},organization:{ORGANIZATION_URN},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATOR_READ))),(impersonator:{PERSON_URN2},organization:{ORGANIZATION_URN2},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATION_PAGE_VIEW))))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAuthorizations?ids=List((impersonator:{PERSON_URN},organization:{ORGANIZATION_URN},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATOR_READ))),(impersonator:{PERSON_URN2},organization:{ORGANIZATION_URN2},action:(organizationRoleAuthorizationAction:(actionType:ADMINISTRATION_PAGE_VIEW))))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'
```

---

#### Sample Response

```json
{
    "statuses": {},
    "results": {
      "(action:(OrganizationRoleAuthorizationActionType:(actionType:ADMINISTRATOR_READ)),impersonator:urn%3Ali%3Aperson%3A12345678,organization:urn%3Ali%3Aorganization%3A11111111)": {
            "impersonator": "urn:li:person:12345678",
            "action": {
                "OrganizationRoleAuthorizationActionType": {
                    "actionType": "ADMINISTRATOR_READ"
                }
            },
            "organization": "urn:li:organization:11111111",
            "status": {
                "com.linkedin.organization.Approved": {}
            }
        },
        "(action:(OrganizationRoleAuthorizationActionType:(actionType:ADMINISTRATION_PAGE_VIEW)),impersonator:urn%3Ali%3Aperson%3A12345679,organization:urn%3Ali%3Aorganization%3A11111112)": {
            "impersonator": "urn:li:person:12345679",
            "action": {
                "OrganizationRoleAuthorizationActionType": {
                    "actionType": "ADMINISTRATION_PAGE_VIEW"
                }
            },
            "organization": "urn:li:organization:11111112",
            "status": {
                "com.linkedin.organization.Denied": {
                    "reasons": [
                        "ORGANIZATION_INACTIVE",
                        "MEMBER_HAS_INSUFFICIENT_PERMISSIONS_IN_ACCESS_CONTROL"
                    ]
                }
            }
        }
    },
    "errors": {}
}
```

### Batch Find Organization Authorization Information by authorizationAction and Authenticated Member

Look up Organization Authorizations using AuthorizationAction and authenticated member. The impersonator that's fetched Organization Authorizations against is always set to the authenticated member. Please refer to the batch finder usage instructions in [LinkedIn API Methods](../../../../shared/api-guide/concepts/methods).

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationAuthorizations?bq=authorizationActionsAndImpersonator&authorizationActions=List((authorizationAction:(organizationAnalyticsAuthorizationAction:(actionType:VISITOR_ANALYTICS_READ))),(authorizationAction:(organizationAnalyticsAuthorizationAction:(actionType:FOLLOWER_ANALYTICS_READ))))
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationAuthorizations?bq=authorizationActionsAndImpersonator&authorizationActions=List((authorizationAction:(organizationAnalyticsAuthorizationAction:(actionType:VISITOR_ANALYTICS_READ))),(authorizationAction:(organizationAnalyticsAuthorizationAction:(actionType:FOLLOWER_ANALYTICS_READ))))' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "elements": [
                {
                    "impersonator": "urn:li:person:12345678",
                    "action": {
                        "OrganizationAnalyticsAuthorizationAction": {
                            "actionType": "VISITOR_ANALYTICS_READ"
                        }
                    },
                    "organization": "urn:li:organization:11111111",
                    "status": {
                        "com.linkedin.organization.Approved": {}
                    }
                },
                {
                    "impersonator": "urn:li:person:12345678",
                    "action": {
                        "OrganizationAnalyticsAuthorizationAction": {
                            "actionType": "VISITOR_ANALYTICS_READ"
                        }
                    },
                    "organization": "urn:li:organization:11111112",
                    "status": {
                        "com.linkedin.organization.Approved": {}
                    }
                }
            ],
            "paging": {
                "count": 10,
                "start": 0,
                "links": []
            }
        },
        {
            "elements": [
                {
                    "impersonator": "urn:li:person:123345678",
                    "action": {
                        "OrganizationAnalyticsAuthorizationAction": {
                            "actionType": "FOLLOWER_ANALYTICS_READ"
                        }
                    },
                    "organization": "urn:li:organization:11111111",
                    "status": {
                        "com.linkedin.organization.Approved": {}
                    }
                },
                {
                    "impersonator": "urn:li:person:12345678",
                    "action": {
                        "OrganizationAnalyticsAuthorizationAction": {
                            "actionType": "FOLLOWER_ANALYTICS_READ"
                        }
                    },
                    "organization": "urn:li:organization:11111112",
                    "status": {
                        "com.linkedin.organization.Approved": {}
                    }
                }
            ],
            "paging": {
                "count": 10,
                "start": 0,
                "links": []
            }
        }
    ]
}
```