---
layout: default
title: UI Content Review Demonstration | Ian Kelley
description: Demonstrating the evolution from AI-assisted interface content creation to context-specific content standardization.
permalink: /samples/ui-content-review/
---

<div class="case-study" markdown="1">

[← Back to UI/UX content design case study](/projects/ui-ux-content-strategy/)

<p class="eyebrow">Illustrative writing sample · UX Writing</p>

# UI Content Review Demonstration

Demonstrating the evolution from AI-assisted interface
content creation to context-specific recommendations
that establish a single source of truth.

*This fictional example illustrates the methodology I
developed for enterprise UI content creation. It does
not contain proprietary product content or represent
an original company deliverable.*

## Scenario

A user is attempting to save a maintenance request
with a due date that occurs before the start date.

The application requires the due date to occur on
or after the start date.

## Original interface content

> ERROR
>
> The inputted Due Date is invalid. Please try again.

### Identified issues

- The title does not identify the specific problem.
- Capitalization is inconsistent with sentence case.
- The wording is unnecessarily awkward.
- The message does not explain the validation rule.
- The user is not given a clear recovery instruction.

## First-generation agent: recommendation A

<div class="project-card" markdown="1">

### Due date is before the start date

Select a due date that is on or after the start date.

</div>

**Editorial rationale**

- Identifies the cause of the validation error.
- Provides a specific, actionable recovery instruction.
- Uses consistent terminology and sentence case.
- Removes unnecessary technical language.

## First-generation agent: recommendation B

<div class="project-card" markdown="1">

### Check the due date

The due date must be on or after the start date.

</div>

**Editorial rationale**

- Uses a concise, task-oriented title.
- Clearly communicates the validation requirement.
- Maintains consistent terminology.
- Provides a shorter alternative without sacrificing
  functional accuracy.

## Editorial comparison

| Evaluation criteria | Recommendation A | Recommendation B |
| --- | --- | --- |
| Technical accuracy | Meets requirement | Meets requirement |
| Sentence case | Consistent | Consistent |
| Clarity | Explicitly identifies the issue | Clearly states the validation rule |
| Tone | Direct and instructional | Conversational and concise |
| Recovery guidance | Provides a direct instruction | Explains the required correction |

## Evaluating the first-generation approach

Both recommendations satisfy the established writing
requirements and accurately communicate the applicable
product behavior.

However, they are not equally effective for every
interface context.

Providing multiple acceptable recommendations requires
the designer to determine which option best supports
the intended customer experience.

While this approach was effective for independent
content creation, product-wide content standardization
required a single source of truth.

## Second-generation agent: preferred recommendation

The second-generation methodology evaluates the
specific interface context and produces one preferred
recommendation supported by editorial rationale.

<div class="project-card" markdown="1">

### Due date is before the start date

Select a due date that is on or after the start date.

</div>

### Standardized output

| Field | Content |
| --- | --- |
| Accepted | Due date is before the start date. Select a due date that is on or after the start date. |
| Reasoning | Identifies the specific validation issue, communicates the applicable requirement, provides an actionable recovery instruction, and maintains consistent terminology and sentence case. |

### Why this recommendation is preferred

The user has encountered a validation error while
attempting to complete a task.

In this context, identifying the specific cause of
the error and providing an explicit recovery instruction
is more useful than presenting a general instruction
to check the date.

The recommendation therefore prioritizes:

- Contextual relevance.
- Technical accuracy.
- Actionable recovery guidance.
- Editorial consistency.
- Reduced ambiguity.

The preferred recommendation establishes a single
source of truth for recommended interface wording while
preserving the reasoning behind the editorial decision.

## Human editorial accountability

A single AI-generated recommendation does not eliminate
the need for human verification.

The recommendation must still be evaluated against
actual product behavior, established writing standards,
and the intended customer experience before
implementation.

The objective of the second-generation methodology
is to reduce unnecessary editorial ambiguity,
not to transfer final editorial accountability
to artificial intelligence.

## Verification safeguards

Before implementing interface content, the reviewer
should confirm that:

- The wording accurately reflects product behavior.
- The recovery instruction is technically valid.
- Terminology matches the surrounding interface.
- The recommendation follows established writing standards.
- No unsupported functionality or behavior has been
  introduced.
- The message is appropriate for its intended audience
  and interface context.

AI supports content creation and evaluation.
Final editorial decisions remain human responsibilities.

---

[← Back to UI/UX content design case study](/projects/ui-ux-content-strategy/)

</div>
