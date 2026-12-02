# Profile Components API (/profileComponents) - LinkedIn | Microsoft Learn

The Profile Components API enables authenticated partner applications to create and manage deliverables associated with a member's connected apps. A deliverable represents a piece of work or supporting evidence that demonstrates a member's capabilities or activity with a partner's product. Deliverables support app-related projects and, starting in `LinkedIn-Version``202609`, positions (work experience entries).

Each `ProfileComponent` is identified by a read-only `ProfileComponentUrn` and contains an `entity` field whose shape depends on the component type. The supported entity types are:

- `project` — an app-related project deliverable, including a title, description, start and end dates, and any associated media.
- `position` — a work experience (position) entry. Available starting `LinkedIn-Version``202609`. See Position Object.

Note

`education` and `skill` components are read-only: you can retrieve them with batch get and the `myComponents` finder, but create and update requests for these types return `501 Not Implemented`. Reads of `skill` and `languageScore` components require the September 2026 override version, which you select by sending `LinkedIn-Version: 202609.02`. Earlier versions, including the monthly `202609`, return `501 Not Implemented` for these types. See Required Headers. This page does not yet document the `education`, `skill`, and `languageScore` entity fields.

Each project is associated with a parent connected app, identified by `profileCredibilitySignalUrn`. This field identifies the [Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context) entity that the deliverable belongs to.

A project's `media` array can reference images or documents previously uploaded through the [Images API](images?context=linkedin/consumer/context) or [Documents API](documents?context=linkedin/consumer/context), or an external URL. Use the media identifier (`ImageUrn` or `DocumentUrn`) returned by those APIs when populating a `Media` entry. A project can include multiple images or documents, but can contain at most one URL.

Important

This API is currently in **Closed Beta**. Access is by invite-only from the LinkedIn Business Development team. See [Getting Started](../getting-started) for enrollment details.

The Profile Components API is scheduled to launch in **early September 2026**.

## Endpoint

```http
https://api.linkedin.com/rest/profileComponents
```

## Methods

- POST – Batch Create Profile Components
- GET – Get a Profile Component by ID
- GET – Batch Get Profile Components
- POST – Partially Update a Profile Component
- DELETE – Batch Delete Profile Components

## Required Headers

All requests must include the following headers:

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `******` | OAuth 2.0 access token with `rw_credibilitySignals` scope, or `r_profile_context` for unrestricted reads (`project` and `position`) and `w_profile_context` for writes restricted to `position` components. |
| `LinkedIn-Version` | `202608` (`202609` or later required for `position`; `202609.02` required for `skill` and `languageScore` reads) | API version. The `YYYYMM.NN` form selects an override cut of that month, for example `202609.02` for the second September 2026 cut. |
| `X-Restli-Protocol-Version` | `2.0.0` | Rest.li protocol version |
| `X-RestLi-Method` | `BATCH_CREATE`, `BATCH_GET`, or `BATCH_DELETE` | Required on batch requests. Set it to the batch method being called. |

Note

`rw_credibilitySignals` permits reads and writes for all implemented component types (`project` and `position`). `r_profile_context` permits reads without type restriction; `w_profile_context` permits writes only when every component in the request is a `position` component.

## Schema

### ProfileComponent Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `urn` | `ProfileComponentUrn` | Read-only identifier for this profile component. | Yes |
| `entity` | ProfileComponentEntity | The underlying data for this profile component, whose shape depends on the component's type (for example, project details for a Project component). | Yes |

### ProfileComponentEntity Object

| Field | Format | Description |
| --- | --- | --- |
| `project` | Project | Represents a Project profile component. |
| `position` | Position | Represents a Position profile component. Available starting `LinkedIn-Version``202609`. |

Note

The schema (as of `LinkedIn-Version``202609`) also defines `education`, `languageScore`, and `skill` members. `education` and `skill` are readable but not writable through this API. This page does not yet document their fields.

### Project Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `title` | MultiLocaleString | Title of the project. See [MultiLocaleString](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalestring). | Yes |
| `description` | MultiLocaleRichText | Description of the project. See [MultiLocaleRichText](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalerichtext). | No |
| `startMonthYear` | Date | Month and year the project was started. See [Date](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#date). | No |
| `endMonthYear` | Date | Month and year the project ended. See [Date](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#date). | No |
| `media` | array[Media] | Media entries (images, documents, or links) associated with the project. See Media object. | No |
| `created` | long | Read-only timestamp (epoch millis) when the project was created. | No |
| `lastModified` | long | Read-only timestamp (epoch millis) when the project was last modified. | No |
| `connectedApplicationAttributes` | ConnectedApplicationAttributes | Identifies the connected app details associated with this project. | No |
| `activityMetrics` | array[ActivityMetric] | Latest approved Activity metrics associated with the Project. The array may contain at most two metrics. See [Activity Metrics](activity-metrics?context=linkedin/consumer/context) for the field schema and usage. | No |

### ConnectedApplicationAttributes Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `profileCredibilitySignalUrn` | `ProfileCredibilitySignalUrn` | URN of the [connected app](credibility-signal-v2?context=linkedin/consumer/context) associated with this entity. | Yes |

### Position Object

> 
> Available starting `LinkedIn-Version``202609`.

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `title` | MultiLocaleString | Job title of the position. See [MultiLocaleString](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalestring). | Yes |
| `companyName` | MultiLocaleString | Name of the company/organization for the position, as entered by the member. | Yes |
| `companyNameMemberInput` | boolean | `true` if `companyName` was directly entered/selected by the member, as opposed to being defaulted or inferred. | No |
| `companyUrn` | `OrganizationUrn` | URN of the company/organization associated with this position, when it can be resolved to a known organization on LinkedIn. | No |
| `description` | MultiLocaleRichText | Description of the position. See [MultiLocaleRichText](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalerichtext). | No |
| `startMonthYear` | Date | Month and year the position was started. See [Date](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#date). | No |
| `endMonthYear` | Date | Month and year the position ended. | No |
| `location` | MultiLocaleString | Location associated with the position. | No |
| `employmentStatusUrn` | `EmploymentStatusUrn` | URN identifying the employment status connecting the title and the company for this position (for example, permanent or contract). | No |
| `promotionIndicated` | boolean | `true` if the member has indicated that this position represents a promotion. | No |
| `created` | long | Read-only timestamp (epoch millis) when the position was created. | No |
| `lastModified` | long | Read-only timestamp (epoch millis) when the position was last modified. | No |

### Media Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `content` | union[`image`: `ImageUrn`, `document`: `DocumentUrn`, `url`: `Url`] | The media content, which can be a previously uploaded image, a previously uploaded document, or an external URL. | Yes |
| `title` | MultiLocaleString | Title of the media. See [MultiLocaleString](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalestring). | No |
| `description` | MultiLocaleString | Description of the media. See [MultiLocaleString](../../../../shared/references/v2/object-types?context=linkedin/consumer/context#multilocalestring). | No |
| `previewImage` | `ImageUrn` | Thumbnail image for the media. Currently supported only when `content` is a URL. | No |

## POST – Batch Create Profile Components

Creates one or more profile components (deliverables) associated with a member's connected app.

```http
POST https://api.linkedin.com/rest/profileComponents
```

### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents' \
  -H 'LinkedIn-Version: 202608' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'X-RestLi-Method: BATCH_CREATE' \
  -H 'Authorization: ******' \
  -H 'Content-Type: application/json' \
  --data '{
    "elements": [
      {
        "entity": {
          "project": {
            "title": {
              "localized": {
                "en_US": "Partner Integration Rebuild"
              }
            },
            "description": {
              "localized": {
                "en_US": {
                  "rawText": "Rebuilt the partner'"'"'s core integration workflow."
                }
              }
            },
            "startMonthYear": {
              "month": 1,
              "year": 2026
            },
            "media": [
              {
                "content": {
                  "image": "urn:li:image:C4E10AQ"
                }
              },
              {
                "content": {
                  "url": "https://example.com/project"
                },
                "previewImage": "urn:li:image:D5F20BQ"
              }
            ],
            "connectedApplicationAttributes": {
              "profileCredibilitySignalUrn": "urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)"
            }
          }
        }
      }
    ]
  }'
```

### Sample Response

```http
HTTP/1.1 200 OK
```

```json
{
  "elements": [
    {
      "status": 201,
      "id": "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))"
    }
  ]
}
```

### Sample Request — Position

Available starting `LinkedIn-Version``202609`. Creating a `position` component requires the `rw_credibilitySignals` scope, or `w_profile_context` when the request contains only `position` components.

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents' \
  -H 'LinkedIn-Version: 202609' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'X-RestLi-Method: BATCH_CREATE' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Content-Type: application/json' \
  --data '{
    "elements": [
      {
        "entity": {
          "position": {
            "title": {
              "localized": {
                "en_US": "Senior Software Engineer"
              }
            },
            "companyName": {
              "localized": {
                "en_US": "Example Corp"
              }
            },
            "companyNameMemberInput": true,
            "startMonthYear": {
              "month": 3,
              "year": 2024
            }
          }
        }
      }
    ]
  }'
```

### Sample Response — Position

```http
HTTP/1.1 200 OK
```

```json
{
  "elements": [
    {
      "status": 201,
      "id": "urn:li:profileComponent:(POSITION,urn:li:position:(urn:li:person:DfQ3IP5,456))"
    }
  ]
}
```

## GET – Get a Profile Component by ID

Retrieves a profile component by its URN.

```http
GET https://api.linkedin.com/rest/profileComponents/{PROFILE_COMPONENT_URN}
```

### Sample Request

```bash
curl -X GET 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  -H 'LinkedIn-Version: 202608' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Authorization: ******'
```

### Sample Response

```json
{
  "urn": "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))",
  "entity": {
    "project": {
      "title": {
        "localized": {
          "en_US": "Partner Integration Rebuild"
        }
      },
      "description": {
        "localized": {
          "en_US": {
            "rawText": "Rebuilt the partner's core integration workflow."
          }
        }
      },
      "startMonthYear": {
        "month": 1,
        "year": 2026
      },
      "media": [
        {
          "content": {
            "image": "urn:li:image:C4E10AQ"
          }
        },
        {
          "content": {
            "url": "https://example.com/project"
          },
          "previewImage": "urn:li:image:D5F20BQ"
        }
      ],
      "connectedApplicationAttributes": {
        "profileCredibilitySignalUrn": "urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)"
      }
    }
  }
}
```

## GET – Batch Get Profile Components

Retrieves Profile Components identified by their `ProfileComponentUrn`s. A request may contain up to 10 URNs. Each requested URN is reported independently, so a failure for one Profile Component does not prevent successful Profile Components from being returned.

```http
GET https://api.linkedin.com/rest/profileComponents?ids=List({PROFILE_COMPONENT_URN},...)
```

### Sample Request

```bash
curl -X GET 'https://api.linkedin.com/rest/profileComponents?ids=List(urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29)' \
  --header 'LinkedIn-Version: 202608' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: BATCH_GET' \
  --header 'Authorization: ******'
```

### Sample Response

```http
HTTP/1.1 200 OK
```

```json
{
  "statuses": {
    "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))": 200
  },
  "results": {
    "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))": {
      "urn": "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))",
      "entity": {
        "project": {
          "title": {
            "localized": {
              "en_US": "Partner Integration Rebuild"
            }
          },
          "description": {
            "localized": {
              "en_US": {
                "rawText": "Rebuilt the partner's core integration workflow."
              }
            }
          },
          "startMonthYear": {
            "month": 1,
            "year": 2026
          },
          "connectedApplicationAttributes": {
            "profileCredibilitySignalUrn": "urn:li:profileCredibilitySignal:(0,APP::urn:li:standardizedProduct:123::user1)"
          },
          "created": 1787884583126,
          "lastModified": 1787884583126
        }
      }
    }
  },
  "errors": {}
}
```

Successful values are returned in `results` with their HTTP status in `statuses`. Any per-URN failures are returned in `errors` under the corresponding `ProfileComponentUrn`.

## POST – Partially Update a Profile Component

Updates selected fields without replacing fields that are not named in the patch. Patches must target whole fields directly under `entity.project` or `entity.position`, matching the component type of the target URN. Use `$set` to replace a field and `$delete` to remove a field.

The currently writable Project fields are `title`, `description`, `startMonthYear`, `endMonthYear`, `media`, `connectedApplicationAttributes`, and `activityMetrics`.

The currently writable Position fields are `title`, `companyName`, `companyNameMemberInput`, `companyUrn`, `description`, `startMonthYear`, `endMonthYear`, `location`, `employmentStatusUrn`, and `promotionIndicated`.

```http
POST https://api.linkedin.com/rest/profileComponents/{PROFILE_COMPONENT_URN}
```

### Set a Project field

The following request replaces the complete `title` field. Fields not named in the patch remain unchanged.

#### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: 202608' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$set": {
            "title": {
              "localized": {
                "en_US": "Updated Partner Integration"
              }
            }
          }
        }
      }
    }
  }'
```

#### Sample Response

```http
HTTP/1.1 204 No Content
```

### Delete a Project field

The following request removes the complete `description` field while preserving all other Project fields.

#### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/profileComponents/urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29' \
  --header 'LinkedIn-Version: 202608' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: PARTIAL_UPDATE' \
  --header 'Authorization: ******' \
  --header 'Content-Type: application/json' \
  --data '{
    "patch": {
      "entity": {
        "project": {
          "$delete": [
            "description"
          ]
        }
      }
    }
  }'
```

#### Sample Response

```http
HTTP/1.1 204 No Content
```

### Partial-update rules

| Rule | Description |
| --- | --- |
| Whole-field updates | Set or delete the complete Project field. Patches below a Project field, such as updating only `title.localized.en_US`, are not supported. |
| Unmasked fields | Any field not selected by `$set` or `$delete` remains unchanged. |
| Contradictory operations | A request cannot set and delete the same field. |
| Read-only fields | `urn`, `created`, and `lastModified` are server-owned and cannot be updated. |
| Empty patches | A patch must set or delete at least one writable field. |

## DELETE – Batch Delete Profile Components

Deletes Profile Components identified by their `ProfileComponentUrn`s. A request may contain up to 10 URNs. LinkedIn verifies that each Profile Component belongs to the authenticated member. Each requested URN is reported independently, so one failure does not prevent other valid Profile Components from being deleted.

```http
DELETE https://api.linkedin.com/rest/profileComponents?ids=List({PROFILE_COMPONENT_URN},...)
```

### Sample Request

```bash
curl -X DELETE 'https://api.linkedin.com/rest/profileComponents?ids=List(urn%3Ali%3AprofileComponent%3A%28PROJECT%2Curn%3Ali%3Aproject%3A%28urn%3Ali%3Aperson%3ADfQ3IP5%2C123%29%29)' \
  --header 'LinkedIn-Version: 202608' \
  --header 'X-Restli-Protocol-Version: 2.0.0' \
  --header 'X-RestLi-Method: BATCH_DELETE' \
  --header 'Authorization: ******'
```

### Sample Response

```http
HTTP/1.1 200 OK
```

```json
{
  "results": {
    "urn:li:profileComponent:(PROJECT,urn:li:project:(urn:li:person:DfQ3IP5,123))": {
      "status": 204
    }
  },
  "errors": {}
}
```

A successfully deleted Profile Component has a per-URN status of `204`. Any per-URN failures are returned in `errors` under the corresponding `ProfileComponentUrn`.

## Error Codes

| HTTP Status | Description | Resolution |
| --- | --- | --- |
| `400` | Bad request. A required parameter is missing or malformed. | Verify that the `entity.project` or `entity.position` object and its required fields (for example, `title`) are present and correctly formatted. |
| `401` | Unauthorized. The access token is invalid or expired. | Refresh the access token using the refresh token flow. |
| `403` | Forbidden. The application does not have the required scope for the requested operation. | For reads, ensure the token has `rw_credibilitySignals` or `r_profile_context` (both are type-unrestricted). For writes, ensure the token has `rw_credibilitySignals`, or `w_profile_context` with every component in the request being a `position` component. |
| `404` | The specified profile component URN was not found. | Verify the URN returned from the batch create response. |
| `426` | Upgrade Required. The specified `LinkedIn-Version` is deprecated or expired. | Update the request to use a currently supported `LinkedIn-Version` value. |
| `429` | Too many requests. The application has exceeded its daily rate limit. | Reduce request frequency. Contact your LinkedIn technical contact to review rate limit allocations. |
| `500` | Unhandled service error. | Retry with exponential backoff. Contact LinkedIn API support if the issue persists. |
| `501` | Not Implemented. The request creates or updates an `education` or `skill` component, which are read-only. It is also returned for `skill` and `languageScore` reads on versions earlier than `202609.02`. | Omit `education` and `skill` entities from create and update requests. For `skill` and `languageScore` reads, send `LinkedIn-Version: 202609.02`. |

For general API error handling guidance, see the [LinkedIn API Error Handling Guide](../../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context).

## Related Resources

- **[Overview](../overview)** – Product overview and use cases
- **[Getting Started](../getting-started)** – OAuth setup and token generation
- **[Credibility Signal V2 API](credibility-signal-v2?context=linkedin/consumer/context)** – Create and manage a member's connected apps
- **[Images API](images?context=linkedin/consumer/context)** – Upload image assets to attach to a project's media
- **[Activity Metrics](activity-metrics?context=linkedin/consumer/context)** – Add partner-validated activity statistics to a Project
- **[FAQ](../faq)** – Rate limits, data storage, and integration questions
- **[Certification](../certification)** – Required test cases for production access
- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – 3-legged OAuth implementation