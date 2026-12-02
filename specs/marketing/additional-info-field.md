# LMS API Additional Info Fields - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Additional Info Fields are the replacement for [API Decoration](../shared/api-guide/concepts/decoration). These fields provide additional information for a field that's present in a schema. For example, the `referenceInfo` field in [Accounts](integrations/ads/account-structure/create-and-manage-accounts#schema) provides information about the reference field. The field needs to be explicitly specified in projections for it to be returned in the response. For example, to get `referenceInfo` field in [Accounts](integrations/ads/account-structure/create-and-manage-accounts#schema), you must specify the reference info in the request projection.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adAccounts/{adAccountID}?fields=id,name,reference,referenceInfo
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adAccounts/{adAccountID}?fields=id,name,reference,referenceInfo' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```JSON
{
    "reference": "urn:li:person:xdfs902",
    "name": "Account Name",
    "id": 1234,
    "referenceInfo": {
        "person": {
            "vanityName": "john.doe",
            "id": "xdfs902"
        }
    }
}
```

## API Decoration Deprecation

[API Decoration](../shared/api-guide/concepts/decoration) is a mechanism in LinkedIn's APIs to fetch data belonging to a [URN](../shared/api-guide/concepts/urns) object without having to make an extra call to that object's API. We have decided to deprecate API Decoration as we have found the syntax to not be user friendly. We're instead going to enhance the API schemas with the fields that are commonly queried in decoration requests.

Important

Refer to [this video](https://youtu.be/RI3nqQfwXnc?feature=shared) to understand how to handle the deprecation of API decoration.

We're going to roll out these changes a few APIs at a time every month. Refer to [recent changes](integrations/recent-changes) page to know which APIs will have the new enhanced schemas. These changes are going to be versioned, the old way of API Decoration will be available in the older versions. The newer versions won't support API decorations and will have enhanced schemas.