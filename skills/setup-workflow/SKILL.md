---
name: setup-workflow
description: "Configure or revise a project's agent workflow, permissions, tool requirements and approved skill installation."
argument-hint: "[project context or settings to change]"
disable-model-invocation: true
---

# Setup Workflow

Set up the agent workflow of one project through a conversation with the user. Write a short project overview and workflow map in root `AGENTS.md`, shared workflow rules in `<agent-docs>/workflow/workflow.md`, and per-skill settings in `<agent-docs>/workflow/<skill>.md`.
Use the same steps for an initial setup and for a rerun that changes some settings.

Setup writes project rules. With separate approval, it also installs skills. Setup keeps installed skill files unchanged and does not run their workflows.

## Rules for every step

- **Ask.** Ask only what the project files and the user's answers do not already settle. Ask in small rounds. One answer can settle several questions.
  Use the question tool as `## Questions` in [core rules](references/core-rules.md#template) says.
  Ask each choice with known options as a separate question, and mark one option as recommended. Ask an open question for project-specific details. If no option fits, let the user describe the workflow or point to its source.
- **Permission.** Only an explicit "yes" from the user grants a permission. A recommendation, silence or an unanswered question grants nothing.
- **Approval sets.** Rules, installation and later operations are three separate approvals. Approval of one set does not approve another.
  Approval of the rules or the installation does not approve implementation, publication or global changes.
  A configured workflow, a saved list of wanted skills or a tool named in setup approves no installation, connection or use.
- **Mandatory rules.** A company or project rule wins over a skill default and over a preference.
  If two rules conflict and their authority is not clear, show both sources. Block the affected action until the owner decides. Continue the other setup work.
- **Blockers.** If a required skill, source, tool or operation is missing or forbidden, record the blocked step and tell the user. Keep the step blocked and continue the unrelated work.
  Use no substitute procedure: restore no removed helper, download no substitute and patch no caller.
- **Credentials.** Ask for no credentials and record none.

## 1. Read the current state

1. Read the project: instructions and how the client loads them, product documentation, task sources, repository layout, checks and representative tests. Ask the user only for what these sources do not give.
2. For an initial setup, or a change of instruction owner or memory, read [project artifacts](references/project-artifacts.md). Keep existing instructions, client wrappers and records.
3. If shared files in a company repository are restricted, agree an allowed local loading mechanism with the user.
4. If the project spans repositories, find out whether setup targets the home repository or one child. Follow the [home-repo boundaries](references/project-artifacts.md#multi-repository-homes) and keep the existing navigation.
   If the home must be created or reorganized first, recommend that the user run `setup-home-repo` separately. Setup does not do that migration.
5. On a rerun, show the current settings, the known skill availability and the open gaps. Ask what the user wants to change.
   Limit later reading, questions, edits and checks to that change and to what depends on it. If the user wants only an overview, stop here and write nothing.

**Done when:** the scope, the instruction owner, the current settings and the requested change are known. Inaccessible sources are listed as gaps.

## 2. Agree the rules

Go through the parts below in order. On a rerun, ask only the parts that the change affects.

### 2.1 Shared rules

1. Ask which company or project rules setup must keep. Accept links, paths or a description in the user's words.
2. Read those sources through approved access. For each rule, record whether it is mandatory or a preference, what it applies to and when the agent checks it.
3. Agree these topics:
   - Product purpose, working boundaries and authoritative requirements.
   - Artifact locations, owners, formats and visibility: tracked, ignored or local. Link external sources instead of local copies.
   - Autonomy and human checkpoints. Ask about read-only exploration and about implementation delegation as two questions. Options for each: allowed within agreed limits, needs separate approval, or not allowed. Writes follow the delivery, tracker or tool rules.
   - Languages for conversation, artifacts and instructions. To configure writing styles, read [writing routes](references/writing.md).
   - Memory: directory, reading and update checkpoints, writer and approval scope. Follow [project artifacts](references/project-artifacts.md).
   - Retention: ask how many entries `CONTEXT.md` keeps before the oldest closed ones move to `HISTORY.md`. Offer `20` as the default. Every session writes corrections and decisions to `RETRO.md` without approval; tell the user this and that `retro` sorts them.
4. If Git settings are missing or change, read [delivery settings](references/delivery.md).
5. Check whether `writing-for-human` is installed for each selected client, in the project or user-wide. If it is not, recommend it for natural conversation with the user. Ask where to install it: user-wide or in the project. Install it only after approval, by the [install plan](references/skills.md#install-plan-and-approval), and configure its route in [writing routes](references/writing.md).

### 2.2 Skills

1. Offer the skills from [the catalog](references/catalog.md) as one multi-select. `retro` is always selected: tell the user and leave it out of the options. Make each other skill a separate option, and add "no other skills" and the skills that the user suggests. Offer no ready-made bundles.
   Show each skill's purpose, its [installation status](references/skills.md#check-installation-status) and your recommendation. Leave every option unselected until the user selects it.
2. Use the selection to decide which skill-specific questions apply. If a later answer makes a selected skill unsuitable, return to the selection before final approval.
3. For installation or a change of client or scope, read [deployment](references/skills.md).
4. Before you propose settings for a selected skill, read its `SKILL.md`. Agree its sources, output location, project practices and allowed operations.
   For each step that has a setting in [skill settings](references/core-rules.md#skill-settings), ask where the step runs and which agent, model and reasoning effort it uses. If the user names no effort, write `default effort`. Offer only the places that the skill supports. List the agents and models that the harness offers.
5. For `investigate`, `to-plan`, `to-spec`, `to-tickets` and `wayfinder`, ask the questions in [skill questions](references/skill-questions.md).

### 2.3 Implementation, TDD, simplify and review

1. For `tdd`, ask: "How do we work with tests here? Which test types and existing examples should guide us? What infrastructure or mocking constraints apply?" Find the test commands yourself.
2. For review, ask which requirements, coding practices and examples guide it. Accept a project procedure or another review skill. Record the procedure and the choice of review skill as prose in `<agent-docs>/workflow/code-review.md`.
3. Ask each question below that belongs to a selected skill, as a separate form question with its options. Each such question is required, also when the user has no preference.
   1. TDD trigger: does `implement` start TDD automatically, or only when the user asks?
   2. TDD location: the current session, or a subagent that writes only the failing tests? For a subagent, also ask its agent, model and reasoning effort, and record it as `test-writer`.
   3. Simplify trigger: does `implement` start `simplify-codebase` automatically after the implementation, or only when the user asks?
   4. Simplify location: where does `simplify-codebase` look for simplifications: a subagent (recommended) or the current session? The implementing session always applies them.
   5. Review trigger: does `implement` start review automatically, or only when the user asks?
   6. Agents for each role: which agent, model and reasoning effort for the `implement` workers, the `simplify-codebase` finder, the Standards reviewer and the Spec reviewer? List what the active harness and worker launcher offer. Assume no model names: harnesses name models and roles differently. A common split is a standard model for workers, the finder and Standards, and the strongest model for Spec.
   7. Review follow-up: report findings and wait, or fix and review again?
   8. Review rounds: how many fix-and-review rounds before the agent stops and asks? Offer `3` as the default.
   9. Verify trigger and location: does `implement` start `verify` automatically after the implementation, or only when the user asks? Does it run in the current session (recommended) or a subagent? For a subagent, also ask its agent, model and reasoning effort, and record it as `verifier`. Ask the other `verify` questions in [skill questions](references/skill-questions.md#verify).
4. Ask the [review coverage questions](references/skill-configs.md#review-coverage). Record the answers in `<agent-docs>/workflow/code-review.md` in up to three lines, or in `<agent-docs>/project/review.md` if they are longer. [Skill settings](references/core-rules.md#skill-settings) give the meaning of the other answers.
5. Before you record an answer, check that the skill can run it. For example, the session that runs `code-review` launches its reviewers as subagents. If the harness cannot launch subagents, show the gap and ask the user how review runs instead. An `execution` value does not remove the skill's own subagent steps.
6. Record the installed `SKILL.md` path of `tdd`, `simplify-codebase`, `verify` and `code-review` for each client, with `~` for the home folder, in their `skill` setting in `<agent-docs>/workflow/<skill>.md`. Record the installed path of `implement/WORKER.md` in `<agent-docs>/workflow/implement.md`. Check that each path exists and that each worker can read it.
7. Read the active harness's current documentation in this setup before you state how deep subagents can launch subagents. Your memory of the harness is not a source. Also check any local client settings or environment variables that set that limit. Record the result in the `Subagent depth:` line of `<agent-docs>/workflow/workflow.md`. If you cannot verify the limit, write `not verified; subagents launch no subagents` and tell the user.

The user can always start `tdd`, `simplify-codebase`, `verify` or `code-review` manually, whatever the trigger. With `manual`, `implement` shows the step as off, and the user can turn it on for a task.

TDD keeps the red-green loop: one test, then one implementation step. It is not a test-writing phase before implementation. If TDD runs in a subagent, that subagent writes only the failing tests, from the requirements and the interface.

Each `implement` worker runs in a separate session with its own thread and launches its own subagents. For the workers:

1. Ask which tool starts worker sessions.
2. Ask whether dispatch needs approval, and which branch, worktree or workspace isolation workers use.
3. Ask for the integration owner, the target branches and the delivery procedure of each repository.
4. Record the answers in `<agent-docs>/workflow/implement.md`.

### 2.4 Search

1. Ask: "Should bulk searches across files, logs and the web run in the current session or in a subagent?"
2. If the user selects a subagent, list the search agents of the harness: user-defined agents, built-in search roles and cheaper models. Ask which agent and model to use.
3. Record the matching search variant from [core rules](references/core-rules.md).

### 2.5 Other skills and tools

1. Ask: "Do we need any other skills, tools or MCP integrations for this repository? Give a name, a link or a short description, or say none."
2. For each addition, agree its purpose, when to use it and its allowed actions. If its targets and data are not defined, ask about them.
3. Find out whether the addition is available or needs setup. Check that the client and the delegated workers can reach it and its instructions.
4. Record a missing tool or MCP configuration as a prerequisite for separately approved work.
5. Ask for practices or examples that the earlier questions did not cover.

### 2.6 Compatibility

Before you call a route usable, read the real calls of its skills and the [catalog dependencies](references/catalog.md#dependencies). Check the selected settings against client capabilities and the handoff from `implement` to review. Look for these gaps:

- A required helper skill is not installed.
- The review comparison does not include the intended changes.
- A mandatory operation is forbidden.
- A separate session is selected, but the client cannot start one and no user-started handoff is agreed. Setup does not create sessions.

Record each gap with its blocked step in the report and in `CONTEXT.md`. `AGENTS.md` holds rules, not the current state: write a gap there only as a rule that stays true, such as "a deploy to staging needs approval".

**Done when:** every applicable topic has an agreed answer, an authoritative source, or a recorded gap with its blocked action. Unselected workflows need no answers.

## 3. Draft and get approval

1. Read [the AGENTS.md structure](references/AGENTS.md), [core rules](references/core-rules.md) and [skill config files](references/skill-configs.md). Follow their drafting rules.
2. Read the installed `writing-technical` and `writing-for-agents` skills and apply both to every file that you draft. If one is missing, stop this step, tell the user and offer its [bounded installation](references/skills.md#install-plan-and-approval).
3. Draft the short root `AGENTS.md`: project overview, layout or related repositories, constraints, commands and tools, project rule pointers and the compact workflow map.
4. Draft `<agent-docs>/workflow/workflow.md` with the agreed shared workflow rules, search setting, subagent depth, memory rules and writing routes.
5. Draft `<agent-docs>/workflow/<skill>.md` only for selected skills that have project settings, tools, sources or constraints. Use a skill default only where it fits the project rules and permissions.
6. Link existing practices instead of copying them. The setup references are drafting guides, not project runbooks.
7. Put each mandatory restriction in root `AGENTS.md` or in the linked document that controls its action.
8. For a private policy, record only what the visibility rules permit. Check that the intended reader can open the authoritative rule.
9. Show a preview: the line count of root `AGENTS.md`, the files under `<agent-docs>/workflow/` and `<agent-docs>/project/` that you will create or edit, changed rules and pointers, changed visibility and compatibility gaps. Mark new or changed permissions and mandatory restrictions. On a rerun, also list the permissions and restrictions that stay the same.
10. Show the [installation plan](references/skills.md#install-plan-and-approval) as a separate set of actions. Get approval for each set.

**Done when:** the owner approved the affected rules and files, and separately any installation. An open conflict blocks only its own action.

## 4. Apply the changes

1. Read the target files again and merge only the approved edits.
2. On an initial setup, create or reuse `AGENTS.md` in the repository root, `CONTEXT.md`, `HISTORY.md` and `RETRO.md` in `<agent-docs>/`, `workflow.md` and the needed `<skill>.md` files in `<agent-docs>/workflow/`, and approved files under `<agent-docs>/project/`, as [project artifacts](references/project-artifacts.md) describes.
3. On a rerun, keep unrelated settings, user edits and history. Update only the approved parts of `AGENTS.md`, `<agent-docs>/workflow/` and `<agent-docs>/project/`.
4. Apply the approved loading and visibility changes. Create plans, specs, tickets, glossaries and ADRs only when a task needs them. A move or a storage migration needs its own approval.
5. If the user approved installation, follow [deployment](references/skills.md#run-the-approved-plan).
6. Add a writing-style pointer only when its target file is readable.

**Done when:** each approved edit and installation has an observed result or a named blocker.

## 5. Verify and hand over

1. Check that root `AGENTS.md` keeps the [size limit](references/AGENTS.md#drafting-rules), gives every pointer a trigger, and links `<agent-docs>/workflow/workflow.md` and each created `<agent-docs>/workflow/<skill>.md`.
2. Read `AGENTS.md` against the [drafting rules](references/AGENTS.md#drafting-rules). It has `## Layout` or `## Related repositories`. It names each source once. It repeats no rule of a linked document and no step of a skill. Remove each sentence that fails.
3. Check `<agent-docs>/workflow/workflow.md` and each `<agent-docs>/workflow/<skill>.md`: all agreed settings are filled, and every file has one clear owner with no duplicate rules.
4. Check local pointers, artifact paths, client loading where you can observe it, and skill discovery and prerequisites.
5. Check the cases that apply:
   - **Rerun:** unrelated settings, user edits and installations stay as they were.
   - **Conflict:** a project restriction wins over a skill default or a proposed permission, and the affected action is blocked.
   - **Home repository:** each child keeps its own instructions, and each session and worker can read the shared pointers.
   - **Automation:** every setting has an answer. With `manual`, `implement` launches nothing automatically.
   - **Review coverage:** the pre-commit review covers the intended files at the agreed checkpoint, also with another reviewer or endpoint.
   - **Reach:** each added skill, tool, MCP integration and policy pointer is reachable by its reader, including delegated workers, or is recorded as a prerequisite.
   - **Gaps:** each missing helper, source or separate session is recorded with its blocked step or agreed handoff.
6. For memory or writing changes, also use the checks in their references.
7. Tell the user which checks were static and which ran live. Get approval before you launch a client or a helper as a probe.

**Done when:** you reported the saved files, the changed settings, the installation and discovery results, the limits of verification and the blocked actions. Tell the user that they can run `setup-workflow` again whenever project rules or selected skills change. Stop after setup.
