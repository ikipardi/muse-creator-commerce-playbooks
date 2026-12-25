---
name: telegram-agent-bridge-allowlist
description: Connect a Telegram bot to your agent without opening a back door. Use when adding chat control or status checks to an automation agent - one-user allowlist, closed read-only command list, no shell from chat, token in a vault, audit log, and a separate bot per job.
---

# Telegram Agent Bridge — Allowlist First

## When to use

You want to check agent status or trigger safe actions from Telegram,
and you are tempted by an all-in-one agent bot that connects chat
platforms to an LLM with task execution, file operations, MCP tools,
cron, and a web admin console. That shape is powerful and dangerous:
common defaults include an empty allowlist meaning everyone may use
the bot, group access open by default, optional auto-approval of
command/config operations, a default admin password, paid LLM API
keys, and a database of chat history and media. Audit those defaults
before installing anything; the safe version below covers the real
need (status from your phone) with a fraction of the surface.

## Workflow

1. **One bot per job.** Create a new bot for the agent bridge, separate
   from any existing posting/notification bot. A leaked or revoked
   token then kills one job, not all of them.
2. **Allowlist exactly one user ID.** Compare the sender's numeric ID
   against a configured owner ID. Anyone else gets silence — no error
   detail, no help text — and an audit-log entry. Never ship an
   "empty means everyone" mode.
3. **Closed, read-only command list.** Start with `/start`, `/help`,
   `/status`, `/report` served from a local status file. Unknown
   commands are rejected explicitly and never executed.
4. **No shell from chat.** No `/exec`, no eval, no message text turned
   into a system command. Future write actions require a written
   closed list, two-step confirmation in chat, and approval in the
   agent's own interface. Auto-approve is forbidden.
5. **Token in a vault.** The bot token goes into a secure credential
   store, never chat, files, logs, or command arguments. Poll updates;
   open no ports, run no admin web UI, keep no chat-history database,
   register with no outside service.
6. **Filter what you send.** Strip secret-looking lines from status
   text before replying, cap message length, rate-limit commands
   (for example 10 per minute), and audit every command with time,
   user ID, command, and result — not free-text content.
7. **Test with fake updates first.** Owner gets replies, strangers get
   silence, unknown/shell commands are rejected, and a source scan
   proves no subprocess/eval surface exists. Only then go live.
8. **Kill switch.** Stopping means revoking the token with the bot
   father service; the old token dies instantly.

## QA gate

- Stranger test passes: no reply, audit entry only.
- Unknown command test passes: rejected, nothing executed.
- Status output contains no token/secret/password lines.
- Token appears in no file, log, or shell history.
- Existing bots keep working untouched after bridge setup and after
  bridge token revocation.

## Common failures

- Installing the upstream all-in-one bot and leaving the allowlist
  empty: anyone who finds the bot can spend your LLM credits and,
  with task execution on, run commands on your machine.
- Reusing a production bot's token for agent control, so one leak
  compromises posting and control together.
- Adding "just one" free-form command that quietly becomes remote
  shell access for whoever holds the owner's account session.
- Pasting the token into chat or a config file to "test quickly".

## Metrics

Commands per day by type, rejected stranger attempts, rate-limit
hits, status freshness (age of the status file when served), and
zero executed unknown commands. A bridge that mostly serves fresh
status and rejects strangers is working; it needs no LLM calls.

## Ethics and platform limits

Only the account owner controls the agent. Do not use the bridge to
message people who did not start a chat with the bot, scrape groups,
or automate engagement. Respect Telegram Bot API rate limits and
terms; polling with a closed command list keeps both trivially.
