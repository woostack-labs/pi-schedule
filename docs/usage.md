# Using schedules

## Schedules

Each job uses one of two schedule types:

| Field  | Job type                                                                                                               | Example                                                              |
| ------ | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `cron` | Recurring. Fires on every match of a standard 5-field cron expression: minute, hour, day of month, month, day of week. | `*/10 * * * *` (every 10 minutes), `0 9 * * 1-5` (09:00 on weekdays) |
| `in`   | One-shot. Fires once after a delay of `s`, `m`, `h`, or `d`, then removes itself.                                      | `90s`, `45m`, `2h`                                                   |

Things to know about cron jobs:

- **They follow the clock, not the creation time.** `*/10` fires at :00, :10, :20, and so on, so
  the first fire can come less than ten minutes after you create the job. Deliveries and other
  activity never shift the schedule.
- **Timezones:** expressions use the machine's local timezone unless you set `tz` to an IANA name
  such as `America/New_York`.
- **Syntax:** croner evaluates the expressions and also accepts its extensions `L`, `W`, and `#`.
  Expressions with second or year fields (6 or 7 fields) are rejected.

## Tool: `schedule`

Pi calls this tool when you ask for a schedule in plain words. For "every 10 minutes, check on the
running subagents and report anything stalled", it sends:

```json
{
  "action": "create",
  "cron": "*/10 * * * *",
  "name": "checkpoint",
  "prompt": "Check on the running subagents and report anything stalled."
}
```

The reply gives the next two fire times, to confirm the schedule is what was meant:

```text
Scheduled job a3f1 (checkpoint): cron "*/10 * * * *". Next: 11/20/2026, 3:40:00 PM, 11/20/2026, 3:50:00 PM.
```

| Action   | Parameters                                                                                      | Result                                                               |
| -------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `create` | `prompt` (required); exactly one of `cron` or `in`; optional `name`; cron only: `tz`, `maxRuns` | The job id, the schedule, and the next fire times                    |
| `list`   | none                                                                                            | Each job's id, name, schedule, run count, next fire time, and prompt |
| `cancel` | `id`, or `all: true`                                                                            | Which jobs were cancelled                                            |

`maxRuns` stops a cron job after that many fires. Without it, a cron job runs until it is
cancelled. Invalid input, such as a bad expression, an unknown timezone, an expression that never
matches again, or a delay that is too short, returns a tool error, and no job is created.

## Command: `/schedule`

```text
/schedule                                    List jobs
/schedule list                               List jobs
/schedule cron "<expr>" [tz=<IANA>] [name=<name>] [maxRuns=<n>] <prompt>
/schedule in <duration> [name=<name>] <prompt>
/schedule cancel <id|all>
```

Quote the cron expression, because it contains spaces:

```text
/schedule cron "0 9 * * 1-5" tz=America/New_York name=standup Summarize yesterday's commits
```

## How jobs behave

- **Delivery:** a fire adds a visible message to the conversation. Slash commands, skills and
  prompt templates in the prompt [do not run](../SECURITY.md#trust-boundaries).
- **Cancelling:** each cron message tells the model how to cancel its job once it is no longer
  needed, as in the session below.
- **No pile-up:** if an earlier fire of a job hasn't reached the conversation yet, for example
  because it is waiting behind a long tool call, later matches are skipped and don't count as runs.
- **Reload and resume:** jobs are restored when the same session is reopened, through `/reload`,
  `/resume`, or `pi -c`. A cron job continues at its next match after now, and missed matches are
  not caught up. A one-shot job whose time passed while the session was closed is dropped, and Pi
  shows a notice.
- **Forks:** forks and clones start with no jobs, so two sessions never run the same check-in.
- **Exit:** quitting Pi stops all jobs. Pending timers never keep `pi -p` or an RPC process alive.
- **Subagents:** subagent sessions that run without extensions can't schedule jobs.

![A Pi session in which pi-schedule fires run 1 and run 2 of job 9124. After run 1, Pi reads deploy-status.txt and reports that staging is still deploying. After run 2, it reports "Staging finished" with the deployed version and calls the schedule tool to cancel job 9124.](images/schedule-fired.png)

## Limits

- A session can have at most 10 jobs.
- Cron jobs fire at most once a minute, and one-shot delays must be at least 1 minute.
