# Campaign Objectives - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

This document highlights the relationship between the campaign manager UI selections and the corresponding endpoint objects in the API.

Read more: [Marketing Platform Primer](../../../getting-started)

## Campaigns

Marketing campaigns are structured like this:

1. Ad account
    1. Campaign group
        1. Campaign
        2. Objective
        3. Creative
        4. Launch/manage

The Campaign Objective will determine which *ad format*, *bidding strategy*, and *optimization* settings are available.

### Objective

A Campaign Objective is the basic intent of a campaign strategy. While these are relatively straightforward, there are differences in configuration and implementation.

There are seven primary campaign objectives.

![Campaign Objective](../../../../media/campaign-objective.png)

Read more:

- [Objective Pricing table](https://www.linkedin.com/help/lms/answer/104431?accountId=505521827)
- [Objective descriptions](https://www.linkedin.com/help/lms/answer/a424570?accountId=505521827)

### Format

Read more:

- [Campaign Formats](../campaign-formats)
- [Ad Formats](https://www.linkedin.com/help/lms/answer/a422880)

### Bidding

Bidding strategies are outlined in [Create and Manage Campaigns](create-and-manage-campaigns#optimization-of-campaigns).

### Optimization

Campaigns optimizing for MAX\_CONVERSION must have a conversion associated with it to be activated. Campaigns of this type should be created and then associated with a conversion before activating. See [Conversion Tracking](../../ads-reporting/conversion-tracking) for instructions on creating conversions and associating them with campaigns.

Read more:

- [Optimization of Campaigns](create-and-manage-campaigns#optimization-of-campaigns)
- [Optimization by Objective Type](create-and-manage-campaigns#optimization-based-on-objectivetype)

### Validation

During campaign creation, certain fields that are expected to be set with specific values for each `ObjectiveType` and will be *validated by the API*. The following table lists the validations for each `ObjectiveType`:

Read more:

- [Validations by Campaign Format](../campaign-formats)
- [Validations by Objective Type](create-and-manage-campaigns#optimization-based-on-objectivetype)

## Campaign Objective API Mapping

### Brand Awareness

```https
objectiveType: BRAND_AWARENESS
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***adFormat*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***bidStrategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Image](https://www.linkedin.com/help/lms/answer/a420760)[Video](https://www.linkedin.com/help/lms/answer/a423762)[Event](https://www.linkedin.com/help/lms/answer/a459550) | STANDARD\_UPDATESINGLE\_VIDEOSPONSORED\_UPDATE\_EVENT | SPONSORED\_STATUS\_UPDATESPONSORED\_VIDEOSPONSORED\_UPDATE\_EVENT | Reach | [MAX](https://www.linkedin.com/help/lms/answer/a423490) | MAX\_REACH | CPM |
|  |  |  | Impressions | [MAX](https://www.linkedin.com/help/lms/answer/a423490)TGT[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_IMPRESSIONSTARGET\_COST\_PER\_IMPRESSIONNone | CPM |
| [Carousel](https://www.linkedin.com/help/lms/answer/a423087) | CAROUSEL | SPONSORED\_UPDATE\_CAROUSEL | Impressions | [MAX](https://www.linkedin.com/help/lms/answer/a423490)TGT[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_IMPRESSIONSTARGET\_COST\_PER\_IMPRESSIONNone | CPM |
|  |  |  | Reach | [MAX](https://www.linkedin.com/help/lms/answer/a423490) | None | CPM |
| [Text](https://www.linkedin.com/help/lms/answer/a424670)[Spotlight](https://www.linkedin.com/help/lms/answer/a420806)[Follower](https://www.linkedin.com/help/lms/answer/a423314) | TEXT\_ADSPOTLIGHTFOLLOW\_COMPANY | TEXT\_ADSPOTLIGHT\_V2FOLLOW\_COMPANY\_V2 | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Conversation](https://www.linkedin.com/help/lms/answer/a421723) | SPONSORED\_MESSAGE | SPONSORED\_INMAILS | Sends | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Document](https://www.linkedin.com/help/lms/answer/a737898) | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | Reach | [MAX](https://www.linkedin.com/help/lms/answer/a423490) | MAX\_REACH | CPM |

### Website Visits

```https
objectiveType: WEBSITE_VISIT
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Image](https://www.linkedin.com/help/lms/answer/a420760)[Carousel](https://www.linkedin.com/help/lms/answer/a423087)[Video](https://www.linkedin.com/help/lms/answer/a425322)[Event](https://www.linkedin.com/help/lms/answer/a459550) | STANDARD\_UPDATECAROUSELSINGLE\_VIDEOSPONSORED\_UPDATE\_EVENT | SPONSORED\_STATUS\_UPDATESPONSORED\_UPDATE\_CAROUSELSPONSORED\_VIDEOSPONSORED\_UPDATE\_EVENT | Landing page clicks | [MAX](https://www.linkedin.com/help/lms/answer/a423490)TGT[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CLICK | \*CPM if MAX CLICK\*CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Text](https://www.linkedin.com/help/lms/answer/a424670)[Spotlight](https://www.linkedin.com/help/lms/answer/a420806) | TEXTSPOTLIGHT | TEXT\_ADSPOTLIGHT\_V2 | Landing page clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Message](https://www.linkedin.com/help/lms/answer/a421723)[Conversation](https://www.linkedin.com/help/lms/answer/a421723) | SPONSORED\_INMAILSPONSORED\_MESSAGE | SPONSORED\_INMAILSSPONSORED\_MESSAGE | Sends (msg formats) | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |

### Engagement

```https
objectiveType: ENGAGEMENT
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Image](https://www.linkedin.com/help/lms/answer/a420760)[Carousel](https://www.linkedin.com/help/lms/answer/a423087)[Video](https://www.linkedin.com/help/lms/answer/a423762)[Event](https://www.linkedin.com/help/lms/answer/a459550) | STANDARD\_UPDATECAROUSELSINGLE\_VIDEOSPONSORED\_UPDATE\_EVENT | SPONSORED\_STATUS\_UPDATECAROUSELSPONSORED\_VIDEOSPONSORED\_UPDATE\_EVENT | Engagement clicks | [MAX](https://www.linkedin.com/help/lms/answer/a423490)TGT[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CLICKTARGET\_COST\_PER\_CLICKENHANCED\_CONVERSION | \*CPM if MAX CLICK\*CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Follower](https://www.linkedin.com/help/lms/answer/a423314) | FOLLOW\_COMPANY | FOLLOW\_COMPANY\_V2 | Engagement clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Conversation](https://www.linkedin.com/help/lms/answer/a421723) | SPONSORED\_MESSAGE | SPONSORED\_MESSAGE | Sends (msg formats) | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Document](https://www.linkedin.com/help/lms/answer/a737898) | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | Reach | [MAX](https://www.linkedin.com/help/lms/answer/a423490) | MAX\_REACH | CPM |

### Video Views

```https
objectiveType: VIDEO_VIEW
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Video](https://www.linkedin.com/help/lms/answer/a423762) | SINGLE\_VIDEO | SPONSORED\_VIDEO | Video views | [MAX](https://www.linkedin.com/help/lms/answer/a423490)TGT[MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPV (if MAX\_VIDEO\_VIEW) |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |

### Lead Generation

```https
objectiveType: LEAD_GENERATION
format: CampaignFormat
```

::: moniker range="li-lms-2026-01"

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
| - [Lead Gen](https://www.linkedin.com/help/lms/answer/a422440)<br>- [Carousel](https://www.linkedin.com/help/lms/answer/a423087)<br>- [Video](https://www.linkedin.com/help/lms/answer/a423762)<br>- [Message](https://www.linkedin.com/help/lms/answer/a421723) | - LEAD\_GENERATION\_FORM\_SPONSORED\_CONTENT<br>- LEAD\_GENERATION\_FORM\_CAROUSEL\_SPONSORED\_CONTENT<br>- VIDEO\_LEAD\_GENERATION\_FORM\_SPONSORED\_CONTENT<br>- LEAD\_GENERATION\_FORM\_SPONSORED\_INMAIL | {varies} | Leads (SU formats ONLY) | - [MAX](https://www.linkedin.com/help/lms/answer/a423490)<br>- [MAN](https://www.linkedin.com/help/lms/answer/120554) | - MAX\_LEAD<br>- MAX\_QUALIFIED\_LEAD<br>- ENHANCED\_CONVERSION | - CPM if MAX\_LEAD or MAX\_QUALIFIED\_LEAD<br>- CPC |
|  |  |  | Clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| - [Message](https://www.linkedin.com/help/lms/answer/a421723)<br>- [Conversation](https://www.linkedin.com/help/lms/answer/a421723) | - SPONSORED\_INMAIL<br>- SPONSORED\_MESSAGE | - SPONSORED\_INMAILS<br>- SPONSORED\_MESSAGE | Sends (msg formats) | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Document](https://www.linkedin.com/help/lms/answer/a737898) | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | Leads | - [MAX](https://www.linkedin.com/help/lms/answer/a423490)<br>- [MAN](https://www.linkedin.com/help/lms/answer/120554) | - MAX\_LEAD<br>- MAX\_QUALIFIED\_LEAD<br>- ENHANCED\_CONVERSION | - CPM if MAX\_LEAD or MAX\_QUALIFIED\_LEAD<br>- CPC |

::: moniker-end

::: moniker range="li-lms-2026-02 li-lms-2026-03 li-lms-2026-04 li-lms-2026-05 li-lms-2026-06 li-lms-2026-07 li-lms-2026-08 li-lms-2026-09 li-lms-2026-10 li-lms-2026-11"

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
| - [Lead Gen](https://www.linkedin.com/help/lms/answer/a422440)<br>- [Carousel](https://www.linkedin.com/help/lms/answer/a423087)<br>- [Video](https://www.linkedin.com/help/lms/answer/a423762)<br>- [Message](https://www.linkedin.com/help/lms/answer/a421723) | LEAD\_GENERATION\_FORM\_SPONSORED\_CONTENTLEAD\_GENERATION\_FORM\_CAROUSEL\_SPONSORED\_CONTENTVIDEO\_LEAD\_GENERATION\_FORM\_SPONSORED\_CONTENTLEAD\_GENERATION\_FORM\_SPONSORED\_INMAIL | {varies} | Leads (SU formats ONLY) | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_LEADMAX\_QUALIFIED\_LEADENHANCED\_CONVERSION | - CPM if MAX\_LEAD or MAX\_QUALIFIED\_LEAD<br>- CPC |
|  |  |  | Clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Message](https://www.linkedin.com/help/lms/answer/a421723)[Conversation](https://www.linkedin.com/help/lms/answer/a421723) | SPONSORED\_INMAILSPONSORED\_MESSAGE | SPONSORED\_INMAILSSPONSORED\_MESSAGE | Sends (msg formats) | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Document](https://www.linkedin.com/help/lms/answer/a737898) | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | SPONSORED\_UPDATE\_NATIVE\_DOCUMENT | Leads | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_LEAD<br>- MAX\_QUALIFIED\_LEAD<br>- ENHANCED\_CONVERSION | - CPM if MAX\_LEAD or MAX\_QUALIFIED\_LEAD<br>- CPC |

::: moniker-end

### Website Conversions

```https
objectiveType: WEBSITE_CONVERSION
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Image](https://www.linkedin.com/help/lms/answer/a420760)[Carousel](https://www.linkedin.com/help/lms/answer/a423087)[Video](https://www.linkedin.com/help/lms/answer/a423762) | STANDARD\_UPDATECAROUSELSINGLE\_VIDEO | SPONSORED\_STATUS\_UPDATESPONSORED\_UPDATE\_CAROUSELSPONSORED\_VIDEO | Website conversions (SU formats ONLY) | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CONVERSIONENHANCED\_CONVERSION | CPM if MAX\_CONVERSIONCPC |
|  |  |  | Landing page clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Text](https://www.linkedin.com/help/lms/answer/a424670)[Spotlight(LMS)](https://www.linkedin.com/help/lms/answer/a420806) | TEXTSPOTLIGHT | TEXT\_ADSPOTLIGHT\_V2 | Landing page clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Spotlight(LTS)](https://www.linkedin.com/help/lms/answer/a420806) | SPOTLIGHT | SPOTLIGHT\_V2 | Landing page clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Message](https://www.linkedin.com/help/lms/answer/a421723)[Conversation](https://www.linkedin.com/help/lms/answer/a421723) | SPONSORED\_INMAILSPONSORED\_MESSAGE | SPONSORED\_INMAILSSPONSORED\_MESSAGE | Sends (msg formats) | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |

### Job Applicants

```https
objectiveType: JOB_APPLICANT
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Job](https://www.linkedin.com/help/lms/answer/a425322)[Image](https://www.linkedin.com/help/lms/answer/a420760) | JOBSSTANDARD\_UPDATE | JOBS\_V2SPONSORED\_STATUS\_UPDATE | Landing page clicks | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CLICKNone | \*CPM if MAX CLICK\*CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Spotlight(LMS)](https://www.linkedin.com/help/lms/answer/a420806) | SPOTLIGHT | SPOTLIGHT\_V2 | Landing page clicks | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CLICKNone | \*CPM if MAX CLICK\*CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Spotlight(LTS)](https://www.linkedin.com/help/lms/answer/a420806)[Job](https://www.linkedin.com/help/lms/answer/a425322) | SPOTLIGHTJOBS | SPOTLIGHT\_V2JOBS\_V2 | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |

### Talent Lead

```https
objectiveType: TALENT_LEAD
format: CampaignFormat
```

| UI | API | API | UI | UI | API & UI | API & UI |
| --- | --- | --- | --- | --- | --- | --- |
| ***Ad Format*** | ***campaign.format*** | ***creativeType*** | ***Optimization Goal*** | ***Bidding Strategy*** | ***optimizationTargetType*** | ***Cost Type*** |
|  |  |  |  |  |  |  |
| [Image](https://www.linkedin.com/help/lms/answer/a420760)[Carousel](https://www.linkedin.com/help/lms/answer/a423087)[Video](https://www.linkedin.com/help/lms/answer/a423762) | STANDARD\_UPDATECAROUSELSINGLE\_VIDEO | SPONSORED\_STATUS\_UPDATESPONSORED\_UPDATE\_CAROUSELSPONSORED\_VIDEO | Talent leads | [MAX](https://www.linkedin.com/help/lms/answer/a423490)[MAN](https://www.linkedin.com/help/lms/answer/120554) | MAX\_CLICKENHANCED\_CONVERSION | \*CPM if MAX CLICK\*CPC |
|  |  |  | Landing page clicks | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPC |
|  |  |  | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |
| [Spotlight](https://www.linkedin.com/help/lms/answer/a420806) | SPOTLIGHT | SPOTLIGHT\_V2 | Impressions | [MAN](https://www.linkedin.com/help/lms/answer/120554) | None | CPM |