# Images API (/profileImages) - LinkedIn | Microsoft Learn

The Images API enables authenticated partner applications to upload and fetch image assets that can be attached to [Profile Components API](profile-components?context=linkedin/consumer/context) deliverables (for example, project media).

Partners upload images using a two-step process:

1. Call `initializeUpload` to register the upload and receive a temporary `uploadUrl` along with the image's read-only `ImageUrn`.
2. Upload the raw image bytes to that `uploadUrl`.

Supported formats are JPG, GIF, and PNG, with a maximum of 36,152,320 pixels. GIFs support up to 250 frames.

The Images API supports `initializeUpload`, get, and batch get operations.

Important

This API is currently in **Closed Beta**. Access is by invite-only from the LinkedIn Business Development team. See [Getting Started](../getting-started) for enrollment details.

The Images API is scheduled to launch in **early September 2026**.

## Endpoint

```http
https://api.linkedin.com/rest/profileImages
```

## Methods

- POST – Initialize Image Upload
- PUT – Upload the Image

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

### Image Object

| Field | Format | Description | Required |
| --- | --- | --- | --- |
| `id` | `ImageUrn` | Unique, read-only URN for the image. Returned from `initializeUpload`. | Yes |
| `owner` | URN | The member (`urn:li:person`) that owns this image asset. | Yes |
| `status` | MediaStatus | Processing status of the image: `WAITING_UPLOAD`, `PROCESSING`, `PROCESSING_FAILED`, or `AVAILABLE`. | No |
| `downloadUrl` | URL | Public URL to download/view the image. Empty if the image isn't available, failed processing, and so on. | No |
| `downloadUrlExpiresAt` | Time | Milliseconds since epoch (1970-01-01 00:00 UTC) when `downloadUrl` expires. | No |
| `aspectRatioHeight` | float | The aspect ratio height of the image (for example, `9` for 16:9). Empty if the image isn't available. | No |
| `aspectRatioWidth` | float | The aspect ratio width of the image (for example, `16` for 16:9). Empty if the image isn't available. | No |

## POST – Initialize Image Upload

Registers an image upload and returns a temporary upload URL along with the image's URN.

```http
POST https://api.linkedin.com/rest/profileImages?action=initializeUpload
```

### Sample Request

```bash
curl --location --request POST 'https://api.linkedin.com/rest/profileImages?action=initializeUpload' \
  -H 'LinkedIn-Version: 202608' \
  -H 'X-Restli-Protocol-Version: 2.0.0' \
  -H 'Authorization: ******'
```

### Sample Response

```json
{
  "image": "urn:li:image:C4E10AQ",
  "uploadUrl": "https://www.linkedin.com/dms-uploads/C4E10AQ/uploaded-image/0?...",
  "uploadUrlExpiresAt": 1650567510704
}
```

## PUT – Upload the Image

Uploads the raw image bytes to the `uploadUrl` returned from `initializeUpload`.

### Sample Request

```bash
curl --location --upload-file ./project-screenshot.png \
  --header 'Authorization: ******' \
  '{uploadUrl from the previous step}'
```

## Error Codes

| HTTP Status | Description | Resolution |
| --- | --- | --- |
| `400` | Bad request. The uploaded file doesn't match a supported format or exceeds the maximum pixel count. | Verify the image is JPG, GIF, or PNG and within the 36,152,320 pixel limit (250 frames for GIFs). |
| `401` | Unauthorized. The access token is invalid or expired. | Refresh the access token using the refresh token flow. |
| `403` | Forbidden. The application does not have the required `rw_credibilitySignals` scope. | Ensure the member has granted consent and the scope is present in the token. |
| `404` | The specified image URN was not found. | Verify the URN returned from the `initializeUpload` response. |
| `426` | Upgrade Required. The specified `LinkedIn-Version` is deprecated or expired. | Update the request to use a currently supported `LinkedIn-Version` value. |
| `429` | Too many requests. The application has exceeded its daily rate limit. | Reduce request frequency. Contact your LinkedIn technical contact to review rate limit allocations. |
| `500` | Unhandled service error. | Retry with exponential backoff. Contact LinkedIn API support if the issue persists. |

For general API error handling guidance, see the [LinkedIn API Error Handling Guide](../../../../shared/api-guide/concepts/error-handling?context=linkedin/consumer/context).

## Related Resources

- **[Overview](../overview)** – Product overview and use cases
- **[Getting Started](../getting-started)** – OAuth setup and token generation
- **[Profile Components API](profile-components?context=linkedin/consumer/context)** – Create and manage deliverables that reference uploaded images
- **[Documents API](documents?context=linkedin/consumer/context)** – Upload document assets to attach to a project's media
- **[FAQ](../faq)** – Rate limits, data storage, and integration questions
- **[Certification](../certification)** – Required test cases for production access
- **[Authorization Code Flow](../../../../shared/authentication/authorization-code-flow?context=linkedin/consumer/context)** – 3-legged OAuth implementation