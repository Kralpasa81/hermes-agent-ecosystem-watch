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
Latest daily note: [2026-12-13](daily/2026-12-13.md)

- **Latest Hermes signal:** **Hermes Agent v1.0.3 (Dec 12)** — patch release rolling ~372 PRs since v1.0.2 into every channel (macOS `.dmg`/`.zip`, Windows installers, Linux AppImages, Microsoft Store, CLI, Docker, Hermes Cloud). Fixes the Windows Store-style app's in-app update, which failed with `0x80073D02` while the gateway ran; from this release on, in-app updates drain the gateway themselves. Follows **v1.0.2** (Dec 11, desktop builds complete) and **v1.0.1** (Dec 10, ~311 PRs since v1.0.0). ([v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3))
- **Latest ecosystem signal:** **GPT-6.3 Astra in the OpenAI API (Dec 11)** — a new frontier model for demanding coding, analysis, and research work. ([Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-13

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
