# Telegram (with Whisper)

Telegram bridge for Claude Code with built-in OpenAI Whisper voice transcription.

Voice messages arrive in Claude as `🎤 <transcribed text>` instead of opaque audio attachments. Falls back gracefully if `OPENAI_API_KEY` is missing or transcription fails.

## Installation

```
/plugin marketplace add dastanko/claude-plugins
/plugin install telegram@dastanko-plugins
```

Then launch Claude Code with:

```bash
claude --channels plugin:telegram@dastanko-plugins
```

## Configuration

Token files live in `~/.claude/channels/telegram/.env`:

```
TELEGRAM_BOT_TOKEN=123456789:AAH...
OPENAI_API_KEY=sk-proj-...
```

Without `OPENAI_API_KEY`, voice messages still arrive but are not transcribed.

## Pairing

DM the bot, then in Claude Code:

```
/telegram:access pair <code>
/telegram:access policy allowlist
```

See [ACCESS.md](./ACCESS.md) for full access-control reference.

## Origin

Forked from `anthropics/claude-plugins-public` (Apache-2.0). See `NOTICE` for the list of changes. Hard fork — not tracked against upstream.
