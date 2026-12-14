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
Latest daily note: [2026-12-14](daily/2026-12-14.md)

- **Latest Hermes signal:** **Hermes Agent v1.0.3 (Dec 12)** remains the current stable. The daily canary `canary.20261214T070524Z-v1.0.3` (Dec 14) adds Desktop sign-in to CLI-backed providers with multi-account, `ConfigStore` cross-process locking + atomic key-level writes, manual `/compress` via Responses `compaction_trigger`, and Codex Responses video analysis (sampled frames + `input_audio`). ([v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3), [canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3))
- **Latest ecosystem signal:** **GitHub Copilot retires six models (effective Dec 14)** — Claude Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, Kimi K3 leave every Copilot surface (Kimi K3 successor TBA). Also, **Google's business Gemini agent goes multi-model** (Claude now, OpenAI in preview this week). ([changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/), [Axios](https://www.axios.com/2026/12/09/google-gemini-agent-openai-anthropic))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-14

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
