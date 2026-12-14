# Structure of the generated AGENTS.md

Read this file before you draft a project's root `AGENTS.md`. The outline below is a template. It is not active policy and grants no permissions.

## Drafting rules

1. **Size.** Keep root `AGENTS.md` under 120 lines. Put shared workflow rules in `<agent-docs>/workflow/workflow.md`, skill settings in `<agent-docs>/workflow/<skill>.md`, and project procedures, standards and long fact sets in `<agent-docs>/project/`.
2. **Content.** Root `AGENTS.md` holds only what the project is, its layout or repositories, its mandatory constraints and permissions, its main commands and tools, a table of pointers to project rules and docs, and a compact workflow map. Coding style, test rules, delivery procedures, review checklists and per-skill configuration live in linked files.
3. Fill the fields from the setup conversation. Omit unselected skills and every field without an agreed answer.
4. Keep existing headings and the user's additions.
5. Name each source once, in the `## Project rules` table or in the one workflow file that uses it.
6. Write no fact that a linked document or a skill already states.
7. Give each pointer a trigger: "Read X when Y."
8. List only the commands that an agent needs often, and name the file that holds the rest. Do not copy what the environment already holds, such as the full script list or config values.
9. For writing-style pointers, use [writing routes](writing.md). For memory, use [project artifacts](project-artifacts.md).
10. For a multi-repository home, keep its navigation owner and add the `## Related repositories` section. Omit `## Layout` for a multi-repository home, and omit `## Related repositories` for one repository.
11. For an extra coding practice, link its source in `## Project rules` or in the relevant `<agent-docs>/workflow/<skill>.md`. Do not copy the guide.
12. For an addition without an agreed answer, record the blocked action and its owner. Write no placeholder instruction.

## Project files

Project rules and knowledge that do not fit in root `AGENTS.md` go to `<agent-docs>/project/`. These names are defaults. The owner can choose others.

| File | Holds | Read when |
| --- | --- | --- |
| `architecture.md` | Modules, boundaries, data flow, external systems | You change a module boundary or add a module. |
| `standards.md` | Coding standards, practices, examples | You write or review code. |
| `testing.md` | Test types, seams, infrastructure, mocking limits | You write or change a test. |
| `delivery.md` | Commit convention, permissions, PR/MR and deploy procedure, templates | You commit, push, open a PR/MR or deploy. |
| `review.md` | Review standards, comparison base, evidence rules | Before review. |
| `pitfalls.md` | Traps, behavior of external systems and approaches that failed, with the reason | You plan a change or debug a failure. |
| `verification.md` | The long verification procedure: environments, access, test data | Before `verify` runs a check. |

Create a file only when the project has content for it. If an existing source holds the content, link it and do not copy it.

## Outline

Replace each angle-bracket field with the agreed rule.

```markdown
# <Project name>

## Project
<What the project is and who uses it, in 2-4 sentences. Stack. Where the requirements come from.>

## Layout
<Repository type (single repo or monorepo), main folders or services and entry points, up to 10 lines. For several repositories, use `## Related repositories` instead.>

## Related repositories
<Home or repository-index pointer, with each repository's purpose and agreed portable location.>
<Before child work, read its applicable instructions. Shared-rule and skill loading for child-start sessions and workers.>
<Ownership and access rules for cross-repository task artifacts. Cloning and worktree permissions remain separate.>

## Constraints
<Mandatory restrictions that no linked document states, and when to check them. A mandatory document goes in `## Project rules`, marked mandatory. Do not copy private policy.>
<Autonomy and human checkpoints. Permissions for read-only exploration, implementation delegation, concurrent work and external writes.>
<Environment boundaries.>
The user decides whether to accept the work.

## Commands and tools
| Task | Command |
| --- | --- |
| <Typecheck, one test file, full tests, lint, run locally> | <command> |

<Shared tools and integrations: purpose, trigger, approved targets and data, allowed actions, prerequisite. Put skill-specific tools in `<agent-docs>/workflow/<skill>.md`.>

## Project rules
Read a source when its trigger applies.
| Source | Read when |
| --- | --- |
| <`<agent-docs>/project/...` file, delivery rules, tracker, specification, ticket, plan, research, glossary or ADR source> | <trigger> |

<Artifact owners, formats and visibility, if they are not obvious from the table.>

## Workflow
Before your first reply, and again after a compaction or a resume, read `<agent-docs>/workflow/workflow.md`, `<agent-docs>/CONTEXT.md` and `<agent-docs>/RETRO.md`.
Before you run a skill, read its file in `<agent-docs>/workflow/` if listed below.

<Phase list from [core rules](core-rules.md#phase-list), filtered to selected skills, linking each configured skill to `<agent-docs>/workflow/<skill>.md`.>
```
