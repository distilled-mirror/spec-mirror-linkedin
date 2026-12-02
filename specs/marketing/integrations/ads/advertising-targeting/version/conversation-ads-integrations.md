# Conversation Ads API - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Linkedin is introducing its next generation of APIs to create and manage Conversation Ads, enabling advertisers to better deliver automated messages to a targeted LinkedIn member's inbox. This API replaces the previous /sponsoredConversations API.

### Permissions

| Permission | Description |
| --- | --- |
| `rw_ads` | Manage and read an authenticated member's Ad Accounts. In addition, authenticated member must have READ access for a Company Page. Have one of the following Ad Account roles:- `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER` |
| `r_ads` | Read an authenticated member's Ad Account. Restricted to Ad Accounts in which the authenticated member has one of the following Ad Account roles. - `ACCOUNT_BILLING_ADMIN`<br>- `ACCOUNT_MANAGER`<br>- `CAMPAIGN_MANAGER`<br>- `CREATIVE_MANAGER`<br>- `VIEWER` |

See [Account Access Controls](../../account-structure/account-access-controls) for more information on ad account roles.

## Workflow

1. Create a `SponsoredConversation`.
2. If you're using attachments in a conversation, upload [SponsoredMessageContent Asset](../../../../community-management/shares/images-api).
3. Create a tree of SponsoredMessageContent to represent a conversation.
4. Update `SponsoredConversation` with reference to first `SponsoredMessageContent`.
5. Create an [AdInMailContent](message-ads-integrations#create-inmail-content) using [GuidedReplies](message-ads-integrations#guided-conversation) as sub-content by using the Urn of the completed Sponsored Conversation.
6. Create a DRAFT conversation ad creative with the `adInMailContent URN` returned in the previous step as its content reference. See [Create and Manage Creatives](../../account-structure/create-and-manage-creatives#create-and-manage-creatives).
7. Test the [DRAFT](message-ads-integrations#send-test-inmail) conversation ad.
8. Make any necessary modifications based on testing.
9. The creative should be in DRAFT status. Activate the creative by updating the creative status to ACTIVE.

Note

The creative will be directed to the review queue after activation.

Note

A "Not Interested" CTA is automatically included on intro messages for Conversation Ads. The CTA is applied at render time and is not exposed in the API. Use test sends to preview the behavior.

## Sponsored Conversations

This section explains how to manage sponsored ad conversations.

### SponsoredConversation Schema

| Field | Type | Description |
| --- | --- | --- |
| id | SponsoredConversationUrn | (read-only) ID key for the current conversation. |
| parentAccount | Sponsored Account URN | (create-only) The parent account associated with this conversation. |
| firstMessageContent | Sponsored Message Content URN | (update-only) Update the conversation with its first message content. |
| headlineText | optional string | The conversation headline's text. This text is displayed both in the headline view and detail view, specified by the advertiser. When absent headline will display first line of the first message content. |

Validations:

- The specified `parentAccount` must exist and be valid.
- The user must have the permission to manage the account.
- You can't set the `firstMessageContent` when initially creating a `sponsoredConversation`. It can only be set by a subsequent partial update call.

## Create a Sponsored Conversation

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds
```

```json
{
  "parentAccount": "urn:li:sponsoredAccount:520866471"
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "parentAccount": "urn:li:sponsoredAccount:520866471"
}'
```

---

Successful response will have Status `201 Created` and the ID in the `x-restli-id` response header. For example,`urn:li:sponsoredConversation:164380864`

## Get a Sponsored Conversation

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/conversationAds/{conversationUrn}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/conversationAds/urn:li:sponsoredConversation:2988042' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
  "id": "urn:li:sponsoredConversation:2988042",
  "parentAccount": "urn:li:sponsoredAccount:504513845",
  "headlineText": "subject of this ad"
}
```

## Update a Sponsored Conversation

In the following example, the `firstMessageContent` field is changed to point to the first message of the conversation.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationUrn}
```

```json
{
  "patch": {
     "$set": {
        "firstMessageContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:185204:14253)"
     }
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/urn:li:sponsoredConversation:185204' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "patch": {
     "$set": {
        "firstMessageContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:185204:14253)"
     }
  }
}'
```

---

A successful response returns a `204 No Content` HTTP status code.

## Batch Get Sponsored Conversations

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/conversationAds?ids=List({conversation-urn1},{conversation-urn2})
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/conversationAds?ids=List(urn:li:sponsoredConversation:704255,urn:li:sponsoredConversation:703695)' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
    "statuses": {
        "urn:li:sponsoredConversation:704255": 200,
        "urn:li:sponsoredConversation:703695": 200
    },
    "results": {
        "urn:li:sponsoredConversation:704255":
         {
            "id": "urn:li:sponsoredConversation:704255",
            "parentAccount": "urn:li:sponsoredAccount:520866471"

        },
        "urn:li:sponsoredConversation:703695":
        {
            "id": "urn:li:sponsoredConversation:703695",
            "parentAccount": "urn:li:sponsoredAccount:520866471",
        }
    },
    "errors": {}
}
```

## Sponsored Message Contents

### SponsoredMessageContent Schema

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| id | SponsoredMessageContentUrn | (read-only) The ID key for this message | Yes |
| sponsoredConversation | SponsoredConversationUrn | The conversation to which this message belongs | Yes |
| nextAction | SponsoredMessageContentUrn or SponsoredMessageOption[] | Indicates whether this message’s next action is another message or an array of options | No |
| bodySource | Either a text string, an AdFormUrn, or a mediaAttachment consisting of an ImageUrn and an optional text string | A message can consist of either simple text, or a lead generation form, or an image attachment with an optional attachment text | Yes |

### SponsoredMessageOption Schema

| Field | Type | Details | Required |
| --- | --- | --- | --- |
| replyType | String. Allowed values: - LEAD\_GENERATION<br>- SIMPLE\_REPLY<br>- EXTERNAL\_WEBSITE<br>- LEAD\_GENERATION\_THANK\_YOU | The type of the reply this option will generate | Yes |
| nextContent | SponsoredMessageContentUrn | The next message this option will generate | No |
| optionText | String | The text displayed on the button | Yes |
| landingPage | URL | If specified, the button will redirect to this URL | No |

### Validations

The following validations occur when managing `SponsoredMessageContent`, otherwise it will throw validation errors (4xx error code).

All `SponsoredMessageContents` within a conversation has the following tree level checks:

- The maximum number of `SponsoredMessageContents` within a conversation is 25.
- All `SponsoredMessageContentUrn` references must exist.
- Cyclical references between the message nodes are not allowed.

Individual `SponsoredMessageContent` Checks:

- If the `bodySource` is a `leadGenerationForm`:
    - The message type must be `OPTION_PROVIDING`.
    - It must have at least one `LEAD_GENERATION_THANK_YOU``SponsoredMessageOption`.
    - The `leadGenerationForm` account needs to match the Conversation `parentAccount`.
- If the `bodySource`is text:
    - The text length must be less than or equal to 500 characters.
- If the `bodySource` is `mediaAttachment`:
    - The attachment must be an `imageUrn`.
    - The text length must be less than or equal to 500 characters.
    - If `nextAction` is an array of `SponsoredMessageOption`, the array must consist of at least 1 `SponsoredMessageOption` but no more than 5.

Individual `SponsoredMessageOption` Validations:

- `optionText` must be between 1 and 35 characters.
- If the type of the option is `LEAD_GENERATION`:
    - The `nextAction` field must exist and is required to point to a `SponsoredMessageContent` with a bodySource of type `leadGenerationForm`.
- If the type of the option is `LEAD_GENERATION_THANK_YOU`:
    - The `bodySource` of this `SponsoredMessageContent` must be `leadGenerationForm`.
    - Note that the `optionText` will always be set to the thank you message from the ad form regardless of the input provided for the `SponsoredMessageOption``optionText`.
- If the type of the option is `EXTERNAL_WEBSITE`:
    - The landingPage field must exist.
    - The `nextAction` must not point to a `SponsoredMessageContent` with a `bodySource` of type `leadGenerationForm`.
- If the type of the option is `SIMPLE_REPLY`:
    - The `landingPage` must not exist.
    - The `nextAction` must exist.
- The `nextAction` must not point to a `SponsoredMessageContent` with a `bodySource` of type `leadGenerationForm`.
- If the type of the option is `UNKNOWN`:
    - This is always invalid.

## Create Sponsored Message Content

Note

`{conversationAdsId}` is returned in the response header as shown in the first step when you create a **Sponsored Conversation** using `(POST /conversationAds)`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents
```

```json
{
  "bodySource": {
     "text": "test message"
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "bodySource": {
     "text": "test message"
  }
}'
```

---

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents
```

```json
{
  "bodySource": {
    "mediaAttachment": {
      "attachment": "urn:li:image:C5506AQGB9eP_4gNpEQ",
      "text": "test text"
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "bodySource": {
    "mediaAttachment": {
      "attachment": "urn:li:image:C5506AQGB9eP_4gNpEQ",
      "text": "test text"
    }
  }
}'
```

---

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents
```

```json
{
  "bodySource": {
    "leadGenerationForm": "urn:li:adForm:434835"
  },
  "nextAction":{
    "options":[
      {
        "replyType": "LEAD_GENERATION_THANK_YOU",
        "optionText": "Visit website"
      }
    ]
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "bodySource": {
    "leadGenerationForm": "urn:li:adForm:434835"
  },
  "nextAction":{
    "options":[
      {
        "replyType": "LEAD_GENERATION_THANK_YOU",
        "optionText": "Visit website"
      }
    ]
  }
}'
```

---

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents
```

```json
{
  "bodySource": {
    "leadGenerationForm": "urn:li:adForm:434835"
  },
  "nextAction":{
    "options":[
      {
        "replyType": "LEAD_GENERATION_THANK_YOU",
        "optionText": "Visit website"
      },
      {
        "replyType": "SIMPLE_REPLY",
        "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
        "optionText": "Simple reply"
      },
      {
        "replyType": "EXTERNAL_WEBSITE",
        "optionText": "Visit website",
        "landingPage": "http://www.linkedin.com"
      }
    ]
  }
}
```

# [curl](#tab/curl)
```curl

curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "bodySource": {
    "leadGenerationForm": "urn:li:adForm:434835"
  },
  "nextAction":{
    "options":[
      {
        "replyType": "LEAD_GENERATION_THANK_YOU",
        "optionText": "Visit website"
      },
      {
        "replyType": "SIMPLE_REPLY",
        "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
        "optionText": "Simple reply"
      },
      {
        "replyType": "EXTERNAL_WEBSITE",
        "optionText": "Visit website",
        "landingPage": "http://www.linkedin.com"
      }
    ]
  }
}'
```

---

A successful response returns a `201 Created` HTTP status code and the ID in the `x-restli-id response` header, e.g. `"urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)"`.

## Get Sponsored Message Content

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents/{messageUrn}
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents/{messageUrn}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0'

```

---

#### Sample Response

```json
{
  "id": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)",
  "sponsoredConversation": "urn:li:sponsoredConversation:186604",
  "bodySource": {
    "leadGenerationForm": "urn:li:adForm:434835"
  },
  "nextAction":{
    "options":[
      {
        "replyType": "LEAD_GENERATION_THANK_YOU",
        "optionText": "Visit website"
      },
      {
        "replyType": "SIMPLE_REPLY",
        "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
        "optionText": "Simple reply"
      },
      {
        "replyType": "EXTERNAL_WEBSITE",
        "optionText": "Visit website",
        "landingPage": "http://www.linkedin.com"
      }
    ]
  }
}
```

## Get All Sponsored Message Content

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents
```

# [curl](#tab/curl)
```curl
curl --location --request GET 'https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

#### Sample Response

```json
{
  "paging": {
    "start": 0,
    "count": 10,
    "links": []
  },
  "elements": [
    {
      "id": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)",
      "sponsoredConversation": "urn:li:sponsoredConversation:186604",
      "bodySource": {
        "leadGenerationForm": "urn:li:adForm:434835"
      },
      "nextAction":{
        "options":[
          {
            "replyType": "LEAD_GENERATION_THANK_YOU",
            "optionText": "Visit website"
          },
          {
            "replyType": "SIMPLE_REPLY",
            "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
            "optionText": "Simple reply"
          },
          {
            "replyType": "EXTERNAL_WEBSITE",
            "optionText": "Visit website",
            "landingPage": "http://www.linkedin.com"
          }
        ]
      }
    },
    {
      "id": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14278)",
      "sponsoredConversation": "urn:li:sponsoredConversation:186604",
      "bodySource": {
        "text": "Sample text"
      },
      "nextAction":{
        "options":[
          {
            "replyType": "EXTERNAL_WEBSITE",
            "optionText": "Other website",
            "landingPage": "http://www.microsoft.com"
          }
        ]
      }
    }
  ]
}
```

## Update Sponsored Message Content

In the following example, the `bodySource` text field is updated.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents/{messageUrn}
```

```json
{
  "patch": {
    "$set": {
      "bodySource": {
         "text": "New updated text"
      }
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents/{messageUrn}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "patch": {
    "$set": {
      "bodySource": {
         "text": "New updated text"
      }
    }
  }
}'
```

---

A successful response returns a `204 No Content` HTTP status code.

## Batch Create Sponsored Message Content

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents
```

```json
{
  "elements": [ {
    "bodySource": {
      "leadGenerationForm": "urn:li:adForm:434835"
    },
    "nextAction":{
      "options":[
        {
          "replyType": "LEAD_GENERATION_THANK_YOU",
          "optionText": "Visit website"
        },
        {
          "replyType": "SIMPLE_REPLY",
          "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
          "optionText": "Simple reply"
        },
        {
          "replyType": "EXTERNAL_WEBSITE",
          "optionText": "Visit website",
          "landingPage": "http://www.linkedin.com"
        }
      ]
    }
  },{
    "bodySource": {
      "text": "Sample text"
    },
    "nextAction":{
      "options":[
        {
          "replyType": "EXTERNAL_WEBSITE",
          "optionText": "Other website",
          "landingPage": "http://www.microsoft.com"
        }
      ]
    }

  }]
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationAdsId}/sponsoredMessageContents' \
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method:BATCH_CREATE' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "elements": [ {
    "bodySource": {
      "leadGenerationForm": "urn:li:adForm:434835"
    },
    "nextAction":{
      "options":[
        {
          "replyType": "LEAD_GENERATION_THANK_YOU",
          "optionText": "Visit website"
        },
        {
          "replyType": "SIMPLE_REPLY",
          "nextContent": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14253)",
          "optionText": "Simple reply"
        },
        {
          "replyType": "EXTERNAL_WEBSITE",
          "optionText": "Visit website",
          "landingPage": "http://www.linkedin.com"
        }
      ]
    }
  },{
    "bodySource": {
      "text": "Sample text"
    },
    "nextAction":{
      "options":[
        {
          "replyType": "EXTERNAL_WEBSITE",
          "optionText": "Other website",
          "landingPage": "http://www.microsoft.com"
        }
      ]
    }

  }]
}'
```

---

## Batch Update Sponsored Message Content

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents?ids=List({message-urn1},{message-urn2})
```

```json
{
  "entities": {
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)": {
      "patch": {
        "$set": {
          "bodySource": {
            "text": "New updated text"
          }
        }
      }
    },
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14278)": {
      "patch": {
        "$set": {
          "bodySource": {
            "text": "New updated text2"
          }
        }
      }
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl --location --request POST 'https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents?ids=List({message-urn1},{message-urn2})'
-H 'Authorization: Bearer {INSERT_TOKEN}' \
-H 'Linkedin-Version: {version number in the format YYYYMM}' \
-H 'X-RestLi-Method:BATCH_UPDATE' \
-H 'Content-Type: application/json' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
--data-raw '{
  "entities": {
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)": {
      "patch": {
        "$set": {
          "bodySource": {
            "text": "New updated text"
          }
        }
      }
    },
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14278)": {
      "patch": {
        "$set": {
          "bodySource": {
            "text": "New updated text2"
          }
        }
      }
    }
  }
}’
```

---

### Sample Response

```json
{
    "elements": [
        {
            "location": "/conversationAds/urn:li:sponsoredConversation:186604/sponsoredMessageContents/urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14250)",
            "status": 204,
            "id": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14250)"
        },
        {
            "location": "/conversationAds/urn:li:sponsoredConversation:186604/sponsoredMessageContents/urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14251)",
            "status": 204,
            "id": "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14251)"
        }
    ]
}
```

## Batch Delete Sponsored Message Content

```http
DELETE https://api.linkedin.com/rest/conversationAds/{conversationUrn}/sponsoredMessageContents?ids=List({message-urn1},{message-urn2})'
```

```json
{
  "results": {
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14277)": {
      "status": 204
    },
    "urn:li:sponsoredMessageContent:(urn:li:sponsoredConversation:186604,14278)": {
      "status": 204
    }
  },
  "errors": {}
}
```

### References

Legacy /sponsoredConversations API