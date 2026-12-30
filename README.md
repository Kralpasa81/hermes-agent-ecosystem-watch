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
Latest daily note: [2026-12-30](daily/2026-12-30.md)

- **Latest Hermes signal:** **Hermes Agent canary `canary.20261230T064714Z-v1.1.2` (Dec 30)** — a follow-up canary continuing **compaction phase 2** (typed agent config, turn-state latches, route-credential role), plus single-classification turn outcomes, consolidated rate-limit cooldown (`fallback_cooldown`), a Desktop composer that can **choose/create/open a project**, and a broad bug-fix batch. Stable remains **v1.1.2** (Dec 27). ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2))
- **Latest ecosystem signal:** **Google Cloud Antigravity Swarm + Gemini Orchestrator** — the multi-agent `/swarm` workflow and a Carbon-planner / Hydrogen-executor **Gemini Orchestrator** reach Google Cloud customers. ([SecurityBrief](https://securitybrief.asia/story/google-cloud-adds-swarm-gemini-orchestrator-to-antigravity))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-30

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
