# Event Management Overview - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Event Management APIs enable developers to create, manage, and promote LinkedIn Events (both on and off-platform) for their clients. This includes event creation, updates, visibility/registration management, and access to comprehensive performance data. Paid and organic performance data are available via the Advertising API's [Ad Analytics](../integrations/ads-reporting/ads-reporting) with organic data also accessible through the Community Management API's [Share Statistics](../community-management/organizations/share-statistics). The API comprises two main components:

- **[Event Management API](events):** Streamline event creation and management on LinkedIn. Seamlessly create, update, and manage both on- and off-platform LinkedIn Events directly from your preferred platform.
- **[Event Ads API](../integrations/ads/advertising-targeting/version/event-ads-integrations)**: Amplify event reach and engagement on LinkedIn. Automate event ad creation, management, and performance to connect with a professional audience and drive event success.

## Use Cases

### Event Management API - Use Cases

- **Seamless Event Creation and Management:** Use the Event Management API to create, update, and manage both on- and off-platform LinkedIn Events directly from your preferred event technology platform. Streamline event setup, registration management, and attendee communication.
- **Event Registrations**: Use the Event Management API to attach a custom registration form during event creation. This allows for a frictionless registration process for LinkedIn members and guarantees relevant information is collected for all attendees of the event. Note - you’ll need to request access to the Advertising API product to create a custom registration form. Registration form data can be downloaded manually from the Event Details Page UI or the Lead Sync API can be used to sync event leads and have them automatically flow through to existing CRMs or other data hubs. Registration forms must be created and approved before they can be attached to an event. A registration form can only be added at the point of event creation and can't be edited after it's attached.
- **Event Control Center**: Leverage the Event Management API to create a centralized place for all event-related activities, integrating LinkedIn events into existing workflows and dashboards within your chosen event platform.
- **Automated Event Updates**: Use the Event Management API to automate event updates and synchronize data between your event platform and LinkedIn, ensuring consistency and eliminating manual data entry.
- **Unified Event Measurement and Reporting**: Combine data from your event platform and LinkedIn using the Event Management API to gain a holistic view of event performance, including registration data, attendance metrics, and engagement insights (leveraging [Share Statistics](../community-management/organizations/share-statistics), within the Community Management API).

### Event Ads API - Use Cases

- **Simplified Event Promotion at Scale:** Use the Event Ads API to create and manage large-scale LinkedIn ad campaigns promoting events to precisely defined professional audiences. Leverage automated campaign creation and management to efficiently reach a broad audience and drive event registrations.
- **Amplifying In-Person, Virtual, and Hybrid Events:** Use the Event Ads API to boost awareness and registrations for all event types – in-person, virtual, and hybrid. Promote events before, during, and after they occur, maximizing reach and engagement throughout the event lifecycle.
- **Driving Measurable Event Growth:**Use the Event Ads API to track event ad performance and measure the impact of your campaigns on registrations, attendance, and post-event engagement. Access comprehensive data and analytics to optimize campaigns and demonstrate the ROI of your event marketing efforts.
    - **Pre-Event Promotion:** Use the Event Ads API to create targeted ad campaigns that drive awareness and registrations for upcoming events. Reach specific professional audiences with compelling ad creatives and drive traffic to event registration pages.
    - **During-Event Engagement:** Use the Event Ads API to promote live virtual events on LinkedIn and interact with attendees in real-time. Extend the reach of your live events and engage with a wider audience beyond those directly participating.
    - **Post-Event Follow-Up:** Re-engage event attendees and connect with those who couldn't attend using the [Matched Audiences API](../matched-audiences/matched-audiences) and event engagement retargeting. Share post-event content, highlight key takeaways, and nurture leads, extending the value of your event.
- **Driving Measurable Event Growth:** Use the Event Ads API to track event ad performance and measure the impact of your campaigns on registrations, attendance, and post-event engagement. Access comprehensive data and analytics to optimize campaigns and demonstrate the ROI of your event marketing efforts.

### Combined Use cases (Event Management & Event Ads)

Combine the Event Management and Event Ads APIs to manage the entire event lifecycle from creation and promotion to post-event engagement and analysis via [Share Statistics](../community-management/organizations/share-statistics) for organic reporting and [Ad Analytics](../integrations/ads-reporting/ads-reporting) for ads reporting. Integrate LinkedIn events into workflows, automate processes, and maximize impact through organic and paid strategies. This helps marketers manage campaigns, act on leads, engage audiences, prove event value, and increase LinkedIn events.

## Apply for Access

| API product | Availability | How to Request |
| --- | --- | --- |
| Event Management API | Available to all developers as a self-serve API product on request. | Apply for access from your [developer portal](https://www.linkedin.com/developers/apps) and use the [getting started](../quick-start#step-6-get-started-with-the-event-management-api) guide. |

## Postman Collection

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/collection/heynbfh/events-management-api)

## Versioning

LinkedIn’s Marketing API Program supports versioning so API partners can release changes over time. This document explains how to use versioned APIs. For more information about using versioned APIs, refer to [Versioning](../versioning).

## Integration Requirements

If you are an API partner integrating with the Event Management API, please review the [Integration Requirements](integration-requirements-event-management) to understand the capabilities you need to build and demonstrate during the Technical Sign Off process.

## Stay Informed and Get Support

These resources can help you stay on top of new features, migrations, and deprecations:

- Check out the [Recent Changes](../integrations/recent-changes) page to see the latest API releases.
- Check out the [Developer Portal](https://developer.linkedin.com/product-catalog/marketing) to know more about our API products.
- Use the [Migrations](../integrations/migrations) page to stay on top of breaking changes.
- Need help? Reach out to Developer Support by submitting a [support ticket](https://www.linkedin.com/help/linkedin/ask/dsapi).