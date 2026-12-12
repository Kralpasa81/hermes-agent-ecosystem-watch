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
Latest daily note: [2026-12-12](daily/2026-12-12.md)

- **Latest Hermes signal:** **Hermes Agent v1.0.2 (Dec 11)** — ships the desktop builds v1.0.1 left out: macOS (`.dmg`/`.zip`), Windows (x64/arm64/universal), and Linux AppImages (x64/arm64) now run the same version as the CLI, Store, and Docker, with self-update from `.dmg`/`.exe`, desktop fixes (chat-switch flicker, live-dictation transcript, Portal Simple controls, signed-out Webapp box), path-scoped `hermes import` restores with an exact `--keep-host` undo point, and a NixOS home-routing fix. Follows **v1.0.1** (Dec 10, ~311 PRs since v1.0.0). ([v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2), [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1))
- **Latest ecosystem signal:** **Claude Code 2.1.346 (Dec 11)** — MCP/observability/gateway/sandbox hardening: `claude mcp get` redacts secret header/env values, background MCP tool results over 50k chars are saved to a file instead of consuming context, OTel spans gain `error.type`/request settings/tool names, `cc_entrypoint` is added to `metadata.user_id` for LLM-gateway attribution, macOS gains `sandbox.allowNewRepositories`, and Linux (breaking) launches the system `bwrap`/`socat`. Plus ~58 bug fixes. ([changelog](https://code.claude.com/docs/en/changelog))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-12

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
