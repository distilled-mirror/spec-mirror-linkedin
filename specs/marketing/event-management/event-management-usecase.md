# Event Management Use Cases - LinkedIn | Microsoft Learn

With events being a cornerstone of driving brand awareness and pipeline, businesses, and event organizers have recognized the power of reaching a broader audience by having a virtual component (even if they host the event in-person). Virtual and hybrid events provide extended reach, enhanced accessibility, and improved scalability, delivering a high return on investment due to reduced hosting costs.

![Statistics on hybrid/virtual events, brand awareness, and in-person events](../../event-management/media/event-management-usecase1.jpg)

## Why

Event organizers and marketers run events on LinkedIn for several reasons:

- With over a billion members, LinkedIn can reach a broad audience of engaged, professional profiles. Not only can LinkedIn help drive brand awareness with events, LinkedIn makes it easy for members to take the next step and register for an event using prefilled information from a member’s LinkedIn profile.
- LinkedIn can seamlessly amplify content. LinkedIn’s relevance models and distribution capabilities ensure an event can be surfaced to the right person at the right time, throughout the event lifecycle: pre, during, and post.
- LinkedIn delivers value by fostering connections between professionals and brands, facilitating measurable growth. Its diverse range of tools and features supports scaling this growth, from thought leadership posts about events to engagement retargeting and messaging. LinkedIn’s suite of products effectively nurtures potential buyers, guiding them from event attendees to closed deals.

![Benefits of LinkedIn Events including engagement rates and attendee conversion metrics](../../event-management/media/em-usecase2.jpg)

## Why Event APIs

For event marketers, agencies, and technology platforms seeking to streamline event operations, amplify visibility, and drive meaningful connections within the professional landscape, LinkedIn’s Event APIs provide a powerful, integrated solution. By centralizing event creation, management, and promotion—both organic and paid—directly within existing workflows, these APIs empower users to effortlessly connect with their target audience on LinkedIn, maximizing event reach, engagement, and business impact.

- **[Event Management API](event-management-overview)** Event organizers can create an event presence on LinkedIn organically by creating an event post/page hosted on the brand’s Company Page. Once created, the event is shared with Company Page followers and LinkedIn members can be invited to join the event. Creating events on LinkedIn is available to any Company Page (no subscription or payment required), and now with the Event Management API, creation is made even easier.
- **[Event Ads API](../integrations/ads/advertising-targeting/version/event-ads-integrations)** Event marketers can enhance their organic LinkedIn events by opting for paid promotion, ensuring the event reaches a designated target audience effectively. With LinkedIn’s Event Ads API, partners, and their customers can seamlessly create and manage Event ad campaigns. Using the Event Ads API, event marketers can easily select target audiences and optimize delivery based on their campaign objective (e.g., brand awareness, engagement, or website visits). Campaigns can also be set up to run at specific points throughout the event lifecycle.

LinkedIn’s Event ad format offers an engaging and dynamic experience for event attendees, with the event media changing automatically throughout the event phases:

- **Pre-event:** The ad showcases the cover image for the event, details on event date, timing, and location. Additionally, the ad enables the target audience to register for the event with one-click, directly in the feed.
- **During the event:** The ad displays a live stream video in the feed. Clicking on the ad opens a live theater view where members can comment and react in real-time.
- **Post-event:** The ad displays a video recording of the live stream in the feed, engaging those who weren’t able to attend the live event and re-engaging members who attended and wanted to watch more.

![Event ad lifecycle showing pre-event registration, live streaming, and post-event replay phases](../../event-management/media/em-usecase3.jpg)

## APIs for Event-Related Use Cases

Beyond the Event Ads API and Event Management API, there are additional APIs that you can leverage to create a fully-integrated event experience across event creation, event distribution, and event reporting.

![Event integration diagram showing API touchpoints across event lifecycle](../../event-management/media/em-usecase4.jpg)

- **Creation:**

    - **[Event Management API](event-management-overview)**: Create an event, event page, and event post on your LinkedIn Company Page.
    - **[Advertising API](../quick-start#step-2-get-started-with-the-advertising-api)**:
    - Create ad campaigns and ad creatives.
    - Create custom registration forms that can be attached to an event during event creation.
    - **[Community Management API](../community-management/community-management-overview)**: Includes the following endpoints/APIs for organic content and post creation:
    - **Videos API**
    - **Documents API**
    - **Posts API**
- **Distribution:**

    - **[Event Ads API](../integrations/ads/advertising-targeting/version/event-ads-integrations)**: Distribute the event to a targeted audience with paid promotion.
    - Select a specific campaign objective (e.g., Brand Awareness, Engagement, Website Visit).
    - **[Matched Audiences API](../matched-audiences/matched-audiences)**:
    - Extend attendee and registrant data to LinkedIn’s professional profiles.
    - Build new targeting audiences via a contact or company list.
    - Leverage engagement signals from previous ad campaigns on LinkedIn to retarget specific audiences.
    - **[Live Events API](../../dma/pages-data-portability/events/live-videos)**: Connect an event to a live stream.
    - **[Comments API](../community-management/shares/comments-api)**: Comment as the Company Page on an event (enables event moderation).
- **Reporting:**

    - **[Campaign Reporting API](../integrations/ads-reporting/ads-reporting)**: View performance of event ad campaigns, including breakdowns by event stage (pre, during, and post).
    - **[Share Statistics API](../community-management/organizations/share-statistics#retrieve-statistics-for-specific-ugc-posts)**: Retrieve analytics and stats for organic event posts (note: Share Statistics is an endpoint under Community Management).
    - **[Lead Sync API](../lead-sync/leadsync-overview)**: Sync event registrant data from LinkedIn to CRMs or other lead management systems.

## Permissions

Applications must have an access token with the permissions specified under [Event Management API](../increasing-access#what-permissions-are-available).

### Pre-requisites

- Your developer application must have access to the **Event Management API** product, which requires agreeing to the [Marketing API terms](https://www.linkedin.com/legal/l/marketing-api-terms) and [API terms of use](https://www.linkedin.com/legal/l/api-terms-of-use).
- Your developer application will separately require access to the [Live Events API](../../consumer/) product to stream the actual event at its designated time.
- Your developer application may separately require access to the **Ads API Product** and the **Community Management API Product**to fully explore and implement use cases across LinkedIn’s organic and paid surfaces:
    - [Getting access to Ads API Product](../quick-start#step-1-apply-for-api-access)
    - [Getting access to Community Management Product](../quick-start#step-3-get-started-with-the-community-management-api)
    - Your developer application may also separately require the **LeadSync API** product and the **Matched Audiences**product to build full funnel and nurturing capabilities:
        - [Getting access to LeadSync API Product](../quick-start#step-4-get-started-with-the-lead-sync-api)
        - [Getting access to Matched Audiences Product](../quick-start#step-1-apply-for-api-access)

## Use Cases

### Use Case 1: Event Audiences

| Customer Job | How to Solve with LinkedIn APIs |
| --- | --- |
| Customer has past event registrant list they want to use. | Map a custom audience list to LinkedIn member profiles. This creates a DMP segment that can be targeted in an ad campaign using the [Matched Audiences API](../matched-audiences/matched-audiences). |
| Customer wants to use engagement signals from those who previously engaged with their content on LinkedIn to build a new audience segment. | Create retargeting audience via [Engagement Retargeting](../integrations/ads/advertising-targeting/engagement-retargeting) endpoint. |
| Customer wants to use an existing registrant list and expand it to include other potential registrants. | Step 1: Leverage [Matched Audiences](../matched-audiences/matched-audiences) API to create a targetable audience segment.Step 2: Using the matched audience DMP segment as a seed, leverage [Predictive Audiences](https://www.linkedin.com/help/lms/answer/a1631056) in Campaign Manager to develop an expanded audience list. |
| Customer wants to exclude people who have already registered for their event from the target audience of a paid social campaign on LinkedIn. | Step 1: Use the [Matched Audiences API](../matched-audiences/matched-audiences) to upload a list of people who have already registered for an event (list will dynamically update as more people register).Step 2: Run ad campaigns and exclude the DMP segment created via Matched Audiences API. |

### Use Case 2: Event Registrations / Lead Management

| Customer Job | How to Solve with LinkedIn APIs |
| --- | --- |
| Customer wants to leverage LinkedIn lead gen forms / registration forms to seamlessly collect registrant details. | Note: LinkedIn lead gen forms offer pre-fill from member profile, work email validation, custom fields/questions, clear consent capture, etc.Step 1: Create a custom registration form via the [Advertising API](../quick-start#step-2-get-started-with-the-advertising-api).Step 2: Attach a registration form to the event during event creation using the [Event Management API](event-management-overview).Note: Lead generation objective is not yet available for Event ads via the Event Ads API (coming soon). |
| Customer wants to sync leads / registrant info collected from LinkedIn with existing CRMs and downstream platforms. | Integrate with the [Lead Sync API](../lead-sync/leadsync-overview) and accept `leadType = Event`. |

### Use Case 3: Event Live Streaming

| Customer Job | How to Solve with LinkedIn APIs |
| --- | --- |
| Customer wants to multi-cast their event to LinkedIn, in addition to a partner or third-party platform to increase event reach. | Leverage [Live Events API](../../dma/pages-data-portability/events/live-videos) to ingest Real-Time Messaging Protocol content and stream to LinkedIn. |
| Customer wants to create a LinkedIn post with the event and live stream via partner platform. | Leverage [Live Events API](../../dma/pages-data-portability/events/live-videos) and [Scheduled Live](../../consumer/integrations/live-video/live-video-scheduled-live) endpoint to create the event page on LinkedIn via API and stream to the event page. |
| Customer wants to moderate comments on their live event on LinkedIn. | Use [Comments API](../community-management/shares/comments-api) to post comments as the Company Page, delete attendee comments, get / read comments. |

### Use Case 4: Event Content

| Customer Job | How to Solve with LinkedIn APIs |
| --- | --- |
| Customer wants to bulk upload event-related video assets to Campaign Manager for future use in ad campaigns. | Leverage the [Videos API](../community-management/shares/videos-api) to upload video-based media. These media uploads can then be referenced in a User-Generated Content (UGC) Post or various sponsored content and campaign ads.To promote the video, use the [Video Ads API](../integrations/ads/advertising-targeting/create-and-manage-video). |
| Customer wants to bulk upload event-related video assets to their Company / Organization Page for easy creation of page posts in the future. | Leverage the [Videos API](../community-management/shares/videos-api) to upload video-based media. These media uploads can then be referenced in a User-Generated Content (UGC) Post or various sponsored content and campaign ads.To post the video organically to the Company / Organization page, use the [Posts API](../community-management/shares/posts-api). |
| Customer wants to post event clips, highlight reels, and other video content directly to their Company / Organization Page. | Leverage the [Videos API](../community-management/shares/videos-api) to upload video-based media. These media uploads can then be referenced in a User-Generated Content (UGC) Post or various sponsored content and campaign ads.To post the video organically to the Company / Organization page, use the [Posts API](../community-management/shares/posts-api). |
| Customer wants to share non-video event media organically to their Company / Organization Page (e.g., documents, decks, PDFs). | Leverage the [Documents API](../community-management/shares/documents-api) to upload document-based media. These media uploads can then be referenced in a User-Generated Content (UGC) Post or various sponsored content and campaign ads.To post the document organically to the Company / Organization page, use the [Posts API](../community-management/shares/posts-api).To promote the document as a Document Ad, leverage the [Document Ads API](../integrations/ads/advertising-targeting/version/document-ads). |
| Customer wants to promote content to distribute their content broadly to a target audience. | Leverage the [Advertising API](../integrations/ads/getting-started) to create various ad campaigns to promote different types of content. |