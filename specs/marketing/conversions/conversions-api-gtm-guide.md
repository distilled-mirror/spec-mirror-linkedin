# Conversions API - Google Tag Manager (GTM) Server-Side Tagging - Implementation Guide - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The LinkedIn Conversions API Tag template directly connects marketing data from an advertiser’s server or Google Tag Manager(GTM) and LinkedIn. This enables advertisers to measure the performance of their LinkedIn marketing campaigns no matter where the conversion happens and use this data to power campaign optimization.

This guide explains the process of configuring your GTM environment paired with a server on Google Cloud Platform (GCP) to send key web and offline event data to the LinkedIn Conversions API. Conversion event data will flow from your website through to your GTM web container to your own server container (configured with GCP) where an event tag makes the API call to LinkedIn.

The [LinkedIn Conversions API Tag template](https://github.com/linkedin-developers/linkedin-capi-tag-template/blob/main/template.tpl) is developed and maintained by LinkedIn following the [Google Custom Tag Template](https://developers.google.com/tag-platform/tag-manager/templates). If you have any questions about setting up Google products, please contact your Google representative or review Google’s documentation.

This configuration guide provides the following steps:

- Prerequisites you need to implement this solution.
- How to configure your GTM web container and conversion events to work with your implementation of the GA4 Web Tag.
- How to pass data from your website to your GTM web container and then to your GTM server container (on GCP).
- How to configure your GTM server container for the data to be passed to LinkedIn’s Conversions API endpoint.

## Prerequisites

1. Review the LinkedIn’s Conversion API product, see [here](../integrations/ads-reporting/conversions-api).
2. Review Google’s [Introduction to Server-Side Tagging](https://developers.google.com/tag-platform/tag-manager/server-side/intro) and [Custom Tag Templates](https://developers.google.com/tag-platform/tag-manager/templates).
3. Have GA4 conversion events configured and tracked on your website.
4. Have a [GTM account](https://developers.google.com/tag-platform/tag-manager) and [web container](https://support.google.com/tagmanager/answer/6103696?hl=en) up and running.
5. Generate a LinkedIn API access token as outlined [here](https://www.linkedin.com/help/lms/answer/a1718034)..

Note

This solution is only available if you're using GA4. If your system runs on an older version than GA4, you must upgrade before proceeding.

## Configuration Steps

### Create a GTM Server Container

You must configure both a server container and a web container within your GTM account.

- `Web container`: If you don't have a GTM account already set up, start by installing a web container in your GTM account. For more information, see [here](https://support.google.com/tagmanager/answer/6103696?#install).
- `Server container`: Create a server container within your GTM account to set up a tagging server URL. For more information, see [here](https://developers.google.com/tag-platform/tag-manager/server-side) to complete this step.

Starting up a server container requires configuring a tagging server. GCP offers a default deployment that can be completed when setting up the server container. For more information, see [here](https://developers.google.com/tag-platform/tag-manager/server-side#what_is_the_domain_of_my_tagging_server). If you want to use any other cloud provider (Azure or AWS etc), you’ll need to complete the manual server setup as documented [here](https://developers.google.com/tag-platform/tag-manager/server-side/manual-setup-guide).

### Configure Your Web and Server Containers

1. To configure web container, create the following:
    1. A `Google Tag` where you'll configure the `server_container_url`.
    2. A `GA4 Event tag` where you'll configure the event schema for the conversion event that will be passed to the `server_container` and on to LinkedIn.
2. To configure server container, create the following:
    1. A `GA4 Client` that will listen for the GA4 conversion event.
    2. A `LinkedIn | CAPI Tag`, based on the [template](https://github.com/linkedin-developers/linkedin-capi-tag-template/blob/main/template.tpl), that will convert the standard event model from GA4 to the LinkedIn Conversions API event schema and then sends the event data to the Conversions API endpoint.

### 1. Web Container Setup

#### ‘Google Tag’ Configuration - Set the Tagging Server URL

In this section, you'll configure your web container to send your website data to the tagging server you created earlier. Google’s documentation on sending data to the server-side tag manager can be found [here](https://developers.google.com/tag-platform/tag-manager/server-side/send-data?hl=en#google-analytics-4).

1. To set up a new ‘Google Tag’, see [here](https://support.google.com/tagmanager/answer/9442095?hl=en#config).
2. After creating a new `Google Tag`, you need to set the `Tag ID` and add a `Configuration Parameter` under the `Configuration Settings`.

Note

- The `Configuration Parameter` field should be set to `server_container_url` and the `Value` field set to the `Server container URL` that's found in the server\_container ‘Admin’ &gt; ‘Container Settings’ page.
- If you're setting up server-side tagging for the first time, when you add the server container URL, all of your event traffic will be sent to the server container. To continue sending data to GA4, you'll need an additional GA4 server-side tag in the server container and make sure that it fires on all events you want to send to GA4.

#### `GA4 Event Tag` - Create a Conversion Event Tag

If you don't have a GA4 Event tag already set up, perform the following steps:

1. Navigate to **Tags** &gt; **New** &gt; **Template Gallery** and select a new ‘GA4 Event’ tag.
2. Set an **Event Name** and name the tag. Configure this tag to be triggered by the desired conversion event.

#### `GA4 Event Tag` Event Schema Configuration

You need to create a Data Layer Variable for each of the [GTM Common Event Schema](https://developers.google.com/tag-platform/tag-manager/server-side/common-event-data)’s user\_data parameters you want to pass to LinkedIn. These variables will then be mapped to the **Data Layer Variable** name. Google’s documentation on configuring data-layer variables is found [here](https://support.google.com/tagmanager/answer/6164391?hl=en). For example, to pass a user's first name to the server container, create a variable named `user_data_first_name` and then map this variable to the Data Layer Variable name `user_data.address.first_name`.

The variable data will be read from the event using the [common event schema](https://developers.google.com/tag-platform/tag-manager/server-side/common-event-data). Similar to the example above, if you want to pass a hashed email address, you need to define the parameter name as `user_data.sha256_email_address`. Otherwise, the ‘LinkedIn CAPI Tag’ won't be able to read the variable and pass the data on to LinkedIn’s Conversions API endpoint.

![Web container, event configuration](../../integrations/media/capi-web-container-event-configuration.png)

Note

If you're not using the data layer, you must configure variables for each parameter, as indicated in the table below. This table shows the mappings for LinkedIn API spec and GTM user\_data parameters.

| LinkedIn Conversions API Parameter | GA4 Field Name | GTM Data Layer Variable Name | Required |
| --- | --- | --- | --- |
| ConversionUrn `conversion` | conversion\_rule\_id | eventModel.conversion\_rule\_id | required |
| Conversion Event Time `conversionHappenedAt` | conversion\_happened\_at | eventModel.conversion\_happened\_at | required |
| Event Id `eventId` | event\_id | eventModel.event\_id | optional |
| Sha256 Hashed Email `SHA256_EMAIL` | user\_data.sha256\_email\_address | eventModel.user\_data.sha256\_email\_address | \*1 of these IDs is required |
| First-party Click ID `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID` | user\_data.linkedinFirstPartyId | eventModel.user\_data.linkedinFirstPartyId | \*1 of these IDs is required |
| Acxiom ID `ACXIOM_ID` | user\_data.acxiomID | eventModel.user\_data.acxiomID | \*1 of these IDs is required |
| IP Address `PLAINTEXT_IP_ADDRESS` | user\_data.ip\_address | eventModel.user\_data.ip\_address | \*1 of these IDs is required |
| Google Ad ID `GOOGLE_AID` | user\_data.gaid | eventModel.user\_data.gaid | \*1 of these IDs is required |
| First Name `firstName` | user\_data.address.first\_name | eventModel.user\_data.address.first\_name | optional |
| Last Name `lastName` | user\_data.address.last\_name | eventModel.user\_data.address.last\_name | optional |
| Country Code `countryCode` | user\_data.address.country | eventModel.user\_data.address.country | optional |
| Company Name `companyName` | user\_data.companyName | eventModel.user\_data.companyName | optional |
| Job Title `title` | user\_data.title | eventModel.user\_data.title | optional |
| conversionValue `conversionValue` | user\_data.currency and user\_data.value | eventModel.user\_data.currency, eventModel.user\_data.value | optional |

### 2. Server Container Setup

### Configure the GA4 Client

The GTM server container comes with a default GA4 client that will listen for events configured with the GA4 Web Tag. Specifically, the GA4 client will listen to the /g/collect route on the tagging server URL and then sends the eventModel (which represents all the data from the conversion event) to the downstream ‘LinkedIn | CAPI Tag’. With the default GA4 client installed in your server container, you can proceed to the tag setup. If the default GA4 client is not installed, navigate to **Clients** &gt; **New** &gt; **Edit**, select **Google Analytics: GA4**, add a name, and save the changes.

### Configure the ‘LinkedIn | CAPI Tag’

‘LinkedIn | CAPI Tag’ is the server-side tag that converts the standard event model data from the GA4 client to the LinkedIn Conversions API event schema and sends the data to LinkedIn.

To easily send the conversion event data to LinkedIn, you must:

1. Install the ‘LinkedIn | CAPI Tag’ from the **Community Template Gallery**.
2. Navigate to **Tags** &gt; **New** &gt; **Edit** &gt; **Community Template Gallery** and select ‘LinkedIn | CAPI Tag’.

Note

- Select the correct called ‘LinkedIn | CAPI Tag’ by LinkedIn-developers.
- Configure this tag to be triggered by any events received by the GA4 client and sent to LinkedIn. 3. To install this tag, you'll need the conversion rule ID and a LinkedIn API access token. See OAuth Token Generation documentation [here](https://www.linkedin.com/developers/tools/oauth/token-generator) and Postman Getting Started guide [here](../../shared/authentication/postman-getting-started). Click [here](https://www.linkedin.com/help/lms/answer/a1718034) to generate an access token now.

Note

The conversion rule ID can be found by navigating to the conversion rule in question within Campaign Manager, opening the settings page, and navigating to step 3. On this screen, select the option **Use a tag manager**, scroll down, and you’ll see the ID under **Conversion ID for Google Tag Manager**. Paste both your access token and the conversion rule ID into the tag configuration page.

Once you have configured the above steps, you're set to begin streaming conversion events to LinkedIn’s conversions API.

To test and inspect your setup, utilize Google Tag Manager’s [preview mode](https://support.google.com/tagmanager/answer/6107056?hl=en), which is available on both the web container and the server container.