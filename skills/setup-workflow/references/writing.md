# Project writing contract

Read this file when you configure writing routes, languages, clients or instruction loading.
The writing skills are independent. Setup's own use of `writing-technical` and `writing-for-agents` in [step 3](../SKILL.md#3-draft-and-get-approval) does not depend on the routes selected here.
Record the approved routes in `## Writing` of `<agent-docs>/workflow/workflow.md`.

## Routes and languages

1. Agree the language separately for conversation, artifact prose and reusable instructions.
2. If the project has no rule for an output, offer two options: follow a named project convention, or use a named language. For conversation, also offer "follow the user's language".
3. If languages differ by audience or artifact, record the project's own routing rule.
4. Keep a writing policy that is already in effect.
5. For each route without a policy, offer three options: the proposed skill below, an existing policy without a new skill, or no extra style. The owner can choose different styles for different outputs.

| Output | Proposed skill | When the agent reads it |
| --- | --- | --- |
| Conversation with a person | `writing-for-human` and its language reference | At the first prompt of a session, before the first reply |
| Authored content: presentations, talks, articles, posts, emails and messages | `writing-content` | Before the agent writes or edits content, also for a draft in chat |
| Structured technical artifacts: ADRs, docs, specs, tickets, reports, `CONTEXT.md`, `HISTORY.md`, `RETRO.md` | `writing-technical` | Before the agent writes or edits the artifact, also for a draft in chat |
| Reusable rules: skills, `AGENTS.md`, procedural references | `writing-for-agents` | Before the agent writes or edits the rules |

- A route becomes a project requirement only after the user approves the configuration.
- Each skill still works alone. Its own scope can be wider than its role here.
- For a mixed document, choose the route by the purpose of each section. A document that agents read is not automatically a rule.
- Keep the required formats, technical content and permissions.
- ASD-STE100 is English. For a required non-English artifact, use an adaptation and claim no English conformance.

## Check the selected skills

1. For each selected writing skill, run the [same-name check](skills.md#check-same-name-copies).
2. Report its reference files, scope, path and discovery in each client. If you cannot check access, report it as unknown, not as missing.
3. Reuse a compatible copy and a trigger that already works. A missing pointer does not need a reinstall.
4. If a selected skill is missing, offer two options: approve its [bounded installation](skills.md#install-plan-and-approval), or leave the route unavailable. A missing writing skill blocks only its own route.

## Instruction loading

For each selected route, choose one of three: keep an existing rule, add a project pointer, or leave the route off. Installation does not turn a skill on, also when the install is global.

1. `<agent-docs>/workflow/workflow.md` holds the project writing pointers, and root `AGENTS.md` triggers reading `workflow.md` before the first reply. Use a client import only when the client needs it to reach root `AGENTS.md`.
2. If the user asks for user-wide activation, show that target separately for approval.
3. If the user selected global changes, check the effective user-wide source in the [client table](project-artifacts.md#client-loading).
4. Route a helper's output by what it is: a helper that returns an artifact follows the artifact route.
5. A native shared-rule file is an option only after the user approves its target and effects.

## Pointer text

Translate the approved triggers into the instruction language. Keep the style details in the installed skills.

> Talk to the user in <language>. Before your first reply, read the installed `writing-for-human` skill and its <language> reference.

> Write presentations, talks, articles, posts and messages in <language>. Before you write or edit them, read the installed `writing-content` skill and the applicable genre and language references.

> Write technical documents, tickets, reports and memory in <language>. Before you write one, read the installed `writing-technical` skill.

> Before you write a skill or a procedure for agents, read the installed `writing-for-agents` skill.

Skip a pointer when the user's global instructions already load that skill and the repository is personal. In a team repository, write the pointer, so that every member gets the same rules.

1. In the preview, show the exact pointers, clients, profiles and project or global targets.
2. Write a new pointer only after the selected client can read its target.
3. If installation fails or the user declines it, report the unavailable route and the pointer that you did not write. Keep unrelated instructions.
4. Keep project writing paths, roles, languages and routing in `<agent-docs>/workflow/workflow.md`.
5. A new pointer cannot change the style of a reply that the session already gave. Tell the user if the client needs a reload or a new session. This setup installs no startup hook.

## Verify

1. Check the selected skills, the local pointers and the instruction entry point. Report these checks separately from observed model behavior.
2. Check the cases that apply: the first reply of a session, an artifact draft in chat, a slide or article draft in chat, memory versus rules, a mixed document, a non-English artifact.
3. Also check: one writing skill alone, setup alone, no writing skill selected, a missing or declined installation, an existing global trigger, a helper without inherited instructions.
4. On an unrelated rerun, keep the accepted choices.
5. Launch a live client or a helper as a probe only with the user's approval.

**Done when:** each approved writing route is configured or has a precise installation or loading blocker, and every unselected skill stays optional.
