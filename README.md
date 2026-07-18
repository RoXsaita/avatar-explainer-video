# avatar-explainer-video

A Claude skill that turns a document (PDF, article, notes, topic) into a short cinematic explainer video with an AI presenter — optionally **you**, from a single photo — narrated in Egyptian Arabic or any language, generated entirely through the **Higgsfield MCP**.

Built from a real production session: avatar identity locking, multi-shot scene prompts, dialect-safe narration, per-scene approval, and free server-side assembly.

## What you need

- Claude (Claude Code, or claude.ai with skills support)
- The [Higgsfield MCP](https://higgsfield.ai) connected, with a paid plan / credits

## Install

**Claude Code** — one command:

```bash
git clone https://github.com/RoXsaita/avatar-explainer-video ~/.claude/skills/avatar-explainer-video
```

Or just tell your agent:

> Install the skill from https://github.com/RoXsaita/avatar-explainer-video — clone it into my skills directory.

(Project-local install: clone into `.claude/skills/avatar-explainer-video` inside the project instead.)

## Use

Start a new session and say something like:

> /avatar-explainer-video — here's a PDF about wind turbines, make me an explainer video. I want to be the presenter.

The agent will read your document, ask one short round of questions (your photo, dialect, format, length), then generate: an anchor still of you in the scene → each ~10s scene → the assembled final video. You approve each asset **after** it's generated — no prompt-approval ping-pong.

## What's inside

- `SKILL.md` — the workflow: interview → identity Element → anchor still → scenes → assembly, with cost discipline and dialect rules
- `references/prompt-templates.md` — the scene prompt patterns that make output look filmed rather than generated
