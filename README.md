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
Latest daily note: [2026-12-02](daily/2026-12-02.md)

- **Latest Hermes signal:** **Hermes Agent v0.23.6** (patch, dated Dec 1, published Dec 2) rolls ~586 PRs since v0.23.5 into CLI/installers, Microsoft Store, Docker, and Hermes Cloud. Messaging providers (Feishu/Lark, QQ Bot, DingTalk, Weixin) move out of core into plugins, the ByteRover and RetainDB memory providers are removed, and a cron Inbox for scheduled-job results plus `/usage` prompt-cache (live/cold) visibility surface ahead of the v0.24.0 curated notes. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6))
- **Latest ecosystem signal:** **OpenAI Codex Cloud gains browser + desktop control** (Nov 30) — cloud Codex tasks can open a browser/desktop, click through an app, reproduce a bug, and verify the fix end-to-end without a local machine; plus **GitHub Copilot for JetBrains** scheduled automations + model changes. ([Neowin](https://www.neowin.net/news/openais-codex-cloud-can-now-use-a-browser-and-desktop-to-build-and-test-apps/))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-02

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
