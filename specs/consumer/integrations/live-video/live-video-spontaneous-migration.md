# Spontaneous Live Events Migration Guide - LinkedIn | Microsoft Learn

We are consolidating our Live Events API around a single flow: Scheduled Live Events. Everything, whether the event will go live at a specific time or immediately, will now be created and managed under the scheduled live flow. We are retiring the spontaneous live events flow, moving to a single flow that gives everyone a consistent API surface and allows consolidation of logic around a single integration path.

## What's Changing

The Live Events API has historically supported two paths: spontaneous and scheduled. The scheduled flow is already the primary path for most of our creators. We are now standardizing on it for all use cases, regardless of when the event will go live.

Going forward, only the scheduled live flow will be supported. You can use the same scheduled flow with `scheduledAt` set to 1 minute from now to provide continued support for the "go live now" use case.

The following table summarizes the key differences between the two flows:

| Aspect | Spontaneous Flow (Deprecated) | Scheduled Flow (New Standard) |
| --- | --- | --- |
| Steps | `/liveAssetActions` (register) → `/assets` (poll) → `/ugcPosts` → `/liveAssetActions` (end) | `/assets` (upload image) → `/liveVideos` → `/ugcPosts` → `/liveAssetActions` (register) → `/assets` (poll) → `/liveVideos` (link asset) → `/liveAssetActions` (end) |
| `shareMediaCategory` | `LIVE_VIDEO` | `URN_REFERENCE` |
| Media URN in Post | `urn:li:digitalmediaAsset:...` | `urn:li:liveVideo:...` |
| `distribution` field | Not required | Required (`feedDistribution`, `distributedViaFollowFeed`) |
| Post-registration step | None | Must PATCH `liveVideo` with registered asset |
| New APIs | None | `POST /liveVideos`, `POST /liveVideos/:id` (PATCH) |

![Spontaneous live event flow](../../../media/live-video-spontaneous-flow.png)

![Scheduled live event flow](../../../media/live-video-scheduled-flow.png)

## Deprecated Flow: Spontaneous Live Events

This is the flow being retired. It is provided here as reference for partners currently using this integration path.

### Step 1: Register the Live Event

#### Request

```http
POST https://api.linkedin.com/v2/liveAssetActions?action=register
```

#### Sample Request Body

```json
{
  "registerLiveEventRequest": {
    "owner": "urn:li:person:12345",
    "recipes": ["urn:li:digitalmediaRecipe:feedshare-live-video"],
    "region": "WEST_US"
  }
}
```

#### Sample Response

```json
{
  "value": {
    "asset": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q",
    "ingestUrls": [
      {
        "url": "rtmps://live-ingest.linkedin.com:443/live/abc123def456",
        "ingestProtocol": "RTMPS"
      },
      {
        "url": "rtmp://live-ingest.linkedin.com:1935/live/abc123def456",
        "ingestProtocol": "RTMP"
      }
    ],
    "previewUrls": [
      "https://live-preview.linkedin.com/preview/abc123def456.m3u8"
    ]
  }
}
```

### Step 2: Start RTMP(s) Ingestion

Use one of the returned ingest URLs and stream to it. Ingestion must start within 1 hour of registration and within 120 seconds of receiving the URLs.

### Step 3: Check Recipe Status (Optional but Recommended)

#### Request

```http
GET https://api.linkedin.com/v2/assets/C5524AQFazrOYw4_q2Q
```

Wait until the asset's recipe status is `AVAILABLE` before creating the post.

### Step 4: Create UGC Post (Live Video)

#### Request

```http
POST https://api.linkedin.com/v2/ugcPosts
```

#### Sample Request Body

```json
{
  "author": "urn:li:person:12345",
  "lifecycleState": "PUBLISHED",
  "specificContent": {
    "com.linkedin.ugc.ShareContent": {
      "media": [
        {
          "media": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q",
          "status": "READY"
        }
      ],
      "shareCommentary": {
        "attributes": [],
        "text": "Join us as we live stream!"
      },
      "shareMediaCategory": "LIVE_VIDEO"
    }
  },
  "visibility": {
    "com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC"
  }
}
```

#### Sample Response

```
HTTP/2 201
x-li-responseorigin: RGW
location: /ugcPosts/urn:li:ugcPost:6676519700211556352
x-restli-id: urn:li:ugcPost:6676519700211556352
x-restli-protocol-version: 2.0.0
```

```json
{
    "id": "urn:li:ugcPost:6676519700211556352"
}
```

### Step 5: End the Live Event

After the stream ends:

#### Request

```http
POST https://api.linkedin.com/v2/liveAssetActions?action=end
```

#### Sample Request Body

```json
{
  "asset": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q"
}
```

## New Flow: Scheduled Live Events

This is the flow all partners must migrate to. For more details, see [Scheduled Live Events](live-video-scheduled-live).

Note

To replicate the spontaneous "go live now" experience, set `scheduledAt` to 1 minute in the future (`currentTimeMs + 60000`).

### Step 1: Upload Announcement Image (Optional)

If you want a custom announcement image, use `POST /assets?action=registerUpload` and then upload to the returned `uploadUrl`. Otherwise, skip this step; a placeholder image will be used.

#### Request

```http
POST https://api.linkedin.com/v2/assets?action=registerUpload
```

#### Sample Request Body

```json
{
  "registerUploadRequest": {
    "recipes": [
      "urn:li:digitalmediaRecipe:video-liveannouncement-image"
    ],
    "owner": "urn:li:person:12345",
    "serviceRelationships": [
      {
        "relationshipType": "OWNER",
        "identifier": "urn:li:userGeneratedContent"
      }
    ]
  }
}
```

### Step 2: Create Scheduled liveVideo

Important

For "go live now" behavior, set `scheduledAt` to 1 minute in the future. Example: `scheduledAt = currentTimeMs + 60000`.

#### Request

```http
POST https://api.linkedin.com/v2/liveVideos
```

#### (Member Profile) Sample Request Body

```json
{
  "author": {
    "member": "urn:li:person:12345"
  },
  "scheduledAt": 1740000060000,
  "name": "Live now"
}
```

#### (Organization) Sample Request Body

```json
{
  "author": {
    "organization": "urn:li:organization:0000"
  },
  "scheduledAt": 1740000060000,
  "name": "Live now"
}
```

#### Sample Response

```
HTTP/2 201
x-li-responseorigin: RGW
location: /liveVideos/7298765432109876543
x-restli-id: 7298765432109876543
x-restli-protocol-version: 2.0.0
```

```json
{
  "id": 7298765432109876543,
  "scheduledAt": 1740000060000,
  "announcementImage": {
    "media": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q",
    "title": {
      "text": "My live event announcement image",
      "inferredLocale": "en_US"
    }
  },
  "liveVideoAsset": null,
  "state": "PRE_LIVE",
  "ugcPost": null,
  "name": "My Scheduled Live Event",
  "isSpontaneous": false,
  "created": {
    "actor": "urn:li:member:12345",
    "time": 1740000000000
  },
  "lastModified": {
    "actor": "urn:li:member:12345",
    "time": 1740000000000
  }
}
```

### Step 3: Create Announcement Post

Create the post that will show the scheduled (or "about to go live") event. Use the `liveVideo` URN, not the asset URN.

#### Request

```http
POST https://api.linkedin.com/v2/ugcPosts
```

#### Sample Request Body

```json
{
  "author": "urn:li:person:12345",
  "lifecycleState": "PUBLISHED",
  "specificContent": {
    "com.linkedin.ugc.ShareContent": {
      "media": [
        {
          "media": "urn:li:liveVideo:7298765432109876543",
          "status": "READY"
        }
      ],
      "shareCommentary": {
        "attributes": [],
        "text": "Join us as we live stream!"
      },
      "shareMediaCategory": "URN_REFERENCE"
    }
  },
  "visibility": {
    "com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC"
  },
  "distribution": {
    "feedDistribution": "MAIN_FEED",
    "externalDistributionChannels": [],
    "distributedViaFollowFeed": true
  }
}
```

#### Sample Response

```
HTTP/2 201
x-li-responseorigin: RGW
location: /ugcPosts/urn:li:ugcPost:6676519700211556352
x-restli-id: urn:li:ugcPost:6676519700211556352
x-restli-protocol-version: 2.0.0
```

```json
{
    "id": "urn:li:ugcPost:6676519700211556352"
}
```

### Step 4: Register Live Event Asset

When ready to go live, register the live event asset. This step is unchanged from the spontaneous flow.

#### Request

```http
POST https://api.linkedin.com/v2/liveAssetActions?action=register
```

#### Sample Request Body

```json
{
  "registerLiveEventRequest": {
    "owner": "urn:li:person:12345",
    "recipes": ["urn:li:digitalmediaRecipe:feedshare-live-video"],
    "region": "WEST_US"
  }
}
```

#### Sample Response

```json
{
  "value": {
    "asset": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q",
    "ingestUrls": [
      {
        "url": "rtmps://live-ingest.linkedin.com:443/live/abc123def456",
        "ingestProtocol": "RTMPS"
      },
      {
        "url": "rtmp://live-ingest.linkedin.com:1935/live/abc123def456",
        "ingestProtocol": "RTMP"
      }
    ],
    "previewUrls": [
      "https://live-preview.linkedin.com/preview/abc123def456.m3u8"
    ]
  }
}
```

### Step 5: Begin RTMP(s) Ingestion

Start streaming to one of the returned ingest URLs.

### Step 6: Update liveVideo with Registered Asset

Poll `GET https://api.linkedin.com/v2/assets/C5524AQFazrOYw4_q2Q` until the recipe status is `AVAILABLE`. Then link the live asset to the scheduled liveVideo.

Note

Use the `liveVideo` id from Step 2 and the asset URN from Step 4. A `204` response indicates success; the announcement post will now show the live stream.

#### Request

```http
POST https://api.linkedin.com/v2/liveVideos/7298765432109876543
```

#### Sample Request Body

```json
{
  "patch": {
    "$set": {
      "liveVideoAsset": {
        "media": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q"
      }
    }
  }
}
```

### Step 7: End the Live Event

This step is unchanged from the spontaneous flow.

#### Request

```http
POST https://api.linkedin.com/v2/liveAssetActions?action=end
```

#### Sample Request Body

```json
{
  "asset": "urn:li:digitalmediaAsset:C5524AQFazrOYw4_q2Q"
}
```