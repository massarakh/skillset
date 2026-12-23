---
name: to-spec
description: "По итогам интервью grill-me или согласованного обсуждения готовит локальный черновик спецификации (Vision). Запускается только по явной команде to-spec."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

This is the Vision step after `grill-me`. Use only when explicitly invoked. Read the recorded interview decisions when they exist. Keep unsettled requirements visible under Further Notes as open decisions, identifying anything that blocks scope or acceptance.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations.

3. Draft the spec with the template below. Use the project’s spec path and format when defined. Otherwise write a new local draft at `docs/vision.md` in the project repository. If that file belongs to another change, use `docs/changes/<feature-slug>.md`; update an existing spec only when it is the intended target. Add a draft status, and preserve explicit requirement IDs or assign stable IDs if the project uses them.
4. Share the draft path and any decisions that are still open. The owner confirms the Vision before decomposition with `epic-to-issues`. Local drafting does not publish to a tracker, create tickets, or apply readiness labels.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
