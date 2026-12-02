# Website Visitors Retargeting - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The LinkedIn Ads platform offers advertisers the ability to retarget visitors of their website with ad content on LinkedIn. By adding the LinkedIn Insight Tag to their website, advertisers can match website visitors to members on LinkedIn to enable further engagement. Advertisers can also use website retargeting with LinkedIn professional demographic segments for more refined targeting.

A retargeting segment is a private user segment that's populated using tracking data sent from an advertiser’s website. A segment must have a minimum audience count of 300 before it can be used in a campaign. Unless this requirement is met, campaigns using the segment won't start serving right away.

For more information on campaign targeting options, see [Ads Targeting](../integrations/ads/advertising-targeting/ads-targeting), and for information on using retargeting in Campaign Manager, see [Website Retargeting](https://business.linkedin.com/content/dam/me/business/en-us/marketing-solutions/a/targeting/matched-audiences/pdfs/GSG-WebsiteRetargeting.pdf).

The use of this API is restricted to those developers approved by LinkedIn and subject to applicable data restrictions in their agreements.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts data. |
| rw\_dmp\_segments | Access an authenticated member's DMP Segments. Can manage and read audience DMP segments. |

### Conversion Tracking

The advertiser you're working with must have deployed a working and live **Insight Tag** on their website. For more information, see [Conversion Tracking](../integrations/ads-reporting/conversion-tracking).

### Segment State Transition

Website retargeting segments follow the same [state transitions as DMP segments](matched-audiences#dmp-segment-state-transition) however, they'll never be expired.

#### Steps

1. Create Ad Page Set
2. Create Ad Segment
3. Update Ad Segment Source
4. Apply Targeting to Campaign

## Create Ad Page Set

Create an ad page set using the [`adPageSets`](../../shared/references/v2/ads/adpagesets?context=linkedin/marketing/context) API. A page set is a set of pages on the advertiser's website that are configured to be tracked. Every page set is owned by a Sponsored Account (advertiser). LinkedIn members who visit a page in a page set can be added to a retargeting segment.

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/adPageSets
```

```json
{
    "account": "urn:li:sponsoredAccount:$accountId",
    "matchRules": [
        {
            "matchType": "EXACT",
            "matchValue": "foo.com"
        }
    ],
    "name": "TestPageSet"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/adPageSets' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
--data '{
    "account": "urn:li:sponsoredAccount:$accountId",
    "matchRules": [
        {
            "matchType": "EXACT",
            "matchValue": "foo.com"
        }
    ],
    "name": "TestPageSet"
}'
```

---

A successful response returns a `201 Created` HTTP status code and the page set ID in the `x-restli-id` response header.

## Create Ad Segment

Create an empty ad segment for the page set using the [`adSegments`](adsegments) API. You add entities to be retargeted, such as members or companies, to the segment after this step.

A successful response returns a `201 Created` HTTP status code and the ad segment ID in the `x-restli-id` response header.

## Update Ad Segment Source

Create an association between the new page set and the new segment using the [`adSegmentSources`](../../shared/references/v2/ads/adsegmentsources?context=linkedin/marketing/context) API. The API stores associations between an ad page set URN, a segment URN, and a sponsored account URN. This association determines which segment a user should be associated with based on existing page set criteria.

# [http](#tab/http)
```https
PUT https://api.linkedin.com/rest/adSegmentSources/source=urn:li:adPageSet:{id}&segment=urn:li:adSegment:{id}
```

```json
{
    "account": "urn:li:sponsoredAccount:511910281",
    "segment": "urn:li:adSegment:10001",
    "source": "urn:li:adPageSet:10001"
}
```

# [curl](#tab/curl)
```curl
curl -X PUT 'https://api.linkedin.com/rest/adSegmentSources/source=urn:li:adPageSet:{id}&segment=urn:li:adSegment:{id}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
--data '{
    "account": "urn:li:sponsoredAccount:511910281",
    "segment": "urn:li:adSegment:10001",
    "source": "urn:li:adPageSet:10001"
}'
```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id` response header.

## Apply Targeting to Campaign

Add the segment to a campaign using the [`adCampaigns`](../integrations/ads/account-structure/create-and-manage-campaigns) API. The segment ID can be used with other targeting criteria to run a campaign. The campaign is created, but not served until the segment is in `READY` status and has a minimum audience count of 300.

Targeting facets must have `locations` and `interfaceLocales` defined.

# [http](#tab/http)
```https
POST https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaign ID}
```

```json
{
 "patch": {
  "$set": {
   "targetingCriteria": {
    "include": {
     "and": [
      {
       "or": {
        "urn:li:adTargetingFacet:dynamicSegments": [
         "urn:li:adSegment:208133"
        ]
       }
      },
      {
       "or": {
        "urn:li:adTargetingFacet:locations": [
         "urn:li:geo:103644278"
        ]
       }
      },
      {
       "or": {
        "urn:li:adTargetingFacet:interfaceLocales": [
         "urn:li:locale:en_US"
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
curl -X POST 'https://api.linkedin.com/rest/adAccounts/{adAccountId}/adCampaigns/{campaign ID}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
--data '{
 "patch":{
  "$set":{
   "targetingCriteria":{
    "include":{
     "and":[
      {
       "or":{
        "urn:li:adTargetingFacet:dynamicSegments":[
         "urn:li:adSegment:208133"
        ]
       }
      },
      {
       "or":{
        "urn:li:adTargetingFacet:locations":[
         "urn:li:geo:103644278"
        ]
       }
      },
      {
       "or":{
        "urn:li:adTargetingFacet:interfaceLocales":[
         "urn:li:locale:en_US"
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

For more information, see [Ads Targeting](../integrations/ads/advertising-targeting/ads-targeting).

### Delete a Segment Source

Remove an existing association between an ad page set and a segment.

# [http](#tab/http)
```https
DELETE https://api.linkedin.com/rest/adSegmentSources/source=urn:li:adPageSet:{id}&segment=urn:li:adSegment:{id}
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/adSegmentSources/source=urn:li:adPageSet:{id}&segment=urn:li:adSegment:{id}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---