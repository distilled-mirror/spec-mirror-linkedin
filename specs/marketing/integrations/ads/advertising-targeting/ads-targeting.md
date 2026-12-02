# Ad Targeting - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

LinkedIn's Ad Targeting API enables advertisers to better control which audiences see their ads. These controls include a variety of member professional demographics in the LinkedIn platform. Targeting is set at the campaign level, and applies to all creatives associated with that campaign.

The two core concepts for targeting are facets and entities.

Facets are high-level categories of the types of targeting available to you. Facets contain multiple entities which are the specific professional demographic values within that facet.

For example, Industries is a facet. Specific industries such as Computer Software, Biotechnology, and Telecommunications are entities within the Industries facet.

### Permissions

Any application approved for the LinkedIn Marketing API Program can make these API calls using any 3-legged access token. No additional permissions need to be requested during the OAuth flow.

### Targeting Discrimination Notice

Applications utilizing LinkedIn's targeting capabilities are required to display a notice in their user interface notifying advertisers that they can't use LinkedIn to discriminate against members based on personal characteristics. The notice should include the following text:

LinkedIn tools may not be used to discriminate based on personal characteristics like gender, age, race, or ethnicity. [Learn more](https://www.linkedin.com/help/lms/answer/86856).

To learn more about targeting in general on LinkedIn, see [Targeting Options](https://www.linkedin.com/help/linkedin/answer/a424655/targeting-options-and-best-practices-for-linkedin-advertisements?lang=en)and [Best Practices for LinkedIn Advertisements](https://www.linkedin.cn/help/lms/answer/a417950?trk=hc-articlePage-peopleAlsoViewed).

## Ad Targeting Facets

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

Facets are high-level categories of the types of targeting available to you. Use facets to narrow down your intended audience. Refer to [Targeting Criteria Facet URNs](../../../../shared/references/v2/ads/targeting-criteria-facet-urns) for the list of available facets and their URNs.

The `adTargetingFacets` API returns available targeting facets.

#### Sample Request

To add new fields or enums to an existing schema:

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingFacets
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingFacets' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

The response returns facets available to you for targeting. Each targeting type contains the name of the facet, the type, and Finder methods to get more information on the type and values.

To learn more, see the [Ad Targeting Facets API](../../../../shared/references/v2/ads/adtargetingfacets?context=linkedin/marketing/context).

::: moniker range="li-lms-2026-01 li-lms-2026-02"

```json

{ 
   "elements":[ 
      {
         "facetName":"genders",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET"
          ],
         "entityTypes":[ 
            "GENDER"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:genders"
       },
      {
         "facetName":"industries",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD",
            "SIMILAR_ENTITIES"
          ],
         "entityTypes":[ 
            "INDUSTRY"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:industries"
       },
      ... some facets omitted ...
      {
         "facetName":"memberBehaviors",
         "availableEntityFinders":[
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[
            "MEMBER_BEHAVIOR"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:memberBehaviors"
       },
      { 
         "facetName":"growthRate",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[ 
            "FIRMOGRAPHIC"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:growthRate"
       },
      { 
         "facetName":"companyCategory",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[ 
            "FIRMOGRAPHIC"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:companyCategory"
       }
    ]
}
```

::: moniker-end

::: moniker range="li-lms-2026-03 li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

```json
{ 
   "elements":[ 
      {
         "facetName":"genders",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET"
          ],
         "entityTypes":[ 
            "GENDER"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:genders"
       },
      {
         "facetName":"industries",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD",
            "SIMILAR_ENTITIES"
          ],
         "entityTypes":[ 
            "INDUSTRY"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:industries"
       },
      ... some facets omitted ...
      {
         "facetName":"memberBehaviors",
         "availableEntityFinders":[
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[
            "MEMBER_BEHAVIOR"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:memberBehaviors"
       },
      {
         "facetName":"buyerGroups",
         "availableEntityFinders":[
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[
            "BUYER_GROUP"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:buyerGroups"
       },
      { 
         "facetName":"growthRate",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[ 
            "FIRMOGRAPHIC"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:growthRate"
       },
      { 
         "facetName":"companyCategory",
         "availableEntityFinders":[ 
            "AD_TARGETING_FACET",
            "TYPEAHEAD"
          ],
         "entityTypes":[ 
            "FIRMOGRAPHIC"
          ],
         "adTargetingFacetUrn":"urn:li:adTargetingFacet:companyCategory"
       }
    ]
}
```

::: moniker-end

## Ad Targeting Entities

Once you've identified the facet type(s) you'd like to target, you can fetch their entity values.

Use the `adTargetingEntities` API to fetch available options for each facet type. To learn more, see [Ad Targeting Entities](../../../../shared/references/v2/ads/adtargetingentities?context=linkedin/marketing/context).

### Find Entities by Facet

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

This method returns targeting entities contained within a given targeting facet. For example, passing in the industries targeting facet will return names and URNs for all the industry targeting entities.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet={encoded adTargetingFacet URN}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet={encoded adTargetingFacet URN}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Parameters

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| q | Yes | String | This field should always be `adTargetingFacet` for this method. |
| facet | Yes | adTargetingFacet URN | Targeting facet that results should be returned for. |
| locale.language | No | String | A lowercase two-letter language code as defined by [ISO-639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Defaults to "en" if no value is provided. |
| locale.country | No | String | An uppercase two-letter country code as defined by [ISO-3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). Defaults to "US" if no value is provided. |
| queryVersion | No | String | This field should always be `QUERY_USES_VALUES`. |

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3Aseniorities&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3Aseniorities&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "urn": "urn:li:seniority:1",
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Unpaid"
        },
        {
            "urn": "urn:li:seniority:10",
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Owner"
        },
        {
            "urn": "urn:li:seniority:2",
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Training"
        },
        {
            "urn": "urn:li:seniority:3",
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Entry"
        },
        {
            "urn": "urn:li:seniority:4",
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Senior"
        },
    ..
    ]
}
```

#### Ad Targeting Entities for Member Behaviors

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet=urn%3Ali%3AadTargetingFacet%3AmemberBehaviors&queryVersion=QUERY_USES_URNS&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet=urn%3Ali%3AadTargetingFacet%3AmemberBehaviors&queryVersion=QUERY_USES_URNS&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
       {
            "urn": "urn:li:memberBehavior:2",
            "facetUrn": "urn:li:adTargetingFacet:memberBehaviors",
            "name": "Mobile Users"
        },
        {
            "urn": "urn:li:memberBehavior:3",
            "facetUrn": "urn:li:adTargetingFacet:memberBehaviors",
            "name": "iPhone Users",
        },
        ... Some entities omitted ...
        {
            "urn": "urn:li:memberBehavior:13",
            "facetUrn": "urn:li:adTargetingFacet:memberBehaviors",
            "name": "Open to Education",
        },
        {
            "urn": "urn:li:memberBehavior:14",
            "facetUrn": "urn:li:adTargetingFacet:memberBehaviors",
            "name": "Frequent Contributor",
        }
    ],
    "paging": {
        "count": 2147483647,
        "start": 0,
        "links": []
    }
}
```

::: moniker range="li-lms-2026-03 li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

### Ad Targeting Entities for Buyer Groups

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet=urn%3Ali%3AadTargetingFacet%3AbuyerGroups&queryVersion=QUERY_USES_URNS&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=adTargetingFacet&facet=urn%3Ali%3AadTargetingFacet%3AbuyerGroups&queryVersion=QUERY_USES_URNS&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "urn": "urn:li:standardizedProductCategory:1031",
            "facetUrn": "urn:li:adTargetingFacet:buyerGroups",
            "isTargetable": true,
            "name": "Customer Support Software",
            "description": "Software used to assist customers with the use of products and services."
        },
        {
            "urn": "urn:li:standardizedProductCategory:1127",
            "facetUrn": "urn:li:adTargetingFacet:buyerGroups",
            "isTargetable": true,
            "name": "Cybersecurity Software",
            "description": "Software used to protect computer systems and networks from damage, attack, or unauthorized use."
        },
        ... Some entities omitted ...
        {
            "urn": "urn:li:standardizedProductCategory:1396",
            "facetUrn": "urn:li:adTargetingFacet:buyerGroups",
            "isTargetable": true,
            "name": "Human Resources Software",
            "description": "Software used to recruit, hire, train, track performance, and manage compensation for workers in an organization. Can include ensuring compliance with legal requirements, organizational design, creating a talent brand, and policies and training for different workplace situations."
        },
        {
            "urn": "urn:li:standardizedProductCategory:1397",
            "facetUrn": "urn:li:adTargetingFacet:buyerGroups",
            "isTargetable": true,
            "name": "Marketing Software",
            "description": "Software used to identify and anticipate the wants and needs of buyers, increase awareness and positive reputation of an organization and its products, and target buyers who may be interested in the organization products."
        }
    ],
    "paging": {
        "count": 2147483647,
        "start": 0,
        "total": 56,
        "links": []
    }
}
```

::: moniker-end

### Ad Targeting Entities for Company Growth Rate and Category

LinkedIn now enables advertisers to include company growth rate and company category to target LinkedIn members by.

#### Sample Request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?facet=urn%3Ali%3AadTargetingFacet%3AcompanyCategory&q=adTargetingFacet&queryVersion=QUERY_USES_URNS&totals=false
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?facet=urn%3Ali%3AadTargetingFacet%3AcompanyCategory&q=adTargetingFacet&queryVersion=QUERY_USES_URNS&totals=false' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
  {
    "elements": [
        {
            "urn": "urn:li:organizationRankingList:1",
            "facetUrn": "urn:li:adTargetingFacet:companyCategory",
            "name": "Fortune Global 500",
        },
     // ... Some entities omitted ...
        {
             "urn": "urn:li:organizationRankingList:3",
            "facetUrn": "urn:li:adTargetingFacet:companyCategory",
            "name": "Forbes World's Most Innovative Companies",
        }
    ],
    "paging": {
        "count": 2147483647,
        "start": 0,
        "links": []
    }
```

### Find Entities by Similar Entities

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

This method returns targeting entities that are similar to a given targeting entity. For example, passing in the employers targeting facet and an organization URN for a university would return name and URNs of similar employers. In this case, the similar employers would be other universities.

The number of entities per facet is capped to 100 for nearly all facets. The exceptions are employers, employersPast, employersAll, geos, and profileGeos which are capped to 200. To target a larger audience, see [Audiences](../../../matched-audiences/matched-audiences).

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=similarEntities&facet={facetURN}&entities=List({encoded URN1},{encoded URN2})
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=similarEntities&facet={encoded facetURN}&entities=List({encoded URN1},{encoded URN2})' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Parameters

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| q | Yes | String | This field should always be `similarEntities` for this method. |
| facet | Yes | adTargetingFacet URN | Targeting facet that results should be returned for. |
| entities | Yes | Array of URNs | URNs of the entities that will be use to retrieve similar entities for. |
| entityType | No | String | Enum to restrict results to only contain data that matches type requested. Possible values: <br>- AGE<br>- COMPANY<br>- COMPANY\_SIZE<br>- DEGREE<br>- FIELD\_OF\_STUDY<br>- FUNCTION<br>- GENDER<br>- GROUP<br>- INDUSTRY<br>- LOCALE<br>- SCHOOL<br>- SENIORITY<br>- SKILL<br>- TITLE<br>- YEARS\_OF\_EXPERIENCE |
| locale.language | No | String | A lowercase two-letter language code as defined by [ISO-639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Defaults to "en" if no value is provided. |
| locale.country | No | String | An uppercase two-letter country code as defined by [ISO-3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). Defaults to "US" if no value is provided. |
| queryVersion | No | String | This field should always be `QUERY_USES_URNS`. |

#### Sample Request

This example shows how to discover similar employers by passing in an organization URN.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=similarEntities&facet=urn%3Ali%3AadTargetingFacet%3Aemployers&queryVersion=QUERY_USES_URNS&entities=List(urn%3Ali%3Aorganization%3A1003)&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=similarEntities&facet=urn%3Ali%3AadTargetingFacet%3Aemployers&queryVersion=QUERY_USES_URNS&entities=List(urn%3Ali%3Aorganization%3A1003)&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "urn": "urn:li:organization:163361",
            "facetUrn": "urn:li:adTargetingFacet:employers",
            "name": "DataMirror"
        },
        {
            "urn": "urn:li:organization:1666",
            "facetUrn": "urn:li:adTargetingFacet:employers",
            "name": "Intuit"
        },
        {
            "urn": "urn:li:organization:10715",
            "facetUrn": "urn:li:adTargetingFacet:employers",
            "name": "Lexmark Enterprise Software"
        },
        {
            "urn": "urn:li:organization:21867",
            "facetUrn": "urn:li:adTargetingFacet:employers",
            "name": "eClinicalWorks"
        }
    ],
    "paging": {
        "total": 48,
        "count": 2147483647,
        "start": 0,
        "links": []
    }
}
```

### Find Entities by Typeahead

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

This method allows search of targeting entities within a given targeting facet.

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&facet={encoded adTargetingFacet URN}&query={Search Query}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&facet={encoded adTargetingFacet URN}&query={Search Query}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Parameters

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| q | Yes | String | This field should always be `TYPEAHEAD` for this method. |
| facet | Yes | adTargetingFacet URN | Targeting facet that results should be returned for. |
| query | Yes | String | String of partial text to be used for matching with. |
| entityType | No | String | Enum to restrict results to only contain data that matches type requested. Possible values: <br>- AGE<br>- COMPANY<br>- COMPANY\_SIZE<br>- DEGREE<br>- FIELD\_OF\_STUDY<br>- FUNCTION<br>- GENDER<br>- GROUP<br>- INDUSTRY<br>- INTEREST<br>- LOCALE<br>- SCHOOL<br>- SENIORITY<br>- SKILL<br>- TITLE<br>- YEARS\_OF\_EXPERIENCE<br>- MEMBER\_BEHAVIOR |
| locale.language | No | String | A lowercase two-letter language code as defined by [ISO-639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Defaults to "en" if no value is provided. |
| locale.country | No | String | An uppercase two-letter country code as defined by [ISO-3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). Defaults to "US" if no value is provided. |
| queryVersion | No | String | This field should always be `QUERY_USES_URNS`. |
| useCase | No | String | Enum to indicate whether filtering targeting entities for a specific use case is needed. Possible values: <br>- CONNECTED\_TELEVISION\_ONLY\_CAMPAIGN<br><br>`Note`: Applicable only from API versions 202503 and later. |

#### Sample Request: GET Fields of Study Entities for 'Economics'

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&entityType=FIELD_OF_STUDY&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3AfieldsOfStudy&query=econ&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&entityType=FIELD_OF_STUDY&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3AfieldsOfStudy&query=econ&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "urn": "urn:li:fieldOfStudy:100990",
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "Economics"
        },
        {
            "urn": "urn:li:fieldOfStudy:101438",
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "Business/Managerial Economics"
        },
        {
            "urn": "urn:li:fieldOfStudy:100994",
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "International Economics"
        },
        {
            "urn": "urn:li:fieldOfStudy:100993",
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "Development Economics and International Development"
        },
        {
            "urn": "urn:li:fieldOfStudy:100991",
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "Applied Economics"
        },
    ..
    ]
}
```

#### Sample Request: GET Locations Entities for Location 'Africa'

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3Alocations&query=afric&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=typeahead&queryVersion=QUERY_USES_URNS&facet=urn%3Ali%3AadTargetingFacet%3Alocations&query=afric&locale=(language:en,country:US)' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
       {
            "urn": "urn:li:geo:103537801",
            "facetUrn": "urn:li:adTargetingFacet:locations",
            "name": "Africa"
        },
        {
        
            "urn": "urn:li:geo:104035573",
            "facetUrn": "urn:li:adTargetingFacet:locations",
            "name": "South Africa"
        },
    ]
    
}
```

### Find Entities by URNs

[![Try in Postman](../../../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/folder/u3xn48e/ads-targeting)

Get the metadata and value information for a collection of URNs.

Note

All requests are represented in protocol 2.0.0 and require the following header: X-Restli-Protocol-Version: 2.0.0

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=urns&urns={URN}
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=urns&urns={URN}' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Parameters

| Field Name | Required | Type | Description |
| --- | --- | --- | --- |
| q | Yes | String | This field should always be `urns` for this method. |
| urns | Yes | Array of URNs | List of URNs requesting metadata for. |
| locale.language | No | String | A lowercase two-letter language code as defined by [ISO-639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Defaults to "en" if no value is provided. |
| locale.country | No | String | An uppercase two-letter country code as defined by [ISO-3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). Defaults to "US" if no value is provided. |
| queryVersion | No | String | This field should always be `QUERY_USES_URNS`. |
| fetchType | No | String | Determines how much of an URN's descendant tree is returned.<br>- SINGLE\_NODE: Default value. Resolve and return only the entities explicitly requested with no descendants.<br>- LAZY: Resolve and return all entities except those with a large taxonomy size. Supported when passing a single URN value only. |

#### Sample Request to Get Field of Study Names

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=urns&urns=List(urn%3Ali%3AfieldOfStudy%3A100990,urn%3Ali%3Aorganization%3A1035,urn%3Ali%3Aseniority%3A9)&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=urns&urns=List(urn%3Ali%3AfieldOfStudy%3A100990,urn%3Ali%3Aorganization%3A1035,urn%3Ali%3Aseniority%3A9)&locale=(language:en,country:US)' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
    "elements": [
        {
            "facetUrn": "urn:li:adTargetingFacet:fieldsOfStudy",
            "name": "Economics",
            "urn": "urn:li:fieldOfStudy:100990"
        },
        {
            "facetUrn": "urn:li:adTargetingFacet:employersPast",
            "name": "Microsoft",
            "urn": "urn:li:organization:1035"
        },
        {
            "facetUrn": "urn:li:adTargetingFacet:seniorities",
            "name": "Partner",
            "urn": "urn:li:seniority:9"
        }
    ],
    "paging": {
        "count": 2147483647,
        "links": [],
        "start": 0
    }
}
```

#### Sample Request to Get Locations

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/adTargetingEntities?q=urns&queryVersion=QUERY_USES_URNS&urns=List(urn%3Ali%3Ageo%3A102095887,urn%3Ali%3Ageo%3A101857797)&locale=(language:en,country:US)
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/adTargetingEntities?q=urns&queryVersion=QUERY_USES_URNS&urns=List(urn%3Ali%3Ageo%3A102095887,urn%3Ali%3Ageo%3A101857797)&locale=(language:en,country:US)' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}'
```

---

#### Sample Response

```json
{
  "elements": [
    {
      "urn": "urn:li:geo:102095887",
      "facetUrn": "urn:li:adTargetingFacet:locations",
      "name": "California, United States"
    },
    {
      "urn": "urn:li:geo:101857797",
      "facetUrn": "urn:li:adTargetingFacet:locations",
      "name": "Sacramento, California, United States"
    }
  ],
  "paging": {
    "count": 2147483647,
    "links": [],
    "start": 0
  }
}
```

### Discovering Targeting Entities

Following table shows a list of all the targeting facets and the corresponding endpoint to retrieve list of entities for a given targeting facet.

#### Types of Finder

- adTargetingFacet returns all the targeting entities for a given facet.
- typeahead only returns targeting entities for a given targeting facet search query.
- similarEntities returns similar targeting entities for a given targeting entity.

| AdTargetingFacets | Supported Finder | Recommended Finder |
| --- | --- | --- |
| urn:li:adTargetingFacet:genders | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:industries | adTargetingFacet, typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:jobFunctions | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:seniorities | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:ageRanges | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:locations | typeahead only after Bing Geo Migration | typeahead |
| urn:li:adTargetingFacet:profileLocations | typeahead only after Bing Geo Migration | typeahead |
| urn:li:adTargetingFacet:staffCountRanges | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:employers | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:employersPast | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:employersAll | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:groups | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:titles | adTargetingFacet, typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:titlesPast | adTargetingFacet, typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:titlesAll | adTargetingFacet, typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:skills | adTargetingFacet, typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:schools | typeahead | typeahead |
| urn:li:adTargetingFacet:interfaceLocales | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:followedCompanies | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:degrees | adTargetingFacet, typeahead | typeahead |
| urn:li:adTargetingFacet:fieldsOfStudy | adTargetingFacet, typeahead | typeahead |
| urn:li:adTargetingFacet:yearsOfExperienceRanges | adTargetingFacet | adTargetingFacet |
| urn:li:adTargetingFacet:firstDegreeConnectionCompanies | typeahead, similarEntities | typeahead |
| urn:li:adTargetingFacet:audienceMatchingSegments | N/A | N/A |
| urn:li:adTargetingFacet:dynamicSegments | N/A | N/A |
| urn:li:adTargetingFacet:interests | adTargetingFacet, typeahead | typeahead |
| urn:li:adTargetingFacet:memberBehaviors | adTargetingFacet, typeahead | adTargetingFacet |
| urn:li:adTargetingFacet:buyerGroups | adTargetingFacet, typeahead | adTargetingFacet. **Note**: Applicable only from API versions 202603 and above. |
| urn:li:adTargetingFacet:companyCategory | adTargetingFacet, typeahead | adTargetingFacet |
| urn:li:adTargetingFacet:growthRate | adTargetingFacet, typeahead | adTargetingFacet |
| urn:li:adTargetingFacet:revenue | adTargetingFacet, typeahead | adTargetingFacet |

Note

LinkedIn is migrating to a new geo data source (i.e. Bing geo). To understand the complete migration plan for Bing geo, see [Bing geo Migration Guide](bing-geo-migration-guide).

Note

As part of our ongoing efforts to provide a safe and trusted platform for members, we have decided to disable Member Groups’ targeting within the European Economic Area (EEA) and Switzerland (CH) starting May 2024. This means you can no longer use the `urn:li:adTargetingFacet:groups` facet to target members based on their group membership within these regions.