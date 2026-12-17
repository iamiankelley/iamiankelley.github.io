---
layout: default
title: Audience-Specific Release Documentation
permalink: /samples/release-note-samples/
description: Internal and external release documentation developed using an AI-assisted documentation workflow.
---

<div class="case-study" markdown="1">

<p class="eyebrow">Supporting artifact | AI agent development</p>

# Audience-Specific Release Documentation

## About this artifact

These release notes were developed as part of a 90-minute technical documentation leadership assessment for an enterprise software organization.

The assessment required two distinct sets of release notes based on information distributed across a Jira epic, an engineering pull request, and a product team conversation.

The intended audiences were:

- **External:** Insurance carrier administrators and claims managers.
- **Internal:** Customer Success and Support teams.

The following samples are anonymized adaptations of the original submission. They retain the fictional insurance claims scenario and incorporate retrospective editorial and technical corrections.

---

## Sample 1: External release notes

### Automated Severity Triage

**Product:** Claims Manager  
**Release:** Winter 2026  
**Availability:** Pilot and opt-in

### Overview

To help your team process claims more efficiently, Claims Manager now includes automated severity estimates for auto claims. By analyzing photos uploaded during the First Notice of Loss (FNOL), the system can automatically identify claims eligible for your Fast Track queue.

This feature is designed to reduce manual triage time and improve claims processing efficiency.

### Key capabilities

- **Automated Damage Assessment:** The system evaluates FNOL photos to provide an estimated damage severity score.
- **Visual Prioritization:** Adjusters can now see severity badges directly in their claim queues, categorized as Low, Medium, or High. This helps teams prioritize claims based on estimated damage severity.
- **Fast Track Routing:** You can now automate the assignment of eligible low-severity claims. When a claim meets your specified criteria, it is automatically moved to the Fast Track queue for expedited handling.

### Adjuster workflow

Claims routed to the Fast Track queue follow your standard workflow.

**Note:** This feature only automates initial queue assignment. All claims routed to Fast Track still require final review and approval by an adjuster.

### Configuration and settings

Carrier administrators can manage triage settings to align with their specific business rules.

- **Threshold Management:** Define the score below which a claim qualifies for Fast Track routing. The default threshold is 0.8.
- **Navigation:** To adjust these settings, navigate to **Admin > Claims Settings > Triage**.

### Requirements and limitations

- **Routing Criteria:** For a claim to be automatically routed to Fast Track, its severity score must be below the configured threshold, it must have at least three uploaded photos, and the Total Loss indicator must not be selected.
- **Initial Scoring:** The severity estimate is calculated based on the initial set of uploaded photos. Adding additional photos after initial triage does not currently trigger a recalculation.
- **API Access:** For technical teams, the severity estimate is available via the Claims API v3.

### How to enable this feature

This feature is available to participating pilot carriers and carriers that opt in during the Winter 2026 release.

Contact your Customer Success Manager to request enablement for your organization.

---

## Sample 2: Internal release notes

### Photo Severity Triage

**Product:** Claims Manager  
**Feature flag:** `triage_severity_v2` (Default: OFF)  
**Release:** Winter 2026 (Pilot and opt-in only)

### Feature overview

To improve claims processing efficiency, Claims Manager now uses a vision-inference model to automatically score damage severity based on photos uploaded during First Notice of Loss (FNOL).

This allows the system to prioritize claims by estimated damage severity and automatically route eligible claims to the Fast Track queue.

**Note:** A detailed explanation of why a specific score was assigned is not available in this release.

### What's new

- **Automated Severity Scoring:** The system triggers an asynchronous scoring job upon photo upload. It aggregates scores ranging from 0 to 1 across all photos, using the maximum score to determine claim-level severity.

- **Adjuster Queue Badges:** A new severity badge appears in the adjuster queue to help with prioritization:

    - Low: Below 0.4
  - Medium: 0.4 through 0.8
  - High: Above 0.8

  **Verification note:** These badge thresholds reflect the original assessment submission. Engineering confirmation is required before production publication.

- **Fast Track Auto-Routing:** Claims are automatically assigned to the `FAST_TRACK` queue if they meet all of the following criteria:

  - The severity score is below the carrier-defined routing threshold.
  - The `total_loss_indicator` is not true.
  - The claim has at least three photos.

- **Carrier Configuration:** Once the feature is enabled, administrators can configure the routing threshold in **Admin > Claims Settings > Triage**.

### Technical details and API

- **API Update:** The `severity_score` field (float, nullable) has been added to the `claim.triage` object in `GET /v3/claims/{id}`.
- **Latency:** Scoring has a reported p95 completion time of 40 seconds after the final photo upload. The API field remains null until scoring is complete.
- **Default Threshold:** The default `fasttrack_threshold` is 0.8.

**Verification note:** The configurable Fast Track routing threshold and severity badge thresholds represent distinct product behaviors. The original assessment identified conflicting information about the default routing threshold. Both sets of values require engineering confirmation before production publication.

### Requirements and limitations

- **Enablement:** This feature is controlled by a feature flag that is off by default. For the Winter release, availability is limited to three pilot carriers and carriers that opt in through their Customer Success Manager.
- **Scoring Logic:** The score is calculated after the initial photo upload event. If additional photos are added later, the score is not currently recalculated.
- **Model Evaluation:** During pilot testing, the model demonstrated an 87% agreement rate with appraiser-assigned severity. This measures agreement, not independently verified damage assessment accuracy.

### Internal FAQ for Support and Customer Success

**Does this replace the adjuster?**

No. It only changes the initial queue assignment. An adjuster must still review and approve the claim.

**Why didn't a claim route to Fast Track?**

Verify that:

- The severity score is below the configured routing threshold.
- The claim has at least three photos.
- The Total Loss indicator is not selected.

Also verify that the feature is enabled for the carrier and that scoring has completed.

**Can we use the term "AI" with customers?**

No. Legal has requested that customer-facing communications use the term "automated severity estimate."

Internal discussions may use "AI" or "vision model."

---

## Audience adaptation

Both sets of release notes describe the same functionality but prioritize different information based on audience needs.

| Documentation element | External | Internal |
| --- | --- | --- |
| Customer-facing functionality | Included | Included |
| Configuration and requirements | Included | Included |
| Adjuster responsibilities | Included | Included |
| Technical scoring methodology | Omitted | Included |
| API field definitions | Omitted | Included |
| Feature flag details | Omitted | Included |
| Scoring latency | Omitted | Included |
| Model evaluation results | Omitted | Included |
| Support troubleshooting | Omitted | Included |
| Legal terminology guidance | Applied | Explicitly documented |

The objective is not simply to simplify technical content for external audiences. It is to determine which information each audience needs to understand, use, configure, or support the functionality.

## Human editorial oversight

During the original assessment, I reviewed and refined the AI-generated content to improve consistency, readability, and clarity.

My editorial changes included:

- Applying bold formatting to key elements.
- Applying italics to screen names in accordance with established organizational conventions.
- Revising supplemental information to provide additional context and improve comprehension.

These edits demonstrate the importance of human editorial oversight in AI-assisted documentation workflows.

## Retrospective quality assurance

A subsequent review conducted while preparing this portfolio identified additional opportunities to improve the original submission.

The portfolio adaptations incorporate the following changes:

- Identified severity badge thresholds and the default routing threshold as separate verification requirements.
- Clarified the distinction between feature activation and administrator configuration.
- Expanded troubleshooting guidance to address all documented routing criteria.
- Distinguished intended operational benefits from measured results.
- Clarified the interpretation of model evaluation statistics.

These changes were made after the assessment and are not represented as part of the original 90-minute submission.

The original assessment source materials are no longer accessible. Technical values have therefore been retained from the original submission, with outstanding verification requirements explicitly identified.

The retrospective reinforces an important principle: AI-assisted drafting and editorial review do not eliminate the need for authoritative product verification.

## Related artifact

[Release Note Quality Assurance Agent](/samples/release-note-review-agent/)

</div>
