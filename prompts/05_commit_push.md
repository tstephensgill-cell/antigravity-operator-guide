# Prompt: COMMIT / PUSH Separation

**Purpose**: Used to finalize tested work. Commit and Push must ALWAYS be handled in two separate, atomic human-authorized stages. When Anti embeds a bounded `COMMIT` or `PUSH` Red-Gate menu directly in a verified completion report, the human may approve it directly without a redundant `PLAN` turn.

## 1. Commit Phase
```text
COMMIT/VERIFY ONLY:

Stage exactly these files:
<list explicit files>

Verify with `git diff --cached --name-only`.

Commit with: `git commit -m "<message>"`

Limits:
- NO PUSH.
- NO broad git add.
- Stop after TASK RESULT (with optional embedded PUSH Red-Gate menu).
```

## 2. Push Phase (Requires Human Approval)
```text
PUSH/VERIFY ONLY:

Run: `git push origin <branch>`

Limits:
- NO force push.
- NO further edits.
- NO extra commits.
- Stop after TASK RESULT.
- Ensure required mechanical/runtime verification has passed for the target project before push.
- Verify the Execution Surface Lock remained intact before finalizing commit or push readiness.
- Do not push if verification is only syntax/static proof when runtime verification is required by the active Work Package.
- Do not push if unapproved files changed.
- Do not push if the TASK RESULT relies on claims without raw proof.
```
