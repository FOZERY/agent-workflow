# Core project artifacts

Read this file on an initial setup and when you change the instruction owner, project memory, its loading or its retention.
Every project has these artifacts, whatever skills the user selects: the root `AGENTS.md`, `CONTEXT.md`, `HISTORY.md` and `RETRO.md`. Setup always installs `retro`, which sorts `RETRO.md`.

## Layout

The agent-documentation directory is `.docs/` by default. The owner can choose another directory.
The memory filenames are fixed: `CONTEXT.md`, `HISTORY.md` and `RETRO.md`, directly in that directory. `AGENTS.md` stays at the repository root.

```text
AGENTS.md
.docs/
  CONTEXT.md      recent work; every session reads it
  HISTORY.md      condensed older work; read on demand
  RETRO.md        corrections and decisions not yet sorted by retro
  project/        project rules and knowledge, see the AGENTS.md structure
```

In this file, `<agent-docs>` means the selected directory. In `AGENTS.md`, write its real path from the repository root.

Existing memory files:

1. If `CONTEXT.md`, `HISTORY.md` or `RETRO.md` already exist in the selected directory and their roles match this file, reuse them.
2. If `LESSONS.md` exists from an earlier version of this kit, follow [the LESSONS.md migration](#lessonsmd-migration).
3. If memory records have other names or conflicting content, agree with the owner how to keep them and whether to migrate them before you write. Use them as source material. Keep their accepted facts and policy.
4. Keep existing records as they are. Overwrite or rename a record only after the owner approves a migration.
5. If the project forbids the required layout, report the gap to the owner. Create no other memory files in its place.

## AGENTS.md

`AGENTS.md` holds the workflow contract. Use the sections from [the AGENTS.md structure](AGENTS.md).

- Keep mandatory permissions in `AGENTS.md`, or link the existing procedures that hold them.
- `CONTEXT.md`, `HISTORY.md` and `RETRO.md` are memory. They hold no policy.
- Put detailed project rules in `<agent-docs>/project/`, as [the AGENTS.md structure](AGENTS.md#project-files) describes. Leave established sources where they are. A move needs approval.

Implementation plans are task artifacts, not memory. A remote requirement stays authoritative: link it from the plan and do not copy it. For `to-plan` settings, use [skill questions](skill-questions.md#to-plan).

## Client loading

Find out how each selected client loads the root `AGENTS.md`. Use the user-wide column only when the user selected global changes in [writing routes](writing.md#instruction-loading).

| Client | How it loads the project `AGENTS.md` | User-wide instruction source |
| --- | --- | --- |
| Codex | Natively. | The first non-empty `AGENTS.override.md` or `AGENTS.md` under the effective `CODEX_HOME`. See [instruction discovery](https://developers.openai.com/codex/guides/agents-md/). |
| Claude Code | Natively from v2.1.277, but only when no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` exists in the working directory or above it. If one exists, or the session cannot read `AGENTS.md`, add the line `@AGENTS.md` to the project's `CLAUDE.md`. | The loaded user instructions, normally `~/.claude/CLAUDE.md`. Follow configured directories and imports. |
| OMP | Natively in the main session. Task subagents do not get it. | The native agent-directory instructions, normally under `~/.omp/agent`. Follow profiles and `PI_CODING_AGENT_DIR`. Check client behavior before you rely on precedence. |

For Claude Code, see [Claude Code memory](https://code.claude.com/docs/en/memory).

1. Keep existing client wrappers. Add only the import or pointer that the table requires.
2. If another file already owns the shared instructions, agree the owner with the user before you change it. Keep each policy in one place.
3. If the shared instructions cannot change, agree an allowed local mechanism and report the limitation.
4. Show client loading edits separately from installation. If you cannot observe that loading works, mark it as not verified.

## Reading triggers

The [core rules](core-rules.md) block tells the agent when to read memory. Keep that rule only there.

Add this pointer to `AGENTS.md` where the project has domain sources: before a change to domain or architectural behavior, read the relevant glossary and accepted ADRs.

## Multi-repository homes

A home repository coordinates related repositories. Their code, history, trackers and repository rules stay in the child repositories.

1. Use `setup-home-repo` only when the user asks to create a home or migrate material. Setup keeps the existing navigation and ownership.
2. In a home, configure only the shared procedures and sources agreed for its scope. Child test commands, exceptions and domain records stay with their owners.
3. Before work in a child, the agent reads the child's instructions. If home and child procedures conflict, resolve it with the owner. The home does not override the child by default.
4. Agree where cross-repository task artifacts live and who writes them. A shared plan links child tasks and contracts and does not copy their requirements.
5. Home memory records coordinated work. Each child keeps its own memory and history unless the owner approves a migration.
6. Check access and loading from the home, from each selected child session and from delegated workers. A navigation pointer does not load a sibling's instructions or skills. Add explicit pointers or deployments where needed.
7. Use portable paths for team layouts. Keep machine-specific paths in approved local configuration.
8. Record a missing repository as a navigation gap. A clone URL does not permit clone, pull, worktree creation or publication.
9. Keep related-repository pointers in the contract. Configure only the requested scope. Create no empty artifacts in the children.

## CONTEXT.md

`CONTEXT.md` keeps recent work between sessions. Write entries in time order, oldest first, and add new entries at the end. Each entry has:

- The actual date and time with time zone, and the task ID or link. If there is no task, a clear topic.
- What was discussed or done, and the observed result. Keep done work apart from planned work, and decisions apart from proposals.
- Open questions, blockers and the next action, where they exist.
- Pointers to tasks, decisions, `RETRO.md` entries and evidence. No copied transcripts or policy.

Update the file at the agreed checkpoints and within the agreed write authority. The core rules add one checkpoint: before a handoff, a context boundary or the end of a task.
When the file passes the agreed retention limit, the core rules move the oldest closed entries to `HISTORY.md`.
`CONTEXT.md` records what happened. It grants no permissions and does not prove the current state of the code.

## HISTORY.md

`HISTORY.md` keeps the long history of the project: what was done and when. Agents read it only when they need the history of a topic, for example in `recall` or `investigate`, so it can grow.

- Entries are summaries of one period each, oldest first: the period, what was done, and links to tasks, merge requests, PRs and ADRs.
- A summary keeps the links and the outcome. It drops step-by-step detail.
- It holds no rules and no open items. Open items stay in `CONTEXT.md`. A lasting lesson goes to `RETRO.md` as an entry.

Create it with a title and one line that says what it holds.

## RETRO.md

`RETRO.md` is the retro log: corrections and decisions from work on tasks, written as they happen. The `retro` skill sorts the entries into project rules, project knowledge and skills, and removes the processed ones. Until then, sessions follow the entries, as the core rules say.

- Every session appends entries without approval. That is the standing write authority of this file.
- It is not policy. An entry is a candidate until `retro` and the owner accept it.
- Keep secrets, credentials and copied private discussions out of it. Link a review comment instead of copying a long one.

Create it with this content, in the artifact language of the project:

````markdown
# Retro log

Corrections and decisions from work on tasks. Every session adds entries at the end of the file. `retro` sorts them into rules and removes the processed ones. An entry is a candidate, not a rule.

Add one entry for each correction or decision, also when a similar entry exists. Use this format:

```markdown
### <YYYY-MM-DD> <task ID or topic>
- Source: <user review | review comment on MR or PR | user decision | repeated problem | LESSONS.md>, <link>
- What happened: <what the agent did and what was wrong, or what question was open>
- Decision: <the correct way, as one rule that a future agent can follow>
- Scope: <module, files or kind of work where it applies>
- Fixed in: <commit, file or "not fixed">
```

## Entries
````

## Where content goes

When the owner says "remember this", decide the destination from the content. Ask only if the destination, scope or permission is unclear.

| Content | Destination |
| --- | --- |
| Recent discussion, unfinished thought, next action | `<agent-docs>/CONTEXT.md` |
| Correction, decision, owner preference or lesson during a task | `<agent-docs>/RETRO.md`, sorted later by `retro` |
| Accepted project knowledge: traps, behavior of external systems, approaches that failed | `<agent-docs>/project/pitfalls.md` or the topic file under `<agent-docs>/project/` |
| Older closed work | `<agent-docs>/HISTORY.md` |
| Mandatory workflow, workspace, permission or repository rule | Root `AGENTS.md` or the existing procedure |
| Technical decision with real alternatives and trade-offs | The approved ADR location, through the project's decision process |
| Required product behavior or work to do | The specification or task tracker |
| Approach, ordered work and checks for an existing task | The task's implementation plan |

A retrospective gives proposals, not accepted rules. Save approved outcomes to their destination. Keep deferred proposals in `RETRO.md`.
If a mistake can be detected mechanically, prefer an automatic check where permitted. Memory does not replace that check.

## Memory decisions

Agree each decision for `CONTEXT.md` and `HISTORY.md`. For `RETRO.md`, agree only the Git visibility: every session writes it, see [RETRO.md](#retromd).

| Decision | Options |
| --- | --- |
| Writer | The owner, the coordinating agent, or a named maintainer. |
| Agent update authority | Standing permission for agreed routine updates, approval for each update, or no agent writes. For standing permission, record what it covers and what still needs approval. |
| Git visibility | Tracked; untracked with a shared ignore rule; or untracked with a local-only exclusion. This choice does not permit a commit, publication or a tracking change to an existing file. |

1. Agree the update checkpoints, and the retention limit of `CONTEXT.md`: the number of entries, 20 by default, or a link to the project's procedure.
2. With several agents at the same time, one coordinating agent writes the memory. The other agents send it their findings with sources.
3. Memory settings do not permit global client changes, external writes or wider file access.
4. Keep secrets and full private transcripts out of memory.
5. If a remembered preference conflicts with a rule, resolve it with the owner. The rule stays until the owner decides.

## Initial setup and reruns

Initial setup, after approval:

1. Create or update the root `AGENTS.md` and the needed client loading.
2. Create or reuse `CONTEXT.md`, `HISTORY.md` and `RETRO.md` in the selected directory. Follow the project's writing rules and the agreed Git visibility of each file.
3. Fill `CONTEXT.md` from the actual setup discussion and its open questions.
4. Create `RETRO.md` from the [template](#retromd). Add an entry for each preference or lesson that the owner confirmed in the setup discussion and that setup did not write as a rule.
5. Configure the task artifact paths. Create plans, specifications and tickets only when a task needs them.
6. Check that every intended reader can open the referenced artifacts. For a local-only setup, use an allowed local pointer. Keep pointers to private files out of shared files.

Rerun:

1. Keep the existing history and the `RETRO.md` entries.
2. If `HISTORY.md` or `RETRO.md` is missing, create it as on an initial setup. Give it the Git visibility of `CONTEXT.md` unless the owner chooses another.
3. If `LESSONS.md` exists, follow [the LESSONS.md migration](#lessonsmd-migration).
4. Show the configured directory, missing files and loading or ownership gaps. Then ask what to change.
5. A directory change is a migration. Get approval for the affected paths and pointers, keep the history and resolve name collisions first.
6. The memory filenames stay fixed.
7. An unapproved migration, an ownership conflict or a forbidden write blocks only its own action. Report it. Keep the history and create no second memory store.

## LESSONS.md migration

Earlier versions of this kit kept `LESSONS.md`. Its content now goes through `RETRO.md` to the project rules and `<agent-docs>/project/`.

1. Show the owner the entries of `LESSONS.md` and the plan: each current entry becomes a `RETRO.md` entry, and superseded or obsolete entries are dropped. Get approval.
2. Add the approved entries to `RETRO.md`. Use the date of the lesson, `Source: LESSONS.md` with the lesson's original source, `What happened: moved from LESSONS.md`, the lesson as the `Decision`, its scope, and `Fixed in: not applicable`.
3. Move `LESSONS.md` to the Trash. If no Trash is available, rename it to `LESSONS.md.bak` and tell the owner.
4. Remove each pointer to `LESSONS.md` from `AGENTS.md` and the client wrappers.
5. Tell the owner to run `retro` to sort the moved entries.
