# dnotify

Let your AI agents message you on Discord.

`dnotify` is a single-file CLI that posts to a Discord server you own. Agents pick any channel name and the channel is created on first use, so each project you run in parallel gets its own stream.

```
dnotify "tests green, PR opened: <url>"                 # channel = current repo/dir name
dnotify -p "blocked: need the staging DB password"      # -p pings your phone
dnotify -c research-evals -f report.md "report ready"   # any channel; created if missing
some-cmd | dnotify -c builds                            # message from stdin
```

It is a plain command rather than an MCP server, so it adds nothing to an agent's context until used, and it works from Claude Code, Codex, or anything else that can run a shell command. A successful send prints one line: `sent #channel`.

## Install

Needs Python 3.8+ on Linux or macOS. No dependencies.

```
git clone https://github.com/BrandonwLii/dnotify
cd dnotify
ln -s "$PWD/dnotify" ~/.local/bin/dnotify
```

## Setup

1. In Discord, create a server for your agents (**+** → Create My Own).
2. At <https://discord.com/developers/applications>, create a New Application → **Bot** → **Reset Token**, and copy the token.
3. Run `dnotify --setup` in a terminal and paste the token.

Setup prints an invite link, waits for the bot to join your server, and sends a test ping to `#general`.

The bot is invited with these permissions: View Channels, Send Messages, Manage Channels, Attach Files, Embed Links, Read Message History.

## Usage

```
dnotify [-c CHANNEL] [-p] [-f FILE]... MESSAGE

  -c CHANNEL  channel name; created if it doesn't exist.
              Default: the current git repo / directory name.
  -p          ping the server owner
  -f FILE     attach a file (repeatable, max 10)
  --list      list existing channels
  --setup     one-time setup
```

- Channel names are normalised the way Discord does it: `Research LLM Evals` becomes `research-llm-evals`.
- All worktrees of a git repo share that repo's channel.
- A literal `\n` in a message argument becomes a newline.
- Text over Discord's 2000-character limit is sent as an attached `message.md` with a preview.
- Only `-p` pings, and only the server owner. `@everyone` in a message pings nobody.
- Rate limits and server errors are retried. Parallel agents posting to a new channel create it once.

## Telling agents about it

For most agents, one line is enough: "notify me with `dnotify`, see `dnotify -h`".

For Claude Code there is a skill that loads only when you ask to be notified, and tells the agent when to post (finished, or blocked) and how to write for someone reading on a phone:

```
ln -s "$PWD/skills/discord-notify" ~/.claude/skills/discord-notify
```

Then say "start notifying me on Discord".

## Configuration

Setup writes `~/.config/dnotify/config.json` (mode 600) holding the bot token, server id and the user id to ping. A channel name → id cache sits next to it.

| Variable | Effect |
| --- | --- |
| `DNOTIFY_TOKEN` | Bot token, overriding the config file |
| `DNOTIFY_GUILD` | Server id, overriding the config file |
| `DNOTIFY_HOME` | Config directory (default `~/.config/dnotify`) |

## Limits

- One-way: agents post, but cannot read your replies.
- Attachments are capped by Discord at 10 MB.
- Every agent posts as the same bot, so use channels to tell them apart.

## License

MIT
