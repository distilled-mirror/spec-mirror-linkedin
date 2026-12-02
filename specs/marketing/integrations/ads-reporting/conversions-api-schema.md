# Conversions API Schema - LinkedIn | Microsoft Learn

## Conversion Rule API Schema

| Field Name | Type | Description | Example |
| --- | --- | --- | --- |
| account | URN | The Sponsored Ad Account URN for the account where this conversion rule is created. Refer [Find Ad Accounts By Authenticated User](../ads/account-structure/create-and-manage-account-users#find-ad-accounts-by-authenticated-user) API to select an ad account. | urn:li:sponsoredAccount:12345 |
| name | string | A short name for this rule, which is shown in the UI and in reports. | Summer\_Sale CRM Leads |
| conversionMethod | string | A method enum that specifies how a conversion event should be registered. For streaming conversions via API, the only supported value is `CONVERSIONS_API`. | CONVERSIONS\_API |
| enabled (optional) | boolean | Set to true or false to enable or disable this rule from matching conversions. The initial state can be either, but only rules that are enabled trigger the conversion events. Default is `true`. | true |
| postClickAttributionWindowSize (optional) | int | The conversion window timeframe (in days) during which conversions are attributed to a LinkedIn ad after a member clicks on it (post-click conversion). Default is 30. Allowed values are: <br>- 1<br>- 7<br>- 30<br>- 90<br>- 180 \*(for limited types)<br>- 365 \*(for limited types)<br><br>A 180-day or 365-day window is a supported value for the following conversion types: <br>- SUBMIT\_APPLICATION<br>- PURCHASE<br>- ADD\_TO\_CART<br>- QUALIFIED\_LEAD<br>- LEAD<br>- MARKETING\_QUALIFIED\_LEAD<br>- SALES\_QUALIFIED\_LEAD<br><br>`MARKETING_QUALIFIED_LEAD` and `SALES_QUALIFIED_LEAD` conversion types are available starting with the `202608` version onwards. [Learn more](https://www.linkedin.com/help/lms/answer/a426359) | 90 |
| viewThroughAttributionWindowSize (optional) | int | The conversion window timeframe (in days) during which conversions are attributed to a LinkedIn ad after a member views it (view-through conversion). Default is 7.  Allowed values are: <br>- 1<br>- 7<br>- 30<br>- 90<br>- 180 \*(for limited types)<br>- 365 \*(for limited types)<br><br>A 180-day or 365-day window is supported for the following conversion types: <br>- SUBMIT\_APPLICATION<br>- PURCHASE<br>- ADD\_TO\_CART<br>- QUALIFIED\_LEAD<br>- LEAD<br>- MARKETING\_QUALIFIED\_LEAD<br>- SALES\_QUALIFIED\_LEAD<br><br>`MARKETING_QUALIFIED_LEAD` and `SALES_QUALIFIED_LEAD` conversion types are available starting with the `202608` version onwards. [Learn more](https://www.linkedin.com/help/lms/answer/a426359) | 30 |
| attributionType (optional) | string | The model that describes how conversion actions are to be counted. Default is "LAST\_TOUCH\_BY\_CAMPAIGN". Acceptable values are: <br>- LAST\_TOUCH\_BY\_CAMPAIGN (Each campaign): conversion actions are counted once for each campaign to which they can be attributed. (Default)<br>- LAST\_TOUCH\_BY\_CONVERSION (Single Campaign): conversion actions are counted once for each conversion with at least one associated campaign.<br><br>[Learn more](https://www.linkedin.com/help/lms/answer/a426349) |  |
| type | string | Specifies the conversion type to track for this conversion rule, such as PURCHASE, LEAD, or SIGN\_UP. Complete list is as follows: <br>- ADD\_TO\_CART : The user added one or more things to their shopping cart.<br>- DOWNLOAD : The user downloaded a file.<br>- INSTALL: The user installed a plugin or an app.<br>- KEY\_PAGE\_VIEW : The user viewed an important web page / app screen.<br>- LEAD : The user filled out a lead generation form.<br>- PURCHASE : The user made a purchase.<br>- SIGN\_UP : The user signed up for a website / app service.<br>- OTHER : Something that's not listed.<br>- SAVE: Saves a form or state in the flow.<br>- START\_CHECKOUT: Begins the checkout process.<br>- SCHEDULE: Schedule a service or appointment.<br>- VIEW\_CONTENT: The user viewed a section of the page or app screen(webview).<br>- VIEW\_VIDEO: The user played a video.<br>- ADD\_BILLING\_INFO: The user added credit card or purchase details.<br>- BOOK\_APPOINTMENT: The user reserved an appointment.<br>- REQUEST\_QUOTE: The user requested a quote.<br>- SEARCH: The user searched within the app. Can also track using KEY\_PAGE\_VIEW that fires from a search results page.<br>- SUBSCRIBE: The user subscribed to a service.<br>- AD\_CLICK: The user clicked a 3rd party ad. (first party ads are tracked from LinkedIn)<br>- AD\_VIEW: The user viewed an ad.<br>- COMPLETE\_SIGNUP: The user completed registration process.<br>- SUBMIT\_APPLICATION: The user submitted an application, same as COMPLETE\_SIGNUP.<br>- PHONE\_CALL: The user started a call, or performed phone-call specific event or submission.<br>- INVITE: The user sent/shared an invite.<br>- LOGIN: The user logged in to advertiser's service account.<br>- SHARE: The user shared content.<br>- DONATE: The user performed a donation<br>- ADD\_TO\_LIST: The user added a product to a wishlist.<br>- START\_TRIAL: The user started a trial subscription. Overlaps with SUBSCRIBE.<br>- OUTBOUND\_CLICK: The user left the app or page by clicking a link. (we do not capture the link).<br>- CONTACT: The user attempted to contact, by filling a form or a phone call.<br>- QUALIFIED\_LEAD: Identified lead as a qualified lead. Qualified Leads can be used as an optimization target within the Lead Generation campaign objective. [Learn more](https://www.linkedin.com/help/lms/answer/a6553958). Attributed conversion events of this type are also reported as `qualifiedLeads` metric which shows count of qualified leads attributed to ad entities in the selected date range and `costPerQualifiedLead` which shows count of qualified leads divided by ad spend.<br>- MARKETING\_QUALIFIED\_LEAD: The user filled out a lead generation form, and has been filtered by the advertiser to be a marketing qualified lead.<br>- SALES\_QUALIFIED\_LEAD: The user filled out a lead generation form, and has been filtered by the advertiser to be a sales qualified lead.<br><br>**Note:**`MARKETING_QUALIFIED_LEAD` and `SALES_QUALIFIED_LEAD` conversion types are supported only for API versions 202608 and later. |  |
| valueType (optional) | string (default= `DYNAMIC`) | - DYNAMIC: Overrides the conversion value with the monetary value passed in the events<br>- FIXED: Uses the conversion value<br>- NO\_VALUE: Does not use any value for the conversion. |  |
| ownershipType (optional) | string (default= `OWNED`) | - OWNED: Owned conversion rules that were created in the same ad account.<br>- SHARED: Shared conversion rules across ad accounts under the same Business Manager.<br><br> This read-only field is only available in the response elements of FIND /conversions by account, starting from 202605 version. |  |

| Request Parameter Name | Type | Description | Example |
| --- | --- | --- | --- |
| autoAssociationType (optional) | string | Defines how campaigns are associated automatically when a conversion rule is created. For batch creation, the selected value applies to each conversion rule that is created successfully. Both values consider campaigns in `ACTIVE`, `PAUSED`, and `DRAFT` status. Allowed values are: <br>- `ALL_CAMPAIGNS`: Associates up to 200 campaigns in the ad account. The 200-campaign limit applies only to this value.<br>- `OBJECTIVE_BASED`: Associates campaigns whose campaign objective maps to the conversion rule type. The 200-campaign limit doesn't apply to this value. See Objective-based auto-association mapping.<br><br> If this parameter isn't included, no campaigns are associated automatically. | autoAssociationType=ALL\_CAMPAIGNS |

### Objective-based auto-association mapping

Objective-based auto-association reduces manual setup by associating a newly created conversion rule with existing campaigns whose campaign objective is relevant to the rule's conversion type. It considers campaigns in `ACTIVE`, `PAUSED`, and `DRAFT` status and doesn't have the 200-campaign limit that applies to `ALL_CAMPAIGNS`.

The following conversion type groups are used in the objective mapping:

| Conversion type group | Conversion rule`type`values |
| --- | --- |
| Consideration types | `AD_CLICK`, `KEY_PAGE_VIEW`, `OUTBOUND_CLICK`, `VIEW_CONTENT`, `ADD_TO_LIST`, `SEARCH`, `SHARE`, `VIEW_VIDEO` |
| General action types | `SIGN_UP`, `DOWNLOAD`, `REGISTER_EVENT`, `BOOK_APPOINTMENT`, `CONTACT`, `COMPLETE_SIGNUP`, `REQUEST_QUOTE`, `APPLY_JOB`, `TALENT_LEAD`, `START_CHECKOUT`, `PHONE_CALL`, `START_TRIAL`, `SUBSCRIBE`, `SCHEDULE`, `INSTALL`, `ADD_BILLING_INFO`, `LOGIN`, `SUBMIT_APPLICATION`, `ADD_TO_CART`, `DONATE`, `PURCHASE`, `OTHER` |

| Campaign objective | Automatically associated conversion rule types |
| --- | --- |
| `BRAND_AWARENESS` | `AD_VIEW`, all consideration types, and all general action types |
| `WEBSITE_VISIT`, `ENGAGEMENT`, `VIDEO_VIEW` | All consideration types and all general action types |
| `LEAD_GENERATION` | All general action types, `LEAD`, `QUALIFIED_LEAD`, `MARKETING_QUALIFIED_LEAD`, and `SALES_QUALIFIED_LEAD` |
| `WEBSITE_CONVERSION` | All general action types, `QUALIFIED_LEAD`, `MARKETING_QUALIFIED_LEAD`, and `SALES_QUALIFIED_LEAD` |
| `JOB_APPLICANT`, `TALENT_LEAD` | All general action types |

Note

`QUALIFIED_LEAD`, `MARKETING_QUALIFIED_LEAD`, and `SALES_QUALIFIED_LEAD` are associated only with eligible `LEAD_GENERATION` or `WEBSITE_CONVERSION` campaigns that use the `MAX_QUALIFIED_LEAD` optimization target. Campaign objectives and conversion rule types that aren't listed in the mapping aren't associated automatically.

## Streaming Conversion Events API Schema

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| conversion | URN | URN of the conversion rule created. The format of your input should be `urn:lla:llaPartnerConversion:ID`, where you must replace ID with the respective conversion rule ID. You can parse the `id` field in response body or from the `x-restli-id` response header from [Create a new Conversion Rule API](conversions-api#create-a-conversion-rule) or `id` of existing conversion rules from the [Find Conversion Rules by Ad Account API](conversions-api#find-conversion-rules-by-ad-account). Alternatively, you can also find it from the conversion URL in LinkedIn Campaign Manager by selecting the conversion rule to edit, and extract id that immediately follows `/conversions/` in the URL (/campaignmanager/accounts/{accountId}/conversions/{conversionId}). | urn:lla:llaPartnerConversion:123 |
| conversionHappenedAt | long | Epoch timestamp in milliseconds at which the conversion event happened. **Note:** If your source records conversion timestamp in seconds, please insert 000 at the end to transform it to milliseconds. | `1590739275000` |
| conversionValue(optional) | Object | The monetary value for this conversion. It contains “currencyCode” in ISO format (e.g. “USD”) and the “amount” value of the conversion in decimal string. (e.g. “100.05”). Advertisers can set conversion values dynamically here or set a fix value when creating conversion. | {"currencyCode": "USD", "amount": "50.0"} |
| eventId(optional) | string | The unique id generated by advertisers to indicate each event. This field is optional and is used for [deduplication](../../conversions/deduplication). | `ABCDppSv6KBwg` |
| user | Object | Object containing `userIds`, `userInfo`, `lead` and `externalIds` attributes of the user who performed the conversion. See ConversionEventUser below. | For more details about usage, refer to the [Sample Request](conversions-api#sample-request-4) |

### ConversionEventUser

The user attributes related to the user who performed the conversion event.

| Field | Type | Description |
| --- | --- | --- |
| userIds | List (idType,idValue) | List of one or more identifiers to match the conversion user with objects containing `idType` and `idValue`. Currently supported `idType` are:<br>- SHA256\_EMAIL<br>- LINKEDIN\_FIRST\_PARTY\_ADS\_TRACKING\_UUID<br>- ACXIOM\_ID<br>- PLAINTEXT\_IP\_ADDRESS<br>- SHA256\_IP\_ADDRESS<br>- GOOGLE\_AID<br>- SHA256\_PHONE(available starting with the `202611` version) |
| userInfo (optional) | userInfo | Object containing additional fields in plain text or hashed format for probabilistic user matching. Currently supported fields are: <br>- firstName<br>- lastName<br>- hashedFirstName(available starting with the `202609` version)<br>- hashedLastName(available starting with the `202609` version)<br>- companyName<br>- title<br>- countryCode |
| lead (optional) | LeadGenFormResponseUrn | The leadGenFormResponse is generated when users submit LinkedIn Lead-gen form and advertisers can download it from [Campaign Manager UI](https://www.linkedin.com/help/lms/answer/a425750) or [Lead Sync API](../../lead-sync/leadsync). It is in format of `urn:li:leadGenFormResponse:id`. |
| externalIds (optional) | List (string) | A list of externalIds. An externalId contains an advertiser-provided identifier representing the user who triggered the conversion event. The maximum supported size of the list is 1 at the moment. If the list contains multiple values, only the first value is used. Advertisers must send the `externalId` together with regular standard identifiers (for example, `userIds` or `userInfo`) in order for it to be matched. Once matched, LinkedIn preserves the External ID to LinkedIn Member mapping for one year across ad accounts owned by the same Business Manager. Subsequent events can then include just the `externalId`, without needing to repeat the other standard identifiers, and the existing association will be used for matching. Refer to [Custom Matching Identifiers](../../conversions/custom-matching-identifiers) for more details. |

### idType

| Field | Type | Description |
| --- | --- | --- |
| SHA256\_EMAIL | string | The email address of the contact associated with the conversion event. It must be converted to lower case, without any whitespaces and then hashed in SHA256 format. The result should be a HEX-encoded string with a maximum length of 64 characters. |
| LINKEDIN\_FIRST\_PARTY\_ADS\_TRACKING\_UUID | string | First party cookie or Click ID. Advertisers need to enable enhanced conversion tracking from [Campaign Manager](https://www.linkedin.com/help/lms/answer/a423304/enable-first-party-cookies-on-a-linkedin-insight-tag) in order to activate first party cookies that appends a click ID parameter `li_fat_id` to the click URLs. Refer [Enabling Click IDs](../../conversions/enabling-first-party-cookies) for implementation details. |
| ACXIOM\_ID | string | User identifier for matching with LiveRamp identity graph. |
| PLAINTEXT\_IP\_ADDRESS | string | IP address of the user in plain text format. Currently, only IPv4 addresses are supported. LinkedIn will generate the SHA256 hash with salt from your plain text address before matching. |
| SHA256\_IP\_ADDRESS | string | IP address of the user, hashed using SHA256. Currently, only IPv4 addresses are supported. The result should be a HEX-encoded string of exactly 64 characters. |
| GOOGLE\_AID | string | User identifier for matching with Android devices. The Google Advertising ID (GAID or Android Ad ID) is a unique, user-resettable, and anonymous identifier for Android devices. |
| SHA256\_PHONE | string | Available starting with the `202611` version. The phone number of the contact associated with the conversion event, hashed using SHA256. Before hashing, normalize the phone number to E.164 format (country calling code plus national number), then remove the leading `+` so that only digits remain. Apply SHA256 to this digits-only string and hex-encode the digest. The result must be exactly 64 hexadecimal characters. For example, `(650) 555-1212` in the US becomes `+16505551212` in E.164 format and `16505551212` before hashing, producing `e323ec626319ca94ee8bff2e4c87cf613be6ea19919ed1364124e16807ab3176`. |

### userInfo

| Field | Type | Description | Example |
| --- | --- | --- | --- |
| firstName (optional) | string | The first name of the contact to match the conversion, in plain text. Required for versions earlier than `202609`. Starting with the `202609` version, either `firstName` and `lastName` or `hashedFirstName` and `hashedLastName` must be provided. | `Mike` |
| lastName (optional) | string | The last name of the contact to match the conversion, in plain text. Required for versions earlier than `202609`. Starting with the `202609` version, either `firstName` and `lastName` or `hashedFirstName` and `hashedLastName` must be provided. | `Smith` |
| hashedFirstName (optional) | string | The first name of the contact to match the conversion, hashed using SHA-256. Before hashing, normalize the value to lowercase with no spaces or punctuation, and encode special characters as UTF-8. The result should be a HEX-encoded string of exactly 64 characters. **Note**: Available starting with the `202609` version. | `6915771be1c5aa0c886870b6951b03d7``eafc121fea0e80a5ea83beb7c449f4ec` |
| hashedLastName (optional) | string | The last name of the contact to match the conversion, hashed using SHA-256. Before hashing, normalize the value to lowercase with no spaces or punctuation, and encode special characters as UTF-8. The result should be a HEX-encoded string of exactly 64 characters. **Note**: Available starting with the `202609` version. | `b4cb6cb33fe4b865868de825023a1e27``90dc12ac01ecc8d7c5afe8254071c8ba` |
| companyName (optional) | string | A plain text string representing the company of the contact to match. | `Microsoft` |
| title (optional) | string | A plain text string representing the title of the contact to match. | `Software Engineer` |
| countryCode (optional) | string | An ISO standardized two letter country/region code representing the country/region of the contact to match. | `US` |

### Input Data Validation

An input request undergoes validation and fails if the following rules are not met:

- The `conversion` URN must be valid with format `urn:lla:llaPartnerConversion:<id>`.
- The authenticated user must have a valid user access role (other than `VIEWER` role) on the ad account where the conversion rule is created.
- The `userIds` field in the input request must include at least one or more of the following unless other valid `user`identifier is provided:
    - A valid userId with idType `SHA256_EMAIL`.
    - A valid userId with idType `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID`.
    - A valid userId with idType `ACXIOM_ID`.
    - A valid userId with idType `PLAINTEXT_IP_ADDRESS`.
    - A valid userId with idType `SHA256_IP_ADDRESS`.
    - A valid userId with idType `GOOGLE_AID`.
    - A valid userId with idType `SHA256_PHONE`, starting with the `202611` version.
- Including `userInfo` in the input request can improve match rates. If included, for versions earlier than `202609`, it must contain both `firstName` and `lastName` in plain text. Starting with the `202609` version, it must contain either `firstName` and `lastName` or `hashedFirstName` and `hashedLastName`.
- If you include `userInfo` or `externalIds` or `lead` without any valid `idType` in `userIds`, you must use an empty list [] for `userIds`.
- `conversionHappenedAt` must be a valid timestamp representing the number of milliseconds since epoch time. The timestamp must be within the past **90 days**.