---
name: git-push-secret-scan
description: Gate every git push with a secret scan. Use before pushing any repository, before enabling automated sync/commit/push jobs, and immediately after a suspected credential is found in tracked files or history.
---

# Gate a git push with a secret scan

## Scan before any push

- Run a secret scan over the tracked files and the commit history before you push, and scan again after any new file enters the repository.
- Count suspected key-shaped strings by form and by file; record only the count and the file path for each hit.
- Never copy a suspected secret value into a report, a log, a chat message, or a skill file.
- Treat a scan that reports only a form and a count as evidence; treat a claim that a string is valid as unproven until the owner checks it at the issuing console.
- Stop the push when the scan finds any suspected complete key-shaped string. Do not push on a promise to clean the file later.

## Contain a hit before pushing again

- Move the hit file out of the push set and replace the value with a placeholder that names the issuing console for rotation.
- Scan the full history for the same form: a value removed in the latest commit can still sit in an earlier commit.
- Ask the owner to rotate each exposed value at its issuing console, and record the rotation as pending until the owner confirms it.
- Push only after a fresh scan of the cleaned set returns zero suspected complete key-shaped strings.
- Verify the push by checking the remote head and the local head match, and record the head value and the scan count together.
- When a value is already pushed, rotate it at the issuing console first and clean the repository second, so the live value dies before the history is rewritten.

## Keep automated sync from bypassing the gate

- Turn an automated sync route to log-only mode (count and log, no commit, no push) until its scan gate is ready, and verify the change took effect before the next scheduled run.
- Treat every scheduled push route as a separate route; gate or disable each one on its own instead of assuming one fix covers all routes.
- Re-enable an automated route only after its scan gate demonstrably blocks a test case.

## Variations

- Run the scan in a pre-push hook so a manual push and an automated push meet the same gate.
- Keep a human review step between a local commit and a push for repositories that hold sensitive material.
