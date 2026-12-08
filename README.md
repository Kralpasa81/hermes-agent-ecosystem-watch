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
Latest daily note: [2026-12-08](daily/2026-12-08.md)

- **Latest Hermes signal:** **Hermes Cloud machines auto-appear in Desktop/Web (merged Dec 7)** — Cloud machines on your Nous login now show up automatically in Hermes Desktop and the Webapp, with the ability to disconnect one without signing out (main, not yet released). No new stable release since **v0.23.6 (Dec 2)**; daily canaries continue, and the Dec 4 canary's MCP SDK-v2 "discover-first" rework is still the last documented canary change. The **OpenShell sandbox plugin (Dec 3)** remains the strongest recent Hermes signal. ([X](https://x.com/iamlukethedev/status/2130162272740024327))
- **Latest ecosystem signal:** **GitHub Copilot Fusion is GA on all plans (Dec 7)** — the multi-model router now ranks **#1 on the Artificial Analysis Coding Agent Index v2.1** (score 60, $4.13/task) at ~1/3 the per-task cost of Claude Code + Opus 5.5 (max), using turn-by-turn Single/Cascade/Critique routing and a one-root-model cache design; 30% off model costs through Dec 31. ([GitHub blog](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-08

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
