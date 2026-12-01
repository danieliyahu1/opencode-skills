---
name: requirements-review
description: Structured requirements review process — use whenever you receive a product requirements page and need to analyze it before writing an HLD or starting development. Guides you through identifying flows, reviewing each flow against 6 categories, drawing user flow diagrams, and writing acceptance scenarios to surface all gaps before the PM meeting.
---

# Requirements Review Process

Use this skill whenever you receive a requirements page from a product manager and need to review it professionally before starting an HLD or development.

The goal is to shift from **passive reading** to **active analysis** — surfacing all gaps, ambiguities, and missing edge cases before any design or coding begins.

---

## Full Structure

```
Requirements
      ↓
Step 1: First read
        → Understand the problem, who it's for, expected outcome
      ↓
Step 2: Identify all flows
        → List every distinct journey / action / actor
      ↓
Step 3: Structured review per flow
        → Apply 6 categories to each flow
        → Write every gap as a specific question
      ↓
Step 4: User flow diagram per flow
        → Draw all steps and decision points
        → Any undrawable path = gap → add to questions
      ↓
Step 5: Acceptance scenarios per flow
        → Write Given/When/Then for happy path + edge cases
        → Any unwritable scenario = gap → add to questions
      ↓
Consolidated list of questions → ready for PM meeting
```

---

## Step 1: First Read — Understand the Goal

Read the requirements **once, no notes, no analysis**.

Ask yourself:
- What problem is this solving?
- Who is it for?
- What is the expected outcome?

Do not analyze yet — just build a mental picture.

---

## Step 2: Identify All Flows

Read again and list every distinct journey described in the requirements.

How to find flows — ask:
- What are the different **actions** that can be performed?
- Are there different **actors** involved?
- Are there different **starting conditions** that lead to different paths?

Output: A flat list of flows:
```
Flow 1: ...
Flow 2: ...
Flow 3: ...
```

---

## Step 3: Structured Review — Per Flow

For each flow, go through the 6 categories and ask:
**"Does the requirement cover this angle for this flow? If not — it is a gap."**

### The 6 Categories (Fixed — Always Apply All 6)

| # | Category | Questions to ask |
|---|----------|-----------------|
| 1 | **Functional Completeness** | Is the full flow described? What starts it? What ends it? What does success look like? |
| 2 | **Edge Cases & Error Paths** | What can go wrong? What happens in unexpected situations? What if the flow is interrupted? |
| 3 | **Data** | What information is involved? Are constraints defined? What happens to the data? |
| 4 | **Actors & Permissions** | Who can perform this flow? Are there any restrictions on who can do what? |
| 5 | **Non-Functional** | Are there any constraints on performance, security, or reliability? |
| 6 | **Integration** | Does this flow interact with anything else? Does it affect existing behavior? |

**Important:**
- The 6 categories are a **fixed set** — always go through all 6 for every flow
- The questions under each category are **not fixed** — use them as prompts and add your own based on context
- If a category genuinely does not apply to a specific flow, skip it — but always consciously ask first

Output: A list of gaps per flow, written as specific questions:
```
Flow 1 — [name]:
  - [specific question about a gap]
  - [specific question about a gap]

Flow 2 — [name]:
  - [specific question about a gap]
```

---

## Step 4: User Flow Diagram — Per Flow

For each flow, draw the steps and all decision points visually.

```
[Start]
   ↓
[Action]
   ↓
[Decision?]
  /      \
Yes       No
 ↓         ↓
[Result] [Result]
```

Rules:
- Any branch you **cannot draw** = a gap → add to questions list
- Any path with **no result** = a gap → add to questions list

Output: A diagram per flow + any new gaps discovered.

---

## Step 5: Acceptance Scenarios — Per Flow

For each flow, write plain-language scenarios covering the happy path and all edge cases found.

```
Scenario: [name]
  Given  [starting condition]
  When   [action taken]
  Then   [expected result]
```

Rules:
- Cover the **happy path first**, then edge cases
- If you **cannot write a scenario** for a path = a gap → add to questions list
- These scenarios become your **definition of done** — if the PM validates them, you have a contract

Output: A set of scenarios per flow.

---

## Key Rules

| Rule | Description |
|------|-------------|
| Flow level | Always analyze per flow, never the whole feature at once |
| Categories are fixed | Always apply all 6, skip only if genuinely not applicable |
| Questions are open | No template — write whatever gap you find |
| No assumptions | If it is not written in the requirements, it is a gap |
| Every gap = a specific question | Never leave a vague comment |
| Questions reference requirements | Every PM question must cite the requirement number(s) it relates to (e.g., *Req 1.27, 1.27.2*) |
| Scenarios = definition of done | If PM validates them, you have a contract |

---

## How to Apply This Skill

When the user shares a requirements page:

1. Read the requirements provided
2. Execute Steps 1–5 above against those requirements
3. Output the results in this format:

---

### Flows Identified
- Flow 1: ...
- Flow 2: ...

---

### Structured Review — Gaps Found

**Flow 1: [name]**
- Category 2 (Edge Cases): [specific question]
- Category 3 (Data): [specific question]

**Flow 2: [name]**
- Category 1 (Functional Completeness): [specific question]

---

### User Flow Diagrams
[Draw each flow diagram]

---

### Acceptance Scenarios

**Flow 1: [name]**
```
Scenario: [happy path]
  Given ...
  When  ...
  Then  ...

Scenario: [edge case]
  Given ...
  When  ...
  Then  ...
```

---

### Questions for PM Meeting
*Undefined behaviors that need PM clarification before development can begin. Each question references the requirement(s) it relates to.*

1. [question] *(Req X.X)*
2. [question] *(Req X.X, X.X)*
