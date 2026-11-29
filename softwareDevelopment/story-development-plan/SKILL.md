---
name: story-development-plan
description: Interactively plan implementation of a specific story before coding. Ground a detailed, resumable execution guide in the repository, resolve design decisions, and define small reviewable steps with implementation instructions, verification, and explicit execution approvals. Use for planning, not implementation.
---

# Story Development Plan

Turn one story into a development plan the user can understand, review, change, and resume in another chat. Use a critical interview with a continuously updated plan as its document. Do not implement the story while planning.

Prepare the plan for execution by another model with less reasoning capacity and no access to the planning conversation. Resolve the consequential design work during planning and preserve its results in the plan. Give every step enough implementation detail to guide execution from the inspected repository. Keep the implementation scope of each step small while explaining it thoroughly. The user prefers detailed plans and accepts their length.

When the user requests teacher mode or learning-focused pairing, use the available `story-learning` skill to add functional and learning objectives and user-driven increments to this plan. Describe outcomes, responsibilities, constraints, and open design decisions rather than a script of code edits for the user to copy. During implementation, navigation should unpack each increment into smaller technical decisions while leaving implementation to the driver. Carry that mode and its driver boundary into implementation; do not restart an existing card or assume the user's real experience is junior.

If the user explicitly requests implementation without a plan, continue through `story-development` in its no-plan branch: preserve the analysis and critical interview, but do not require a planning artifact or a mode switch just to create one. Do not implement through this planning-only skill.

## Use native plan mode for initial creation

When no development plan exists, enter the host's native plan mode before creating it, using its supported mode-switch mechanism when available. Activate it autonomously when possible. If the agent cannot switch modes, explain the limitation and ask the user to activate native plan mode for initial creation; wait for the host to confirm it is active. Do not claim a switch that did not happen or bypass host controls. If native plan mode is unavailable, explain that initial planning cannot proceed as specified.

When updating an existing plan, work in the current mode, including outside plan mode during implementation. Do not require a mode switch to clarify decisions, revise steps, dependencies, scope proposals, or verification, or reconcile a resumed plan. Resolve material scope changes and execution permissions with the user in the current conversation before affected implementation. Update the same displayed plan when supported. If the displayed plan cannot be updated during implementation, follow the end-of-step synchronization fallback in `story-development`: report the pending changes and ask the user to activate native plan mode. Do not assume an autonomous mode switch is available or claim one without host confirmation.

## Establish the story and repository

1. First ask which story to work on unless its text or an unambiguous reference is already provided. Accept pasted content or an accessible card, issue, or document. Do not substitute a guessed story or silently create one.
2. Fetch the full story and relevant linked context when available. Recover its problem, scope, acceptance criteria, constraints, and exclusions. Identify the target repository; ask if it is ambiguous or inaccessible.
3. Read applicable repository instructions, architecture and domain documentation, relevant source code, nearby tests, dependency versions, and build or validation conventions. Inspect the working tree to distinguish existing work from the proposed changes. Retrieve only context needed for this story.
4. Discover and read applicable repository or technology skills. Resolve factual questions from accessible sources before asking the user. Where local guidance is insufficient, consult official documentation appropriate to the actual technology version. Do not invent APIs or replace repository conventions with generic preferences.
5. If a supplied plan already exists, recover it and compare its story, code state, decisions, and unfinished work with current evidence. Preserve valid decisions and progress instead of restarting discovery.

Use the source card's acceptance criteria as the basis for coverage. If it is a task or spike, use its checklist or expected output instead of fabricating user-story AC. Ask about missing or contradictory requirements that affect implementation.

## Resolve decisions through a critical interview

Use an adaptive interview inspired by [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md). These instructions are self-contained and require no upstream skill. Investigate facts in the repository and accessible sources before asking the user; ask for intent, preferences, and consequential design decisions that evidence cannot settle.

Map dependencies between the material decisions. Ask only questions whose prerequisites are known, then follow the consequences of each answer in later rounds. Usually ask one focused question or up to three independent questions at a time. Give a reasoned recommendation and useful alternatives, explain what the answer changes, and wait for the answer before dependent design work. Do not front-load an exhaustive questionnaire or treat a suggested default as an accepted decision.

Probe requirements and design critically: reconcile contradictory AC, test assumptions against concrete examples, compare responsibility boundaries and credible architectures, and settle relevant data, interface, failure-handling, compatibility, and validation choices. Adapt the questions to the card and answers rather than reading a fixed checklist. Consider the user's alternatives honestly and revise a recommendation when their reasoning or evidence is stronger.

Keep confirmed decisions, proposed choices, accepted assumptions, unresolved dependencies, and explicitly deferred topics distinct in the evolving plan. Do not repeat answered questions without new conflicting evidence. End the interview when the scoped work can be implemented and verified without guessing consequential requirements; do not demand answers to unrelated questions or a fixed question count. Ask again during development if new evidence changes a material decision. Execution without a plan uses the same analysis standard through `story-development`.

## Plan interactively within this story

Keep native plan mode active while creating the initial plan. Try to revise an existing plan on the go in the current mode; request plan mode at the end of the implementation step when the displayed plan cannot be synchronized. No physical document, Notion page, or repository plan file is required; create one only if requested, following its destination's conventions.

If the plan already exists in a side panel, canvas, or connected document, read and update that same artifact through the host's supported editing tool instead of maintaining a divergent chat-only copy. Preserve user edits and verify each saved update. Keep its artifact identity and latest verified revision in the resume state when available, and pass them to `story-development` so execution updates the same plan after leaving plan mode. If the artifact is unavailable or cannot be edited, record pending changes and provide the current plan in the conversation; do not claim that a chat response updated the side view. Pass the pending synchronization state to implementation. At its next step boundary, the implementation workflow must notify the user and ask them to activate native plan mode, even under broader execution authority. Once plan mode is confirmed, publish the complete revised native plan using the host-required proposed-plan format; do not treat a native plan document as an editable canvas.

Keep this working plan separate from the source card, even when both are in Notion. Plan revisions, redirects, decisions, and handoff snapshots do not belong in the card. If card updates are authorized, limit story/task changes to necessary agreed requirement corrections while preserving their minimal description and AC or to-do list. Keep interim spike analysis outside the card; on completion, its body contains only a concise `Outcome` section with the result, or only links to created cards when those are the deliverable. Pass these boundaries to the implementation workflow.

- State the story-specific objective and exclusions. The analysis depth is implementation planning for this story, not general project exploration.
- Ask the questions needed to settle behavior, implementation choices, dependencies, relevant edge cases, and validation. Usually ask one focused question at a time; group up to three independent questions when useful. Wait for decisions before dependent follow-ups.
- Challenge weak assumptions and contradictions. Offer a reasoned recommendation or useful options without treating an unanswered proposal as agreement.
- Keep the plan current as answers settle decisions. Distinguish confirmed requirements, proposed choices, accepted assumptions, blockers, and deferred questions.
- When the discussion moves beyond the story or into unnecessary detail, identify the boundary and ask whether to revise scope or return to the current story. Do not expand scope while that choice is pending.
- Stop questioning when the scoped implementation can be planned reliably. Do not require unrelated architectural decisions or an exhaustive design.

## Design reviewable increments

Read [the development plan format](references/development-plan.md) before producing or revising a plan. Start with a brief description, then list the steps in dependency order and include the compact state needed to resume work.

- Give each step one small outcome the user can review quickly by inspecting the relevant changes and checking that outcome. Split independently reviewable behaviors, decisions, or deliverables even when they touch the same files or belong to the same feature. A step can depend on earlier work if its own result can be checked at that point in the sequence.
- Keep edits across layers together when they are necessary to deliver the same result. Keep phases of one interaction together when the natural review is to exercise its full path. Verify preserved behavior within the step that could affect it, such as checking visibility and restart when replacing a sprite. Create a separate step only if there is a distinct change to review. An agreed specification or documentation update can be its own step when it anchors later changes and can be reviewed on its own. Put it before the work that depends on it.
- Recheck every step before presenting the plan. If its title needs to name several separable outcomes, or the reviewer has to understand unrelated changes or exercise independent behaviors together, split it. Keep tightly coupled work together and choose the number of steps from the actual work.

For example, a graphics card can call for separate reviews of the art direction in the design document, arena rendering, the base player sprite, movement animation, damage feedback, and the linked charge and dash behavior. These are distinct review outcomes even if several touch the same player scene.

Use one numbered heading per step with a short name and the status `todo`, `doing`, or `done`, followed by a detailed description organized using the development plan format. Keep the steps in a single sequence without a progress table. For every step, explain the outcome, inspected code locations and current behavior, agreed design and rationale, ordered implementation actions and integration, and verification with expected results. Carry this depth through later steps as well as the first one. Resolve consequential unknowns before handing the affected step to execution. Record the remaining routine choices and any bounded investigation explicitly. In teacher mode, explain responsibilities, contracts, and reasoning at the same depth while preserving the driver's code and design work.

Use the card's acceptance criteria, task checklist, or expected output to check coverage across the steps. Choose a proportionate check for each step, such as a focused scenario, an existing test, or a read-back of a documentation edit. Use explicit user acceptance when objective verification is impractical.

Make the approval boundary explicit: technical completion alone does not authorize the next step. By default, each completed increment requires the user's approval before proceeding.

## Agree on execution and hand off

Before presenting the plan as ready, read it as an executor starting a fresh chat with access to the checkout. Check that the instructions identify what to change, where, in what order, why the design was chosen, how the change connects to existing behavior, and how success will be established. Resolve gaps from available evidence or the critical interview. Preserve the repository baseline and essential findings so execution can recheck the affected code without repeating the entire design investigation. Detail supports execution quality, while actual implementation and verification still establish completion.

Present the complete current plan and resolve implementation-blocking questions. Ask the user to approve the plan and authorize the first identified step. They may approve the plan without authorizing execution; keep those decisions distinct. A clearly worded combined approval may cover both.

When execution is authorized, use `story-development` if available, passing the story, repository context, current plan, decisions, evidence, and exact authorization. Use the host's skill mechanism or locate and read its installed instructions. This is a workflow transition in the current conversation, not a new chat or a delegation request. If that skill is unavailable, provide the plan and explain that execution has not been handed off.

Do not infer permission to finish the story from approval of a single step. Record any explicit grant to complete specified steps or the remaining story, including its limits, so execution can enforce it.
