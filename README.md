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
Latest daily note: [2026-12-03](daily/2026-12-03.md)

- **Latest Hermes signal:** **Hermes Desktop redesign lands in mainline (Dec 2–3)** — the multi-agent navigation overhaul teased for this week is merging: a Global Nav Sidebar, the Foundations 03.1 page tab bar, and list-panel removal ([#163252](https://github.com/NousResearch/hermes-agent/pull/163252)), plus a cluster of auth/credential fixes (token refresh no longer signs Claude Code out; `/model` switch keeps the route's credential) and approval hardening for wrapped/encoded commands ([#162901](https://github.com/NousResearch/hermes-agent/pull/162901)). Not yet in a stable release.
- **Latest ecosystem signal:** **OpenAI models return to Grok Build (Dec 2)** — OpenAI and SpaceX (xAI) agreed to restore OpenAI models in the tool formerly known as Cursor, reversing OpenAI's August exit plan; GPT-6.2 **Astra** is the named model, with no price/duration/availability terms public. ([Reuters](https://www.reuters.com/business/media-telecom/openai-spacex-reach-deal-bring-openai-models-grok-build-2026-12-03/))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-03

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
