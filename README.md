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
Latest daily note: [2026-12-15](daily/2026-12-15.md)

- **Latest Hermes signal:** **Hermes Agent v1.0.4 (Dec 14)** is the current stable — a patch rolling ~146 PRs (480 non-merge commits) into every channel. Headlines: Desktop **composer autocomplete from past prompts**, **provider sign-in from the desktop app** with multi-account, live voice/dictation waveform, **plugin auto-update on by default**, `security.require_https_downloads`, and cross-process (CAS) config writes. ([v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.4))
- **Latest ecosystem signal:** **GitHub Copilot Day (Dec 15)** runs today; Copilot also added **programmatic tool calling** (public preview, Dec 10) and **GPT-6.3 Astra GA** (Dec 11). ([event](https://github.com/events/github-copilot-day/2026-12), [tool calling](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/), [Astra](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-15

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
