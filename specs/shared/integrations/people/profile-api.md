# Profile API - LinkedIn | Microsoft Learn

Note

The use of this API is restricted to those developers approved by LinkedIn and subject to applicable data restrictions in their agreements.

The Profile API returns a member's LinkedIn profile, subject to the member's privacy settings.

## Usage

You must use an access token to make an [authenticated call](../../authentication/authorization-code-flow) on behalf of a user.

Note

You may only store data returned from the Profile API for the authenticated members with their permission. Please refer to this [document](https://legal.linkedin.com/storing-member-data) for guidance on storing authenticated member data. You may never store data returned from the Profile API for members other than the authenticated member.

## Retrieve Current Member's Profile

### Permissions

This API requires one of the following permissions:

| Permission | Description |
| --- | --- |
| r\_liteprofile | Required to retrieve name and photo for the authenticated user. Please review [Lite Profile Fields](../../references/v2/profile/lite-profile). |
| r\_basicprofile | Required to retrieve name, photo, headline, and vanity name for the authenticated user. Please review [Basic Profile Fields](../../references/v2/profile/basic-profile). Note that the v2 r\_basicprofile permission grants only a subset of fields provided in v1. |
| r\_compliance | [Private permission] Required to retrieve your activity for compliance monitoring and archiving. This is a private permission and access is granted to select developers. |

### Request

To identify and retrieve the current member's profile based on the access token, simply call:

```https
GET https://api.linkedin.com/v2/me
```

### Sample Response

```JSON
{
   "firstName":{
      "localized":{
         "en_US":"Bob"
      },
      "preferredLocale":{
         "country":"US",
         "language":"en"
      }
   },
   "localizedFirstName": "Bob",
   "headline":{
      "localized":{
         "en_US":"API Enthusiast at LinkedIn"
      },
      "preferredLocale":{
         "country":"US",
         "language":"en"
      }
   },
   "localizedHeadline": "API Enthusiast at LinkedIn",
   "vanityName": "bsmith",
   "id":"yrZCpj2Z12",
   "lastName":{
      "localized":{
         "en_US":"Smith"
      },
      "preferredLocale":{
         "country":"US",
         "language":"en"
      }
   },
   "localizedLastName": "Smith",
   "profilePicture": {
        "displayImage": "urn:li:digitalmediaAsset:C4D00AAAAbBCDEFGhiJ"
   }
}
```

## Retrieve Other Member's Profile

To retrieve another member's profile, you will need access to the `Person ID`, available only via certain limited access APIs and subject to member privacy settings.

```https
GET https://api.linkedin.com/v2/people/(id:{person ID})
```

You can also retrieve multiple profiles at once:

```https
GET https://api.linkedin.com/v2/people?ids=List((id:{Person ID1}),(id:{Person ID2}),(id:{Person ID3}))
```

Note

In order to make the sample calls above succeed, you must include `X-RestLi-Protocol-Version:2.0.0` in your request header.

This API will only return data for members who haven't limited their [Off-LinkedIn Visibility](https://www.linkedin.com/help/linkedin/answer/79854).

## Field Selections

By default, only the [Lite Profile Fields](../../references/v2/profile/lite-profile) are returned for a profile request. See the [Profile Fields](../../references/v2/profile) document for a full list of supported fields.

To request more or less fields, you must have additional permissions that are only granted to select partners. Please refer to the [field projections](../../api-guide/concepts/projections) on proper syntax. Below is a sample request:

```https
GET https://api.linkedin.com/v2/people/(id:{profile ID})?projection=(id,firstName,lastName)
```

## Person ID

The `id` returned in the response is the unique identifier of the user. This should be stored and referenced where possible as LinkedIn APIs utilize both [URNs and IDs](../../api-guide/concepts/urns). In our API documentation, we reference this `id` as `person ID`.

Note

Each member `id` is unique to the context of your application only. Sharing a `person ID` across applications will not work and result in a 404 error.

## Public Profile URL

The `vanityName` from [Basic Profile Fields](../../references/v2/profile/basic-profile) is used to represent the public profile URL in the follow format: `www.linkedin.com/in/{vanityName}`.

## Location Display Name

The `geoLocation` from [Location Fields](../../references/v2/profile/location) is the location field using Bing Geo taxonomy.

Note

All use of the Microsoft Bing Maps location data is subject to [Microsoft Bing Maps and MapPoint Web Service End User Terms of Use and Embedded Maps Service Terms of Use](https://www.microsoft.com/en-us/maps/product/terms-april-2011) and the [Microsoft Privacy Statement](https://go.microsoft.com/fwlink/?LinkId=521839). By accessing any Microsoft Bing Maps location data, you are agreeing to be bound by these Microsoft terms.

To determine a member's profile location, refer to the [geoLocation](../../references/v2/profile/location) field. The display name is retrieved from the `geo` field in `geoLocation`. When `autoGenerated` is `true`, the value was system-generated and may not reflect a member-confirmed selection; clients may suggest that members re-select their location. When `autoGenerated` is `false`, the member has explicitly selected the location.

In order to get the display name from the geo URN value of `geo` field, please use the [Geo API](../../references/v2/standardized-data/locations/geo). Alternatively, you can utilize decoration in your Profile request:

```https
GET https://api.linkedin.com/v2/me?projection=(geoLocation(geo~,autoGenerated))

GET https://api.linkedin.com/v2/people/(id:{person ID})?projection=(geoLocation(geo~,autoGenerated))
```

```json
{
  "geoLocation": {
    "geo": "urn:li:geo:12345",
    "autoGenerated": false,
    "geo~": {
      "id": 12345,
      "defaultLocalizedName": {
        "locale": {
          "country": "US",
          "language": "en"
        },
        "value": "San Francisco Bay Area"
      }
    }
  }
}
```