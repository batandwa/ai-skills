---
name: delegated-work-review
description: Review code produced by another AI tool using the pull request description or referenced task details as source of truth, adhere to AGENTS.md and project/architecture docs, detect the originating AI tool from git commits, and pass targeted rework feedback directly back to that tool. Use when reviewing delegated AI work, checking a PR or task completed by another coding agent, or sending review findings back to the tool that authored the commits.
---
# delegated-work-review

Review delegated AI output against PR description or referenced task details and project documentation (`AGENTS.md`, architecture docs), identify the originating tool from git commits, and pass actionable rework feedback directly back to that tool.

## When to Use

  - User asks to review code or a PR produced by another AI tool.
  - User wants review feedback passed back to the AI tool that authored the commits.
  - User references a pull request or task file (for example in `docs/tasks/`) for verification.

## Steps

### 1. Gather Source of Truth and Project Docs

  - Read the pull request description and any referenced task file or issue details.
  - Extract explicit requirements, acceptance criteria, constraints, and out-of-scope notes.
  - Read `AGENTS.md` and any relevant architecture or project documentation contained in the repository.
  - If neither PR description nor referenced task details are present, pause and ask for them before reviewing.

### 2. Inspect Changes and Detect Originating Tool

  - Inspect commits and diff for the branch or PR.
  - Identify the originating AI tool from commit metadata: check `Co-Authored-By` trailers, author/committer name or email, commit message footers/prefixes, or tool-specific markers.
  - Record the detected tool name and commit range.
  - If commits do not identify a tool, or show mixed tools, flag the ambiguity and ask the user to confirm the target tool before routing feedback.

### 3. Review Against Source of Truth and Docs

  - Compare the diff directly against extracted requirements, acceptance criteria, `AGENTS.md`, and project/architecture docs.
  - Flag only concrete issues:
      - Missing or partial requirements
      - Bugs, logic errors, or unhandled edge cases
      - Violations of `AGENTS.md`, architecture docs, or documented repo conventions
      - Constraint violations or unintended changes outside task scope
      - Missing/broken tests or verification gaps
  - Skip stylistic nitpicks unless they violate documented repo conventions or task rules.

### 4. Pass Feedback Back to Originating Tool

  - **Pass:** No blocking issues found. State pass status, summarize verified criteria, and note any minor non-blocking follow-ups.
  - **Rework Needed:** Pass structured rework feedback directly back to the detected tool:
      - If the tool is directly invocable in the current environment (e.g. CLI, subagent, or MCP/tool integration), invoke it with the rework payload below.
      - If manual relay is required, output a single self-contained handoff block explicitly addressed to the detected tool for direct copy-paste (or write a repo-local review file when requested).
      - Include in the rework payload:
          - **Target tool:** exact tool detected from commits
          - **Context:** PR or task reference, branch/commit range, and round number (`Round X of 3`)
          - **Findings:** numbered list of issues with file path, line/symbol reference, what is wrong, and required fix
          - **Verification:** exact commands or checks the tool must run after fixing
          - **Constraints:** remind the tool to adhere to `AGENTS.md` and project docs, and not to alter unrelated code outside listed findings

### 5. Re-review and Escalation

  - On follow-up rounds, review only new commits against previous findings and remaining task criteria.
  - Cap the rework loop at a **maximum of 3 review rounds**.
  - If issues persist after Round 3, stop passing feedback back, halt the loop, and ask the user how to proceed with a summary of remaining blockers.

## Gotchas

  - Never stop at listing review findings. On rework, actively pass the feedback back to the detected tool (or emit a self-contained handoff addressed to it if direct invocation is unavailable).
  - Do not assume a generic tool-agnostic handoff format when commits identify a specific tool. Always name and route feedback to the detected tool.
  - Do not silently pick one tool when commits contain conflicting or missing tool signatures. Ask the user to confirm.
  - Keep rework instructions surgical. Reference exact files, lines, and expected behavior so the receiving tool fixes issues without drifting out of scope.
  - Never invent verification results. Report only checks actually run or clearly mark checks for the worker tool to execute.