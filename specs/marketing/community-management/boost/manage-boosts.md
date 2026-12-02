# Manage boosts - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Starting with version `202611`, you can retrieve an existing boost, update its targeting and political declaration, or delete it through dedicated management resources.

| Context | Resource |
| --- | --- |
| Member | `/rest/memberBoostManage/{campaignId}` |
| Company Page | `/rest/organizationBoostManage/{campaignId}` |

Use a member OAuth access token and include `Linkedin-Version: 202611` and `X-Restli-Protocol-Version: 2.0.0`. The path key is the numeric campaign ID, not a campaign URN. For example, use `222222222` from `urn:li:sponsoredCampaign:222222222`.

## Permissions

| Operation | Member context | Company Page context |
| --- | --- | --- |
| Retrieve | `r_member_boost` or `rw_member_boost` | `r_organization_boost` or `rw_organization_boost` |
| Update or delete | `rw_member_boost` | `rw_organization_boost` |

The authenticated member must be authorized to manage the boost in the selected context.

## Retrieve a boost

Use Status to look up the campaign and account URNs for the post. Post also returns them when the boost is created. Send a GET to the appropriate management resource.

| Parameter | Description | Required |
| --- | --- | --- |
| `campaignId` | The numeric campaign ID in the resource path. | Yes |
| `account` | The URL-encoded sponsored account URN. | Yes |
| `targetPost` | The URL-encoded boosted `ugcPost` or `share` URN. | Yes |
| `organization` | The URL-encoded sponsoring organization URN. | Company Page GET only |

### Member request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/memberBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321&targetPost=urn%3Ali%3AugcPost%3A1234567890
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/memberBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321&targetPost=urn%3Ali%3AugcPost%3A1234567890' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Company Page request

# [http](#tab/http)
```http
GET https://api.linkedin.com/rest/organizationBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321&targetPost=urn%3Ali%3AugcPost%3A1234567890&organization=urn%3Ali%3Aorganization%3A2414183
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
```

# [curl](#tab/curl)
```curl
curl -X GET 'https://api.linkedin.com/rest/organizationBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321&targetPost=urn%3Ali%3AugcPost%3A1234567890&organization=urn%3Ali%3Aorganization%3A2414183' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

### Response schema

GET returns the boost record directly, without a `value` wrapper.

| Field | Description | Required |
| --- | --- | --- |
| `campaignUrn` | The sponsored campaign URN. | Yes |
| `account` | The sponsored account billed for the boost. | Yes |
| `targetPost` | The boosted post URN. | Yes |
| `status` | The current boost lifecycle state. | No |
| `objectiveType` | The campaign objective. | No |
| `runSchedule` | The campaign start and end timestamps in epoch milliseconds. An omitted end indicates no end date. | No |
| `totalBudget` | The budget as a MoneyAmount with `amount` and `currencyCode`. | No |
| `targetingCriteria` | The [November targeting criteria](boost-targeting-and-audiences#targeting-criteria). | No |
| `politicalIntent` | The political declaration enum string. | No |
| `forecast` | The available delivery forecast for the current configuration. | No |

For example, a response can contain:

```json
{
  "campaignUrn": "urn:li:sponsoredCampaign:222222222",
  "account": "urn:li:sponsoredAccount:987654321",
  "targetPost": "urn:li:ugcPost:1234567890",
  "status": "CURRENTLY_BOOSTED",
  "objectiveType": "ENGAGEMENT",
  "targetingCriteria": {
    "includeAll": [
      {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:103644278"}]},
      {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
    ]
  },
  "politicalIntent": "NOT_POLITICAL"
}
```

## Update a boost

Send a Rest.li partial update using HTTP `POST`, `X-RestLi-Method: PARTIAL_UPDATE`, and a `patch` body. Both management resources require the `account` query parameter. Unlike Company Page GET, update doesn't require `organization` or `targetPost` query parameters.

Only `targetingCriteria` and `politicalIntent` are editable. Budget, objective, schedule, and other system-managed fields aren't editable through this resource.

When changing targeting, always send `targetingCriteria.type` and the complete desired `includeAll` list, including a location. If `type` is `USER_AUDIENCE`, also send the saved-audience `id`. Omit `excludeAny` to keep the campaign's existing exclusions, or send `excludeAny: []` to clear them. To replace exclusions, send the desired `excludeAny` list. An exclusions-only targeting update still requires `type`, `id` when applicable, and `includeAll` with a location.

Keep interface locale targeting consistent with the campaign's locale. Changing the criteria's name doesn't rename a saved audience; use [Edit an audience](boost-targeting-and-audiences#edit-an-audience) for that operation.

Retrieve the current boost before previewing a targeting update. If the management patch omits `excludeAny` to preserve exclusions, explicitly include the current boost's `excludeAny` list in the Hydrate request, together with the proposed inclusion rules. Hydrate must preview the effective audience that Manage will save; omitting existing exclusions from the preview can change the forecast and political declaration requirement. When clearing or replacing exclusions, preview the same empty or replacement list that you send in the patch.

Preview the chosen targeting through Hydrate before saving and collect a political declaration when required. For EU targeting, display the mandatory consent using the [required wording and presentation](../../integrations/ads/account-structure/create-and-manage-campaigns#campaign-schema), clearly presented and checked by default before submitting the targeting change. Sending `NOT_POLITICAL` alone doesn't satisfy the consent requirement. An absent `politicalDeclarationRequired` field isn't a confirmed `false`. A successful management update isn't proof that a declaration isn't required. LinkedIn prohibits political advertising.

The management patch uses a direct enum string, such as `"politicalIntent":"NOT_POLITICAL"`, unlike Post's `{"value":"NOT_POLITICAL"}` action parameter. Omitting `politicalIntent` preserves the current declaration. Don't delete `targetingCriteria` or `politicalIntent` with `$delete`.

Important

Political intent declaration is a legal requirement when targeting EU countries. For more information, see [Political advertising in the European Union](https://www.linkedin.com/help/lms/answer/a8013156).

Declaring `POLITICAL` doesn't itself end the boost or prevent managing and updating the campaign. This API behavior doesn't override LinkedIn's prohibition on political advertising or imply approval to serve the ad.

### Sample update request

This example uses `USER_AUDIENCE` with saved-audience ID `12345` and preserves existing exclusions by omitting `excludeAny`.

# [http](#tab/http)
```http
POST https://api.linkedin.com/rest/memberBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
X-RestLi-Method: PARTIAL_UPDATE
Content-Type: application/json

{
  "patch": {
    "$set": {
      "targetingCriteria": {
        "type": "USER_AUDIENCE",
        "id": 12345,
        "includeAll": [
          {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:103644278"}]},
          {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
        ]
      },
      "politicalIntent": "NOT_POLITICAL"
    }
  }
}
```

# [curl](#tab/curl)
```curl
curl -X POST 'https://api.linkedin.com/rest/memberBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0' \
-H 'X-RestLi-Method: PARTIAL_UPDATE' \
-H 'Content-Type: application/json' \
--data '{
  "patch": {
    "$set": {
      "targetingCriteria": {
        "type": "USER_AUDIENCE",
        "id": 12345,
        "includeAll": [
          {"facetUrn": "urn:li:adTargetingFacet:locations", "anyOf": [{"urn": "urn:li:geo:103644278"}]},
          {"facetUrn": "urn:li:adTargetingFacet:interfaceLocales", "anyOf": [{"urn": "urn:li:locale:en_US"}]}
        ]
      },
      "politicalIntent": "NOT_POLITICAL"
    }
  }
}'
```

---

For a Company Page boost, use `/rest/organizationBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321` with the same headers and body. Replace the sample account, campaign, saved-audience ID, and targeting with the boost's actual values.

A successful update returns `204 No Content` with no body. Retrieve the boost again to verify its saved configuration.

## Delete a boost

DELETE removes the boost; it doesn't pause it. Both resources require `account`. Company Page DELETE doesn't require an `organization` query parameter.

### Sample delete request

# [http](#tab/http)
```http
DELETE https://api.linkedin.com/rest/organizationBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321
Authorization: Bearer {access_token}
Linkedin-Version: 202611
X-Restli-Protocol-Version: 2.0.0
```

# [curl](#tab/curl)
```curl
curl -X DELETE 'https://api.linkedin.com/rest/organizationBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321' \
-H 'Authorization: Bearer {access_token}' \
-H 'Linkedin-Version: 202611' \
-H 'X-Restli-Protocol-Version: 2.0.0'
```

---

For a member boost, use `/rest/memberBoostManage/222222222?account=urn%3Ali%3AsponsoredAccount%3A987654321` instead.

A successful deletion returns `204 No Content` with no body. Authorization and campaign deletion restrictions still apply.

## Earlier management flow

Version `202610` uses Init with `campaignUrn` and `accountUrn` to load existing boost details, and `memberBoostCampaign` or `organizationBoostCampaign` to delete a boost.

In version `202611`, both Member and Company Page Init continue to accept optional `campaignUrn` and `accountUrn` action parameters. Init returns lifecycle `status` when a campaign is supplied, and `campaignUrn` can be present in the response. These Init fields remain supported.

The legacy `memberBoostCampaign` and `organizationBoostCampaign` delete resources are deprecated but remain available in versions `202610` and `202611`. For version `202611` and later, use `DELETE /rest/memberBoostManage/{campaignId}` or `DELETE /rest/organizationBoostManage/{campaignId}`, with the required `account` query parameter.

## API errors

| HTTP status | Condition | Resolution |
| --- | --- | --- |
| 400 | Malformed account, post, or organization input; malformed patch; or deletion of `targetingCriteria` or `politicalIntent`. | Correct the input described in the response. Use `$set` for editable fields. |
| 400 | A targeting update omits `type`, omits `id` when `type` is `USER_AUDIENCE`, or omits `includeAll` with a location. | Include the required targeting fields, even when changing only exclusions. |
| 403 | The caller isn't authorized for the boost. | Check the permission and member's access to the selected context and account. |
| 404 | The service can't find a referenced entity. | Verify the campaign, account, and, for GET, post and organization. |
| 422 | A management precondition isn't met, or an entity conflicts with the operation. | Resolve the condition described in the service message before retrying. |
| 500 | The service can't complete the request. | Retry later; contact Developer Support if it persists. |

Authentication and rate-limit failures can also occur before the management operation runs. Use a valid token and respect retry guidance in rate-limit responses.