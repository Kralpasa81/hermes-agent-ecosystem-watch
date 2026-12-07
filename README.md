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
Latest daily note: [2026-12-07](daily/2026-12-07.md)

- **Latest Hermes signal:** **Hermes OpenShell sandbox plugin (announced Dec 3)** — Nous's first-party `openshell` plugin runs a Hermes profile's backend inside an NVIDIA OpenShell sandbox (CNCF), giving OS-enforced control over the files/sites the agent can reach, masking API keys/sign-ins (the sandbox holds placeholders; OpenShell injects the real key only into the matching provider's requests), and offering per-profile on/off with a revert/keep review at switch-off. Beta on Windows 11, macOS, Linux. No new stable release or canary since the Dec 4 canary. ([marketplace](https://hermes-agent.nousresearch.com/marketplace/openshell))
- **Latest ecosystem signal:** **Google Antigravity passes 5M weekly users and resets Gemini quotas (Dec 5)** — Google DeepMind's Varun Mohan announced the milestone and a blanket quota reset, a patch following a Dec 1 adjustment that paid Ultra subscribers say cut weekly allowances ~40%; the wave also adds a `/swarm` command, an in-sandbox interactive terminal, Git integration, 80+ plugins, and scheduled cloud tasks. ([Startup Fortune](https://startupfortune.com/google-says-antigravity-has-5-million-weekly-users-and-resets-gemini-quotas/))
- **Tool watchlist:** [indexes/tool-watchlist.md](indexes/tool-watchlist.md)
- **Starred highlights:** [highlights/starred-highlights.md](highlights/starred-highlights.md)
- **Last update:** 2026-12-07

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
