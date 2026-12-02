# Third-Party Tracking - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

LinkedIn's third-party tracking allows you to add a tag from an approved third-party tracking vendor to your LinkedIn Ad Creative to measure your ad performance. LinkedIn currently supports Google DoubleClick reporting and attribution for LinkedIn Sponsored Content, Dynamic Ads (Spotlight Ads only), and Text Ads. See examples of tracking tags and learn how to [set up and manage third-party tracking](https://www.linkedin.com/help/lms/answer/86288/setting-up-and-managing-third-party-tracking-for-ad-campaigns?lang=en) in Campaign Manager.

Note

Using both click tags and URL landing page link wrappers for a Creative results in clicks being double counted. We recommend using click tags as this most accurately captures all ad engagements, not just landing page link clicks.

## Permissions

| Permission | Description |
| --- | --- |
| rw\_ads | Manage and read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| r\_ads | Read an authenticated member's ad accounts. Restricted to ad accounts in which the authenticated member has one of the following ad account roles. <br>- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

See [Account Access Controls](../ads/account-structure/account-access-controls#ad-account-user-role-definitions) for more information on ad account roles.

### Schema

| Field Name | Type | Description |
| --- | --- | --- |
| account | Account URN | Read-only URN identifying the advertising account associated with the tag. For example, `urn:li:sponsoredAccount:502840441`. |
| entity | SponsoredCreative URN | URN identifying the entity that this third party tracking tag is created for, such as a campaign or creative. For example, `urn:li:sponsoredCreative`. |
| event | ThirdPartyTrackingEvent | The event for which the third party tracking tag should be used. Possible values are IMPRESSION, CLICK. |
| id | long | Read-only numerical identifier for the third party tracking tag; synthetic key that should be omitted during creation. |
| platform | ThirdParty Tracking Platform | The third party tracking platform for this tag. Possible value is DOUBLECLICK |
| trackingUrl | URL | The third-party tracking URL. |

### Get Third-Party Tracking Tag

Use `thirdPartyTrackingTags` to retrieve a previously created third-party tracking tag.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/thirdPartyTrackingTags/19664
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/thirdPartyTrackingTags/19664' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 

```

---

#### Sample Response

```json
{
    "account": "urn:li:sponsoredAccount:502840441",
    "changeTimeStamps": {
      "created": 1536692090000,
      "lastModified": 1536692090000
    },
    "entity": "urn:li:sponsoredCreative:70572434",
    "event": "IMPRESSION",
    "id": 15084,
    "platform": "DOUBLECLICK",
    "trackingUrl": "https://serverside.doubleclick.net/ddm/trackimp/N8480.281152LINKEDINUS/B20690748.213458830;dc_trk_aid=512607074;dc_trk_cid=107409144;ord=[timestamp];dc_lat=;dc_rdid=;tag_for_child_directed_treatment=?"
}
```

### Create Third-Party Tracking Tag

Third-party tracking tags can be created through the API. First, you'll need to get the tag URL from your third-party tracking vendor.

Note

Impression and click tracker tags are accepted; monitoring or blocking tags are not accepted.

#### Sample Request

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/thirdPartyTrackingTags
```

```json
{
    "entity": "urn:li:sponsoredCreative:114862845",
    "event": "IMPRESSION",
    "platform": "DOUBLECLICK",
    "trackingUrl": "https://serverside.doubleclick.net/ddm/trackimp/N8480.281152LINKEDINUS/B20690748.213458830;dc_trk_aid=512607074;dc_trk_cid=107409144;ord=[timestamp];dc_lat=;dc_rdid=;tag_for_child_directed_treatment=?"
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/thirdPartyTrackingTags' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
--data '{
    "entity": "urn:li:sponsoredCreative:114862845",
    "event": "IMPRESSION",
    "platform": "DOUBLECLICK",
    "trackingUrl": "https://serverside.doubleclick.net/ddm/trackimp/N8480.281152LINKEDINUS/B20690748.213458830;dc_trk_aid=512607074;dc_trk_cid=107409144;ord=[timestamp];dc_lat=;dc_rdid=;tag_for_child_directed_treatment=?"
}'
```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id` response header.

A failed response returns a `400 Bad Request` status code. To avoid failures, make sure you verify the following:

- Platform and event values are enums and should be provided as defined in the schema.
- Ensure your tag includes `https`.

### Delete Third-Party Tracking Tag

#### Sample Request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/thirdPartyTrackingTags/19664
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/thirdPartyTrackingTags/19664' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 

```

---

The thirdPartyTrackingTag is deleted and a `204 No Content` is returned.

### Creative Finder

Third-party tracking tags can be retrieved through the ad creative they're associated with. The following request takes in an ad creative URN in the creative parameter to search for third-party tracking tags linked to that ad creative.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/thirdPartyTrackingTags?creative={Sponsored-Creative-Urn}&q=creative&sortOrder=DESCENDING&totals=true
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/thirdPartyTrackingTags?creative={Sponsored-Creative-Urn}&q=creative&sortOrder=DESCENDING&totals=true' \
-H 'Authorization: Bearer {INSERT_TOKEN}'\
-H 'Linkedin-Version: {version number in the format YYYYMM}' \ 
-H 'X-Restli-Protocol-Version: 2.0.0' 
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "account": "urn:li:sponsoredAccount:502840441",
            "changeTimeStamps": {
              "created": 1536692090000,
              "lastModified": 1536692090000
            },
            "entity": "urn:li:sponsoredCreative:70572434",
            "event": "IMPRESSION",
            "id": 15084,
            "platform": "DOUBLECLICK",
            "trackingUrl": "https://serverside.doubleclick.net/ddm/trackimp/N8480.281152LINKEDINUS/B20690748.213458830;dc_trk_aid=512607074;dc_trk_cid=107409144;ord=[timestamp];dc_lat=;dc_rdid=;tag_for_child_directed_treatment=?"
        },
        {
            "account": "urn:li:sponsoredAccount:502840441",
            "changeTimeStamps": {
              "created": 1536691506000,
              "lastModified": 1536691506000
            },
            "entity": "urn:li:sponsoredCreative:70572434",
            "event": "IMPRESSION",
            "id": 15074,
            "platform": "DOUBLECLICK",
            "trackingUrl": "https://serverside.doubleclick.net/ddm/trackimp/N8480.281152LINKEDINUS/B20690748.213458830;dc_trk_aid=512607074;dc_trk_cid=107409144;ord=[timestamp];dc_lat=;dc_rdid=;tag_for_child_directed_treatment=?"
        }
    ],
    "paging": {
        "count": 10,
        "links": [],
        "start": 0,
        "total": 0
    }
}
```