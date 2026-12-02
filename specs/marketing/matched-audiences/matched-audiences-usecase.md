# Matched Audiences Usecases - LinkedIn | Microsoft Learn

## Overview

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

Matched Audiences is a set of targeting capabilities that allow advertisers to combine LinkedIn’s data with their own, ensuring they reach the right audiences on the platform. This enables effective audience segmentation and refined ad targeting.

Subject to members' preferences, LinkedIn Matched Audiences are custom audience segments you can use as targeting selections in your advertising campaigns. With Matched Audiences, you can:

- Upload a list of companies or contacts (one-time transfer).
- Stream a set of companies or contacts (continuous sync).
- Retarget member accounts that:
- Visited a page on your website.
- Engaged with your single image ad.
- Engaged with your document ad.
- Viewed your video ad.
- Opened or submitted your Lead Gen Form.
- Opened a conversation or clicked on any conversation ad call-to-action (CTA).
- Engaged with your Company Page.
- Responded to your LinkedIn Event.
- Connected through Conversions API.

## Why

Partners and end-users require these use cases for the following reasons:

- Account-Based Marketing (ABM): Target high-value accounts with precision.
- Contact Targeting: Engage specific individuals using their professional or personal email addresses.
- Website Retargeting: Re-engage users who have visited your website with tailored ads.

## Permissions

Applications must have an access token with the following permissions:

- `rw_dmp_segments` (For DMP Segment APIs)
- `rw_ads` (For Website Retargeting APIs)

## Pre-requisites

- Your developer application must have access to the Advertising API and Matched Audiences API.
- You need access to at least one ad account with relevant permissions.

## Use Case 1: Account Targeting (ABM)

Create audiences using Company Name or Company Domain to target specific organizations for LinkedIn ad campaigns.

### Procedure/Workflow

1. Obtain User Authorization: Secure permission to access DMP Segment APIs.
2. Create a DMP Segment: Set metadata such as account, type (COMPANY), and sourcePlatform.
3. Upload Company Data: Add company names or domains via Streaming API or CSV upload.
4. Monitor Segment Status: Ensure it reaches READY status.
5. Apply to Campaigns: Use the generated segment in LinkedIn Ads targeting.

#### References

- [Create DMP Segment](create-and-manage-segments#create-dmp-segment)
- [Upload Company Data](create-and-manage-segment-companies#add-or-remove-a-company)
- [Monitor Segment Status](create-and-manage-segment-destinations#dmp-segment-statuses)
- Apply to Campaigns.
- [Upload Contact Data](create-and-manage-segment-companies#add-or-remove-a-company)
- [Website Visitors Retargeting](website-visitors-retargeting)

## Use Case 2: Contact Targeting

Create audiences by matching contact email addresses to LinkedIn members for precise ad targeting.

### Procedure/Workflow

1. Obtain User Authorization: Secure access to DMP Segment APIs.
2. Create a DMP Segment: Set metadata such as account, type (USER), and sourcePlatform.
3. Upload Contact Data: Add SHA256-encoded email addresses via Streaming API or CSV upload.
4. Monitor Segment Status: Ensure it reaches READY status.
5. Apply to Campaigns: Use the generated segment in LinkedIn Ads targeting.

#### References

- [Create DMP Segment](create-and-manage-segments#create-dmp-segment)
- [Upload Contact Data](create-and-manage-segment-companies#add-or-remove-a-company)
- [Monitor Segment Status](create-and-manage-segment-destinations#dmp-segment-statuses)
- Apply to Campaigns.

## Use Case 3: Website Retargeting

Create audiences from website visitors and conversions using the LinkedIn Insight Tag.

### Procedure/Workflow

1. Deploy the LinkedIn Insight Tag: Ensure it's live on the advertiser’s website.
2. Create Ad Page Set: Define the audience source.
3. Create Ad Segment: Set up retargeting parameters.
4. Update Ad Segment Source: Ensure continuous tracking.
5. Apply Targeting to Campaign: Use the retargeting audience for LinkedIn Ads.

Reference: [Website Visitors Retargeting](website-visitors-retargeting)

## Streaming API vs CSV Upload Method

LinkedIn provides two methods for uploading audience data: the Streaming API and the CSV upload method. The Streaming API is recommended for real-time audience updates, allowing advertisers to dynamically add or remove records without disrupting ongoing campaigns. This method ensures seamless updates and higher efficiency for large-scale campaigns. The CSV upload method, on the other hand, is a static upload where advertisers must replace the entire list when updates are needed. While it's simpler to implement, it may cause temporary campaign pauses as the new list processes.

## Additional Links

- [List Uploads](../usecases/matched-audiences/workflows/list-upload)
- [Streaming API](matched-audiences#update-audience-lists-dynamically)