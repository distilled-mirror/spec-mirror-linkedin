# Scores, Reviews and 3P Signals – Capability Statement Guidelines - LinkedIn | Microsoft Learn

## What Is a Capability Statement?

A capability statement is a concise, third-person description of what a member demonstrably does with your product. It appears on a member's LinkedIn profile under the **Apps section** and represents verified, behavior-based proficiency — not a self-reported skill or description.

A capability statement is **not**:

- A marketing description of the product
- A job title or role description
- An aspirational or potential skill
- A certification or course completion summary

The statement must be true at the time of submission and grounded in actual product usage data.

## Statement Formula

Every capability statement follows this two-part formula:

> 
> **Uses [Product] to [Action] + [Specific Output or Outcome]**
> 
> or
> 
> **[Action] in [Product] + [Specific Output or Outcome]**

## Two Required Components

| Component | What It Captures | Why It Matters |
| --- | --- | --- |
| **Action** | The specific functional thing the member does in the product | Grounds the statement in real behavior, not just ownership of a login |
| **Output / Depth** | What the member produces or accomplishes — the artifact, result, or domain | Signals proficiency level without relying on frequency data that goes stale |

## Why Depth, Not Frequency

Frequency is not a component of the statement formula, by design.

- **Frequency is a snapshot, not a truth.** Usage patterns change between jobs, projects, and life stages. A statement built on frequency data either goes stale or requires constant refreshes.
- **Frequency can undersell expertise.** An exec who architected an entire financial model may touch it quarterly. Someone running daily reports may not approach that level of proficiency. Frequency signals habit; depth signals capability.
- **Frequency data is difficult to keep current.** If usage cadence signals are not fresh, displaying them is worse than not displaying them.

Depth of capability — what the member builds, analyzes, or produces — signals genuine proficiency more durably. That is what LinkedIn optimizes for.

## How Statements Must Be Generated

Capability statements must be generated **dynamically** based on each member's actual product usage. Partners typically accomplish this through an LLM or automated evaluation against usage signals — features accessed, outputs created, workflows completed.

Important

Static statements applied uniformly across all members do not meet this standard. A single statement sent to every member cannot reflect individual proficiency and will be treated as non-compliant.

Capability statements must be submitted in **English**. LinkedIn handles localization for display in other languages.

## Quality Standards

Every statement you submit is reviewed against the standards below before it is approved. Statements that do not meet these standards will be returned with specific feedback. There is no limit on revisions, and once a statement meets the bar, it is approved.

### Content Standards

| # | Rule | Why It Matters |
| --- | --- | --- |
| 1 | **Specific action verb** | Avoid "uses" alone. The verb should describe what the member does: builds, analyzes, designs, generates, edits, deploys, reviews, automates. |
| 2 | **Names a real output or outcome** | The statement must reference what is being produced — not just that the member "works in" the product. Output can be an artifact (report, site, video) or an accomplishment (shipped a campaign, automated a workflow). |
| 3 | **Reflects actual usage behavior** | Grounded in usage data — features accessed, outputs created, workflows completed. Not aspirational. Not copy from your product marketing site. |
| 4 | **Third-person present tense** | "Uses X to do Y." Not first person, not past tense, not future tense. |
| 5 | **No marketing language** | No superlatives, no product taglines, no outcome inflation. Objective over subjective. "Designs professional pitch decks" is fine. "Creates stunning, AI-powered presentations that wow audiences" is not. |

### Format Requirements

| Requirement | Detail |
| --- | --- |
| **Character count** | Must be between 40 and 200 characters |
| **No first-person pronouns** | I, my, me, we, our — not permitted |
| **No future or conditional tense** | "will," "would," "can help you" — not permitted |
| **No banned phrases** | Superlatives ("stunning," "powerful," "best-in-class"), certification language ("certified," "completed," "trained"), aspirational language ("aspires to," "learning to," "looking to") |
| **Begins with a capital letter** | Required for display consistency |

### Character and Word Limits

| Field | Limit | Notes |
| --- | --- | --- |
| **Hard character limit** | 200 characters | Statements over this limit will not be approved. |
| **Recommended word count** | 12–18 words | Statements under 8 words are likely too vague. Statements over 20 words are likely trying to say too much. |
| **Minimum character count** | 40 characters | Statements under this threshold are likely incomplete (e.g., "Uses [Product]" alone). |

## Keeping Statements Current

Capability statements should evolve as member proficiency deepens. A member's first statement may reflect basic usage. Later statements should reflect the specificity and sophistication of their actual work.

**When to push an updated statement:**

- A member accesses new features or produces a new output type
- A member gains or loses Top User status
- A member's usage has meaningfully advanced — don't simply reconfirm the previous statement

**When not to update:** Do not push updates on a fixed schedule when there are no meaningful changes in usage.

**Inactive members:** If a member becomes inactive on your platform, you are not expected to refresh their statement. The existing statement remains with its last verified date, which LinkedIn displays visibly on the profile.

## Top User Designation

If you include top user status in your statements, re-evaluate which members qualify quarterly (at a minimum) or after significant changes to your active user base — such as substantial growth, a major new cohort, or significant churn.

## Submission and Approval Process

### Step 1: Prepare Your Statement Library

Before your integration goes live, compile the full set of capability statements you intend to use — covering your range of user types and use cases. Most partners submit between 10 and 50 statements; more complex products with broader user distributions may submit up to 200.

These are your statements, written in your voice. They should reflect how your product actually distinguishes between users — not a single generic statement applied to everyone. Think in terms of the buckets your evaluation logic already uses: different audiences, different use cases, different features accessed, different output types, different proficiency levels.

### Step 2: Submit for Review

Submit your complete statement library to your LinkedIn BD rep. Each statement is evaluated against the content standards and format requirements above. LinkedIn will either approve the statement or return it with specific feedback explaining what needs to change.

Note

Statements must be approved before you get access to production. There is no limit on revisions. Statements that meet all requirements are approved; statements that do not are returned with clear, actionable feedback.

Once approved, LinkedIn will return your statements mapped to unique IDs.

### Step 3: Map Your Users

Your system — typically an evaluation model or classification logic built on your product's usage signals — maps each member to the template ID that most accurately reflects their usage. Different members map to different IDs based on what they actually do in your product.

### Step 4: API Submission

When syncing member data, send the template ID for each member:

```json
{
  "capabilityTemplateId": "your_product_usecase_proficiency_01"
}
```

LinkedIn validates the template ID against the pre-defined templates agreed upon with your LinkedIn contact and renders the corresponding capability statement on the member's profile.

Important

If you do not send a valid template ID, the API returns an error with a clear error code. The Verified App card is not affected — only the capability statement field is rejected.

## Adding New Statements

As your product evolves or new use cases emerge, you can submit additional statements to your BD rep for review at any time. While a new statement is pending review, members who would map to it receive no capability statement. Once approved, those members receive the statement as soon as it is pushed to production.

LinkedIn will provide a standard review turnaround time. Partners in good standing are eligible for expedited review of new statement additions after initial onboarding.

## Ongoing Compliance

Partners are responsible for keeping their ID-to-member mappings accurate as their user base and product evolve. Statements that were approved at onboarding must continue to reflect real usage behavior — a statement approved for a given use case should only be sent for members whose actual usage matches it.

Partners who consistently send statements that do not match member usage, or whose statement library falls materially out of date with their product, may be asked to refresh their library. Continued non-compliance may result in removal from the Verified Apps program.

## Optional: Partner Definition Link

You may include an optional link field alongside the capability statement. When provided, it appears as a secondary callout on the app detail view with the capability statement to "learn more" — linking to your own documentation, external to LinkedIn.com, for the capability statement.

**Benefits:**

- Adds a credibility layer for recruiters and hiring managers who want to verify what the statement means in your product's context
- Reduces the pressure to over-explain capability in the statement itself, preserving character budget for behavior description
- Aligns with how other credentialing systems work — the badge links to the issuer's definition

**Constraints:**

| Constraint | Detail |
| --- | --- |
| Must point to public documentation | Not a login-gated page, dashboard, or sales page |
| Cannot be used for marketing destinations | e.g., sign-up pages |
| Displayed as secondary UI element | The statement itself carries the primary signal |
| URLs are validated at ingestion | If validation fails, the link is rejected but the capability statement is still accepted and displayed without a link |
| LinkedIn does not monitor links after ingestion | You are responsible for keeping links accurate and live. To update a broken or outdated link, resubmit via the API |

## Illustrative Examples

### Pass/Fail Reference

| Pass | Fail | Why It Fails |
| --- | --- | --- |
| Writes and reviews Python functions for data pipeline automation using GitHub Copilot in VS Code | Uses GitHub Copilot | Too vague — no output or domain |
| Designs multi-page websites and landing pages in Lovable using component-based layouts | Builds things in Lovable | No output specificity |
| Builds and deploys full-stack web apps on Replit, including backend APIs and database schemas | Is proficient in Replit | Not behavioral — sounds like a skill tag |
| Automates multi-step workflows in Relay.app connecting CRM, email, and Slack triggers | Uses Relay.app for automation | Too generic — no domain or output |
| Creates slide decks and visual presentations in Gamma for client proposals and internal reviews | Makes great presentations with Gamma | Marketing language, not behavioral |
| Edits and produces short-form video content in Descript, including transcription-based cuts and audiogram exports | Uses Descript for video | Too generic — no output specificity |

### Statements by Product

The following examples illustrate how strong capability statements look across different product categories. These are for reference only — your statements should reflect your specific product features and your members' actual usage.

#### Video & Audio Editing (Descript)

- Records, edits, and publishes podcast episodes in Descript using text-based editing, filler word removal, and multi-track audio.
- Edits long-form video and exports social clips and audiograms in Descript using transcript-based cuts and auto-captions.

*What makes these work:* specific action verbs (records, edits, publishes), named features (text-based editing, filler word removal, transcript-based cuts), and specific output formats (podcast episodes, social clips, audiograms).

#### Workflow Automation (Relay.app)

- Automates multi-step business workflows in Relay.app connecting CRM updates, email triggers, and Slack notifications.
- Uses Relay.app to build multi-step workflows with human-in-the-loop approval steps for sales and operations processes.

*What makes these work:* the second statement references a product-specific differentiator (human-in-the-loop approval) that immediately distinguishes a power user from someone running basic automations.

#### Web App Building (Lovable)

- Builds and deploys full-stack web applications in Lovable with custom UI, database integrations, and GitHub version control.
- Designs and ships customer-facing web applications in Lovable using prompt-based iteration, custom layouts, and one-click deployment.

*What makes these work:* "builds and deploys" covers a full lifecycle, and naming GitHub version control signals someone collaborating with developers — not just using a no-code tool casually.

#### Design & Prototyping (Figma)

- Designs and prototypes responsive web and mobile interfaces in Figma using interactive flows and component-based layouts.
- Builds and maintains component libraries and design tokens in Figma to support cross-functional product and engineering workflows.

*What makes these work:* the second statement signals a design systems contributor, not just a screen designer — "builds and maintains" implies ownership, and cross-functional handoff is a real professional output.

#### AI Creative Tools (Adobe Firefly)

- Generates on-brand marketing imagery in Adobe Firefly using text-to-image prompts and generative fill for campaign assets.
- Designs and retouches visual assets in Adobe Firefly using generative fill and vector recoloring for multi-channel marketing production.

*What makes these work:* naming specific features (generative fill, vector recoloring, text-to-image) separates a real user from someone who opened the product once. The output domain (marketing production, campaign assets) makes it professionally meaningful.

Questions about the capability statement standards or submission process should be directed to your LinkedIn partnership contact.