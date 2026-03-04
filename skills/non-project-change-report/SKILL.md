---
name: non-project-change-report
description: "Produce a detailed, auditable completion report for non-project or cross-system tasks. Use when work touches files outside the current repository (for example ~/.openclaw, /etc, WSL home, Windows profile, services, or global tools) and the user needs exact change traceability: absolute file paths, what changed, and why each step was taken."
---

# Non-Project Change Report

## Overview

Provide a strict reporting workflow for medium or complex tasks outside the active project tree.
Always end with a clear change report that explains file-level edits and rationale.

## Workflow

### 1) Determine scope

Classify the request before execution:
- If changes are only inside the current repository, use normal reporting.
- If any change is outside the repository, use this skill's detailed reporting format.

### 2) Track every operational step

For each meaningful step, capture:
- Target: absolute file path, service, or command target.
- Action: create/update/delete/restart/install.
- Reason: why this step is necessary for the user goal.
- Safety: backup path or rollback method when applicable.

### 3) Verify outcome

Include at least one concrete verification per key change:
- Config verification (selected fields/state).
- Runtime verification (service/process/status command).
- Behavioral verification (expected command output or observable behavior).

### 4) Redact secrets

Never echo raw secrets (API keys, tokens, passwords). Report presence/state only.

### 5) Present final report

Use the structure in `references/report-template.md`.
If nothing was modified, explicitly report "No changes made".

## Output Requirements

Must include:
- A short scope line: in-project vs non-project.
- Full absolute paths for every modified file.
- Per-file explanation: what changed and why.
- Command-level summary for key operational commands.
- Validation evidence and current final state.
- Backup/rollback locations if backups were created.
