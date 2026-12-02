# DMP Segment Companies - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/overview)

DMP Segment Companies is a sub-resource of DMP segments that lets you add companies to a DMP Segment.

This API is restricted to approved LinkedIn developers and is subject to applicable data restrictions in their agreements.

Note

After you create a DMP segment, wait **5 seconds** for it to become available before adding companies.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_dmp\_segments | Access an authenticated member's DMP Segments with the ability to read and manage audience DMP segments. |

Managing audiences is restricted to ad accounts where the authenticated member has a role other than `VIEWER`.

## Schema

| Field Name | Data Type | Description | examples |
| --- | --- | --- | --- |
| action | string | The action to take on this entity. | ADD or REMOVE |
| companyName | string (optional) | A string representing the company's name. | Microsoft |
| companyWebsiteDomain | URL (optional) | A string representing the company's website domain in URL format. e.g. | `www.microsoft.com` |
| companyEmailDomain | URL (optional) | The company email domain string in URL format (sometimes different from the website domain). | linkedin.com |
| organizationUrn | URN (optional) | The LinkedIn company page URN of this particular company. | urn:li:organizationUrn:123 |
| companyPageUrl | URL (optional) | The LinkedIn company page URL of this particular company with a maximum length of 100 characters. | linkedin.com/company/microsoft |
| stockSymbol | String (optional) | The stock symbol of this particular company with a maximum length of 5 letters. | MSFT |
| industries | List[String] (optional) | Maximum three industry names of this particular company each with a maximum length of 50 letters. | ["technology", "software"] |
| city | String (optional) | The city of this particular company with a maximum length of 50 letters. | San Francisco |
| state | String (optional) | The state or province of this particular company with a maximum length of 50 letters. | California or CA |
| country | String (optional) | ISO standardized two letter country code e.g. US | US |
| postalCode | String (optional) | The postal code of this particular company with a maximum length of 20 letters. | 94103 |

### Input data requirements

Input data must provide at least one of the following fields: 

- companyName
- organizationUrn
- companyWebsiteDomain or companyEmailDomain
- companyPageUrl

## Add or Remove a Company

Add or remove a single company from a DMP Segment.

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/zgcukue/streaming-companies-account-targeting)

### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments/10804/companies
```

```json
{
    "action": "ADD",
    "companyName": "LinkedIn",
    "companyWebsiteDomain": "linkedin.com",
    "companyPageUrl": "www.linkedin.com/company/linkedin",
    "stockSymbol": "MSFT",
    "industries": [
      "information technology",
      "software"
    ],
    "city": "Seattle",
    "state": "WA",
    "country": "US",
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments/10804/companies' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "action": "ADD",
    "companyName": "LinkedIn",
    "companyWebsiteDomain": "linkedin.com",
    "companyPageUrl": "www.linkedin.com/company/linkedin",
    "stockSymbol": "MSFT",
    "industries": [
      "information technology",
      "software"
    ],
    "city": "Seattle",
    "state": "WA",
    "country": "US",
}'
```

---

A successful response returns a `201 Created` HTTP status code.

Note

A `201 Created` HTTP status code is returned if you add the same ID again or remove an already deleted ID. This is by design.

## Add or Remove Multiple Companies

Add or remove multiple companies from a DMP Segment by passing the `X-RestLi-Method: BATCH_CREATE` header. This method is more efficient than sending individual requests to add or remove companies. Stream up to **5000** companies in a single batch request. If you see issues with your batch request responses, try to resubmit with smaller batch size.

### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments/10804/companies
```

```json
{
   "elements": [
       {
            "action": "ADD",
            "companyName": "LinkedIn"
       },
       {
            "action": "ADD",
            "companyName": "Microsoft"
       }
   ]
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments/10804/companies' \
-H 'X-RestLi-Method: BATCH_CREATE' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
   "elements": [
       {
            "action": "ADD",
            "companyName": "LinkedIn"
       },
       {
            "action": "ADD",
            "companyName": "Microsoft"
       }
   ]
}'
```

---

A `400 Bad Request` is returned if the request syntax is incorrect. For valid syntax, we return a batch response array with HTTP response status for each element, including `201` status for success and `400` status for errors. If there's an error, the `message` field will reference the `batchIndex`, specifying the exact index of the invalid element that caused the error.

```json
{
"elements":
  [ 
    {    "status”:201
    },
    {
        "status":201
    }
  ]
}
```

## Rate Limits

We have introduced a **1 minute rate limit per user** (member) for our DMP streaming APIs [Users](create-and-manage-segment-users) & [Companies](create-and-manage-segment-companies) to prevent abuse, ensure service stability, and consistent API availability. These limits are enforced in addition to your existing daily limits per user and per app, which can be found in the [Developer Portal](https://www.linkedin.com/developers/) &gt; [My Apps](https://www.linkedin.com/developers/apps) &gt; App &gt; Analytics &gt; Quotas and usage.

For the `/companies` endpoint, an application will have a **1 minute limit** of 300 requests per user. This means an application can make up to 300 requests per user within a minute.

If your application calls `/dmpSegments/users` or `/dmpSegments/companies` too frequently, you may get an HTTP 429 response, indicating that you have exceeded the rate limits.

If your application performs a high volume of automated data pushes, frequent throttling may occur. While this could impact API call throughput, it won't affect the matched audience processing SLA.