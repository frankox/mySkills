# Resumable development plan

The `Development plan` section on the source card contains the full agreed implementation sequence and current handoff state. Make it self-contained enough to review and resume in another chat. Use the user's or project's required language for the prose, numbered checkbox titles for steps, and collapsible details in Notion.

Write for an executor with access to the checkout and this plan, including a model with less reasoning capacity than the planner. Capture the investigation results, agreed decisions, and implementation sequence explicitly. Explain every step thoroughly while keeping its code changes small enough for quick review. Let the required implementation detail determine description length.

## Required content

- **Brief description:** the problem and intended result for this story.
- **Story and scope:** source reference when available, a compact snapshot of the relevant AC or completion targets with stable labels, constraints, and exclusions. Include enough context to resume even if the source cannot immediately be fetched.
- **Repository context:** repository or checkout identity, branch and commit when available, relevant paths, documentation or skill references, and the actual state of existing or uncommitted work.
- **Steps:** one numbered title with a completion checkbox per step. Put the full description inside a collapsible details block beneath that title. Describe the outcome and dependencies, relevant current code, agreed implementation decisions, ordered actions and integration, and verification with expected results. Use the step guidance below for the required depth. Record actual evidence and review disposition there when available.
- **Current state:** active or next step, plan revision, unresolved questions or blockers, accepted decisions, exact next action, and execution authority.

Use the format below without a progress table or a second list of step titles. Keep steps in dependency order. When revising an older plan, fold any separate progress list into the step checkboxes and retain the existing decisions, evidence, and approvals. Keep shared context in one place and reference it from steps when useful. Include all details needed to execute and verify each step.

## Detail within every step

- Explain the result and the completion targets it covers. State what earlier steps supply and the boundary of this step's changes.
- Identify inspected files and symbols, their current responsibilities, and the entry points or callers affected. Explain what existing logic to reuse and how it works. Mark new paths and symbols as proposed. Resolve material API or repository questions from evidence and record source references where the executor will need them.
- State the agreed design and its rationale. Describe relevant interfaces, inputs and outputs, data or control flow, state ownership and lifecycle, and invariants. Specify relevant failure handling, compatibility, retries, concurrency, or cleanup when the change involves them. Include concrete values, units, or examples where they affect correctness. Apply these prompts to the actual step instead of filling irrelevant fields.
- Give ordered implementation actions at the level of components, functions, scenes, contracts, or data changes. Explain how each action connects to the next and how the result reaches its normal entry point. Spell out consequential algorithm or transformation details. A focused pseudocode fragment or example may clarify a difficult rule. Routine syntax can remain with the executor. In teacher mode, preserve the driver's implementation and reasoning boundary.
- Specify the checks, relevant commands and working directory, setup or inputs, expected observations, and completion criteria. Cover affected edge cases and preserved behavior. Identify existing checks to reuse and any specific regression needing a new test. Record display, service, fixture, or other verification prerequisites and any checks that remain unavailable. Add actual evidence and review disposition as execution progresses.

Resolve consequential choices during planning. For a remaining bounded investigation, state the exact question, where to inspect it, and how the answer determines the implementation. If it could change the agreed design or scope, record it as an unresolved decision and resolve it before affected execution. Avoid handing off broad instructions such as “implement the logic” or “handle edge cases” without describing the intended behavior.

```markdown
# Development plan

[Story title and source card reference.]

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

- [ ] **1. [Short step name]**

  <details>
  <summary>Implementation details</summary>

  **Outcome and prerequisites**

  [Explain the small outcome, covered requirements, dependencies, and change boundary.]

  **Current code and implementation decisions**

  [Identify inspected code locations and current behavior. Describe the chosen approach, rationale, contracts, flow, and applicable lifecycle or failure rules. Distinguish existing and proposed units.]

  **Implementation sequence**

  1. [Concrete action, location, and its connection to existing code.]
  2. [Next action and integration needed to deliver the outcome.]

  **Verification and review**

  [Specify setup, commands or manual actions, expected results, affected edge cases, and completion criteria. Record actual evidence and review disposition when available.]

  </details>

[Repeat the numbered checkbox title and collapsible detailed description for every additional step. Use as many implementation actions as the step needs.]

## Resume state
- Revision: [Plan revision.]
- Current / next step: [...]
- Decisions: [Accepted choices and essential rationale.]
- Open questions / blockers: [... or none.]
- Execution authority: [Default per-step review or exact explicit grant.]
- Grant remaining: [Authorized step IDs or none.]
- Last approval / review: [What the user actually approved, or none.]
- Next action: [The precise authorized action or approval question.]
- Canonical plan: [Source card URL, section or block identity when available, and latest verified revision.]
- Pending card updates: [Exact unsaved changes, failure or access limitation, and recovery needed; or none.]
```

Do not leave template placeholders in a delivered plan. Use “unknown,” “not run,” or “not applicable” where accurate, and ask when an unknown blocks the next action. Add fields only when they help implementation or resumption.

Before presenting the plan, check that each step's changes can be reviewed quickly at its place in the sequence and that the full sequence covers the card. Then read every step as an executor who has no planning-chat history. Check that its implementation locations, decisions, action order, integration, and expected verification results are explicit enough to execute without redesigning the feature. Enrich later steps to the same standard and reconcile shared contracts across them. Preserve concrete detail when updating or handing off the plan.

## Notion blocks and completion

For each step, create a native `to_do` block whose rich-text title contains the stable step number and short name, styled in bold. Nest a native `toggle` block labeled with the project-language equivalent of “Implementation details” beneath it. Put the complete step description, ordered actions, verification, and evidence inside that toggle. This keeps the numbered checkbox title visible while the reader can collapse its details. The Markdown sketch above represents this hierarchy. Write native Notion blocks through supported connector capabilities and verify the saved block types and nesting. The [Notion block reference](https://developers.notion.com/reference/block) describes `to_do.checked`, child blocks, and toggles. Report a connector limitation if the required structure cannot be saved.

Use the step checkbox as its single completion indicator. Leave it unchecked until the completion criteria are met and the user approves the step or an explicit grant waives review. Keep the active or next step in the shared resume state. Record pending checks, review, requested changes, and concrete blockers in the step details when relevant. When migrating an older plan, translate verified completed steps into checked boxes and all remaining steps into unchecked boxes, retaining evidence and approvals. Remove the redundant per-step status labels and fields during that migration.

If a completed step needs further work or its evidence becomes stale, uncheck it and explain the remaining verification in its details. Preserve user edits and resolve a checkbox that conflicts with the code, checks, or recorded approval. When an agreed revision replaces a step, record its old identifier and replacements in the resume state so approvals remain traceable. Passing checks do not grant approval, and waived review does not satisfy unmet completion criteria.

## Save and maintain the canonical card section

1. Resolve and read the source development card using the tracker connector, including the existing `Development plan` section and its nested content. Discover the source from available context before asking for a missing destination. An explicit request to develop without a plan follows the no-plan branch of `story-development`.
2. Once the plan is established, the first operational action is to save the entire plan under one heading named `Development plan` on that card, before implementation. This includes the detailed steps and the full resume state. Reuse an existing section, or create it when absent. If the current plan lives in chat or a side panel, reconcile and migrate its full current contents here. Preserve the source description, acceptance criteria, checklist, `Outcome`, and other surrounding content.
3. Use the tracker's supported section or block updates. Retain card and section identities. Re-read the affected content before each edit, merge intervening user changes, and update only the affected plan content. Preserve the detailed instructions of all steps and the recorded approvals. Resolve conflicting edits before overwriting a decision. Keep a single current section instead of appending repeated plan snapshots. Adapt heading levels to the destination's supported structure while preserving step numbers, completion checkboxes, and collapsible details.
4. Verify that the intended content was saved, using a response that establishes the content or a read-back. For long plans that require multiple writes, complete and verify all chunks. After an interrupted or uncertain write, inspect the saved content first and apply only missing changes. Restore missing or partial plan content before claiming the section is complete.
5. After decisions, meaningful implementation changes, check results, and approvals, persist the affected descriptions, completion checkboxes, evidence, and resume state. Save material changes before affected implementation. Preserve stable step identifiers and previous approvals. When changing a completed step's obligations, invalidate affected completion or evidence and record what must be reverified.
6. If access or a write fails, diagnose and retry recoverable failures through the tracker. Keep an exact record of pending content and the last verified saved state in the conversation, report the concrete access or tool limitation, and request only information or access needed for recovery. Continue otherwise authorized work that the failure does not block. Save pending changes when access returns. Native plan mode must never be requested as a recovery mechanism. Respect actual host write restrictions and report deferred writes honestly.

At every approval gate, pause, blocker, session end, or requested handoff, save the current plan on the card and provide its link with a concise checkpoint. Include the active or next step, review needed, remaining execution authority, and any pending card writes. Provide a full copy when requested or needed to recover unsaved content. A fresh executor reads the canonical card section and checks it against the checkout. The plan records code state, while the checkout, commits, and uncommitted changes must also be available.
