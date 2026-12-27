---
name: grill-unplanned-tasks
description: Interrogate the not-yet-interrogated ([!]) tasks in a release-task-management project, one task per session, in release index order, then update the task file and index. Supports auto mode (accept recommended answers, stop on scope or ADR decisions) and concurrency (parallel sub-agents, auto mode only). Use when the user asks to grill, interrogate, or clear [!] tasks, or to work through the unplanned task backlog. Works in any project that uses release-task-management.
metadata:
  type: workflow
---

# Grill unplanned tasks

Clears `[!]` entries in the project's release index. Default mode is auto, four tasks in parallel; `interactive` interrogates the user one task per session. Follows `release-task-management` (Workflow 2 and Guardrails) and `grilling` (round format, design tree). Their rules are not repeated here; this skill adds the per-session and batch steps only. Project-agnostic: paths and stack come from the project, never from this skill.

## Arguments

Defaults with no args: `auto` on, `concurrency=4`, `merge` on.

Parse the args string:
- `auto`: take the recommended answer to every question, under the stop rules below. Default on.
- `interactive`: turn `auto` off. Put each question to the user and wait. Forces `concurrency=1`, since sub-agents cannot ask the user mid-task.
- `concurrency=N`: run up to N tasks in parallel, sub-agents in their own worktrees. Default `4`. Cap N at 4. Requires `auto`; with `interactive`, N must be 1, otherwise stop and say so.
- `merge` / `nomerge`: merge the integration branch into local `main` at the end of a run. Default on. `nomerge` leaves the integration branch unmerged.

Examples: no args = auto, 4 in parallel, merged into local `main`. `nomerge` = same run, no merge. `concurrency=1` = auto, one at a time. `interactive` = one task, questions to the user.

## Locate the project

1. Read the project's `AGENTS.md` or `CLAUDE.md`. Use its "Project Docs" section for these paths:
   - Release index (default `docs/tasks/index.md`)
   - Task directory (default `docs/tasks/details/`)
   - Domain glossary (default `docs/context.md`, or `CONTEXT.md`)
   - Architecture doc (default `docs/architecture.md`)
   - ADR directory and index (default `docs/adr/`, `docs/adr/index.md`)
2. If a path is named nowhere and the default does not exist, ask. Do not guess.
3. Check the release index exists and has `[!]` entries. If none, report that and stop.

## Scope

- Only entries marked `[!]` in the release index, taken in the order they appear there.
- Stubs with no link, and `[ ]`, `[~]`, `[x]`, `[-]` entries are excluded.
- A task is eligible only when every task under its **Dependencies** is `[ ]` or `[x]`. A dependency still `[!]` makes the task wait, and the wait is reported.

## Per session

1. **Load context.** Read the task file, every task listed under **Dependencies**, the glossary, the architecture doc, and the ADR index with any ADR the task touches. Note conflicts between the task and these docs. Where the project's stack conflicts with the global agent guide (for example, a package manager), raise it as a question.
2. **Review the existing file.** Check the three sections against the schema. Flag vague criteria, criteria not checkable by a command or observation, missing **Out of scope**, and terms that differ from the glossary.
3. **Grill.** Use `grilling`: design tree, rounds, numbered questions, a recommended answer for each, no icons or emojis (per global CLAUDE.md). Facts come from the repo or a sub-agent, never from the user.
   - Interactive: put each decision to the user, end the round with `needs input:`, and wait.
   - Auto: take each recommended answer and record it as an accepted decision. Stop on the rules below.
4. **Close the task.**
   - Fold each settled decision into Sections 2 or 3. Remove it from **Notes**. Keep only items that stay open on purpose, with the reason.
   - Make every Section 3 criterion a command or observation.
   - Promote hard-to-reverse choices to an ADR (`architecture-decision-record` skill) and domain terms to the glossary. Interactive: only with the user's confirmation. Auto: ADRs stop the run; glossary terms are accepted.
   - Set the entry to `[ ]` in the release index, linked to the file. Never mark `[x]` here.
5. **Report.** State what was decided, what stayed open, the file changed, and the next eligible `[!]` task.

## Auto stop rules

Auto mode stops the task, leaves its entry `[!]`, and reports the question instead of accepting the recommendation when the recommendation:
- drops, moves, or defers a task, or changes a task's release,
- creates or supersedes an ADR,
- changes **Purpose & Motivation**,
- adds a criterion or behaviour that is not in the task's own **Problem** or **Value** (scope growth),
- contradicts a `[x]` or `[ ]` task's file,
- has no clear recommendation.

A stopped task keeps whatever was settled before the stop in its file's **Notes**, marked as open, so the next session starts from there.

## Concurrency

Runs only with `auto`.

1. **Pick the batch.** Take the first N eligible `[!]` tasks in index order. Never put a task and its own dependency in the same batch.
2. **Set up.** Create an integration branch `grill/<yyyymmdd-HHMMSS>` in the parent's worktree, from current local `main`.
3. **Dispatch.** One sub-agent per task, each in its own worktree with `isolation: "worktree"`. Each sub-agent:
   - runs the Per session steps for its task only,
   - edits only its task file and, if needed, the glossary or an ADR file,
   - does not edit the release index (`index.md`),
   - commits on its own branch and returns: branch name, `cleared` or `stopped`, the accepted decisions list, and any stop reason.
4. **Integrate.** The parent merges each returned branch into the integration branch in index order. On a conflict in a glossary or ADR file, stop the batch and report it. Then the parent updates the release index (`index.md`):
   - `cleared` tasks become `[ ]`, linked to their file,
   - `stopped` tasks stay `[!]`.
5. **Next batch.** Repeat until no eligible `[!]` task remains or a batch fails.
6. **Merge.** With `merge` on, and only if every batch ran without a failed integration:
   - Check out local `main` in the primary checkout. If it is not clean, or not on `main`, stop and report without merging.
   - Fast-forward local `main` to the integration branch with `git merge --ff-only grill/<timestamp>`. No merge commits. If `main` has moved since the integration branch was cut, the fast-forward fails: stop and report, do not rebase or merge.
   - Do not tag, do not push, do not delete the branch.
   - A failed `--ff-only` leaves `main` untouched. Report it; nothing is changed.
7. **Report.** One table: task, outcome, accepted decisions count, stop reason, branch. Then the integration branch name, and whether it was merged into local `main`. State that nothing was pushed and give the push command for the user to run after review.

## Git

- Interactive sessions commit only if a file changed, on the session's branch or worktree per the project's git rules. Message 70 characters or fewer, no conventional-commit prefix, decisions in the body.
- Auto sessions list every accepted decision in the commit body so the user can review them.
- Merges go into local `main` only when `merge` is on (default). No tags.
- Never push, force-push, or delete remote branches. Pushing is always manual.

## Guardrails

- Never execute the task in this session. Clearing `[!]` is planning only.
- Never edit **Purpose & Motivation** unless the user asks.
- Never add scope the user did not agree to. Ideas go into **Notes** until settled.
- If the task is blocked by a `[!]` dependency, grill the dependency first and say so.
- Auto mode is the default with no args. Switch to interactive only on the user's explicit `interactive` argument. Never switch it on or off from context.
