# Non-Project Detailed Change Report Template

Use this template in final responses when the task modifies files or services outside the active project repository.

## 1) Scope

- Task type: `in-project` or `non-project`
- Environment(s): `Windows`, `WSL`, `Linux host`, `cloud`, etc.
- Why detailed reporting was used: one sentence

## 2) Changes by File

For each modified file:

1. File: absolute path
2. Action: created / updated / deleted
3. What changed: concise but concrete
4. Why changed: tie directly to user requirement
5. Safety: backup created? rollback method?

## 3) Operational Commands

For important commands only:

1. Command purpose
2. Command (or sanitized form if sensitive)
3. Key result (success/failure + essential output summary)

## 4) Validation

List concrete checks that prove the target state:

1. Config state check
2. Runtime/service status check
3. Functional check (if applicable)

## 5) Final State

- Active provider/model/service state
- Anything intentionally removed or deprecated
- Remaining known risks or follow-up items

## 6) Rollback

- Backup files and absolute paths
- Exact rollback action for each critical change
