---
name: multi-model-orchestra
description: Orchestrate work across multiple AI models or agent sessions from the centre. Use when a task is split between models (e.g. one plans, one builds, one reviews), when dispatching background agent jobs, when handing work to a desktop agent you cannot message directly, or when several agent lanes run in parallel and quota, logs, and acceptance need watching.
---

# Multi-model orchestra: coordinate delegated agent work from the centre

One coordinator splits the work, dispatches it, relays outputs between models, and accepts the result. The human decides scope, budget, and red lines — they never relay prompts between models by hand.

This skill is the framework: roles, handoff protocol, watching principles, and acceptance rules. Channel-specific dispatch recipes and automation are deliberately out of scope; adapt the framework to your own tools.

## Split first: plan / build / independent review

- Split every non-trivial task into three stages before dispatching anything: a plan stage, a build stage, and an independent review stage.
- Give the stages to different models or sessions where possible (for example: a strong reasoning model plans and adjudicates, a coding model builds, a third lane reviews). The reviewer must not be the builder.
- Keep scarce channels in their assigned role (for example, final review only) and route bulk construction and research to lanes with more quota headroom.
- Write the acceptance test into the task brief before dispatch, phrased as the lived outcome in the user's terms ("cold start reaches the main screen with no extra steps"), not as a feature list.

## Hand off through files, not through the human

- Use one folder per task, with one task file (`task.md`) that states: purpose exactly as the user set it, scope and non-goals, inputs, expected outputs, the acceptance test, and the stop point where the agent waits for a decision.
- Each dispatched lane writes its output to a named file in the same folder (for example `plan-out.md`, `build-out.md`, `review-out.md`). Relay steps get their own file carrying only the prior output plus the next instruction as one complete step.
- When one long job runs in a live desktop session you cannot message directly, use a two-file bridge instead: a report file the agent overwrites after each stage, and an instruction file you overwrite with the next instruction.
  - Every report starts with a timestamp line and a status line — `executing` or `awaiting confirmation` — followed by completed items, key data, and items awaiting approval.
  - The agent re-reads the instruction file on every new message, even one that only says "continue", and notes the executed instruction's timestamp at the top of its next report.
- Verify each file transfer by reading it back — timestamp and status line intact — before you act on it.
- Never write a key, token, password, or any credential into a task, report, relay, or instruction file.
- If an external agent is reachable only through the user's own paste, hand over one merged, copyable prompt — never a chain of fragments, and never ask the user to relay long reports between models you can reach yourself.

## Run independent lanes in parallel

- Start an independent project in a new session/lane in the same turn instead of queueing it behind an unrelated job, when the channel supports concurrent sessions.
- Queue only for a named collision: the same files, the same account or session, a dependency on earlier output, or a quota pool the user has capped for another use. Name the collision when you report the wait.
- Before dispatch, check each channel's remaining quota and reset time — not just the main subscription — and do not dispatch to a channel whose limit is already exhausted.
- Verify an unproven channel with a small probe task first, and send the full task only after the probe's output lands where expected.
- Set an expectation for when the first output should appear, based on how that channel normally behaves, and record it with the task.

## Keep the brief inside the scope the user set

- Write the purpose exactly as the user set it, and brief the lived problem in the user's terms. Do not add framing, constraints, or audiences the user did not ask for.
- A dispatched model raises a limit only when the work is technically impossible, and then with a workaround — not by relabelling the user's problem as unimportant.
- Label anything that has not run on the real target as unverified, however finished it looks.

## Watch the log and the output, not only the process

- Check the log tail and output files periodically while a job runs; choose the interval by job length and stage count. Stay silent while progress is real.
- Treat a quota limit, an auth failure, or a refusal of local execution in the log as a stopped job, even when the process is still alive.
- Never report a job as running from process liveness alone: check that an output artifact has landed or grown, or that a report timestamp has advanced.
- When no output appears well past the expected first-output time, stop waiting on that lane: switch lanes or reschedule after the quota reset.
- Before declaring a graphical or desktop lane down, verify the actual window/session state — one screenshot or one exit code does not prove absence.
- Tell the user only when a stage is approved, a stage is paused, or a decision only they can make is waiting. Report the state, the single blocker, and what happens next.

## Relay outputs and bound pre-authorisation

- Read each model output in full before relaying it, and check its key numbers against the agreed baseline.
- Check output files, timestamps, and counts before reporting progress; a stage report is never proof that files exist.
- Write any pre-authorisation as a chain of named stages with conditions for moving on and conditions for stopping, kept where both sides can see it.
- Let routine progress inside the agreed scope continue without the user. Stop at once on a new requirement, a visual confirmation, a design change, a budget overrun, a baseline regression, or anything only the user can decide — and mark the status `awaiting confirmation`.
- Treat a new requirement as outside pre-authorisation even when an old chain would otherwise allow the next stage.

## Verify a prepared prompt before handing it over

- Treat a prompt the user will paste into an external agent as a dispatch, with the same quota and scope checks as one you send yourself.
- Re-read the standing instruction and current queue before claiming a prompt covers or replaces an earlier instruction; never claim coverage from memory.
- Name allowed and forbidden execution routes in plain words inside the prompt; a casual phrase like "new thread" can route work to a different quota pool than intended.
- Require the external agent to report its execution path and the quota it will draw on before starting, and to stop and ask rather than switch routes on its own.
- If you find an omission, correct it in the same turn and hand over the merged replacement as one copyable block.

## Accept by the core outcome, not the feature list

- Distinguish three states for every promised feature: built, reachable by the intended user, and verified on the target surface. Report the lowest true state; only the last one counts as delivered.
- Treat report-only rules, default-off switches, locked or information-only sections, and unintegrated drafts as not delivered; name the blocker and the exact step that unlocks it.
- Walk the main path as the intended user on every surface they will open, and check the entry point exists where they will look for it.
- Scan delivered data and content for placeholder or incomplete items and contradictions between the report and the data; report those counts with the result.
- Carry every defect the user found in an earlier test into the acceptance checklist and retest those defects by name before handing over a new build.
- Accept a build only when test output shows how many tests actually ran and how many passed and failed; never accept a claimed test total on its own.
- Label a build whose core outcome you could not verify on the target as a skeleton or test build, give the user one test with the observable result that counts as pass, and never present skeleton progress as the effect they asked for.
- Report only the result, what changed, and the next decision; keep long reports in the task folder instead of pasting them to the user.

## Variations

- Split a long task into smaller stages when a model loses context across stages, so each stage ends with a saved output file.
- Replace a file bridge with a direct session command only after verifying the command reaches the same live session, not a fresh one.
