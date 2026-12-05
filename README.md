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
Latest daily note: [2026-12-05](daily/2026-12-05.md)

- **Latest Hermes signal:** **Hermes MCP client flips to SDK v2 "discover-first" (canary, Dec 4)** — the Dec 4 canary (`v0.23.6+canary.20261204T064749Z`) reworks Hermes' MCP client to prefer the stateless SDK v2 server/discover-first protocol (with 2026-07-28 404 handling and a fail-closed `policy.py`) and simplifies `hermes mcp` to 6 verbs + `get`/`logout`/`--json`. An interoperability step toward the stateless 2026-07-28 spec; canary only, not yet stable. No new Hermes release or canary has landed since (as of Dec 5). ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6))
- **Latest ecosystem signal:** **OpenAI retires GPT-5.6 Sol and Terra in ChatGPT + Codex (effective Dec 23)** — GPT-5.6 Sol leaves ChatGPT Chat, and both Sol and Terra leave ChatGPT Work and Codex, with an automatic thread-switch on the next message after Dec 23 (Sol → GPT-6.2 Sol, Terra → GPT-6.1 Terra) and no opt-out; GPT-5.6 Luna remains in Work/Codex and GPT-5.6 Sol stays via Daybreak Blue. A concrete migration deadline for teams pinning model names. ([Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-05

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
