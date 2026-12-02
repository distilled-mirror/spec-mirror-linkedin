# Documents API (/profileDocuments) - LinkedIn | Microsoft Learn

The Documents API enables authenticated partner applications to upload document assets that can be attached to a [Profile Components API](profile-components?context=linkedin/consumer/context) deliverable (for example, project media).

Partners upload documents using the same two-step process as the [Images API](images?context=linkedin/consumer/context):

1. Call `initializeUpload` to register the upload and receive a temporary `uploadUrl` along with the document's read-only `DocumentUrn`.
2. Upload the raw document file to that `uploadUrl`.

The file size can't exceed 100MB or 300 pages. Supported file types are PPT, PPTX, DOC, DOCX, and PDF.

The Documents API supports `initializeUpload`, get, and batch get operations.

Important

This API is currently in **Closed Beta**. Access is by invite-only from the LinkedIn Business Development team. See [Getting Started](../getting-started) for enrollment details.

The Documents API is scheduled to launch in **early September 2026**.

## Endpoint

```http
https://api.linkedin.com/rest/profileDocuments
```

## Methods

- POST – Initialize Document Upload
- PUT – Upload the Document

Note

Get and batch get operations are also supported for this resource, following LinkedIn's standard Rest.li conventions.

## Required Headers

All requests must include the following headers:

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `******` | OAuth 2.0 access token with `rw_credibilitySignals` scope |
| `LinkedIn-Version` | `202608` | API version |
| `X-Restli-Protocol-Version` | `2.0.0` | Rest.li protocol version |

## Schema

### Document Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `id` | `DocumentUrn` | Unique, read-only URN for the document. Returned from `initializeUpload`. | Yes |
| `owner` | URN | The member (`urn:li:person`) that owns this document asset. | Yes |
| `status` | MediaStatus | Processing status of the document: `WAITING_UPLOAD`, `PROCESSING`, `PROCESSING_FAILED`, or `AVAILABLE`. | Yes |
| `downloadUrl` | URL | Public URL to download/view the document. Empty if the document isn't available. | No |
| `downloadUrlExpiresAt` | Time | Milliseconds since epoch (1970-01-01 00:00 UTC) when `downloadUrl` expires. | No |

## POST – Initialize Document Upload

Registers a document upload and returns a temporary upload URL along with the document's URN.

```http
POST https://api.linkedin.com/rest/profileDocuments?action=initializeUpload
```

### Sample Request

```bash
curl -X POST 'https://api.linkedin.com/rest/profileDocuments?action=initializeUpload' \
  -H 'LinkedIn-Version: 202608' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Authorization: ******'
```

### Sample Response

```json
{
  "value": {
    "uploadUrlExpiresAt": 1650567510704,
    "uploadUrl": "https://www.linkedin.com/dms-uploads/D5510AQHXjc/ads-uploadedDocument/0?...",
    "document": "urn:li:document:C5F10AQGKQg"
  }
}
```

## PUT – Upload the Document

Uploads the raw document file to the `uploadUrl` returned from `initializeUpload`.

### Sample Request

```bash
curl --location --upload-file ./project-plan.pdf \
  --header 'Authorization: ******' \
  '{uploadUrl from the previous step}'
```

## Error Codes

| HTTP Status | Description | Resolution |
| --- | --- | --- |
| `400` | Bad request. The uploaded file doesn't match a supported format or exceeds the maximum size/page count. | Verify the document is PPT, PPTX, DOC, DOCX, or PDF and within the 100MB / 300-page limit. |
| `401` | Unauthorized. The access token is invalid or expired. | Refresh the access token using the refresh token flow. |
| `403` | Forbidden. The application does not have the required `rw_credibilitySignals` scope. | Ensure the member has granted consent and the scope is present in the token. |
| `404` | The specified document URN was not found. | Verify the URN returned from the `initializeUpload` response. |
| `426` | Upgrade Required. The specified `LinkedIn-Version` is deprecated or expired. | Update the request to use a currently supported `LinkedIn-Version` value. |
| `429` | Too many requests. The application has exceeded its daily rate limit. | Reduce request frequency. Contact your LinkedIn technical contact to review rate limit allocations. |
| `500` | Unhandled service error. | Retry with exponential backoff. Contact LinkedIn API support if the issue persists. |

For general API error handling guidance, see the [LinkedIn API Error Handling Guide](../../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context).

## Related Resources

- **[Overview](../overview)** – Product overview and use cases
- **[Getting Started](../getting-started)** – OAuth setup and token generation
- **[Profile Components API](profile-components?context=linkedin/consumer/context)** – Create and manage deliverables that reference uploaded documents
- **[Images API](images?context=linkedin/consumer/context)** – Upload image assets to attach to a project's media
- **[FAQ](../faq)** – Rate limits, data storage, and integration questions
- **[Certification](../certification)** – Required test cases for production access
- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – 3-legged OAuth implementation