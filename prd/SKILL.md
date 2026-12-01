---
name: prd
description: "Use when the user says 'write a PRD,' 'create requirements,' 'product requirements,' 'define the product,' or provides feature descriptions that need to be formalized into a PRD."
---

# Product Requirements Document — Hybrid Approach

Write PRDs that combine **human truths** (the quality bar) with **structured requirements** (the technical handoff). The PRD answers "what" and "why." The architect takes it and creates the HLD ("how").

**The PRD is the complete contract:** everything described will be built; everything not described will not be built. The developer is treated like a plumber — they implement exactly what is written and nothing more. If a message, a confirmation, or a state is not written down, it will not exist.

**The PRD is written for a five-year-old:** a child reading it understands the product completely and has no questions about it — what it is, what it does, what happens at every moment — without ever needing to know how it is built. If a sentence can't be understood without knowing the implementation, it doesn't belong in the PRD.

**The PRD is written for a five-year-old:** every sentence must be understandable with no questions about the product — it says what the product does, never how it is built. If a sentence needs implementation knowledge to be understood, it does not belong in the PRD.

---

## When to Use

- User asks to write, create, or draft a PRD
- User provides a feature idea, draft, or notes and needs them formalized
- User wants to improve or restructure an existing PRD
- User needs to define product requirements before handing off to architecture

---

## How It Works

1. **Find the essence before the structure.** What is the one thing this product is? Write it as a one-line ("Hand it over, walk in.") and a hero moment the whole product serves. Everything in the PRD exists to serve that moment.
2. **Decide for the user.** No knobs, no options, no "configurable." When the team can't decide, the PRD must — and the choice goes in the Decisions Log. An open question is a deferred decision; close it or kill it.
3. Take whatever the user provides — a sentence, a paragraph, a draft, a conversation — and produce the full PRD.

**If critical information is missing, ask.** Don't guess at business decisions. But don't interrogate the user either — ask only what you can't reasonably infer.

Examples of "ask":
- You don't know who the user is or what the product does
- A requirement contradicts another and you can't resolve it
- Scope is ambiguous in a way that changes architecture

Examples of "don't ask, just decide or omit":
- Obvious non-functional defaults (HTTPS, responsive design)
- Formatting choices
- Things the user clearly hasn't thought about yet (flag them in the Decisions Log, then close them)

---

## Template

```markdown
# [Product Name] — PRD [Version]

## One Line

[The product in five words or fewer. Everything serves this.]

---

## Promises

**Promise to [persona A]:** "..." 
**Promise to [persona B]:** "..."

---

## The Hero

[The one moment the product lives for. One or two sentences. If this moment doesn't feel like magic, nothing else matters.]

---

## The Story

[1-3 sentences. What does the user do? End-to-end in plain language.]

---

## Human Truths (The Quality Bar)

These are not features. They define "done right."
The architect uses these to make judgment calls.

1. **"[Feeling statement]"**
   [Brief explanation of what this means in practice]

[3-5 truths. Never more than 7. More means you haven't found the essence.]

---

## Scope

| In Scope | Out of Scope |
|----------|-------------|
| ... | ... |

Out of Scope must also state what is deliberately not built: visual styling (colors, fonts, layout, animations), unstated UI, unstated features. Not described = not built.

---

## Functional Requirements

### [Area Name]

| ID | Requirement |
|----|-------------|
| FR-1 | [One sentence. What the system does.] |

[Group by functional area. Keep each requirement atomic — one behavior per row.]

### User experience — exact copy (a requirement)

| ID | Requirement |
|----|-------------|
| FR-x | [Exact, verbatim copy for a moment — dialogs, confirmations, refusals, success/failure messages.] |

[Every user-facing message is a requirement, written verbatim so the developer uses these exact words and invents nothing.]

---

## Non-Functional Requirements

| Category | ID | Requirement |
|----------|-----|-------------|
| Performance | NFR-1 | ... |
| Reliability | NFR-2 | ... |
| Security | NFR-3 | ... |

---

## User Flow

For each persona, give a **main path** (the one motion) and the **scenarios** that live inside it. A flow is never one line — creating, buying, and entering each hold many branches.

### [Persona] — [Goal]

**Main path:** [step → step → step]

| Scenario | What the user sees | FR |
|----------|--------------------|----|
| [Branch or edge] | [Verbatim copy shown at this moment] | [FR reference] |

[Every scenario maps to a requirement. The "What the user sees" column carries the exact copy.]

---

## Acceptance Scenarios

| ID | Scenario | Given | When | Then |
|----|----------|-------|------|------|
| SC-1 | ... | ... | ... | ... |

[Cover: happy path, edge cases, errors, and the confirmation moments — every irreversible action asks first, every purchase answers back, every refusal explains why.]

---

## Decisions Log

| ID | Decision | Choice | Rationale |
|----|----------|--------|-----------|
| DEC-1 | ... | ... | ... |

[Record key decisions so future readers know WHY, not just WHAT. Include "deliberately did nothing" decisions — choosing the least machinery is a decision.]
```

---

## Writing Rules

### The Essence
- Find the one line and the hero moment first. If you can't write the product in five words, you don't know what it is yet.
- Every section serves the hero. Anything that doesn't is a candidate for Out of Scope.

### Written for a Five-Year-Old
- The PRD must be fully understandable with zero knowledge of how the product is implemented. Implementation is the architect's job, never the reader's requirement.
- Test every sentence: would a child have any question after reading it? If "what happens when...?" can be asked and the answer isn't already in the document, the PRD is incomplete. If "how does it work?" can be asked, you've leaked implementation.
- Use plain words. If a term requires technical knowledge, replace it with the product rule it stands for ("the handover requires connectivity" — not the mechanism behind it).
- Every claim is unambiguous. No "etc.", no "friendly message", no "appropriate error". Write the exact words or say nothing.

### Human Truths
- Write in first person from the user's perspective: "I never wonder what to do next"
- Must be testable by feel — if you can't demo it and ask "does this feel right?", rewrite it
- No technical jargon. A designer, PM, and engineer must all understand it the same way
- 3-5 truths. Never more than 7.

### Requirements
- One behavior per row. If you use "and", split into two rows.
- Use "shall" for requirements, not "should" or "could"
- Don't prescribe implementation. Say WHAT, never HOW.
  - Bad: "The system shall use WebSocket for real-time updates"
  - Good: "The system shall display results as they become available"
- **No technology leakage.** Implementation terms (protocols, wallets, chains, consensus, etc.) must not appear in user-facing product language. If a technical fact forces a product rule (e.g., "the handover requires connectivity"), state the rule, not the mechanism.
- **Never expose a knob.** "Configurable" means you haven't decided. State the fixed product rule: "no user shall ever configure or choose it."
- Every requirement must be traceable to at least one human truth

### Exact Copy (the contract)
- Every user-facing message is a requirement, verbatim. Developers must use these exact words.
- Every action answers back: success, failure, and in-between are always visible.
- Every irreversible action asks first, with exact words (deploy, transfer, spend, delete).
- Every refusal explains why, in human words. A blocked user is never left guessing.
- Put the copy in the flow's "What the user sees" column AND in the FR. The duplication is intentional — it guarantees the words get used.

### No Half-Promises
- Never promise something the flow as a whole can't deliver. If the flow requires connectivity, don't promise offline — not even in part. A half-promise is an asterisk; cut it or rephrase honestly.

### Do Nothing Is a Feature
- Prefer the least machinery. "Nothing happens" is often the right product answer (a past ticket stays as it is; the truth speaks for it).
- Record "deliberately did nothing" in the Decisions Log with the rationale.

### User Flow
- A flow is main path + scenarios, never a single line. Each branch and edge is a scenario row, and each row maps to an FR.

### Acceptance Scenarios
- Cover happy path first, then edge cases, then errors
- Cover the confirmation moments: irreversible actions ask first, purchases answer back, refusals explain why
- Use Given/When/Then format
- Be specific enough that QA can write tests from them
- Be general enough that implementation isn't prescribed

### Scope
- "Out of Scope" is mandatory. It prevents scope creep and sets expectations.
- Be explicit. "No user accounts" is better than not mentioning accounts at all.
- State what is deliberately not built: visual styling (colors, fonts, layout, animations), unstated UI. Not described = not built.

### Decisions Log
- Record every non-obvious choice
- Record "decided to do nothing" choices
- Always include rationale — the "why" is more valuable than the "what"
- Close open questions. An open question is a deferred decision; resolve it or kill it. A complete PRD has none.

---

## Anti-Patterns (Reject These)

| Pattern | Problem | Fix |
|---------|---------|-----|
| "The system shall provide a configurable..." | You haven't decided. Decide. | State the fixed product rule; no user configures it. |
| Half-promises / asterisks ("works offline, but only if...") | The flow can't keep it. | Cut it or rephrase honestly. |
| Promising offline/no-connectivity when the flow requires connectivity | Impossible promise. | State the rule: connectivity is required. |
| No exact copy (developer invents the UX) | The app gets ruined by guesses. | Put verbatim messages in the flows AND the FRs. |
| Technology leakage ("covenant UTXO", "confirmation depth") | Users don't care how it works. | State the product rule, never the mechanism. |
| Feature list without human truths | No quality bar. Devs meet the letter, miss the spirit. | Add truths first. |
| Human truths without requirements | Inspirational but unimplementable. | Add structured requirements. |
| No hero / no one-line | The product has no spine. | Write the one line and the hero moment first. |
| Reader needs implementation knowledge to understand it | That's an HLD, not a PRD. A five-year-old should get it. | Rewrite in plain product language; state the product rule, never the mechanism. |
| User flow as one line | Real flows have branches. | Main path + scenario table, each row mapped to an FR. |
| "The system should..." | "Should" is optional. Is it required or not? | Use "shall" or remove it. |
| 50+ requirements in flat list | Unreadable. | Group by area, max ~10 per group. |
| Prescribing architecture | That's the architect's job. | Describe behavior, not mechanism. |
| Missing "Out of Scope" | Guaranteed scope creep. | Always include it, including what's not built (styling, unstated UI). |
| Open questions left open | Deferred decisions. | Close them or kill them in the Decisions Log. |

---

## The Handoff Test

The PRD is complete when:
1. A designer can build wireframes from The Story + Human Truths + User Flow
2. A developer can build the UI from the exact copy in the flows — no message, state, or confirmation left to invention
3. An architect can write an HLD from the Functional/Non-Functional Requirements
4. QA can write test cases from the Acceptance Scenarios
5. A PM can say "yes, this is what we agreed to build"

If any of these five can't do their job from this document alone, the PRD isn't done.
