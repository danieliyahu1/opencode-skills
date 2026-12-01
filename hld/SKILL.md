---
name: hld
description: "Use when the user asks for a High-Level Design (HLD), an architecture/design doc, or when a PRD (ideally reviewed) needs to be turned into a technical design that explains how the system will be built."
---

# High-Level Design (HLD) — Reusable Instructions

An HLD is the bridge between a PRD and implementation.

- PRD answers: **what** and **why** — and carries the **acceptance scenarios**.
- HLD answers: **how** — an implementation spec that tells a developer what to build and how.
- LLD answers: **how** at the code / exact schema level.

Important boundary:

- HLD includes **components with all the details needed to implement them**, system behavior (flows), contracts at the interface level, and open questions.
- HLD does **not** include internal method signatures, detailed function arguments, or full field-by-field API specs. Those belong in an LLD and/or an API spec.

---

## When to Use

- A PRD exists and the team needs a design doc that a developer can implement from.
- You need to align on component boundaries and what each component contains.
- You need to de-risk before implementation (unknowns surfaced, not hidden).

If the PRD is ambiguous, ask the user.

---

## The One Principle: The Developer Is the Customer

The HLD is read by a developer who may not know the project. There are two classic failure modes:

- **Too complex** — the same fact stated 3–4 ways (flow table + sequence diagram + contract + restated acceptance criteria). The system isn't complex; the document is.
- **Too lean** — cutting *coverage* (flows, components) instead of *duplication*. A developer can't implement from a document that describes architecture but not what to build.

**Fix: complete coverage, one home per fact.** Every implementable thing appears once, under its owner. Cut redundancy, never coverage.

A developer should be able to read the HLD top to bottom and implement — knowing **what to build**, **how each piece works**, **how the pieces behave together**, and **what is unknown**.

**Treat the reader like they are five years old.** No assumed knowledge, no implicit context, no "obvious" steps: every fact a developer needs is written down, and a developer who has never seen the project can follow it without asking anyone. If a step is not spelled out, a developer will guess — and guess wrong.

---

## Structure (Implementation-Spec Template)

This is the recommended default: lean, technical, component-centric. Heavy sections (capacity, cross-cutting, rollout) are optional and added only when scale or risk warrants.

```markdown
# [System] — HLD vX

## 0. Source of truth
- Link to the PRD (the source of truth). One line: this HLD covers <requirement ids>;
  the PRD acceptance scenarios are the done-bar.
- No other top matter. The top is a PRD link, nothing more.

## 1. External dependencies
- What we build against (not constraints). Table: dependency → role.
- Include the concrete APIs/docs we use (with links).

## 2. What to build (components)
- The components (deployables/modules). Each component is SELF-CONTAINED —
  all details needed to implement it, including its PRD coverage ("Covers:") and
  its stack.

## 3. Behavior (the PRD's User Flows as trees)
- Draw each PRD User Flow as a tree: the trunk is the main path, branches are the
  scenarios. Every node names the component → API call; every leaf carries the
  exact app response (verbatim copy when the PRD specifies it) + its requirements.
- Start with a short "Components & endpoints" reference so the trees can use short
  names (e.g., Web · Kit · API · wallet · Door · chain).
- Customer-facing narrative stays in the PRD; this is what the system does.

## 4. Open questions
- The unknowns, each stating what it affects. No build order, no gates.
```

---

## Component Anatomy (Each Component Is Self-Contained)

For every component, include everything a developer needs to implement it without reading another section:

- **Responsibility** (and non-responsibility, data ownership).
- **Stack** — the language/framework/SDKs the component is built with (e.g., "TypeScript over kaspa-wasm", "React + Vite"). Without it the developer guesses.
- **States / rules** it implements (if it has any).
- **The exact mechanism**: transaction shapes, schemas, algorithm pseudocode — the concrete details.
- **Failure behavior**: error taxonomy, retries, idempotency, degraded mode.
- **Covers:** the PRD ids (FR / NFR / SC / DEC) it satisfies.

---

## How It Works

1. **Extract design drivers from the PRD** — top flows, entities + lifecycle, NFRs, constraints.
2. **Decompose into components** with strict responsibilities; each owns its data.
3. **Write each component fully** — self-contained, implementable in isolation.
4. **Draw the behavior** — the PRD's User Flows as trees (trunk = main path, branches = scenarios, nodes name component → API calls, leaves carry the exact copy).
5. **State unknowns** — open questions, each with what it affects.
6. **Reference the PRD** — acceptance = the PRD acceptance scenarios (mapped, not restated); every section carries a `Covers:` line.

---

## Flows: Trees with Branches

Every flow has more than one outcome, and **each outcome triggers a different response from the app**. A table hides this; a **tree** shows it. Draw each PRD User Flow as a tree:

- **Trunk** = the main path (the one happy motion), top to bottom.
- **Branches** = every decision/outcome, at the point where it diverges.
- **Every node names the component → API call** (who calls whom, and which endpoint).
- **Every leaf carries the exact app response** (verbatim copy when the PRD specifies it) + its requirements.

```
Flow — The door: Enter   (main path: guard QR → scan → approve → confirmed → walk in)

Door renders event QR, full-screen                     FR-9
└─ attendee scans (wallet + Kit)
   ├─ no live ticket → "You have no ticket for this event."   FR-28
   └─ live ticket → dialog "Hand over your ticket to [event]?"
       ├─ Cancel → nothing happens
       └─ Approve → Kit builds use tx → Kasware signs → broadcast → Chain
           ├─ upstream/network → "No connection - handover can't complete."
           └─ CONFIRMED → Door → API GET /v1/tickets/{id}
               ├─ gone, fresh → "You're in." → admit
               ├─ gone earlier → "This ticket was already used."
               └─ not fresh → "You don't hold this ticket."
```

**Start with a components & endpoints reference** so the trees can use short names (e.g., Web · Kit · API · wallet · Door · chain) and one `[build → sign → broadcast]` shorthand instead of repeating the calls in every branch.

**Each trunk-to-leaf path is independently implementable.** State this in the section: implement one path end-to-end, verify it against the PRD acceptance scenarios (e.g., on a testnet), then add the next branch. The app grows branch by branch.

**Version, not MVP.** State the version once in the section intro (e.g., "Version 1 — demo MVP"). Don't add a per-node version column; don't pad with future/out-of-scope items.

**Standard failure handling, stated once.** For shared mechanics (retry/backoff on `upstream`/`network`), define one rule in the component that owns errors and reference it in branches — don't repeat the mechanics under every branch. The *distinct app response* per scenario is still written at each leaf.

---

## Writing Rules

- The developer is the customer. Cut duplication, never coverage.
- Every component states its stack (language / framework / SDKs); build-time-only tools are marked as such.
- Treat the reader like they are five years old: no assumed knowledge, no implicit context; every step a developer needs is explicit and self-contained.
- Reference the PRD whenever possible: link it at the top, cite requirement IDs throughout (each component carries `Covers:`, each flow leaf carries its FR/SC), and point back to the PRD for the narrative — never let the HLD stand without the PRD behind it.
- Every fact has one home; each component is self-contained.
- Reference the PRD; do not restate it (user flows, scenarios, and decisions live there).
- Acceptance = the PRD acceptance scenarios mapped to what you build; do not restate them.
- Flows are trees with branches (trunk = main path, branches = scenarios), not customer journeys or flat tables.
- Every branch node names the component → API call; every leaf carries the exact app response + its requirements; each trunk-to-leaf path is independently implementable. Build one path, verify it, then add the next.
- Dependencies = what we use; constraints = rules we must obey. State constraints where they apply (e.g., a fee floor in the fee section), never as dependencies.
- Diagrams: keep ASCII/pre blocks. Do not build the document around a diagram tool (e.g., some page editors can't render Mermaid written via an API — verify before committing the doc to it).
- Honest unknowns: open questions with "affects X", not hidden assumptions.
- Dependency direction: core rules at the center; adapters (external APIs, wallets, databases) at the edges behind interfaces. State the dependency rule once.

---

## Anti-Patterns (Reject These)

| Pattern | Problem | Fix |
|---------|---------|-----|
| Same fact in 3+ places (flow table + diagram + contract + restated acceptance criteria) | Feels complex; rots as it drifts | One home per fact |
| Build order / phases / gates in the spec | That's planning, not specification | Drop it; flows carry the behavior |
| Restating the PRD's acceptance criteria | Duplication that drifts | Map them; the PRD is the done-bar |
| Customer journeys written into the HLD | Not what the developer implements | Keep the narrative in the PRD; the HLD shows system behavior |
| No flows | Developer can't see how the pieces orchestrate | Add technical behavior contracts |
| Flow written as a table or a single "Outcomes" line | Hides which component calls which API at each step; a developer can't implement one branch alone | Draw each PRD User Flow as a tree — trunk = main path, branches at each decision, nodes name component → API calls, leaves carry the exact copy |
| No component boundaries | "Where does this live?" is unanswered | Components with all details |
| Steps that assume the reader knows the project ("obviously", "as usual", implicit context) | The developer guesses and guesses wrong | Treat the reader like a five-year-old: spell out every step a developer needs |
| HLD with no PRD references | The developer can't trace "what" to "how"; requirements drift | Link the PRD at the top; cite requirement IDs throughout (Covers:, FR/SC on leaves) |
| Dependencies and constraints mixed | Confuses what we use vs what we obey | Separate them |
| No open questions | Hidden assumptions surprise later | List unknowns with "affects" |
| Components with overlapping write access | No source of truth | Define single-owner data boundaries |
| "Service A calls Service B" with no contract | Ambiguous integration | Purpose + request/response shape + error categories |
| No failure story | Production incidents become surprises | Timeouts, retries, idempotency, degraded modes per component |

---

## The Handoff Test

The HLD is ready when a developer who **does not know the project** can:

1. Open it and know **what to build** — no unanswered "where does this live?"
2. Implement **any component in isolation** — each is self-contained.
3. See **how the pieces behave together** — flows are present.
4. Know **what "done" means** — PRD acceptance scenarios are mapped.
5. Know **what is unknown and what it affects** — open questions are listed.
6. Not feel it is **long or irrelevant** — it is the leanest document that is still complete.

---

## Optional Heavy Sections (Add Only When Warranted)

- **Capacity & Scale Estimates** — when load/concurrency is a real design driver, or a reviewer requires quantification.
- **Cross-Cutting Concerns** (security / reliability / performance / observability / operations / cost) as a section — otherwise fold to one-liners inside the components.
- **Rollout / Migration Plan** — when there is existing data or a real migration.
- **PRD → HLD Traceability table** — when the team needs a formal audit artifact; otherwise the per-section `Covers:` lines are enough.
