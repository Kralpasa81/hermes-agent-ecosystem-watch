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
Latest daily note: [2026-12-29](daily/2026-12-29.md)

- **Latest Hermes signal:** **Hermes Agent canary `canary.20261229T064713Z-v1.1.2` (Dec 29)** — the first canary since v1.1.2 stable lands **compaction phase 2 foundation** (engine roles, `CompactionConfig`, `CompactionTurnState`, `apply_config`, lint scope) as groundwork for the context/compaction machinery, plus a ChatGPT-login Codex WebSocket efficiency change, a `gateway:talaria` managed-gateway skill guide, and a large batch of plugin-catalog entries. Stable remains **v1.1.2** (Dec 27). ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2))
- **Latest ecosystem signal:** **Ollama native agent runtime (v0.40.26)** — a built-in local coding agent behind `ollama run -x` with Ask / Full / Auto permission modes, competing at the self-hosted end of the Claude Code / Codex category. ([release](https://github.com/ollama/ollama/releases/tag/v0.40.26))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-29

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
