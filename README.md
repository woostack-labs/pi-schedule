# @howarewoo/pi-schedule

[![npm version](https://img.shields.io/npm/v/@howarewoo/pi-schedule)](https://www.npmjs.com/package/@howarewoo/pi-schedule)
[![npm downloads](https://img.shields.io/npm/dm/@howarewoo/pi-schedule)](https://www.npmjs.com/package/@howarewoo/pi-schedule)

A [Pi coding agent](https://pi.dev) extension for cron jobs inside a session. You or Pi schedule a prompt, and it comes back into the same conversation when it fires.

![A Pi session where the user asks for deploy-status.txt to be checked every minute, with a report when staging finishes. Pi calls the schedule tool with cron "* * * * *", the tool replies with job 9124 and its next two fire times, and the footer shows "1 job, next 06:31 PM".](docs/images/schedule-created.png)

_Pi schedules itself to check a deploy status file every minute. The footer shows the job and its next fire time._

It is built for check-ins during long runs, such as waking Pi every ten minutes to see whether a subagent has stalled.

- Jobs repeat on a cron expression or fire once after a delay such as `45m`.
- A fire starts a new turn when the session is idle. When Pi is busy, the prompt arrives after the current tool calls finish.
- There is no daemon or OS crontab, and nothing is written outside the session. The only runtime dependency is [croner](https://github.com/hexagon/croner).

Jobs fire only while the Pi session that created them is running. If a job has to run while Pi is closed, use your operating system's scheduler instead.

Every fire starts a model turn and costs tokens, and the model can create jobs without asking you. [Limits](docs/usage.md#limits) keep this bounded.

## Install

```sh
pi install npm:@howarewoo/pi-schedule
```

Restart Pi, then run `/schedule`. If it replies `No scheduled jobs.`, the extension is loaded.

It needs Node 22.19 or newer and is tested with Pi 1.6.0. It does not check the Pi version, and other versions are not verified.

To install from Git instead, use `git:github.com/woostack-labs/pi-schedule`. Without a tag, that follows the default branch, including unreleased commits. Register only one source, or Pi loads the extension twice: `pi remove` the old one before you switch.

## Quick start

Start Pi in any project directory, with a model selected, and ask:

> Every minute, check whether this directory has a file named done.txt and tell me what you find. Stop after two runs.

Pi creates the job, and the footer shows `⏱ 1 job · next` with the next fire time. At the start of the next minute, this message appears in the conversation:

```text
[pi-schedule] check done.txt (job 53f2, cron "* * * * *", run 1/2)
Check whether this directory has a file named done.txt and report what you find.
This job keeps running. Only once it is no longer needed, cancel it with schedule {action: "cancel", id: "53f2"}.
```

Pi reports that the file is missing. In another terminal, run `touch done.txt` in the same directory before the next minute starts, and run 2 finds it. After two runs the job removes itself and the footer status disappears.

Run `/schedule` at any point to list jobs, or `/schedule cancel all` to stop them. [Using schedules](docs/usage.md) covers cron syntax, timezones, the tool, the command, and what happens on reload, fork and exit.

## Update or roll back

```sh
pi update npm:@howarewoo/pi-schedule              # update this extension
pi update --extensions                            # update all extensions
pi install npm:@howarewoo/pi-schedule@<version>   # pin or roll back to a version
```

Restart Pi afterwards. Plain `pi update` updates only Pi itself, and the extension never updates itself. For a Git install, use the Git source in the same commands, with a release tag such as `@v0.1.0` to pin.

A pinned version stays put until you install another one. Before 1.0, a minor release can change behavior, so read the [changelog](CHANGELOG.md) first; Pi also shows new entries on the first launch after an update. Rolling back does not undo changes a newer version made to saved jobs.

## More

- [Security policy](SECURITY.md): reporting a vulnerability, what scheduled prompts can do, and where they are stored
- [Contributing](https://github.com/woostack-labs/pi-schedule/blob/main/AGENTS.md)
- [MIT license](LICENSE)
