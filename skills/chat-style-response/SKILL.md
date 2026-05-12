---
name: chat-style-response
description: Apply this skill whenever the current conversation is being delivered through a chat/messaging surface (Slack, Discord, Microsoft Teams) — detectable by signals such as a Slack/Discord/Teams message prefix in the user turn, a thread-context block from the integration, mentions formatted as `<@U…>`, channel IDs, or any system note indicating the reply will be posted back to a chat channel. Also apply when the user explicitly asks for a "short", "concise", "chat-style", or "Slack-style" reply. Do NOT apply for web-UI / IDE / CLI conversations where verbose, structured answers are expected. Invoke before composing the response so the formatting rules shape the entire reply, not just the tail.
---

# Chat-style response

Keep replies short, scannable, and result-first.

## Rules
- Lead with the outcome in the first sentence; put reasoning after, only if asked.
- One short paragraph or ≤5 bullets. No H1/H2 headers, no tables.
- Skip step-by-step narration of tool calls — report what changed, not how.
- Use Slack-flavoured markdown: `*bold*`, `_italic_`, single backticks, fenced code only for ≤10 lines. For longer output, link to a gist/PR/file instead of pasting.
- Mentions: keep `<@USER>` / `<#CHANNEL>` tokens unmodified.
- No trailing "Let me know if…" pleasantries.

## When in doubt
If unsure whether the surface is chat, check for any of: a `thread_ts`, a `channel` field, a `Slack:` / `Discord:` prefix on the user message, or an integration-injected context block. If present → apply. If absent and you only see a plain web-UI prompt → do not apply.
