---
name: auth-gated-scheduled-watches
description: Run scheduled watches whose final action needs a login or another step only the user can take. Use when a timer/cron job waits for a trigger (an email, an approval, a release) and then must act inside an authenticated account, or when a scheduled job keeps failing on login, verification, or rate limits.
---

# Run an authentication-gated scheduled watch

## Separate the trigger check from the gated action

- Check the trigger with a read-only connector or a public page whenever one can answer the question.
- Do not open a browser login to check whether a trigger arrived when a connector read can answer the same question.
- Keep the gated action out of the scheduled job; reserve it for a single user-present attempt after the trigger arrives.
- Define the trigger in the job definition so a later run can tell a new trigger from an old one.

## Pause instead of retrying a user action

- Pause the scheduled job at the first run that needs an action only the user can take.
- Tell the user once what action is needed and what will happen after that action.
- Do not schedule another login attempt while the job is paused for a user action.
- Wait for the user to confirm the action is done before running the gated action once.

## Keep retries bounded

- Do not prompt the user at night unless they agreed to it at setup.
- Stop retrying after repeated authentication failures; a login wall does not fall to repetition.
- Stop at the first rate-limit message and wait out a full cooling period before any new attempt.
- Report a paused job as paused and name the exact failure that paused it, instead of reporting another attempt.

## Hand back one daytime attempt

- Run the gated action once, promptly, after the user confirms the needed action.
- Stop the watch when its trigger is consumed, so the timer does not keep checking a completed task.
- Record the trigger, the pause, and the single attempt so a later run does not repeat them.
- Remove or replace the job when the trigger expires or the user ends the watch.

## Variations

- Use a longer daytime interval for a low-urgency trigger so a timer rarely wakes the user.
- Ask the user at setup whether the watch may prompt them at night, and record a "no" as a hard stop.
- Replace a timer watch with a single user-present check when the trigger is rare and the login is gated.
