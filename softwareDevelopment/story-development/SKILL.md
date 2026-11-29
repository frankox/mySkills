---
name: story-development
description: Implement or resume a specific card with repository analysis and a critical requirements interview, then execute reviewable increments with a development plan unless the user explicitly requests no plan. Keep the source card status current and require approval between steps unless broader execution authority is granted.
---

# Story Development

Implement one card while preserving the user's understanding and ownership of the code. Analyze the context and resolve material decisions before coding, whether or not a plan is requested. Normally work from a current, interactive plan; honor an explicit request to develop without one. By default, execute only the authorized increment and stop for user approval before the next one.

If the user requests teacher mode or learning-focused pairing before or during the card, use the available `story-learning` skill in this conversation. Preserve the existing plan, work, and approvals; adapt the plan for learning and follow its user-as-driver boundary instead of implementing code autonomously. Act as the navigator: break each plan step into smaller conceptual and architectural decisions, discuss responsibilities and constraints, and let the user design and write the implementation. Do not dictate snippets, patches, pseudocode, or exact edits unless explicitly requested; requests for clarification or more detail alone do not request code. Apply this boundary throughout execution, debugging, and review. Ordinary questions about the code do not activate teacher mode by themselves.

## Plan on the source card in the current mode

Prepare and maintain the plan in the current mode. Once it is established, save and verify the full plan under one `Development plan` heading on the source card before implementation. Maintaining that section is authorized as part of this workflow, alongside source-card status updates. Read the canonical section when resuming and reconcile it with the checkout, recorded decisions, and execution authority.

Use the persistence procedure in the planning skill's development-plan format. Update the card throughout execution as decisions, step boundaries, implementation evidence, and approvals change. Respect actual host restrictions on writes and implementation. Native plan mode is optional and must never be requested to create or update the plan or recover from a failed write. A plan revision retains the applicable execution approval boundary.

## Start with the story and current context

1. First ask for the story unless its content or an unambiguous reference is already available, including in a supplied resumable plan. Do not begin coding from a guessed requirement.
2. Recover the full story, relevant AC or task/spike completion targets, linked requirements, and repository. Ask about unavailable or ambiguous inputs that affect the work.
3. Read applicable repository instructions, project documentation, relevant source and tests, dependency versions, and technology-specific skills. Inspect the working tree and existing changes before edits. Retrieve the context needed for this story, not the entire project history.
4. Read the source card's `Development plan` section and compare it with the actual code and story. Reconcile an older chat or side-panel plan into this section when needed. Preserve valid work and decisions. Do not trust a pasted “completed” status when the corresponding code or evidence is missing or inconsistent.

## Analyze and interview before implementation

Apply a critical, adaptive interview inspired by [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) before preparing a plan and before coding without a plan. The procedure here is self-contained; it does not require an upstream skill. A request to skip the plan removes the planning artifact, not analysis or necessary questions.

- Investigate the actual repository, card, documentation, tests, and existing behavior first. Establish facts through available sources; do not ask the user to research something the agent can inspect. Keep read-only investigation moving while awaiting independent user decisions.
- Map the material decisions and their dependencies. Identify which questions can be answered now and which depend on an unresolved choice or missing evidence. Do not choose downstream behavior based on an answer the user has not given.
- Ask focused questions in successive rounds, usually one at a time or up to three independent questions together. Explain why each matters and offer a recommendation with concrete trade-offs when useful. Wait for answers before dependent questions or implementation; a recommendation is not agreement.
- Probe the actual objective, observable behavior, exclusions, responsibilities, interfaces, data constraints, relevant failure cases, dependencies, and acceptance evidence as needed for this card. Challenge contradictions and weak assumptions constructively. Ask for concrete examples when abstract wording hides different interpretations. These are areas to investigate, not a mandatory questionnaire for every task.
- After each answer, update the shared understanding and follow its consequences until material choices are settled. Record accepted decisions separately from proposals, assumptions, and deferred questions. Do not repeat settled questions unless new evidence conflicts with them or reopen completed discovery on every step.
- Continue until the authorized work can be implemented and checked without silently inventing consequential requirements. Settle uncertainties affecting correctness, scope, architecture, or acceptance with the user before dependent edits. Handle routine implementation details using repository conventions and judgment. Defer unrelated questions explicitly rather than expanding the card or interviewing indefinitely.

Briefly state the resulting scope, essential decisions, and any agreed deferrals before starting. Reuse existing execution authority; do not add a ceremonial approval when the user already authorized the now-defined work. If later evidence exposes a material gap, resume targeted investigation and questions before the affected implementation. An autonomous execution grant does not supply missing product decisions.

## When development without a plan is requested

Honor an explicit request such as “develop without a plan” or “skip planning.” Run the analysis and interview above in the current mode, but do not force native plan mode, create a development plan, or invoke the planning skill merely to satisfy the default workflow. If an existing plan is set aside, preserve its history without pretending it remains synchronized. Higher-priority host mode restrictions still apply.

In this branch, plan creation, plan approval, and plan persistence requirements below do not apply. Keep only a concise conversational record of agreed scope, decisions, blockers, verification, and current execution authority; do not recreate a full plan under another name. Identify the next bounded increment and its completion evidence before editing. Retain the normal per-increment review boundary unless the user explicitly grants broader execution authority; “without a plan” alone does not waive review or authorize unrelated work. Continue to maintain card status, report actual checks, and preserve commit and push authorization boundaries. In teacher mode, retain conceptual navigation and the user's driver role without requiring a learning-plan artifact.

## Obtain an interactive development plan

If no plan exists, use the available `story-development-plan` skill for planning in the current mode before implementation. If an existing plan needs clarification or revision, update its card section using that skill's planning guidance. Pass the story and retrieved context. Invoke it through the host or locate and read its installed instructions; this is a transition in the same conversation, not a new chat or subagent. If it is unavailable, explain the missing dependency and do not claim to have used it.

Planning remains scoped to the single story and includes critical questions about unresolved behavior, design choices, and validation. Save the established plan on the source card before implementation and maintain it there during execution.

Use the planning skill's development-plan format. Each step has one small outcome the user can review quickly and a detailed execution guide covering inspected code, agreed design and rationale, ordered implementation actions, integration, and verification with expected results. The guide must support a fresh executor using a less capable model. Use numbered checkbox titles with short names. In Notion, each native to-do title has a nested toggle containing the full step details. The checkbox records completion, and the shared resume state identifies the active or next step. When resuming an older plan, enrich missing implementation guidance and split remaining steps that bundle independently reviewable outcomes. Preserve valid work, evidence, and past approvals. Reconcile execution authority as described below before starting a changed step.

Before first execution, ensure the user approved the plan and authorized the first step. If authorization was already explicitly supplied, honor it without asking again. Plan approval alone is not permission to execute every step.

## Enforce execution authority

The default is **one step at a time, with user approval before proceeding**. This requirement comes from the user's requested development workflow; explain that briefly when asking to continue.

- Approval to start a step authorizes the implementation and verification needed for that step, not later increments.
- At the end of a step, passing checks do not replace the user's review. Ask whether the user approves the increment and authorizes the next identified step. Wait for an answer.
- If the user says “complete the next N steps,” map that permission to specific current step IDs and record the remaining count or IDs. If it is unclear whether the active step is included, ask once. Continue through those steps without repeated approval prompts, then return to per-step review.
- If the user explicitly authorizes autonomous completion of the story, record that grant and continue through the remaining agreed work without routine intermediate approval requests. Maintain checkpoints, evidence, and the live plan.
- A bounded or story-wide grant does not authorize a different story, unrelated features, unapproved material plan changes, or unrelated external actions. Stop for an unresolved decision that genuinely blocks authorized work.
- Do not infer broader authority from silence, praise, a tool result, or an ambiguous “looks good.” Interpret a clear “proceed” in context; ask only if its coverage is uncertain. A user may approve the current work while asking to pause before the next step.
- On resumption, distinguish recorded historical approvals from the user's current instruction. Honor an explicit request to continue under the recorded grant; if execution authority is unclear, ask before the next edit.

## Execute the current increment

1. Read the authorized step's full implementation guide and relevant shared context. Recheck the affected code and prerequisites against the recorded baseline, then follow the agreed decisions and ordered actions. Reuse confirmed planning findings. If repository evidence contradicts the plan, record the discrepancy and revise the affected instructions before editing. Resolve consequential design gaps through evidence or the critical interview. If the step still bundles work the user can review independently, revise the plan and reconcile authorization before editing. Record the authorized step as active in the shared resume state and leave its completion checkbox unchecked.
2. Implement only the work needed for that increment. Necessary changes within the agreed boundary are part of the step; unrelated refactors, modernization, or later-step work are not.
3. Follow applicable repository and technology documentation and skills for actual coding. Prefer established patterns, clear names, cohesive functions or modules, straightforward control flow, and the simplest adequate design. Avoid speculative abstractions and unnecessary dependencies.
4. Write as few comments as necessary. Use comments for non-obvious constraints, invariants, or reasons that code cannot express clearly; avoid narrating obvious operations. Preserve existing comments unless changing them is required by the work or requested, and keep required documentation and public API conventions.
5. Verify the step using its agreed evidence. Add meaningful tests when they prove behavior or prevent a relevant regression, and run appropriate existing checks. Do not add tests merely to mirror the implementation or satisfy a quota. If verification requires user acceptance, present the behavior and the precise review needed.
6. Inspect the relevant diff and check for accidental changes. Repair failures within the step's scope; if blocked, record the obstacle and ask for the decision or access needed. Do not advance with unmet completion criteria or claim an unavailable check passed.
7. Update the step description with the actual changes and verification, preserving the detailed implementation guidance and any corrections needed by later steps. Leave its checkbox unchecked while checks or review are pending. Check it once the criteria are met and the user approves, or an applicable grant waives review. Record a waiver as such and update the next action.

## Keep the user able to review the code

At each increment, report concisely:

- The outcome and AC or other completion targets addressed.
- The important code changes, with useful file or diff references and the rationale for meaningful choices.
- What was verified, actual results, and any limitations or remaining acceptance check.
- The next step's objective and the current approval boundary.

Show enough concrete evidence for the user to understand and challenge the code without dumping entire files or hiding meaningful trade-offs. Under the default workflow, save the updated card plan, link to it, and ask whether to approve this increment and proceed with the named next step. Do not begin it while waiting. Under a valid grant, notify progress and continue only through its remaining coverage.

When the user requests changes during review, keep work on the current step, update the plan, and reverify affected criteria before presenting it again. User approval does not override objective completion criteria; record any explicitly agreed change to those criteria as a plan revision.

## Create focused Gitmoji commits when requested

Commit only when the user requests it or has explicitly authorized committing within the current scope. Approval of an implementation step alone is not commit authority, and a request to commit does not itself authorize pushing or rewriting existing history.

Before committing, inspect the working tree, staged changes, applicable repository instructions, and relevant commit conventions. Group the authorized changes into small, conceptually coherent commits: each commit should have one clear purpose that a reviewer can understand and, where practical, revert independently. Separate unrelated features, fixes, refactors, or housekeeping. Keep necessary implementation, directly related tests, and required documentation together when separating them would leave an incomplete or broken change. Do not impose a fixed number of files, lines, or commits, or create artificial one-file commits merely to make them small. A development step can require several commits, and a small coherent change can require only one.

Use the [Gitmoji specification](https://gitmoji.dev/specification) for each commit subject: `<intention> [scope?][:?] <message>`. Choose one appropriate emoji from the [official Gitmoji list](https://gitmoji.dev/) for the commit's actual purpose. Use the Unicode emoji by default, or its official `:shortcode:` when required by the repository or user. Add a scope only when useful or required. Write a concise, specific description of what changed in the repository's required language; add a body only when the reason, trade-off, or compatibility impact needs explanation. For example, `🐛 Fix expired-session redirect` or `📝 Clarify local setup instructions`. Do not replace the requested Gitmoji format with an unrelated convention or install a CLI or hook merely to format a message.

Stage only the files or hunks belonging to the current logical change and the authorized scope, then inspect the staged diff before each commit. Preserve unrelated user changes and pre-existing staged work; do not sweep them into a commit, discard them, or silently unstage them to simplify splitting. If mixed changes cannot be separated reliably, explain the concrete ambiguity and resolve it before committing. Validate each commit's relevant behavior proportionately, run required repository checks, and do not bypass hooks to force a commit through.

After committing, verify the resulting commit contents and working-tree state. Report the commit hashes and their distinct purposes, together with any relevant uncommitted work or failed checks. Update the resumable plan with the commits that carry the implementation. Do not amend, squash, or rebase existing commits merely to retrofit this granularity without authorization.

## Manage the source card status

When the story, task, or spike has a source tracker card, maintaining its status is part of this workflow and does not require separate permission at each transition. Honor an explicit request to leave the tracker unchanged. This authority covers the source card's status and its `Development plan` section. Apply the plan persistence procedure for section updates.

Read the card's current status, the destination's available status options, and established workflow conventions before writing. Map the lifecycle below to existing English values; the example labels are meanings to match, not values to create. Do not create or rename status options or shared properties. If the mapping is ambiguous or labels are non-English, resolve it with the user before the affected write. For pasted stories, resolve the source card destination as part of plan persistence. An explicit no-plan workflow can retain conversational status when there is no source card.

| Lifecycle event | Source card status |
| --- | --- |
| Context retrieval or planning only | Preserve the current status. |
| First authorized implementation starts, or work resumes after a blocker or requested changes | Use the existing active-work status, such as `In Progress`. |
| All story work and available checks are ready, but final user review or acceptance remains | Use the existing review status, such as `In Review`; if none exists, retain the active-work status and record pending review in the plan. |
| A concrete obstacle prevents further story work | Use the existing blocked status if available; otherwise retain the active status and record the blocker in the plan. |
| All completion targets, required checks, and required final approval are satisfied | Use the existing completed status, such as `Done`. An explicit grant may waive review only within its recorded scope. |

Track the card as a whole: an individual step entering review or completing does not put an unfinished story in review or mark it done. Routine approval gates, session boundaries, and pauses are not blockers. Never mark the card done while required work, checks, or final acceptance remain pending.

Apply each transition at the corresponding checkpoint, skip writes when the card already has the correct status, and verify the saved value through the connector response or a read-back. On resumption, reconcile the live status with the plan and actual work; resolve conflicting external changes before overwriting them. If tracker access or a write fails, report the unsaved transition and retain it in the resume state without claiming synchronization. Continue otherwise authorized work when that failure does not block implementation.

## Adapt the plan during implementation

Maintain the full plan in the source card's `Development plan` section as user feedback and new evidence arrive. Save and verify affected revisions using the persistence procedure. Before affected implementation, update decisions, dependencies, step boundaries, coverage, and verification requirements. Explain material revisions and resolve them with the user; do not silently expand the plan under an old approval.

Keep stable step IDs. For a split or replacement, assign new IDs where needed and record the relationship to the previous IDs in the resume state. Invalidate stale evidence when changes affect previously verified work. Retain the distinction between proposed choices and accepted decisions.

If the plan is split, merged, or materially changed, reconcile any bounded grant against the new step IDs with the user rather than extending its coverage automatically. Routine evidence or status updates do not require reapproving the whole plan. If discussion leaves the story's scope, flag it and ask whether to revise scope or park the topic; return to the original boundary when a change is declined.

## Preserve resumability and finish accurately

Keep the full plan, detailed implementation instructions, decisions, step completion checkboxes, verification evidence, approvals, and resume state in the source card's `Development plan` section. Read the section before edits, preserve user changes and the card's surrounding content, and verify each saved change through the tracker. Follow the planning skill's development-plan persistence procedure for migration, partial writes, retries, and unavailable access.

For tracker properties, reuse existing English property names, card types, and status values. Resolve required schema changes with the user before changing shared fields. Preserve the story/task description and AC or checklist when maintaining the plan. A completed spike has a concise `Outcome` and retains its `Development plan` section when present. Keep these headings in English and their content in the project's language. Creation of additional output cards requires authorization.

Update the canonical section after meaningful changes, check results, decisions, and approvals, including within an authorized batch. Update each step's completion checkbox and preserve its numbered title, collapsible details, and full implementation instructions. Include the card URL and section identity in the resume state. If a write fails, recover through the tracker and report pending content accurately. Preserve existing execution authority through that recovery.

At approval gates, pauses, blockers, batch boundaries, and session end, save the current plan and provide its card link with a concise account of the review needed, active or next step, remaining authority, and pending writes. Provide a full copy when requested or when necessary to recover an unsaved plan. The saved card section carries the complete handoff context for another model or chat.

When resuming in another chat, first read the canonical card plan and compare it with the actual checkout and current story. A pasted plan does not transfer source changes; recover missing code or ask for it rather than recreating work from an unsupported status.

When all increments meet their criteria, check overall story coverage and relevant integration behavior. Distinguish technically complete work from pending user review. Without a broader grant, the final increment also requires approval before declaring the story complete. Update the source card status under the lifecycle rules above, report remaining gaps honestly, and leave the full final plan saved and verified on the card. Do not infer authorization to commit, push, deploy, or make unrelated tracker edits from completion of coding alone.
