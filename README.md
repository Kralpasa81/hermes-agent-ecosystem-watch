# Hermes Agent Ecosystem Watch

A curated GitHub watch repo for **Hermes Agent**, Hermes-adjacent tooling, and the wider **AI agent / coding assistant / MCP / automation** ecosystem.

## What this repo tracks
- **Hermes-first signals**: releases, docs, changelog-worthy fixes, gateway/tool/provider/MCP changes
- **Hermes-adjacent developments**: Nous Research news or ecosystem moves that can affect real Hermes usage
- **Broader agent ecosystem**: Codex, Claude Code, Copilot, MCP infrastructure, coding agents, agent tooling
- **Practical watch items**: not hype alone, but changes that may affect real workflows

## Repository map
- `daily/` — daily dated notes
- `indexes/daily-index.md` — chronological archive index
- `indexes/tool-watchlist.md` — tracked tools, programs, and platforms worth watching
- `highlights/starred-highlights.md` — highest-signal developments only

## Current snapshot
Latest daily note: [2026-12-25](daily/2026-12-25.md)

- **Latest Hermes signal:** **Hermes Agent v1.1.0 (stable, Dec 23)** — the first full curated release of the 1.x line: Opus 5.6 / Sonnet 5.6 / GPT-6.3 Astra / Gemini Helium / Inkling 2 Mini / DeepSeek V4.1 Flash become selectable, a new `hermes_sdk` plugin SDK and Desktop plugin surfaces land, `hermes update` checks state compatibility before changing anything, and language servers flip to opt-in. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0))
- **Latest ecosystem signal:** **Ollama native agent runtime (v0.40.26)** — a built-in local coding agent behind `ollama run -x` with Ask / Full / Auto permission modes, competing at the self-hosted end of the Claude Code / Codex category. ([release](https://github.com/ollama/ollama/releases/tag/v0.40.26))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-25

## How updates are written
1. Hermes Agent and Hermes-adjacent changes are checked first.
2. Then broader AI agent ecosystem developments are reviewed.  
3. Only meaningful updates are promoted into highlights or the tool watchlist.
4. A daily file is still committed even on quiet days, so the history stays continuous.

## Signal rules
- **High signal** = directly changes workflows, capabilities, packaging, reliability, limits, or integration options.
- **Medium signal** = interesting platform/tool movement worth tracking.
- **Low signal** = ignored unless it clearly matters for practical use.

## Why this repo exists
This repo is a clean public record of useful Hermes and AI agent ecosystem changes. Instead of losing important updates in chats, release feeds, and scattered bookmarks, the signal is collected here in a searchable structure.
