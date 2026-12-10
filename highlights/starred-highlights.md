# Starred Highlights

Only the strongest signals are kept here.

## Highlight rule
Use this page for developments that meaningfully change:
- capabilities
- reliability
- workflow speed
- limits/access
- ecosystem interoperability

## Current starred items

### 2026-12-10
- ⭐ **Claude async tools + Managed Agents permission policies (Dec 9):** Anthropic added **asynchronous tool execution** to the Messages API and Managed Agents (Claude keeps working while a slow tool runs instead of blocking), extended **permission policies to custom tools** (`auto` / `always_ask` / `always_allow`; agent + custom toolsets default `always_allow`, MCP toolsets `always_ask`), added a **pause switch for self-hosted agents**, and shipped a **Workload Authorization Grant (WAG)** beta for agent identity. A capability + reliability + security/interoperability signal for agent infrastructure. ([release notes](https://platform.claude.com/docs/en/release-notes/overview))

### 2026-12-09
- ⭐ **Hermes Agent v1.0.0 — The Olympus Release (Dec 8):** Hermes is out of beta. The release fully documents v0.23.1–v0.23.6 (~22,110 commits, ~5,345 PRs, ~3,340 issues closed, ~2,300 contributors since v0.23.0; plugin catalog ~2,900 entries). Headlines: a **redesigned Desktop + Webapp** (default, classic under Settings → Appearance); **permissioned remote/Cloud desktop access** (Settings → Machines → Your computer; Ask every time / Always allow; dangerous-command approvals and API-key stripping retained); **Hermes Cloud machines auto-appear** plus Backup & Transfer / `hermes cloud transfer`; **always-on behavior** (login startup, live channel add without restart, polite restart); a **self-managing prompt cache** (`prompt_caching.cache_ttl: auto`, `/usage` countdown, ~15% lower API spend); **crash-resilient subagents** (`delegation.auto_resume: true`, no step cap); **one-screen MCP** (`/mcp` / `hermes mcp`, self-healing connections, Google/Entra/monday.com sign-in); **gateway-hosted group chats + routines Inbox**; one-question free setup; Esc-Esc rewind; ~50x faster installers. A capability + workflow + reliability + access + interoperability signal. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0))

### 2026-12-08
- ⭐ **GitHub Copilot Fusion is GA on all Copilot plans (Dec 7):** The multi-model router (from Project HydraFusion) chooses models, workflow, and reasoning effort per turn — Single, Cascade, or Critique — and now ranks **#1 on the independent Artificial Analysis Coding Agent Index v2.1** (score 60) at **$4.13/task**, the lowest cost of the top five (~67% cheaper and roughly half the tokens/time of Claude Code + Opus 5.5 max, which costs $12.61/task). Terminal-Bench 4.1 stays 71.2% (5.4 pts ahead of Opus 5.5 / Fable 5.2) at 88% less cost than Fable 5.2 and 57% less than Opus 5.5; a "one root model owns the conversation" design holds a 95% prompt-cache hit rate while moving work between models. Paid Copilot plans get 30% off model costs through Dec 31. A capability + cost signal for multi-model agent routing. ([GitHub blog](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/))

### 2026-12-06
- ⭐ **Hermes OpenShell sandbox plugin (announced Dec 3):** Nous's first-party `openshell` plugin runs one Hermes profile's backend inside an NVIDIA OpenShell sandbox (CNCF), giving OS-enforced control over the folders/websites the agent can reach and masking API keys and provider sign-ins — the sandbox holds placeholders, and OpenShell injects the real key only into requests to the matching provider. Per-profile toggle (`hermes -p <profile> sandbox on` or the Desktop Sandbox page), and switching off lists the cron jobs/scripts/hooks the sandboxed profile changed with revert/keep choices. Beta on Windows 11, macOS, Linux. A security + interoperability signal: OS-enforced process isolation and credential masking for a Hermes profile. ([marketplace](https://hermes-agent.nousresearch.com/marketplace/openshell))

### 2026-12-05
- ⭐ **OpenAI retires GPT-5.6 Sol and Terra in ChatGPT + Codex (effective Dec 23):** GPT-5.6 Sol leaves ChatGPT Chat, and both Sol and Terra leave ChatGPT Work and Codex, with an automatic thread-switch on the next message after Dec 23 (Sol → GPT-6.2 Sol, Terra → GPT-6.1 Terra) and no opt-out. GPT-5.6 Luna remains in Work/Codex, and GPT-5.6 Sol stays reachable via Daybreak Blue. In Codex the models left the picker Dec 2; a config that sets `reasoning_effort=none` on Sol will break on GPT-6.2 Sol. A limits/access + migration-deadline signal for a major coding agent. ([Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes))

### 2026-12-04
- ⭐ **Hermes MCP client moves to SDK v2 "discover-first" (canary, Dec 4):** The Dec 4 canary (`v0.23.6+canary.20261204T064749Z`) reworks Hermes' MCP client to prefer the stateless **SDK v2 server/discover-first** protocol (with 2026-07-28 404 handling and a fail-closed `policy.py`), and simplifies `hermes mcp` to 6 verbs + `get`/`logout`/`--json` while collapsing the MCP auth/connection/reconcile modules. An interoperability step aligning Hermes' MCP surface with the stateless 2026-07-28 spec — canary only, not yet stable. ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6))

### 2026-12-03
- ⭐ **OpenAI models return to Grok Build (Dec 2):** OpenAI and SpaceX (xAI) agreed to restore OpenAI models in Grok Build (the tool formerly known as Cursor), reversing OpenAI's August plan to stop supplying models after SpaceX acquired Cursor. GPT-6.2 **Astra** is the named model; no price, contract value, duration, or availability terms are public, and OpenAI frames it as an "engineering/technical progress" outcome. A distribution/interoperability signal: a frontier model supplier keeps its newest tier inside a rival-owned editor. ([Reuters](https://www.reuters.com/business/media-telecom/openai-spacex-reach-deal-bring-openai-models-grok-build-2026-12-03/))
- ⭐ **Hermes Desktop redesign merges into mainline (Dec 2–3):** The multi-agent navigation overhaul teased for "this week" is landing — a Global Nav Sidebar, Foundations 03.1 page tab bar, list-panel removal ([#163252](https://github.com/NousResearch/hermes-agent/pull/163252)), and Routines list/detail aligned to Figma ([#163296](https://github.com/NousResearch/hermes-agent/pull/163296)). Still mainline, not yet in a stable release. A workflow/UX signal for Hermes users.

### 2026-12-02
- ⭐ **Hermes Agent v0.23.6 (Dec 1/2):** The third 0.23.x patch rolls ~586 PRs into every distribution channel (CLI/installers, Microsoft Store, Docker, Hermes Cloud). Real changes for setups: Feishu/Lark, QQ Bot, DingTalk and Weixin leave core for plugins (auto-installed for existing homes; Feishu default-idle), and the ByteRover + RetainDB memory providers are removed. The release also lists — undocumented until v0.24.0 — a cron Inbox for scheduled-job results in Desktop/Web, `/loop --forever` + `--later`, `/mute` per-chat toggle, `/usage` + status bars showing live/cold prompt cache, Portal sign-in expiry warnings, opt-in Matrix catch-up, agent-CLI provider pooling, and a large batch of plugin-catalog entries. A capability + workflow + access signal; curated notes ship with v0.24.0. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6))
- ⭐ **OpenAI Codex Cloud browser + desktop control (Nov 30):** Cloud Codex tasks can now use a browser and desktop to open the app being built, click through UI, reproduce a reported bug, apply a fix, and verify it — all without the developer's machine staying on. The same update cuts median cloud-environment connection 40% (2.54s→1.52s), adds GitLab + GitHub Enterprise Cloud repos, SSH, OIDC temp credentials, Tailscale private-DB access, HIPAA eligibility, and a no-repo default environment. A capability + workflow step for a major coding agent. ([Neowin](https://www.neowin.net/news/openais-codex-cloud-can-now-use-a-browser-and-desktop-to-build-and-test-apps/))

### 2026-12-01
- ⭐ **Gemini subscriptions coming to Hermes Agent (expected Dec 2):** Google's Logan Kilpatrick replied "December 2nd we take the first step" to a request for Gemini plans to work in any harness, and Hermes Release Watch (Nov 15) reported Nous is working with Google to bring paid Gemini subscriptions into Hermes "the approved way, with Google's sign-off" — with Nous co-founder Teknium quoting the hint. Today Gemini in Hermes runs on an API key, while Claude and ChatGPT subscribers already bring their plans. Hermes's place in the first wave is likely but unconfirmed (Google has not named Hermes or specified qualifying plans). A limits/access + interoperability signal. ([TestingCatalog](https://www.testingcatalog.com/gemini-subscriptions-may-reach-hermes-agent-on-december-2/))
- ⭐ **Hermes Desktop full redesign + roadmap (teased for this week):** Teknium's Nov 24 roadmap lists Desktop Redesign, "Google ___????", Mobile App, Proactivity, and Bots Market, and says the new desktop app is done and should be trialable "early next week" (this week). In-progress designs show a multi-agent home screen (all agents + chats in one sidebar), per-agent pages/settings, routines gathered in one place, and skills/plugins/tools on a single page, plus light/dark themes and a phone layout. Proactivity step one is open PR #158289 (proactive scheduled jobs behind a "Schedule this job?" approval card). A workflow/capability signal moving Hermes toward a bot-first, always-on surface. ([TestingCatalog](https://www.testingcatalog.com/nous-research-readies-hermes-desktop-redesign-for-next-week), [PR #158289](https://github.com/NousResearch/hermes-agent/pull/158289))

### 2026-11-28
- ⭐ **Hermes Agent v0.23.5 (Nov 28):** The second stable patch this week rolls ~338 PRs since v0.23.4 into the CLI/installers, Microsoft Store, Docker, and Hermes Cloud. Headline: idle gateway chats compact in the background on every route (reliability), `read_file` negative-offset tails + directory listing and `search_files` "whole answer" reporting (workflow), a bounded default-plugins preflight before local gateway start, plugin OAuth redirect-URI pinning, Solstice moved to the stateless Interactions API, new plugin API surfaces (turn origin, session-created, cron scheduling, gateway silence), and fixes keeping plugin work bound to the right profile on rename/move/remove. A capability + reliability + operational signal. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5))
- ⭐ **Google Workspace MCP servers + CLI GA (Nov 24):** Google-hosted Workspace MCP servers (Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, Tasks; Keep soon) and the Workspace CLI (`gwscli`) are generally available under free/paid usage tiers — and, critically, from **Feb 1, 2027** AI agents must reach Workspace data through MCP/CLI rather than direct REST APIs (technical enforcement). An interoperability/access signal: a major enterprise platform is now mandating MCP as the agent-access path. ([announcement](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html))

### 2026-11-26
- ⭐ **OpenAI corrects Codex usage and merges ChatGPT + Codex limits (Nov 25):** OpenAI corrected the counting of some GPT-6.2 Astra/Sol requests in Codex (incl. Ultrafast mode) that had used less allowance than intended, so paid users now reach their limit sooner at the same price; and as ChatGPT's chat/work tabs merge into one interface, OpenAI will begin sharing a single usage allowance between ChatGPT and Codex for Plus/Pro/Business in December. A limits/access signal for the Codex/ChatGPT agent surface — watch for effective allowance changes on paid plans. ([The Verge](https://theverge.com/ai-artificial-intelligence/1042187/openai-is-combining-chatgpt-and-codex-usage-limits))

### 2026-11-25
- ⭐ **MCP servers ship skills, run tasks, and ask for input (Anthropic / MCP, announced Nov 24):** Skills over MCP (public beta) lets a server publish skills alongside its tools — loaded on demand and updated with the server — while **Tasks** (GA) runs long-running work or full agent loops in the background and **Elicitation** (GA) pauses a server mid-call to ask the user for input (e.g. confirm cost before a paid or destructive action). **File Uploads** passes PDFs/spreadsheets/images to a server without the context window (rolling out soon). All are open MCP spec extensions, so any compatible client — not just Claude — can use them; MCP now sees 700M+ monthly SDK downloads and 10k+ connectors. An interoperability signal that makes MCP servers behave more like agents, and it touches the same skills surface Hermes already has. ([article](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more))
- ⭐ **Anthropic launches Claude Ship (announced Nov 23):** A post-PR automation layer combining Code Review (GA, adversarial finding verification, Quick/Standard/Deep levels), PR Steward (beta, keeps a PR green across CI/merge conflicts/review feedback), and Claude Approvals (beta, a repo policy file that decides what is mergeable). A `/ship` command in Claude Code pushes, opens, reviews, and iterates on a PR. A workflow + automation signal for policy-driven AI merge gates. ([article](https://claude.com/resources/articles/introducing-claude-ship))

### 2026-11-24
- ⭐ **Hermes Agent v0.23.4 — Gemini 4 Hydrogen/Neon/Carbon + gateway migration + plugin config:** The Nov 24 stable patch (rolling ~229 PRs since v0.23.3) brings three Gemini 4 variants (**Hydrogen, Neon, Carbon**) to Nous Portal, OpenRouter, and Vertex; `hermes gateway migrate --backends` to fold an old serve/dashboard backend onto the gateway (with a System page card); and `hermes plugins config` for terminal-side plugin settings editing. It also adds Desktop approval cards for a sandbox's folder and site requests, a configurable `skills.index_desc_limit`, and managed-scope config honored by security and URL-safety reads. An access + operational signal; full curated notes ship with v0.24.0. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4))

### 2026-11-21
- ⭐ **Hermes Enterprise — Nous Research × Microsoft partnership (Nov 18):** Hermes Agent is now available in native Microsoft enterprise services: **Microsoft Store** (Hermes Desktop for Windows), **Microsoft Teams** (delegate knowledge work and review the result in-chat), and **Azure Container Apps Sandboxes** (isolated microVMs that start in <1s and release compute when idle). **Collective Wisdom** converts a successful recurring approach into a reusable skill teammates can share after review, with the shared intelligence kept as a private company asset; strict data-residency customers can run it in their own Azure tenant. Nous reports Hermes is the #1 public open agent on OpenRouter (~2T tokens/day). A capability + access + interoperability signal: Hermes gains a first-party enterprise deployment path inside the Microsoft stack. ([press release](https://nousresearch.com/hermes-enterprise-in-microsoft-teams))

### 2026-11-20
- ⭐ **Hermes Agent v0.23.3 — prompt-cache lifecycle controller, GPT-6.2 Astra/Sol on OpenRouter + Nous Portal:** The Nov 19 stable patch (rolling ~370 PRs since v0.23.2) brings a prompt-cache lifecycle controller that warms the cache through long tool runs and compacts idle chats before the 1h cache expires (`prompt_caching.cache_ttl` now defaults to `auto`); compaction archives the tool results it drops and proactive tool-result pruning is on by default; GPT-6.2 Astra and Sol (+ Pro) are now reachable on OpenRouter and Nous Portal; and the storage layer is split behind a persistence interface with a SQLite backend. A reliability + cost + access/interoperability signal; full curated notes ship with v0.24.0. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.3))

### 2026-11-18
- ⭐ **OpenAI releases GPT-6.2 Astra and GPT-6.2 Sol (Nov 17):** OpenAI's most capable models yet for cybersecurity tasks, with GPT-6.2 Astra the first externally released model to meet the **High threshold for AI Self-Improvement**. OpenAI tightened default restrictions on higher-risk cyber assistance and added vetting for more permissive access in response. Available in ChatGPT Work and Codex (Plus/Pro/Enterprise/Edu) and generally available in GitHub Copilot, where early testing shows more real code-review issues caught with fewer tokens. A capability + limits/access signal for agentic coding and security work. ([announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [system card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol))
- ⭐ **GitHub Copilot Fusion joins the public Terminal-Bench 4.1 leaderboard (Nov 17):** Fusion Max posted a **71.2%** resolution rate — 5.4 points ahead of Opus 5.5 and Fable 5.2 — while costing **~88% less than Fable 5.2** and 57% less than Opus 5.5, on independent Stanford/Harbor/Laude-hosted leaderboards. Fusion also expanded to github.com, Visual Studio, and GitHub Mobile beta, and added Claude Sonnet 5.5 → Fusion Max, GPT-6.1 Terra → Fusion High, and MAI-Code-2 → Fusion Standard. A capability + cost signal for multi-model agent routing. ([changelog](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models))

### 2026-11-17
- ⭐ **Hermes Agent v0.23.2 — durable subagents, fallback-chain checks, finer cron control:** The Nov 16 stable patch (rolling ~1,989 PRs since v0.23.1) brings three operational upgrades for self-hosted Hermes: durable subagents that survive a gateway restart or crash and continue on their own conversation; `hermes fallback check` to verify fallback-chain readiness; and per-job cron options (`wrap_response`, a fresh thread per run). It also adds a per-session prompt-cache clock, `hermes update --force`, new plugin APIs (`ctx.fork_session`, `ctx.redact_text()`, `ctx.register_idle_task`), Gemini Interactions API by default (Gemini 3+ and Gemini 4 Carbon), and fast mode for Claude Mythos 5.2. A capability + reliability + workflow signal; full curated notes ship with v0.24.0. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.2))

### 2026-11-15
- ⭐ **Anthropic opens self-hosted Claude Managed Agents (private beta, Nov 12):** Enterprises can now run the entire Managed Agents service — the agent harness, sandboxes, and session history — on their own cloud or on-premise infrastructure, not just the isolated sandbox. Same core APIs, with model choice (Anthropic or another provider), keeping agent credentials and session data inside the customer's perimeter. A limits/access + interoperability shift for enterprise agent deployment. ([docs](https://platform.claude.com/docs/en/managed-agents/self-hosted), [Help Net Security](https://www.helpnetsecurity.com/2026/11/12/anthropic-self-hosted-claude-managed-agents/))

### 2026-11-10
- ⭐ **Hermes Agent v0.23.1 (patch) fixes a silent plugin-install regression:** since the Nov 9 plugin-catalog deploy, the published `plugin-catalog.json` exceeded the 2 MiB client cap, so every `hermes plugins install` silently fell back to the catalog the release shipped with — new plugins couldn't be found and installs pinned to the release's own catalog. v0.23.1 raises the cap to 16 MiB, and the same window exposes a broader plugin API (session-scoped env values, plugin JSON-RPC methods/events, `llm.oneshot`, `on_session_open` and `post_curator_run` hooks, compression-stable `conversation_id`). A reliability + plugin-ecosystem-interoperability signal; full curated notes ship with v0.24.0. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.1), [fix #151860](https://github.com/NousResearch/hermes-agent/pull/151860))

### 2026-11-09
- ⭐ **Hermes Cloud — Nous-hosted, always-on Hermes Agent:** Nous moved the full Hermes runtime into its own managed cloud. Pick a name and model in Nous Portal and the agent runs 24/7 in its own container, opens in a browser tab with the same interface as Hermes Desktop, handles scheduled jobs while your machine is off, and can be attached to from Hermes Desktop. Plus/Super/Ultra Portal plans each include one Cloud agent. A limits/access change: Hermes now has a first-party managed-hosting path. ([announcement](https://x.com/NousResearch/status/2119851439904510217))
- ⭐ **Claude Fable 5.2 / Mythos 5.2 (Anthropic):** Two new models built for "daunting" technical challenges — Fable 5.2 targets hard software-engineering, math, and robotics work, can orchestrate agent teams and long-running projects, and is 20% cheaper than the 5.1 generation ($8/M input, $40/M output). Nous surfaced Fable 5.2 in Hermes Agent the same day. ([Anthropic](https://anthropic.com/claude-fable-and-mythos-5-2))
- ⭐ **Hermes official Security plugin (`hermes-security`):** Nous shipped a first-party codebase security reviewer — it maps what an attacker can reach and which inputs the code trusts, splits the code across parallel subagents, checks every candidate finding, and traces whether an attacker can actually exploit it; with test confirmation it writes and runs a small reproduction in a temporary repo copy. Reports record evidence and ruled-out findings and export to SARIF. A meaningful new official-plugin capability (security review) for Hermes, runnable from chat, CLI, or Desktop. ([announcement](https://x.com/NousResearch/status/2119501958981857543))
- ⭐ **Hermes Marketplace community tier passes 1,000 plugins:** about a week after the unified plugins/skills/connectors marketplace launched, the community tier crossed 1,000 entries (confirmed by Teknium, Nov 8) — a concrete extensibility/interoperability signal alongside the running $20k Plugin Hackathon. ([marketplace](https://hermes-agent.nousresearch.com/marketplace?kind=plugins&tier=community))

### 2026-11-08
- ⭐ **DeepSeek Super-agent (open source, MIT):** DeepSeek's Harness team open-sourced a prototype autonomous coding agent that watches developer group chats (GitHub, optional Feishu), spots and reproduces bugs without being summoned, and prepares fixes for human review — the clearest open-source counter to Claude Code / Codex and a template for "proactive" agents that need minimal human attention. A capability + openness signal for the coding-agent category. ([Bloomberg](https://bloomberg.com/news/articles/2026-11-01/deepseek-drops-enhanced-coding-agent-with-aim-to-rival-anthropic), [GitHub](https://github.com/deepseek-ai/dsh-superagent-prototype))

### 2026-11-07
- ⭐ **Arete-27B — Nous Research's value-aligned open-weight Qwen3.8-27B:** Post-trained over Alibaba's Qwen3.8-27B to reinforce Western values, cutting propaganda-framed answers from 22% to 1% and raising fact score from 2.32 to 2.98 (out of 5) on an open 803-prompt, seven-category eval (`Propaganda_Eval`), with no Hermes Bench (65.60% vs. 65.77%) or Terminal-Bench-2.1 (70% vs. 67%) regression. Weights, eval, and training data are all open. A limits/access shift for value-sensitive local/self-hosted agent workloads. ([blog](https://nousresearch.com/arete))

### 2026-11-06
- ⭐ **Hermes Agent v0.23.0 — The Hearth Release:** The most user-visible Hermes release since v0.22.0. It serves the full Desktop workspace from your own gateway in a browser tab, moves to a single-gateway architecture where CLI/TUI/Desktop/editors/bots/cron are all clients of one conversation owner, and adds `/rewind`, inline terminal images, paid-tool price tags + spend limits (enforced even in YOLO mode), self-updating plugins (catalog 600→1,050+ with a Verified tier), a leaner 58→44 skill set with `hermes curator lock`, and major speed/memory work for long-lived gateways (~1,570 fewer tokens per one-shot cron call, millisecond `patch`/`write_file` with LSP). Directly changes capabilities, workflow speed, reliability, and access for Hermes users. ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.0))
- ⭐ **Hermes Plugin Hackathon ($20k):** A 7-day Nous Research push (Nov 4–11) to grow the Hermes plugin ecosystem, with every accepted entry listed in the new unified Hermes Marketplace — a meaningful signal for the extensibility/interoperability surface of Hermes. ([announcement](https://x.com/NousResearch/status/2118094256438936062))

### 2026-11-05
- ⭐ **Hermes hardens MCP consent rows (mainline):** Each MCP consent row in Desktop now shows a scrubbed `launch` line — what the server runs or contacts (e.g. `Runs: npx -y ...`, `Connects to: https://...`) — before the user installs/enables/authorizes it, with secret flags, credential params, and URL userinfo redacted. A targeted MCP approval-surface transparency change; not yet in a stable release. ([commit](https://github.com/NousResearch/hermes-agent/commit/3dbb1303fe3d3cb69615a7b3a811ee9ecfe13446))
- ⭐ **GitHub Copilot reaches Xcode's native coding assistant (public preview):** Copilot is now usable inside Apple's built-in Xcode assistant (Xcode 27.3 beta, macOS Tahoe 26.6+), a meaningful interoperability/access expansion beyond the standalone extension and VS Code. ([changelog](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant))

### 2026-11-04
- ⭐ **Hermes ships two back-to-back patch releases (v0.22.6 → v0.22.7):** Rolling ~950 PRs since v0.22.5, the pair adds a webapp served from the gateway's own listener (`hermes webapp`, plus a Desktop Web Access pane and Desktop plugins in a browser tab), `/model reset`, per-skill locks against autonomous writes, opt-in prepared compaction (`compression.prepare_ahead`), `hermes cron cancel` with a per-job missed-run policy and a Stop button, a `pre_llm_call` hook that can block a turn before inference, `hermes migrate`, and opt-in OS-keychain vault-key storage. Directly changes capability, workflow, and reliability for Hermes users; full curated notes ship with v0.23.0. ([v0.22.7](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.7), [v0.22.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.6))
- ⭐ **Mistral Large 4 (Le Chonk) open weights:** A 1-trillion-parameter multimodal model is now fully open-weight, leading open-weight agentic-coding benchmarks (Terminal-Bench 4.0: 41%) while using ~47% fewer tokens per task than the previous open leader. A meaningful limits/access shift for self-hosted and sovereign agentic-coding deployments. ([Mistral](https://mistral.ai/news/mistral-large-4-oss/))

### 2026-11-01
- ⭐ **Hermes hardens approval prompts against hidden-character spoofing:** A cluster of mainline commits makes dangerous invisible content — zero-width and bidi-override characters, ANSI/OSC escapes, carriage returns, and padding — visible as explicit escapes before a human approves, and pages long approval commands so every line is reviewable. This prevents approving a command other than what actually runs. Display-only; the executed command is unchanged. ([Source](https://github.com/NousResearch/hermes-agent/commit/3f5612cde62556d0b73558230f4acb0e98279d83))
- ⭐ **GitHub Copilot Fusion reaches GA (Universe 2026):** Copilot's multi-model routing/orchestration layer is now generally available; Fusion Max posted within two points of Claude Code + Opus 5.5 Max on the Artificial Analysis Coding Agent Index at roughly half the cost and ~40% less time per task. ([Source](https://github.blog/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/))

### 2026-10-27
- ⭐ **OpenAI releases GPT-6.1 Terra for computer-use agents:** Available in Codex, ChatGPT Work, and the API, Terra pairs visual reasoning and UI action with substantially lower standard pricing than the prior Terra generation. It is a meaningful new routing option for high-volume multimodal automation. ([Source](https://openai.com/index/introducing-gpt-6-1-terra/))

### 2026-10-26
- ⭐ **Hermes splits GitHub Copilot into a Labs provider plugin:** A merged mainline refactor removes Copilot-specific core logic in favor of generic provider-profile hooks. Existing Copilot profiles are designed to receive an automatic plugin migration, while non-Copilot profiles stop touching incidental GitHub credentials. This is an important modularity and operational-safety shift, pending its next release cut. ([Source](https://github.com/NousResearch/hermes-agent/pull/144788))
- ⭐ **MCP reference servers v2.1.0 fixes eight vulnerabilities:** Update the filesystem and everything packages to `2.0.1`, and `mcp-server-fetch` to `2026.10.24`. The fixes matter directly to agent deployments that expose local files or web-fetch capabilities. ([Source](https://github.com/modelcontextprotocol/servers/releases/tag/v2.1.0))

### 2026-10-25
- ⭐ **Hermes cron MCP allowlist safety fix:** Scheduled jobs that explicitly named one MCP server could incorrectly receive every enabled server. The fixed matching preserves the requested scope (including `no_mcp`), restoring least-privilege behavior for automation. ([Source](https://github.com/NousResearch/hermes-agent/commit/11cebb30dafd478c7f30818715ba248f24e44212))

### 2026-10-23
- ⭐ **Hermes Agent v0.22.5:** The latest stable patch rolls the post-v0.22.4 work into every main distribution channel. Explicitly named improvements span pluggable delegation, agent import/migration, MCP serving, sign-in, update/gateway recovery, and experimental MCP events; full curated notes are planned for v0.23.0. ([Source](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.5))
- ⭐ **OpenAI Decisions API GA:** A dedicated GPT-6 Luna endpoint for structured probabilities, choices, and scores makes fast routing and control decisions a first-class agent building block; it also supports GPT-Live, caching, images, and JSON inputs. ([Source](https://openai.com/index/decisions-api/))

### 2026-10-22
- ⭐ **Hermes Agent v0.22.4:** The October 21 patch improves Desktop and plugin-install reliability, fixes WhatsApp re-pairing, and adds `mcp-serve` to the catalog—a direct Hermes-as-MCP-server interoperability path. ([Source](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.4))

### 2026-10-02
- ⭐ **Hermes Agent v0.21.0 - The Pantheon Release & v0.21.5 Stable:** The "Pantheon Release" (v0.21.0, Aug 31, 2026) introduced transformative features including **Bot Mode** for multi-agent societies, **`hermes peer`** for direct bot-to-bot DMs, **Persistent Cron Jobs** with memory and `continuity=true`, **Live Subagent Orchestration** for real-time control, an **Enhanced MCP Command Center**, and **Agent-Driven Desktop Browser** capabilities. This release, followed by the latest stable v0.21.5 (Sep 24, 2026), significantly elevates Hermes's multi-agent workflow, task reliability, and ecosystem integration. ([Source](https://github.com/NousResearch/hermes-agent/releases))
- ⭐ **Anthropic Claude Opus 4.6 - 1M Token Context, Agent Teams, Adaptive Thinking, Enhanced Coding:** (Feb 05, 2026) Marks a substantial leap in Claude's intelligence and agentic potential, offering a 1M token context window (beta), agent teams in Claude Code, adaptive thinking, and advanced coding capabilities. This expands its utility for complex, long-running agentic tasks. ([Source](https://www.anthropic.com/news/claude-opus-4-6))
- ⭐ **GitHub Integrates Claude Code & OpenAI Codex in Public Preview:** (Feb 02, 2026) A pivotal move embedding leading AI coding agents directly into mainstream developer workflows on GitHub and VS Code for Copilot Pro+ and Enterprise users. This enables direct assignment of agent tasks to major models within the GitHub ecosystem. ([Source](https://github.com/orgs/community/discussions/186179))

### 2026-09-29
- ⭐ **Anthropic Claude Sonnet 5.5 Release:** (Sep 28, 2026) Anthropic announced Claude Sonnet 5.5, offering 30% faster performance and up to 30% cost reduction, now the default Sonnet model on the Anthropic API. This upgrade significantly enhances capabilities for AI-assisted development. [[Source](https://www.anthropic.com/news/claude-sonnet-5-5)]
- ⭐ **OpenAI DevDay 2026 — GPT-6.1 Sol and Dots:** GPT-6.1 Sol delivers near-Astra agentic-coding, computer-use, and professional-work capability at one-fifth of Astra's price ($2/M input, $0.10/M cached, $10/M output), a major step down in the cost of capable agents. DevDay also introduced **Dots** (always-on agents inside ChatGPT) and **Agents API computer use**, extending hosted agent execution beyond chat. ([GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol/), [Dots](https://openai.com/index/introducing-dots/), [Recap](https://openai.com/index/devday-2026-recap/))

### 2026-09-22
- ⭐ **Anthropic Claude Opus 5.5 — flagship 5.5-family model:** Leads agentic coding and knowledge work, performs at the level of Claude Fable 5.1 for most tasks, and costs 40% less to run than Opus 5 on typical workloads. Recorded retroactively on 2026-11-02 after being missed. ([Source](https://www.anthropic.com/claude-opus-5-5))

### 2026-09-17
- ⭐ **OpenAI GPT-6 Astra Launch:** OpenAI's new model brings stronger biological reasoning to its API.
- ⭐ **Anthropic Claude 4 New API Capabilities & Claude Code Beta:** Introduces code execution, MCP connector, Files API, prompt caching, and IDE integrations for Claude Code.

### 2026-09-15
- ⭐ **AI Agent Security Exploits and Detections:** The CrowdStrike demo and Claude cookie exploit reports highlight a rapidly evolving threat landscape for AI agents, pushing the need for advanced security measures and monitoring.
- ⭐ **GitHub Copilot Expands Model Support with GPT-6 Astra and Gemini 3.8 Flash:** The integration of these cutting-edge models significantly enhances Copilot's capabilities, offering developers more powerful and diverse AI assistance directly within their workflow.

### 2026-09-14
- ⭐ **OpenAI Launches Managed Agents API**: Significant for enterprise AI agent development, simplifying deployment and management in corporate environments. (Source: [InfoWorld](https://www.infoworld.com/article/4221163/openai-launches-managed-agents-api-to-simplify-enterprise-ai-agent-development.html))
- ⭐ **GitHub Copilot CLI: HydraFusion Live**: Introduces multi-model orchestration for advanced coding assistance, enhancing code generation. (Source: [GitHub Community Discussions](https://github.com/orgs/community/discussions/206492))
- ⭐ **Anthropic Fable 5.1 and Mythos 5.1 Released**: Anthropic's most advanced models for coding and knowledge work, enhancing efficiency and capability. (Source: [Anthropic News](https://www.anthropic.com/))

### 2026-09-09
- ⭐ **Hermes Agent OAuth Live:** Nous Research launched OAuth for Hermes Agent, enabling 1-click connection to Honcho from Hermes Desktop and the CLI. This significantly streamlines user authentication and integration workflows. (Source: Facebook Group post by Nous Research)

### 2026-09-08
- ⭐ **Anthropic Claude Opus 5 Released:** Major performance and cost efficiency improvements, more than doubling Opus 4.8 on Frontier-Bench v0.1. Crucial for advanced agent task execution.  
  Source: https://thenewstack.io/best-ai-coding-agents-2026-ranked/
- ⭐ **OpenAI GPT-5.6 Family (Sol, Terra, Luna) & Sol Ultra Integration:** New flagship models generally available, with Sol Ultra integrating into the Codex client for cooperative subagents.  
  Source: https://thenewstack.io/best-ai-coding-agents-2026-ranked/
- ⭐ **Claude & OpenAI Codex Agents on GitHub Copilot (Public Preview):** Deep integration into GitHub and VS Code for Pro+ and Enterprise users, enabling direct assignment of agent tasks to major models within development workflows.  
  Source: https://github.blog/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/

### 2026-09-03
- ⭐ **MAI-Code-1.1-Flash rolling out in GitHub Copilot**  
  Microsoft's updated coding model with native vision support (image understanding) and improved performance rolling out across Copilot clients. Replaces MAI-Code-1-Flash on Sep 10.  
  Source: https://www.neowin.net/news/microsoft-releases-mai-code-11-flash-coding-model-to-better-compete-with-chinese-models/
- ⭐ **Claude Fable 5.1 and Mythos 5.1 launched (Sep 1, 2026)**  
  Anthropic's most advanced models for coding and knowledge work now generally available in Claude API, Claude Code, and GitHub Copilot (Fable 5.1).  
  Source: https://www.anthropic.com/claude-fable-and-mythos-5-1

### 2026-09-02
- ⭐ **Copilot code review can approve pull requests — public preview (Sep 1)**  
  Copilot can now submit a counted PR approval against required-approvals rules. Off by default; configurable at enterprise / org / repo level, with per-path controls. Approval dismissed on new commits. First meaningful step toward AI-backed merge gates in GitHub-native workflows.  
  Source: https://github.blog/changelog/2026-09-01-copilot-code-review-can-now-approve-pull-requests

### 2026-08-27
- ⭐ **Anthropic's Model Hardware Standard (MHS) Research Preview:** A significant step towards standardized, safe operation of AI agents with physical devices, broadening the scope of agentic AI.

### 2026-08-24
- ⭐ **MCP Security Alert** — CSA Research published bulletin on MCP auto-execution risks with coding assistants.
- ⭐ **DeepSeek V4-Pro general availability** — Adaptive reasoning profiles, tiered pricing, and API compatibility now widely available.

### 2026-08-11
- ⭐ **Hermes Agent v0.20.0 "The Herald Release" (Aug 3, 2026)**  
  Autonomous functions, flexible Python evaluation, improved safety/conversion tools. Foundation for v0.21.0.  
  Source: https://github.com/NousResearch/hermes-agent/releases/tag/v2026.8.3

### 2026-08-09
- ⭐ **Claude Code Auto Mode becomes default (Aug 14, 2026)**  
  Significant shift toward greater agent autonomy in coding workflows. Auto mode catching 89% of harmful actions vs 13.6% from human review.  
  Source: https://techcrunch.com/2026/08/09/anthropic-is-turning-claude-codes-auto-mode-on-by-default/

### 2026-07 (ongoing)
- ⭐ **MCP specification 2026-07-28** — Stateless protocol (no handshake/sessions), HTTP-native, routable/cacheable/traceable. Updated TypeScript, Python, Go, C# SDKs. Now fully adopted by Cloudflare, Google, and major MCP client implementors.  
  Source: https://blog.modelcontextprotocol.io/posts/2026-07-28/
- ⭐ **Claude Sonnet 5** — Significant performance leap for coding and agent workflows.
- ⭐ **Hermes Desktop public preview (Jun 2, 2026)** — Hermes Agent as a native app for macOS/Windows/Linux.
