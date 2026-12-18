---
name: discord-notify
description: Send the user Discord notifications with the `dnotify` CLI. Use when the user asks to be notified, pinged or kept updated on Discord.
---

The user has a private Discord server for messages from their agents. Post to it with `dnotify` (on PATH):

```
dnotify "tests green, PR opened: <url>"          # channel = current repo/dir name
dnotify -p "blocked: need the staging DB password"   # -p pings their phone
dnotify -c research-evals -f report.md "report ready"  # any channel name; created if missing
some-cmd | dnotify -c builds                      # message from stdin
```

It prints `sent #channel` on success. `dnotify --list` shows existing channels.

## When to post

Only once the user has asked for Discord notifications, and until they say stop. Then, unless they gave other rules:

- **Finished** the task, or a milestone they'd want to know about: post without `-p`.
- **Blocked** or need a decision from them: post with `-p`, and say exactly what you need.
- Don't post routine progress, and don't post the same thing twice.

## How to write them

They read these on a phone, away from the session. Lead with the outcome, one to three lines, and include the link, path or number that matters. Discord markdown works. Put long output in a file and attach it with `-f` rather than pasting it.

## Channels

One channel per project is the default, and usually right. Make another with `-c` when a project has a separate stream worth muting on its own (e.g. `myapp-ci`). Reuse a channel name once chosen.

If `dnotify` says it is not set up, tell the user to run `dnotify --setup` in a terminal; don't retry.
