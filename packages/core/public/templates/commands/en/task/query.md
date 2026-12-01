# /lattice/task/query

**[Required before execution]** Before executing this command, you must first invoke the `lattice` skill with the Skill tool, then continue with the following steps.

**[Dependencies]** (all located in the lattice skill directory):
- project-context.md: project context and cross-project search
- spec-workflows.md: spec applicability and full-text reading
- task-workflows.md: task documents and checkpoints
- command-reference.md: CLI parameter dictionary
- subagent-delegation.md: delegation for search and full-text reading

**Goal**: Query projects, tasks, and engineering memory by intent. Answer from applicable specs, past decisions, or current evidence.

**Read-only constraint**: Query and inspect sources. File, task, and index writes are prohibited, including checkpoints and spec links.

## Command argument parsing

- Extract the subject, purpose, and points to verify from arguments and conversation. With no arguments, use the question already stated in the conversation.
- Resolve ambiguity from known project and task context. Ask for the missing detail if plausible interpretations would change the answer.

## Choose queries by evidence needed

| Evidence needed | Query and verification |
|---|---|
| Project or task status, or a named record | Query directly with `ltc project list / info` or `ltc task list / info / progress`, or read the named record. Answer once the evidence suffices. |
| Applicable rules, contracts, or module responsibility | Find and read relevant specs in full. Check applicability. |
| Precedent, past decisions, or changes over time | Search relevant tasks and read their PRDs and relevant checkpoints. Read `design.md` for trade-offs. |
| Feasibility, compliance, or placement of a project proposal or change | **Search both** applicable specs and relevant past tasks. Verify conclusions against current implementation, diffs, or existing verification records. If placement depends on component status, check migration, replacement, or retirement records and their rollout status. |

## Execution steps

1. **Set scope.** Combine evidence types as needed. For exploratory queries with a known project or task, start with `ltc context --query "<subject and purpose>" --json`. Pass `--task <id>` for an identified task or `--project <id>` for a project outside the current directory. Follow [project-context.md] and [subagent-delegation.md] for scope and delegation.
2. **Fill gaps.** If context misses needed evidence, search with `ltc search "<terms>" --type spec --json` or `ltc search "<terms>" --type task --json`. Use constraints and domain terms for specs. Use subject names, former names, and decisions for history. Expand to related or other projects when the judgment requires it.
3. **Read and verify.** Select and read specs using [spec-workflows.md#Read Related Specs in Full by Task Topic]. Apply [spec-workflows.md#Levels] to scope and conflicts. Use only the read and verification steps. Check task status, PRDs, and relevant records using [task-workflows.md#Task Directory Structure]. Follow new terms, linked tasks, or referenced specs if they may affect the conclusion.
4. **Check evidence before answering.** If the evidence appears only in a title or search snippet, open the source to verify it. Verify current state for conclusions that depend on it. If evidence remains insufficient, report the search scope, the gap, and its effect on the conclusion.

## Output requirements

- Lead with the answer. For judgments, cite the spec clauses, task records, or current evidence used and explain how each affects the conclusion.
- Summarize multiple tasks or projects in a table or list.
