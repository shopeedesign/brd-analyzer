---
name: brd-analyzer
description: Analyze a BRD to extract business context, pain points, requirement gaps, product options, and meeting questions before a PRD is written.
---

# BRD Analyzer

Use this skill when the user wants help understanding a BRD, summarizing business requirements, challenging assumptions, or preparing for alignment meetings.

## Inputs

Collect these before analyzing:
- BRD source: pasted text, local file, Google Doc link, or document ID
- Target systems or product areas
- Any extra context from the user

## Execution

1. Read the BRD content.
   If the source is a Google Doc, use `google-workspace` if available in this environment. If not, ask the user for the relevant text or document export.
2. Gather system context.
   If the user has internal docs, use `confluence-search` or local repo docs to understand current capabilities and constraints.
3. Produce an analysis, not a restatement.

## Output

Structure the result in three sections:

### 1. Business Pain Points
- Current state
- What is broken or inefficient
- Why the request matters now

### 2. Requirement Summary
- Core asks, distilled
- Priority assessment
- Missing information, contradictions, or weak assumptions

### 3. Product Options And Open Questions
- Two or three plausible solution directions grounded in current system capability
- Risks and implementation considerations
- A meeting-ready list of questions to confirm with stakeholders

## Rules

- Do not rewrite the BRD line by line.
- Be explicit when something is unclear or inconsistent.
- Prefer concrete product reasoning over generic wording.
- If there is not enough context to judge feasibility, say what is missing.
