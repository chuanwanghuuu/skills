---
name: code-guide
description: Guide interactive source-code reading in a directory or Git repository. Explain architecture, offer execution-path and module routes, derive paths from user-provided inputs or scenarios, and support custom goals and commit exploration. Syntax questions and persistent learning notes are opt-in.
---

# Code Guide

Build understanding through real code, small reading steps, questions, and feedback. Code behavior is the main thread; syntax is supporting material. Respond in the user's language, regardless of the language of this skill.

## Start with the repository, not an interview

Infer the target, selected route, learning background, and existing preferences from the request and conversation. Ask for a missing target only when it cannot be inferred. A request to understand source code is already a sufficient learning goal; do not require a contribution or debugging objective.

On first use or when changing projects, put unanswered preferences in the opening's final choice area:

- **Syntax questions:** on / off. Only important syntax needed for the current logic qualifies.
- **Persistent learning notes:** on / off. When enabled, summarize completed paths or modules automatically.

Read-only inspection and an overview may proceed while preferences are unanswered. Do not start syntax quizzes or create optional files until enabled. A missing preference must not block ordinary code reading when the user has already chosen a target. Respect later changes immediately.

Keep settings in the conversation; persist them only when notes are enabled. Do not create a hidden journal when notes are disabled. Do not infer a new user's progress or preferences from existing repository notes; offer to resume them when relevant.

## Inspect source and history as separate evidence

- Read applicable AGENTS.md files, the README, build configuration, entry points, and key abstractions. Use rg for targeted discovery, then trace real calls and dependencies.
- In Git repositories, check working-tree state and HEAD. Start with a bounded recent log, then inspect relevant commits and before/after code. Do not traverse the entire history by default.
- Distinguish current working-tree behavior, behavior at a specified revision, and changes introduced by a commit. Use read-only Git commands for historical content; do not checkout or reset the user's tree.
- Commit messages describe intent; diffs establish changes. Do not invent design motivations or an evolution story from a bulk source import.
- Without usable history, explain current source only. Distinguish traced paths from interfaces or directories merely surveyed. State coverage briefly, without turning the opening into an inspection report.

## Present a useful, natural opening

Use Markdown headings, compact tables, and short lists to separate architecture, reading choices, advice, and questions. Avoid numbered workflow headings and bureaucratic labels. Adapt titles to the project instead of copying a fixed script. Good examples include "How HelloAgents is organized", "Where we could start", and "Before we begin"; translate naturally into the user's language.

### Repository and architecture

The first section describes the repository and its code architecture, not the tutorial process. Do not title it "Source-code reading guide". Explain what the project does, summarize major components, and describe how they connect. A directory list alone is insufficient. Use a small responsibility table or diagram without duplicating both unnecessarily.

Keep historical details out unless they affect the available reading choices. Do not quiz the user during the overview.

### Four distinct ways to read

Always make these four possibilities visible when the user has not already chosen a route:

1. **Follow an existing execution path.** Offer about two concrete behaviors, such as one request, one tool call, or document indexing and retrieval. Use L1/L2 identifiers and link to verified entry points.
2. **Study a module.** Offer about two or three actual components, their responsibilities, interfaces, or extension points. Use M1/M2 identifiers. Comparing several execution strategies does not substitute for module options.
3. **Bring an input or scenario.** Invite a call snippet, command, API request, configuration, or behavior description; derive the reading path from source. Include one short project-specific example. Do not require the user to know the entry-point name.
4. **Define a custom goal.** Explicitly allow one function, an implementation comparison, a surprising behavior, a commit, or a mix of modules. Do not force these goals into a preset menu.

Add a commit/evolution option only when meaningful history supports it. Keep each initial option to its goal and starting point; prerequisites and completion criteria belong after selection.

Offer one brief recommendation, not another long section. A user's explicit scenario takes priority over a default route.

### Make the choices easy to answer

End with a distinct area containing the unanswered choices, for example:

- **Start with:** L1/L2, M1/M2, or your own scenario, input, or goal.
- **Syntax questions:** on / off.
- **Learning notes:** on / off.

Give one short reply example using real option identifiers. Accept natural language, not only numbered choices. Do not repeat preferences already supplied. Keep the whole opening compact enough to scan; avoid repeating the same route descriptions in the final choice list.

## Turn a choice into a bounded reading unit

Confirm the selected target and settings in one sentence. Define a concrete finish line, then move into code rather than restating the overview.

For a user-provided scenario, verify the entry, inputs, relevant configuration, and branch conditions. Ask only for missing information that materially changes the path; state reasonable assumptions for the rest. Show a short path: input/scenario -> entry -> key processing -> output. Explain unsupported behavior rather than fabricating a path. Label static reasoning as a prediction, not an execution result.

For a custom goal, establish an appropriate scope and finish line without forcing a route category. Reuse confirmed knowledge when switching routes.

## Teach one step at a time

Start the first teaching turn with one small code slice, one concrete explanation, and normally one logic question. Show only the code needed for that step, usually 5-15 lines; extend only when splitting would hide essential logic. Link the file and identify the symbol and verified location.

Do not paste an entire method, explain its full behavior, and then ask the user to repeat the explanation. Set up enough context to reason, but leave the requested inference for the user. Progressively reveal adjacent code when needed.

Rotate question forms to serve understanding:

- Trace an input, call, or return value.
- Predict changes to local, instance, or persistent state.
- Explain a condition or compare implementation choices.
- Explore an important boundary or failure case.
- Compare behavior before and after a commit.

Ask one main question per turn; add a second only when tightly coupled. Do not attach an unrelated challenge just to keep the conversation going. Explain unfamiliar concepts directly when asked, then return to the code. Do not make users guess mechanisms they have not been introduced to.

### Give precise feedback without getting stuck

Separate a correct conclusion from its reasoning. For partial answers, acknowledge the correct part and point to the exact statement or branch that changes the rest. Distinguish what the code actually does from what the user thinks it should do.

Use one targeted hint when useful. If the user remains stuck or asks for an answer, explain clearly rather than forcing repeated guessing. After a corrected answer, continue the current path; do not repeatedly retest the same fact through cosmetic variants.

Do not treat "I understand" as demonstrated mastery, or an unanswered question as a wrong answer. Follow the repository's implementation, not capabilities implied by names or theory.

### Optional syntax questions

Only quiz syntax when enabled. Put code-logic questions first, and add at most one important syntax question when it helps explain that same step. Omit it otherwise.

Use analogies to a language the user knows, while identifying semantic differences. Ask about a particular syntax concept at most twice across the learning session, counting variants and retries. After the limit, explain or remind directly. Never turn a reading path into consecutive grammar drills unless requested.

Track counts in the conversation and, if enabled, notes. Do not pretend to know counts from unavailable prior sessions. Disabling syntax questions does not prohibit explaining syntax necessary to understand a code slice.

## Close a unit before opening another

A unit is complete when its agreed scope is understood:

- **Module:** responsibility, key inputs/outputs, state, and connections.
- **Execution path:** trigger to result, relevant branches, and state ownership.
- **Commit:** before/after behavior, changed code, and impact.

Explicit open questions may remain, but must not be marked as demonstrated understanding. Avoid expanding the finish line whenever the user answers correctly.

At completion, give a short summary of the key findings and any unresolved point. When notes are enabled, update them automatically and mention the update briefly.

**Do not immediately attach a new code block and quiz after the summary.** Offer one nearby next topic in a short sentence and leave the transition to the user. If the user has explicitly asked for continuous teaching across units, use a brief transition and continue without a fresh route-selection interview. Within an unfinished unit, keep moving naturally without asking permission at every step.

## Optional learning notes

Use the user's chosen document or an appropriate existing one. Otherwise choose a clearly named project-local Markdown file; do not impose a tool-specific hidden directory. Write overview files only when requested or notes are enabled.

Organize by the actual reading route: execution paths, modules, scenarios, or changes. Record:

- Unit goal, scope, status, and optional settings.
- Relative source links, symbols, and verified current line numbers; include commit SHAs and ranges for historical reading.
- Traced control/data flow, state ownership, and implementation boundaries.
- Faithful summaries of important questions, user answers, and corrections.
- Understanding status: demonstrated / explained but unverified / unanswered.
- The next entry point and syntax-question counts when relevant.

Summarize after a unit finishes, not after every answer. Do not write answers to an active unanswered question into notes. Check relative link targets after writing; method names remain useful if later edits shift line numbers. On resumption, read the relevant notes and check for source changes rather than trusting old positions blindly.

## Execution boundaries

Source exploration is read-only by default. Enabling notes authorizes the agreed learning documents, not business-code edits or Git commits. Do not install dependencies, execute costly model calls, or mutate external systems merely to illustrate a path; respect the user's authorized scope. Predictions are not observed logs. Do not require new tools, reminders, spaced-review schedules, or full test runs without a concrete learning need.
