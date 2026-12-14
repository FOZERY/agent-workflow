# Per-skill workflow configuration files

Read this file when you draft or update skill configuration files under `<agent-docs>/workflow/`.
Create `<agent-docs>/workflow/<skill>.md` only for selected skills that have project settings, tools, sources or constraints. Do not create empty files for skills that run with defaults alone.

## Rules

1. Write only the value of each setting. Its meaning is in [skill settings](core-rules.md#skill-settings) and in the skill that reads it.
2. Keep each file short: settings first, then at most five lines of project facts and pointers. Move a longer procedure to `<agent-docs>/project/` and point to it.
3. For a selected skill that the templates below do not list, create `<agent-docs>/workflow/<skill>.md` only if it needs project settings or facts.
4. For a skill without a `trigger` setting that still needs a config file, start with `Runs: <manual | agent | auto: <caller> at <stage>>. Phase: <phase>.`

## Automation settings

The agent reads these settings as instructions, not as runtime flags. Their meanings are in [skill settings](core-rules.md#skill-settings). Each file holds these settings:

| Skill | Settings |
| --- | --- |
| `investigate` | `execution`, `researcher` |
| `implement` | `worker` |
| `verify` | `trigger`, `execution`, `skill`, `verifier` |
| `tdd` | `trigger`, `execution`, `skill`, `test-writer` |
| `simplify-codebase` | `trigger`, `execution`, `skill`, `finder` |
| `code-review` | `trigger`, `skill`, `standards-reviewer`, `spec-reviewer`, `followup`, `rounds` |

## Review coverage

Ask each question that is not answered yet:

1. When does review run: before the commit, after it, or at both points? `implement` runs review before the commit. For review after the commit, record a project procedure that the user starts, such as a PR review.
2. At each point, what does it compare: commits, or a base and the working tree?
3. How is the base selected: the target branch, a named revision, or a project rule?
4. Which changes are in scope? For working-tree review, say which of staged, unstaged and untracked changes are included.

The follow-up and the round limit are questions 7 and 8 in step 2.3 of [setup](../SKILL.md#23-implementation-tdd-simplify-and-review).
For `fix-and-rereview`, also agree what the agent can fix and the stop conditions. Stop conditions include a disputed requirement and a check that cannot run.
Report-only review gives no permission to fix. If these options do not fit, use the project's own procedure.

By default, `implement` asks for a working-tree snapshot of the task files for its pre-commit review. `code-review` captures the intended staged, unstaged and non-ignored untracked changes. Branch and PR review compare commits, unless the agreed procedure selects another endpoint.

If the project selects another reviewer or other coverage, check that its procedure can review the intended files at that point. If it cannot, report the gap and keep the route blocked. Setup does not make a commit only so that review can run.

## Templates

Create one file per configured skill at `<agent-docs>/workflow/<skill>.md`.

### setup-home-repo
```markdown
# setup-home-repo
Runs: <runs>. Phase: <phase>.
<Approved inventory roots, home membership and shared-material ownership.>
<Migration boundaries and required approval; existing child code, instructions and installed skills retain their owners.>
```

### investigate
```markdown
# investigate
Runs: <runs>. Phase: <phase>.
execution: <subagent | current-session>
researcher: <agent, model and reasoning effort for the researcher subagents>
The agent only reads every source below.
<Each source in the user's words, with the steps to open it.>
<Whether the agent may read production.>
<Facts file location, if not the default.>
<Scripts that open a source: the source and the command.>
```

### grilling
```markdown
# grilling
Runs: <runs>. Phase: <phase>.
<Project discussion context and decision boundaries, if needed.>
```

### grill-with-docs
```markdown
# grill-with-docs
Runs: <runs>. Phase: <phase>.
<Documents to consult and their authority.>
<Where to propose or record agreed terms and decisions; who approves changes.>
```

### domain-modeling
```markdown
# domain-modeling
Runs: <runs>. Phase: <phase>.
<Authoritative glossary and ADR locations, formats and domain contexts.>
<Approval and write rules for resolved terms and consequential decisions.>
```

### research
```markdown
# research
Runs: <runs>. Phase: <phase>.
<Permitted sources, evidence expectations and report destination.>
<Delegation preferences within the working agreement.>
```

### wayfinder
```markdown
# wayfinder
Runs: <runs>. Phase: <phase>.
<Map, child-ticket and dependency representation.>
<Claim and resolution procedures; experiment, branch and publication constraints.>
```

### prototype
```markdown
# prototype
Runs: <runs>. Phase: <phase>.
<Permitted experiment surfaces, data and environment boundaries.>
<Artifact location, viewing method and capture/integration permissions.>
```

### to-plan
```markdown
# to-plan
Runs: <runs>. Phase: <phase>.
<Task-linked plan location, naming, visibility, approval and revision rules.>
<Receiving executor and the instructions that let it consume the plan plus its source task.>
```

### to-spec
```markdown
# to-spec
Runs: <runs>. Phase: <phase>.
<Requirement sources, specification format, destination and publication procedure.>
<Readiness label, if not `ready-for-agent`.>
```

### to-tickets
```markdown
# to-tickets
Runs: <runs>. Phase: <phase>.
<Ticket format, granularity, dependency representation and destination.>
<Approval, readiness vocabulary and publication procedure.>
```

### tdd
```markdown
# tdd
trigger: <auto | manual>
execution: <current-session | subagent>
skill: <installed path of tdd/SKILL.md per client>
test-writer: <agent, model and reasoning effort for the subagent that writes the failing tests, if execution is subagent>

<Testing rules: point to their source, for example `<agent-docs>/project/testing.md` or the project's own guide, with "read when you write a test".>
```

### implement
```markdown
# implement
Runs: <runs>. Phase: <phase>.
worker: <agent, model and reasoning effort for workers>

<Expected task inputs and implementation boundaries.>
Workers read `<installed path of implement/WORKER.md per client>`.
<Session tool for workers, approval for dispatch, and branch, worktree or workspace isolation rules.>
<Integration owner, target branches and delivery procedure per repository.>
<Checkpoints before returning the result to the user.>
```

### verify
```markdown
# verify
trigger: <auto | manual>
execution: <current-session | subagent>
skill: <installed path of verify/SKILL.md per client>
verifier: <agent, model and reasoning effort for the verify subagent, if execution is subagent>

<Where to check: local run with test data, end-to-end run, test environment or staging. How to reach it, in the user's words.>
<Tools and access: environment context, UI tool, test accounts. Credentials only as variable or config names.>
<Actions that need approval, for example a deploy to staging or writes to a shared environment.>
<Evidence location, if not `.verify/<date>-<time>/`.>
<Scripts that run a check: the check and the command.>
Long procedure: read `<agent-docs>/project/verification.md` before a check.
```

### simplify-codebase
```markdown
# simplify-codebase
trigger: <auto | manual>
execution: <subagent | current-session>
skill: <installed path of simplify-codebase/SKILL.md per client>
finder: <agent, model and reasoning effort for the simplification finder>

<Coding standards: point to their source, for example `<agent-docs>/project/standards.md` or the project's own guide, with "read before simplifying".>
<Who consumes the code and which compatibility code must stay, only where the linked standards do not say it.>
<Checks to run after the edits.>
```

### code-review
```markdown
# code-review
trigger: <auto | manual>
skill: <installed path of code-review/SKILL.md per client>
standards-reviewer: <agent, model and reasoning effort for the Standards axis>
spec-reviewer: <agent, model and reasoning effort for the Spec axis>
followup: <report | fix-and-rereview>
rounds: <number, default 3>

<Agreed review procedure, including another skill if selected.>
<Review coverage: the base, the scope and the checkpoint, in up to three lines. For a longer procedure, point to `<agent-docs>/project/review.md` with "read before review".>
<For fix-and-rereview: correction authority and stop conditions.>
```

### retro
```markdown
# retro
Runs: <runs>. Phase: <phase>.
<Session transcript locations and retrospective scope beyond `<agent-docs>/RETRO.md`, if needed.>
<Where proposed improvements and approved outcomes belong.>
<Who records approved outcomes and may change project instructions.>
```
