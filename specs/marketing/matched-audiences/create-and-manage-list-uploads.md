# DMP Segment List Uploads - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/6yc1z1m/audiences)

Advertisers can upload their first party data as a CSV list of companies or contacts to match with companies or members to create new audience (DMP) segments for targeting specific accounts within LinkedIn advertising campaigns.

DMP Segments act as staging entities, which can take in user information such as SHA256-hashed email addresses or company names from a third-party provider, map them to LinkedIn member profiles or company pages, and output [`adSegments`](../../shared/references/v2/ads/adsegmentsources), which can then be used with other LinkedIn ads APIs. The list may take up to 48 hours to process.

The use of this API is restricted to those developers approved by LinkedIn and subject to applicable data restrictions in their agreements.

## Permissions

| Permission | Description | Endpoints |
| --- | --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts data. | - adCampaigns<br>- dmpSegments/listUploads<br>- adSegments |
| rw\_dmp\_segments | Access an authenticated member's DMP Segments. Can manage and read audience DMP segments. | - dmpSegments<br>- dmpSegments/listUploads<br>- dmpSegments/users<br>- dmpSegments/companies<br>- adSegments |

## Steps

1. Create List File
2. Upload List File
3. Create List Upload DMP Segment
4. Attach the Uploaded List to a DMP Segment
5. Monitor Status of DMP Segment
6. Update Campaign Targeting with a Created adSegment

## Create List File

The list file must be in CSV format. It is recommended the file has UTF-8 encoding. See [Account and Contact Targeting List Templates](https://www.linkedin.com/help/lms/answer/81059) to download a sample CSV file.

### Account Lists

#### Supported Header List

| Header Name | Header Alias | Description |
| --- | --- | --- |
| companyname |  | Company name, for example, Microsoft |
| companydomain | companyemaildomain,emaildomain,domain | Company email domain with a maximum length of 100 characters, for example, `microsoft.com` |
| companywebsite | website | Company website with a maximum length of 100 characters, for example, `microsoft.com` |
| linkedincompanypageurl |  | Linkedin company page URL, for example, https://www.linkedin.com/company/microsoft |
| stocksymbol | stockticker,ticker | Stock symbol with a maximum length of 5 characters, for example, MSFT |
| city | ct | City name with a maximum length of 50 characters, for example, Seattle |
| state | st,province,pr | State/Province name with a maximum length of 50 characters for example, Washington |
| companycountry |  | ISO standardized two letter country code, for example, US |
| zipcode | zip,pincode | Zip code with a maximum length of 20 characters, for example, 941031234 |
| industry |  | Industry name with a maximum length of 50 characters, for example, Technology |
| industrytwo |  | Indutry name with a maximumm length of 50 characters, for example, Technology |
| industrythree |  | Industry name with a maximum length of 50 characters, for example, Technology |

#### Header requirements

- The header row must be included for proper parsing and it should always be the first now.
- Include header names and header aliases defined in the supported header list above.
- Provide multiple headers in a header row, and multiple headers must be comma separated.
- Duplicate headers are not allowed. Note that different header names of the same type are also considered duplicates, for example, `companywebsite` and `website` are duplicate headers because they all refer to a company website.
- A header row must contain at least one of the header names:
    - companyname
    - companydomain
    - companywebsite
    - linkedincompanypageurl

.

#### Content requirements

- Include one instance of data per row.
- If a company name does contain a comma, the whole company name must be enclosed in double quotes. For example, `test,company,name` should be converted to `"test,company,name"` in a CSV file.
- LinkedIn recommends at least 1,000 companies, with a maximum list size of 300,000.
- The file must be in CSV format.

#### Sample Data

See the following example to upload an account list. Each list must be a separate CSV file.

#### Companies

| companyname |
| --- |
| Microsoft |
| LinkedIn Corp |
| "Company,name,test" |

#### Companies and Company Domains

| companyname | companydomain |
| --- | --- |
| LinkedIn | linkedin.com |

#### Company Website, LinkedIn Company Page URL, and Stock Symbol

| companywebsite | linkedincompanypageurl | stocksymbol |
| --- | --- | --- |
| linkedin.com | www.linkedin.com/company/microsoft | MSFT |

#### Companies, Location, and Industry

| companyname | city | state | companycountry | industry |
| --- | --- | --- | --- | --- |
| LinkedIn | Mountain view | CA | US | Software |

Note

Matched company lists can't be shared with advertisers.

### Contact Lists

#### Supported Header List

| Header Name | Header Alias | Description | Data Format |
| --- | --- | --- | --- |
| email |  | Email address | SHA256 hashed |
| googleaid |  | Google Android mobile advertiser id | Plain text |
| googleuid |  | Google user id | Plain text |
| firstname | fn,first | First name with a maximum length of 35 characters, for example, Mike | Plain text |
| lastname | ln,last | Last name with a maximum length of 35 characters, for example, Smith | Plain text |
| employeecompany |  | Company name with a maximum length of 50 characters,for example, Microsoft | Plain text |
| title | jobtitle | Job title name with a maximum length of 50 characters, for example, Software Engineer | Plain text |
| country |  | ISO standardized two letter country code, for example, US | Plain text |

#### Header requirements

- Include the header row for proper parsing. The header row should always be the first now.
- Only use header names and header aliases defined in the supported header list above.
- Provide multiple headers in a header row, and multiple headers must be comma separated.
- Duplicate headers are not allowed. Note that different header names of the same type are also considered duplicates, for example, `firstname` and `fn` are duplicate headers because they all refer to a first name.
- A header row must contain at least one of the following header names:
    - Email
    - Google Aid
    - Google Uid
    - First name and Last name.

#### Content Requirements

The following content requirements must be followed:

- Include one contact per row.
- At least 10,000 rows with a maximum list size of 300,000.
- Minimum audience count of 300 must be satisfied.
- Must be in CSV format.

#### Email Hashing Guideline

Email addresses must be SHA256 hashed before you upload the list. If you use the LinkedIn Campaign Manager Tool, the UI hashes them for you. For parity in results (match rates) with the API, it's important that you follow these guidelines.

1. Convert email addresses to all lowercase.
2. Remove all whitespaces.
3. Generate SHA256 hex hash. abc@example.com should be converted to FA922CB41FF930664D4C9CED3C472CE7ECF29A0F8248B7018456E990177FFF75 (NOT case-sensitive).

#### Sample Data

See the following example to upload a contact list. Each list must be a separate CSV file.

##### Email only

| email |
| --- |
| 7e27ef2718f1aaddb03936077715a60244e380ef09e27504fcb3184a2af7b6ea |
| cb39d1f4b7f209e5bb36f71c20aa4c0d0b2ecf7b21d99d5d6cfc4b4c81898b24 |

##### Multiple IDs

| email | googleaid |
| --- | --- |
| 7e27ef2718f1aaddb03936087714a60244e380ef09e27504fcb3184a2af7b6ea | 30F8fc7b-a9ef-4,830-a636-1f0deb4f189e |
| cb39d1f4b7f209e5bb36f72c60aa4c0d0b2ecf7b21d99d5d6cfc4b4c81898b24 | d0901f0e-7d98-4,804-af54-751ff829520a |

##### People match

| firstname | lastname | country | employeecompany | title |
| --- | --- | --- | --- | --- |
| mike | smith | US | linkedin | Engineer |
| mark | wang | US | microsoft | Accountant |

## Upload List File

Following is the two-step process to upload the media:

1. Generate an upload URL. Refer to the Generate File Upload URL section for details.
2. Upload a CSV file on the generated URL. Refer to the Upload to the URL section for details.

### Generate File Upload URL

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/n28t4tt/csv-list-upload-account-contact-targeting)

To upload the CSV list file to LinkedIn, use the `generateUploadUrl` method. The files must be in CSV format and should contain either company lists or contact lists. The CSV files must be UTF-8 encoded for accurate results.

#### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments?action=generateUploadUrl
```

```json
{
    "owner": "urn:li:sponsoredAccount:506303764"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments?action=generateUploadUrl' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "owner": "urn:li:sponsoredAccount:506303764"
}'
```

---

#### Sample Response

```json
{
    "value": "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQLyKYkphCZFGAAAAZIr97lnLfOOIW0Eey2VXGwEnbZfjYQOcOf4EXepcIvFAGLecbGyRO9G9JI9Hv3CoUR9jZEmWcN3DxSmqmsI4xngPP-bq_DTwUZX3hPnTN6VU2XpV-ppnBcu8BDedFiPdauevctMKQ4qm_23zV_HENe9BwlW6nJaaPCT_pGXjwloeVqSzp60a05_V9VkD7the2y-0zg_YVdqzLOmzZEcmQGD1x8gbEigmviyi7kLeWH4S-0zR9pjbRQiDM8TZuhNymkhdxoGzbfrZm8g_Wo1UFc48naWq_vK8PyHFmQOPvF2kZLtWlSpFQCM-DgVXG8jJ0WUFFd3xNd5zPgQD-QFTP5igQlDCp4q8Y_oiFqmG3VoS-MHwNJYIEa9kkGhDJgvafotzIJ4SuQC2qGnXr_0VyvCmLUAU1834KwpLWL0JPzCOnM1_7JAUnpyxYpSYjm_Q4p-eqWUUI6LQF4B21bpxdn8YZ1jzHszZHRtx1RBhEzqp1NuaDDLPH2PTaA6SWvn4oyyb08BFe7b_WE-3X-jlqZVlT3MxYf3OfoQOw5tzjlBSgVQanJ215NMEPb6EEppnMkgD1nCiH-wG9XE7FIAgmNfInTFRGakLPMT6HtbriRUisfEG9vXrBcRFUeoVpJnE3S9UGH7rSz2ruoDTbjo-ZcajkO6vQ1behggPXFYT4skj8mSaLij5OpBftPFGUVquFVp7G1uLLqp83G7xvp94kYdlRo7S6YAS9vYhAfUmDRnjXv6VlaRXnLlery-fXdvxUq1Jf41OpxhV1MCdXI4j6hhmK__0jaaFzix0cTqNMA7skTuyuceqmiBRBKpo06sxOEM1JP_fZeZKKqa_Oy_FC2nsZrWcdKT1iFbGzFZKi8wwVztdbCs5h0YyFKVzsglPiysHjV-BI02l61iwUOsbvDJkdFYUU3wdfJ4Mg"
}
```

### Upload to the URL

Upload audience list CSV file to the generated URL returned in the `value` field of the previous step's response body.

#### Sample Request

# [http](#tab/http)
```https
POST https://www.linkedin.com/ambry/?x-li-ambry-ep=AQLyKYkphCZFGAAAAZIr97lnLfOOIW0Eey2VXGwEnbZfjYQOcOf4EXepcIvFAGLecbGyRO9G9JI9Hv3CoUR9jZEmWcN3DxSmqmsI4xngPP-bq_DTwUZX3hPnTN6VU2XpV-ppnBcu8BDedFiPdauevctMKQ4qm_23zV_HENe9BwlW6nJaaPCT_pGXjwloeVqSzp60a05_V9VkD7the2y-0zg_YVdqzLOmzZEcmQGD1x8gbEigmviyi7kLeWH4S-0zR9pjbRQiDM8TZuhNymkhdxoGzbfrZm8g_Wo1UFc48naWq_vK8PyHFmQOPvF2kZLtWlSpFQCM-DgVXG8jJ0WUFFd3xNd5zPgQD-QFTP5igQlDCp4q8Y_oiFqmG3VoS-MHwNJYIEa9kkGhDJgvafotzIJ4SuQC2qGnXr_0VyvCmLUAU1834KwpLWL0JPzCOnM1_7JAUnpyxYpSYjm_Q4p-eqWUUI6LQF4B21bpxdn8YZ1jzHszZHRtx1RBhEzqp1NuaDDLPH2PTaA6SWvn4oyyb08BFe7b_WE-3X-jlqZVlT3MxYf3OfoQOw5tzjlBSgVQanJ215NMEPb6EEppnMkgD1nCiH-wG9XE7FIAgmNfInTFRGakLPMT6HtbriRUisfEG9vXrBcRFUeoVpJnE3S9UGH7rSz2ruoDTbjo-ZcajkO6vQ1behggPXFYT4skj8mSaLij5OpBftPFGUVquFVp7G1uLLqp83G7xvp94kYdlRo7S6YAS9vYhAfUmDRnjXv6VlaRXnLlery-fXdvxUq1Jf41OpxhV1MCdXI4j6hhmK__0jaaFzix0cTqNMA7skTuyuceqmiBRBKpo06sxOEM1JP_fZeZKKqa_Oy_FC2nsZrWcdKT1iFbGzFZKi8wwVztdbCs5h0YyFKVzsglPiysHjV-BI02l61iwUOsbvDJkdFYUU3wdfJ4Mg
```

# [curl](#tab/curl)
```curl
curl -i -X POST "https://www.linkedin.com/ambry/?x-li-ambry-ep=AQLyKYkphCZFGAAAAZIr97lnLfOOIW0Eey2VXGwEnbZfjYQOcOf4EXepcIvFAGLecbGyRO9G9JI9Hv3CoUR9jZEmWcN3DxSmqmsI4xngPP-bq_DTwUZX3hPnTN6VU2XpV-ppnBcu8BDedFiPdauevctMKQ4qm_23zV_HENe9BwlW6nJaaPCT_pGXjwloeVqSzp60a05_V9VkD7the2y-0zg_YVdqzLOmzZEcmQGD1x8gbEigmviyi7kLeWH4S-0zR9pjbRQiDM8TZuhNymkhdxoGzbfrZm8g_Wo1UFc48naWq_vK8PyHFmQOPvF2kZLtWlSpFQCM-DgVXG8jJ0WUFFd3xNd5zPgQD-QFTP5igQlDCp4q8Y_oiFqmG3VoS-MHwNJYIEa9kkGhDJgvafotzIJ4SuQC2qGnXr_0VyvCmLUAU1834KwpLWL0JPzCOnM1_7JAUnpyxYpSYjm_Q4p-eqWUUI6LQF4B21bpxdn8YZ1jzHszZHRtx1RBhEzqp1NuaDDLPH2PTaA6SWvn4oyyb08BFe7b_WE-3X-jlqZVlT3MxYf3OfoQOw5tzjlBSgVQanJ215NMEPb6EEppnMkgD1nCiH-wG9XE7FIAgmNfInTFRGakLPMT6HtbriRUisfEG9vXrBcRFUeoVpJnE3S9UGH7rSz2ruoDTbjo-ZcajkO6vQ1behggPXFYT4skj8mSaLij5OpBftPFGUVquFVp7G1uLLqp83G7xvp94kYdlRo7S6YAS9vYhAfUmDRnjXv6VlaRXnLlery-fXdvxUq1Jf41OpxhV1MCdXI4j6hhmK__0jaaFzix0cTqNMA7skTuyuceqmiBRBKpo06sxOEM1JP_fZeZKKqa_Oy_FC2nsZrWcdKT1iFbGzFZKi8wwVztdbCs5h0YyFKVzsglPiysHjV-BI02l61iwUOsbvDJkdFYUU3wdfJ4Mg" \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
--data-binary @/path/to/list.csv
```

---

#### Sample Response

Since we used the `-i` option with curl, the headers will be included in the response. The response header `location` contains the `media ID` used as an input file later.

```json
HTTP/2 201
cache-control: no-cache, no-store
pragma: no-cache
location: /AAYAAwEvAAQAAQAAAAAAAAv-R5Tyj8t6SZGT6Wjwlp-3Qg.csv
[...]
content-length: 0
```

## Create List Upload DMP Segment

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/n28t4tt/csv-list-upload-account-contact-targeting)

To accept media URNs of the uploaded CSV files as input, a DMP Segment has to be created with a specific `sourcePlatform` field called `LIST_UPLOAD`.

The `type` of DMP Segment determines the type of CSV file (company list or SHA256-hashed emails) to be ingested. Use `COMPANY_LIST_UPLOAD` for any company lists and `USER_LIST_UPLOAD` for email lists.

A `LIST_UPLOAD` segment can't be used to add or remove users dynamically.

#### Schema

| Usecase | sourcePlatform | type |
| --- | --- | --- |
| Uploading account lists (Company list) | LIST\_UPLOAD | COMPANY\_LIST\_UPLOAD |
| Uploading contact lists | LIST\_UPLOAD | USER\_LIST\_UPLOAD |

#### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments
```

```json
{
    "account": "urn:li:sponsoredAccount:506303764",
    "destinations": [
        {
            "destination": "LINKEDIN"
        }
    ],
    "name": "DMP segment for CSV uploads",
    "sourcePlatform": "LIST_UPLOAD",
    "type": "COMPANY_LIST_UPLOAD"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "account": "urn:li:sponsoredAccount:506303764",
    "destinations": [
        {
            "destination": "LINKEDIN"
        }
    ],
    "name": "DMP segment for CSV uploads",
    "sourcePlatform": "LIST_UPLOAD",
    "type": "COMPANY_LIST_UPLOAD"
}'
```

---

See [create DMP segments](create-and-manage-segments#create-dmp-segment) for more information.

Note

After you create a DMP segment, you must wait 5 seconds for the segment to be available to attach lists.

## Attach List to DMP Segment

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/n28t4tt/csv-list-upload-account-contact-targeting)

Once you have created the DMP segment, associate a list upload with the segment. The body of this call should include an `inputFile` field containing the media URN returned in the previous CSV file upload response.

Note

A DMP Segment can only have one list upload attached to it.

#### Sample Request

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads
```

```json
{
    "inputFile": "urn:li:media:/AAYAAwEvAAQAAQAAAAAAAAv-R5Tyj8t6SZGT6Wjwlp-3Qg.csv"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
    "inputFile": "urn:li:media:/AAYAAwEvAAQAAQAAAAAAAAv-R5Tyj8t6SZGT6Wjwlp-3Qg.csv"
}'
```

---

A successful response returns a `201 Created` HTTP status code, the created list upload ID in the `x-restli-id` response header, and the complete path in the `Location` header.

## Monitor Status of DMP Segment

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/n28t4tt/csv-list-upload-account-contact-targeting)

It takes up to 48 hours for a DMP segment to move from PROCESSING to READY state. Use GET `/dmpSegments` to check its status. When the DMP Segment status is `READY`, the `destinationSegmentId` under `destinations` contains the target `adSegment` URN.

#### Sample Request

# [http](#tab/http)
```https
GET https://api.linkedin.com/rest/dmpSegments/22685
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/dmpSegments/22685' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "account": "urn:li:sponsoredAccount:518513895",
    "created": 1536351127000,
    "destinations": [
        {
            "audienceSize": 5900,
            "created": 1536351127000,
            "destination": "LINKEDIN",
            "destinationSegmentId": "urn:li:adSegment:164005",
            "lastModified": 1536976381000,
            "matchedCount": 5800,
            "status": "READY"
        }
    ],
    "id": 22685,
    "inputCount": 6095,
    "lastModified": 1536976381000,
    "name": "DMP segment for CSV uploads",
    "sourcePlatform": "LIST_UPLOAD",
    "type": "COMPANY_LIST_UPLOAD"
}
```

## Update Campaign Targeting with a Created adSegment

When a DMP segment is in `READY` state, the `adSegment` URN is available for targeting. The advertiser can now use the segment in addition to other targeting criteria to run their campaign.

The following request updates an existing campaign with the new ad segment.

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}
```

```json
{
 "patch":{
  "$set":{
   "targetingCriteria":{
    "include":{
     "and":[
      {
       "or":{
        "urn:li:adTargetingFacet:audienceMatchingSegments":[
         "urn:li:adSegment:30000"
        ]
       }
      },
      {
       "or":{
        "urn:li:adTargetingFacet:locations":[
         "urn:li:geo:103644278"
        ]
       }
      }
     ]
    }
   }
  }
 }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaignId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data '{
 "patch":{
  "$set":{
   "targetingCriteria":{
    "include":{
     "and":[
      {
       "or":{
        "urn:li:adTargetingFacet:audienceMatchingSegments":[
         "urn:li:adSegment:30000"
        ]
       }
      },
      {
       "or":{
        "urn:li:adTargetingFacet:locations":[
         "urn:li:geo:103644278"
        ]
       }
      }
     ]
    }
   }
  }
 }
}'
```

---

## Get DMP Segment's List Upload

Get list uploads associated with a DMP Segment. Note that only one list upload will be returned even though the response returns an array.

#### Sample Request

# [http](#tab/http)
```https
GET https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "created": 1535418156000,
            "dmpSegmentId": 55484,
            "id": 52105,
            "inputFile": "urn:li:media:<REDACTED>",
            "lastModified": 1535418156000
        }
    ],
    "paging": {
        "count": 10,
        "links": [],
        "start": 0
    }
}
```

Also get a specific list upload by ID.

#### Sample Request

# [http](#tab/http)
```https
GET https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads/{listId}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/dmpSegments/{dmpSegmentId}/listUploads/{listId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "created": 1535417362000,
    "dmpSegmentId": 55484,
    "id": 52095,
    "inputFile": "urn:li:media:<REDACTED>",
    "lastModified": 1535417362000
}
```

## Delete a List From a DMP Segment

Delete a list upload from a DMP Segment, identified by its unique ID.

# [http](#tab/http)
```https
DELETE https://api.linkedin.com/v2/dmpSegments/{dmpSegmentId}/listUploads/{listId}
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/v2/dmpSegments/{dmpSegmentId}/listUploads/{listId}' \
-H 'Authorization: Bearer {INSERT_TOKEN}'
```

---

A successful response returns a `204 No Content` HTTP status code.