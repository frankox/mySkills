# Resumable development plan

The plan is both the agreed implementation sequence and the current handoff state. Make it self-contained enough to review and resume in another chat. Use the user's or project's required language for the prose and the three status tokens below for step headings.

Write for an executor with access to the checkout and this plan, including a model with less reasoning capacity than the planner. Capture the investigation results, agreed decisions, and implementation sequence explicitly. Explain every step thoroughly while keeping its code changes small enough for quick review. Let the required implementation detail determine description length.

## Required content

- **Brief description:** the problem and intended result for this story.
- **Story and scope:** source reference when available, a compact snapshot of the relevant AC or completion targets with stable labels, constraints, and exclusions. Include enough context to resume even if the source cannot immediately be fetched.
- **Repository context:** repository or checkout identity, branch and commit when available, relevant paths, documentation or skill references, and the actual state of existing or uncommitted work.
- **Steps:** one heading per step with its stable number, short name, and status. Under it, describe the outcome and dependencies, relevant current code, agreed implementation decisions, ordered actions and integration, and verification with expected results. Use the step guidance below for the required depth. Record actual evidence and review disposition there when available.
- **Current state:** active or next step, plan revision, unresolved questions or blockers, accepted decisions, exact next action, and execution authority.

Use the format below without a progress table or a second list of step titles. Keep steps in dependency order. When revising an older plan, fold any separate progress list into the step headings and retain the existing decisions, evidence, and approvals. Keep shared context in one place and reference it from steps when useful. Include all details needed to execute and verify each step.

## Detail within every step

- Explain the result and the completion targets it covers. State what earlier steps supply and the boundary of this step's changes.
- Identify inspected files and symbols, their current responsibilities, and the entry points or callers affected. Explain what existing logic to reuse and how it works. Mark new paths and symbols as proposed. Resolve material API or repository questions from evidence and record source references where the executor will need them.
- State the agreed design and its rationale. Describe relevant interfaces, inputs and outputs, data or control flow, state ownership and lifecycle, and invariants. Specify relevant failure handling, compatibility, retries, concurrency, or cleanup when the change involves them. Include concrete values, units, or examples where they affect correctness. Apply these prompts to the actual step instead of filling irrelevant fields.
- Give ordered implementation actions at the level of components, functions, scenes, contracts, or data changes. Explain how each action connects to the next and how the result reaches its normal entry point. Spell out consequential algorithm or transformation details. A focused pseudocode fragment or example may clarify a difficult rule. Routine syntax can remain with the executor. In teacher mode, preserve the driver's implementation and reasoning boundary.
- Specify the checks, relevant commands and working directory, setup or inputs, expected observations, and completion criteria. Cover affected edge cases and preserved behavior. Identify existing checks to reuse and any specific regression needing a new test. Record display, service, fixture, or other verification prerequisites and any checks that remain unavailable. Add actual evidence and review disposition as execution progresses.

Resolve consequential choices during planning. For a remaining bounded investigation, state the exact question, where to inspect it, and how the answer determines the implementation. If it could change the agreed design or scope, record it as an unresolved decision and resolve it before affected execution. Avoid handing off broad instructions such as “implement the logic” or “handle edge cases” without describing the intended behavior.

```markdown
# Development plan: [Story title]

## Description
[Brief problem and intended result.]

## Story and scope
- Source: [Card/issue URL or supplied story text reference.]
- Completion targets: [AC-1: ...; AC-2: ...; or task/spike targets.]
- Constraints and exclusions: [...]

## Repository context
- Repository / checkout: [...]
- Branch / observed commit: [... or unavailable.]
- Relevant code and guidance: [...]
- Working tree / existing work: [...]

## Steps

### 1. [Short step name] — todo

#### Outcome and prerequisites

[Explain the small outcome, covered requirements, dependencies, and change boundary.]

#### Current code and implementation decisions

[Identify inspected code locations and current behavior. Describe the chosen approach, rationale, contracts, flow, and applicable lifecycle or failure rules. Distinguish existing and proposed units.]

#### Implementation sequence

1. [Concrete action, location, and its connection to existing code.]
2. [Next action and integration needed to deliver the outcome.]

#### Verification and review

[Specify setup, commands or manual actions, expected results, affected edge cases, and completion criteria. Record actual evidence and review disposition when available.]

[Repeat the numbered heading and detailed description for every additional step. Use as many implementation actions as the step needs.]

## Resume state
- Revision: [Plan revision.]
- Current / next step: [...]
- Decisions: [Accepted choices and essential rationale.]
- Open questions / blockers: [... or none.]
- Execution authority: [Default per-step review or exact explicit grant.]
- Grant remaining: [Authorized step IDs or none.]
- Last approval / review: [What the user actually approved, or none.]
- Next action: [The precise authorized action or approval question.]
- Displayed plan: [Existing artifact reference and latest verified revision, when available; otherwise unavailable or not applicable.]
- Pending plan synchronization: [Unsaved changes, failure or unavailable capability, and required mode-switch action; or none.]
```

Do not leave template placeholders in a delivered plan. Use “unknown,” “not run,” or “not applicable” where accurate, and ask when an unknown blocks the next action. Add fields only when they help implementation or resumption.

Before presenting the plan, check that each step's changes can be reviewed quickly at its place in the sequence and that the full sequence covers the card. Then read every step as an executor who has no planning-chat history. Check that its implementation locations, decisions, action order, integration, and expected verification results are explicit enough to execute without redesigning the feature. Enrich later steps to the same standard and reconcile shared contracts across them. Preserve concrete detail when updating or handing off the plan.

## State and approval

- `todo` means work has yet to start.
- `doing` starts before the authorized edits and continues through pending checks or review.
- `done` means the completion criteria are met and the user approved the step or an explicit grant waived that review.

Record pending review, requested changes, waived review, and concrete blockers in the description or resume state when relevant. A blocker keeps the step at `todo` or `doing` according to whether it has started. When an agreed revision replaces a step, record its old identifier and replacements in the resume state so recorded approvals remain traceable. Passing checks do not grant approval, and waived review does not satisfy unmet completion criteria.

## Keep the plan current

These updates apply to the working plan in the conversation or an explicitly requested separate plan document, never to the source backlog card. Do not append plan snapshots or a development history to that card.

After a decision, meaningful implementation change, check result, or approval, update the affected descriptions, heading statuses, and resume state. Keep all current steps visible, including those already done. Preserve stable step identifiers and previous approvals when revising the sequence. When changing a completed step's obligations, invalidate affected completion or evidence and explain what must be reverified.

When an existing side view or connected document displays the plan, persist those updates to the same artifact using the host's supported editing tool and verify the saved content or revision. Preserve its identity across planning and execution. Try to synchronize necessary revisions alongside development in the current mode; applicable scope and execution approvals still apply. A chat snapshot or separate checklist is not evidence that the side view changed. Record any failed or unavailable synchronization and pending changes in the resume state. At the end of the current authorized step, or an earlier stopping checkpoint, explicitly say that the displayed plan needs updating and ask the user to activate native plan mode. This fallback also applies under broader execution grants. Wait for host confirmation, publish the full revised plan using the supported plan-output mechanism, and retain the remaining execution authority when returning to implementation. Do not claim the displayed copy is current without verification.

At every approval gate, pause, blocker, session end, or requested handoff, provide the complete current plan in a copyable form. A short progress message or a native list of step titles alone is not sufficient for resumption. Under an authorized multi-step batch, keep the working plan current after every step and present the full snapshot at the batch boundary rather than demanding intermediate approval.

The plan records code state; it does not transport code. For resumption elsewhere, identify the checkout, commits, and uncommitted work that must be available. Do not claim that pasting the plan reconstructs missing changes or commit work merely to make the plan portable.
