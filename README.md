<div align="center">

<img src="banner.png" alt="Tech Radar: a daily log of tech news and tools, checked at the source" width="1200">

<h1>Tech news, checked at the source.</h1>

<p>
  <a href="https://github.com/mkprimestudio/tech-radar"><img src="https://img.shields.io/badge/source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source on GitHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge" alt="License: MIT"></a>
</p>

</div>

Tech Radar is a daily log of tech news and tools worth knowing about: a release, a platform change that breaks things, or a tool worth a look.
Three to five entries a day, newest first, each one linked to its original source and read there before it went in.

## How it is kept

- **Read at the source.** Every entry links to the page it came from, and the entry says what that page says. No copied paragraphs, no numbers I did not read myself.
- **No sponsor links, no affiliate links, no referral codes.** If an entry is here, it is because it was worth knowing, not because someone paid for it.
- **Corrections are edits to the log**, not silent deletions: a wrong entry gets fixed where it stands.
- **The one exception** is the short note from the maintainer at the bottom, which is about my own work.

## Reading it

The whole log is this file, newest first, one `### date` section per day. Watch the repository (Watch, then Custom, then Releases off) if you want the days as they land, or open it whenever you need something to read with coffee.

## The log

### 2027-01-01

- **[Plausible Analytics](https://github.com/plausible/analytics)** — Privacy-first web analytics that needs no cookies and stays small enough to self-host; v3.2.2 is the current release. AGPL-3.0.

- **[Pandoc](https://github.com/jgm/pandoc)** — The universal document converter: markdown, HTML, DOCX, LaTeX, EPUB and dozens more in either direction; 3.15 shipped on 17 December. GPL-2.0.

- **[ShellCheck](https://github.com/koalaman/shellcheck)** — Static analysis for shell scripts that catches quoting bugs, unsafe globs and portability traps before they run; v0.12.0 shipped in December. GPL-3.0.

- **[TeslaMate](https://github.com/teslamate-org/teslamate)** — A self-hosted data logger and dashboard for a Tesla, keeping the driving history on your own server. AGPL-3.0.

- **[Livebook](https://github.com/livebook-dev/livebook)** — Interactive Elixir notebooks for code and data workflows, with charts and collaboration built in; v0.19.13 shipped on 16 December. Apache-2.0.

### 2026-12-31

- **[apple/container](https://github.com/apple/container)** — Apple's tool for running Linux containers in lightweight virtual machines on a Mac, written in Swift and tuned for Apple silicon; v1.8.0 shipped on 15 December. Apache-2.0.

- **[Monica](https://github.com/monicahq/monica)** — A personal CRM that keeps the details of friends, family and business relationships, now pitched as a backend your agents can read from. AGPL-3.0.

- **[Psalm](https://github.com/vimeo/psalm)** — A static analysis tool for PHP that does type inference and taint analysis to find bugs and security holes; 7.61.0 shipped today. MIT.

- **[Peekaboo](https://github.com/openclaw/Peekaboo)** — A macOS CLI and optional MCP server that lets an agent capture screenshots and ask a local or remote vision model what is on screen. MIT.

- **[Gumroad](https://github.com/antiwork/gumroad)** — Gumroad's own storefront codebase, published in the open and still shipping daily; the latest release landed today. MIT.

### 2026-12-30

- **[Horizon](https://github.com/Thysrael/Horizon)** — A personal AI news radar: it pulls a set of sources, ranks them with a model and pushes the short version to you through a webhook, Feishu bot or MCP. MIT.

- **[Hugo](https://github.com/gohugoio/hugo)** — A static site generator written in Go, fast enough to rebuild a large site in seconds; v0.173.2 shipped on 27 December. Apache-2.0.

- **[esbuild](https://github.com/evanw/esbuild)** — An extremely fast JavaScript and CSS bundler that also minifies and transpiles TypeScript and JSX. MIT.

- **[pydantic](https://github.com/pydantic/pydantic)** — Data validation built on Python type hints, the layer most Python APIs and agent tools use to check inputs; v2.14.4 shipped in November. MIT.

- **[ESLint](https://github.com/eslint/eslint)** — The JavaScript linter most projects still run in CI, now on the v10 line with v10.17.0 out on 11 December. MIT.

### 2026-12-29

- **[DBeaver](https://github.com/dbeaver/dbeaver)** — A free universal database tool and SQL client that talks to Postgres, MySQL, SQLite, Oracle, SQL Server, Snowflake and more from one window. Apache-2.0.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** — A distributed, RESTful search and analytics engine, the open fork of Elasticsearch, with dashboards and plugins in sibling repositories. Apache-2.0.

- **[Appwrite](https://github.com/appwrite/appwrite)** — A self-hostable backend for apps and agents in one package: auth, databases, storage, functions, messaging, hosting, realtime and a WAF. BSD-3-Clause.

- **[Solid](https://github.com/solidjs/solid)** — A declarative JavaScript UI library built on fine-grained reactivity, without a virtual DOM. MIT.

- **[optimizerDuck](https://github.com/itsfatduck/optimizerDuck)** — An open-source Windows optimisation and debloat tool covering performance, privacy and startup tweaks. GPL-3.0.

### 2026-12-28

- **[Node.js 26.15.1](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)** — Fixes a critical memory-corruption bug in `JSON.parse()` that affects every earlier 26.x release: a remote unauthenticated attacker who can send JSON can crash the process and, as the project demonstrated, run code on the server. The 24.x and 22.x lines ship older V8 versions and are not affected.

- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** — An unofficial Bitwarden-compatible password server written in Rust, small enough to run on modest hardware. AGPL-3.0.

- **[Ardia](https://github.com/ardia-browser/ardia)** — A free open-source Chromium browser with Arc's sidebar layout, built-in uBlock Origin and a CLI that lets your own agents drive it, on desktop and mobile. GPL-3.0.

- **[dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)** — A terminal UI plugin for the DSH agent harness, installed with one npm command. MIT.

- **[RuView](https://github.com/ruvnet/RuView)** — Turns commodity WiFi signals into presence detection, spatial sensing and vital-sign monitoring without any camera. MIT.

### 2026-12-27

- **[Claude Opus 5.6 and Sonnet 5.6 in Copilot](https://github.blog/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)** — Both are now generally available in GitHub Copilot. Opus 5.6 requires data retention by default so Anthropic's safety classifiers can run; zero data retention is available for eligible enterprise customers. (GitHub Changelog, 21 Dec)

- **[Secret scanning: Anthropic and Baseten detectors](https://github.blog/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)** — Secret scanning now catches Anthropic OAuth tokens and client secrets, Baseten API keys, LogicMonitor SCIM tokens and Stone Pagamentos keys, and push protection blocks Anthropic tokens by default. (GitHub Changelog, 26 Dec)

- **[GitHub Apps trust Actions workflows](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)** — In public preview, a trusted Actions workflow can use its OIDC token to authenticate as a GitHub App, which cuts down on static credentials stored in Actions secrets. (GitHub Changelog, 18 Dec)

- **[dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** — A DeepSeek harness that runs coding agents natively on a phone and can also drive your computer remotely. AGPL-3.0.

- **[claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** — Notes and practices for moving from vibe coding to agentic engineering with Claude Code. MIT.

### 2026-12-26

- **[Transitions.dev](https://github.com/Jakubantalik/transitions.dev)** — A collection of 66+ crafted CSS transitions, each shown as an interactive card, plus a motion skill for agents. Free for personal and commercial use with a custom licence; the tooling is MIT.

- **[Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge)** — Agent skills that turn a request into 2D game art: characters, moves and maps, and small games you can play in the browser. MIT.

- **[Gemini DemoLab](https://github.com/google-gemini/demolab)** — The Gemini team's library of skills, prompts and scripts for building and reproducing their model demos. Apache-2.0.

- **[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — A design-intelligence skill that pushes a coding agent toward professional UI and UX across platforms. MIT.

- **[HexStrike AI](https://github.com/0x4m4/hexstrike-ai)** — An MCP server that lets agents drive 150+ security tools for pentesting and vulnerability discovery. MIT. Use it only on systems you own or are authorised to test.

### 2026-12-25

- **[Immich](https://github.com/immich-app/immich)** — A high-performance, self-hosted photo and video library with mobile apps, usually described as the open alternative to Google Photos. AGPL-3.0.

- **[MLflow](https://github.com/mlflow/mlflow)** — An open-source AI engineering platform for agents, LLMs and classic ML: debug, evaluate, monitor and compare runs, with access control over models and data. Apache-2.0.

- **[echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)** — Turns Echo Dot 2/3 and Echo 2 speakers into local Home Assistant voice satellites: it keeps Amazon's microphone processing and wake word, replaces Alexa with a small local daemon, and needs no cloud. MIT.

- **[Arman VPN Client](https://github.com/armanlife/arman-vpn-client)** — An unofficial Firefox VPN client for Android, Windows, macOS and Linux that signs in with your Mozilla account. GPL-3.0.

- **[Rune](https://github.com/anomalyco/rune)** — A native UI framework that spans Rust, Swift, Kotlin and the web from one codebase. MIT.

### 2026-12-24

- **[LiteLLM](https://github.com/BerriAI/litellm)** — An AI gateway that calls 100+ model APIs through one OpenAI-style interface, with cost tracking, guardrails, load balancing and logging. MIT, except the `litellm/enterprise/` directory which carries its own licence.

- **[pi](https://github.com/earendil-works/pi)** — An agent toolkit from Mario Zechner and Armin Ronacher: a unified LLM API, an agent loop, a terminal UI and a coding-agent CLI in one project. MIT.

- **[sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** — Anthropic's lightweight sandbox that puts filesystem and network restrictions on arbitrary processes at the OS level, without needing a container. Apache-2.0.

- **[monty](https://github.com/pydantic/monty)** — Pydantic's secure Python sandbox written in Rust, built for running code an AI wrote. MIT.

- **[t3code](https://github.com/pingdotgg/t3code)** — Controls Claude Code, Codex and similar agents from any computer or phone. MIT.

### 2026-12-23

- **[Chrome 159 stable](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html)** — Google shipped 159.0.8154.112/.113 for Windows and macOS, and 159.0.8154.112 for Linux, on December 17 with 16 security fixes, one of them critical: a use-after-free in FileAPI. Worth updating if you run anything in Chrome.

- **[jcode](https://github.com/1jehuang/jcode)** — A coding agent harness written in Rust for heavy multi-agent development workflows, with a terminal UI. MIT.

- **[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — A personal trading agent from HKUDS with backtesting and a multi-agent setup. Research tooling, not advice. MIT.

- **[horizon](https://github.com/horizon-rust/horizon)** — Minecraft 26.3 rewritten in Rust, aiming to run the same world on a native engine. LGPL-3.0.

- **[ohmygame](https://github.com/WhiteTowerAI/ohmygame)** — An open-source studio for making games with AI in one app: a game canvas, your own model key, nothing tied to a hosted service. Apache-2.0.

### 2026-12-22

- **[NOCA](https://github.com/NVIDIA/NOCA)** — NVIDIA's open computer-use agent and CLI, which runs desktop, browser and terminal workflows across several isolated machines from one terminal. Apache-2.0.

- **[Reverse API Engineer](https://github.com/kalil0321/reverse-api-engineer)** — Turns a website into a typed API client, driven by Claude Code, Codex, Cursor or OpenCode. MIT.

- **[open-code-review](https://github.com/alibaba/open-code-review)** — Alibaba's code review tool, pairing deterministic pipelines with an LLM agent to leave line-level comments, with built-in rules for null-pointer, thread-safety, XSS and SQL injection issues. Apache-2.0.

- **[OpenHack](https://github.com/openhackai/OpenHack)** — A local AI security scanner that reviews source code and pentests running web apps you are authorised to test. AGPL-3.0.

- **[google/skills](https://github.com/google/skills)** — Google's own set of agent skills for its products and technologies, packaged for coding agents. Apache-2.0.

### 2026-12-21

- **[garak](https://github.com/NVIDIA/garak)** — NVIDIA's open-source vulnerability scanner for LLMs: it probes a model for jailbreaks, data leakage, prompt injection and other failure modes, then reports what got through. Apache-2.0.

- **[GNM](https://github.com/google/GNM)** — Google's open ecosystem of parametric human models and perception stacks, starting with GNM Head, aimed at building realistic 3D heads and faces from a compact set of parameters. Apache-2.0.

- **[VoiceStudio](https://github.com/debpalash/VoiceStudio)** — A fully local alternative to ElevenLabs: voice cloning, voice design, dubbing, dictation, transcription and audiobook creation, running on your own machine. AGPL-3.0.

- **[3FS](https://github.com/deepseek-ai/3FS)** — DeepSeek's distributed file system built for AI training and inference workloads; the vnext branch adds erasure coding and a dedicated KVCache client. MIT.

- **[Mermaid](https://github.com/mermaid-js/mermaid)** — Generates flowcharts, sequence diagrams and mind maps from plain text the way Markdown renders prose; version 13 shipped this week. MIT.

### 2026-12-20

- **[age](https://github.com/FiloSottile/age)** — A small, modern file encryption tool and Go library: short explicit keys, no config options, and composable the way UNIX tools are. BSD-3-Clause.

- **[Gopeed](https://github.com/GopeedLab/gopeed)** — A fast cross-platform download manager for HTTP, BitTorrent, Magnet, HLS, FTP and ed2k, written in Go with a Flutter UI. GPL-3.0.

- **[tailcat](https://github.com/tailscale/tailcat)** — netcat over Tailscale's data plane without the control plane, from Tailscale's own team. BSD-3-Clause.

- **[Basalt](https://github.com/jesdga95/basalt)** — A local inference engine tuned for NVIDIA Blackwell, aimed at running large models on your own GPU. MIT.

- **[Orca](https://github.com/stablyai/orca)** — Runs a fleet of coding bots on the subscription you already pay for (Claude Code, Codex, Grok), on desktop, mobile or a remote runtime. MIT.

### 2026-12-19

- **[Gemini Skills](https://github.com/google-gemini/gemini-skills)** — Google's own library of skills for the Gemini API, SDK and model interactions, made to keep an agent's knowledge of the API current instead of frozen at training time. Apache-2.0.

- **[World Monitor](https://github.com/koala73/worldmonitor)** — An open-source real-time global intelligence dashboard with a REST API and an MCP server, covering geopolitics, conflicts, shipping chokepoints, markets and country risk. AGPL-3.0.

- **[Argus](https://github.com/Ray-lea/Argus)** — A modern Windows task manager written in Rust with GPUI, presented as a faster and more detailed replacement for the built-in one. AGPL-3.0.

- **[Unity Catalog](https://github.com/unitycatalog/unitycatalog)** — An open, multi-modal catalog for data and AI assets, with a format- and engine-agnostic interface over tables, files and models. Apache-2.0.

- **[Decepticon](https://github.com/BitterSecurity/Decepticon)** — An autonomous hacking agent built for red-team and penetration-testing work. Apache-2.0. Only point it at systems you own or are authorised to test.

### 2026-12-18

- **[Anarlog](https://github.com/fastrepl/anarlog)** — A local-first AI notepad for meetings: no bot joins the call, notes live in a local SQLite file, and you bring your own model key. A native Rust/GPUI alternative to Granola. MIT.

- **[Cinetic](https://github.com/Leonxlnx/cinetic)** — A motion design skill for coding agents: give the agent a brief and it writes the script, animates the artwork, cuts to music and exports the film, handing back the code to change it. MIT.

- **[openpilot](https://github.com/commaai/openpilot)** — An operating system for robotics, used today to upgrade driver assistance on more than 300 supported car models. MIT.

- **[GPUI](https://github.com/zed-industries/gpui)** — A GPU-accelerated UI framework for Rust that mixes immediate and retained modes, and the framework the Zed editor is built on. Apache-2.0.

- **[Superpowers](https://github.com/obra/superpowers)** — A software development methodology for coding agents built from small composable skills, covering the work from idea and planning through implementation and review. MIT.

### 2026-12-17

- **[Hindsight](https://github.com/hindsightai/hindsight)** — An agent memory system built around learning over time rather than only recalling past conversations, which is where most memory layers stop. MIT.

- **[WaCRM](https://github.com/ArnasDon/wacrm)** — A self-hostable WhatsApp CRM template: shared inbox, contacts, sales pipelines, broadcasts and no-code automations, meant to be forked, rebranded and hosted yourself. MIT.

- **[Rusty Teams](https://github.com/danieldaeschle/rusty-teams)** — A native, fast Microsoft Teams chat client for the desktop, offered as a lighter alternative to the official app. MIT.

- **[Passenger](https://github.com/Zaneris/passenger)** — An open-source C# and .NET IDE for Windows, macOS and Linux: a Roslyn-based editor, a debugger with Hot Reload, a CPU and memory profiler, XAML tooling and an MCP server for coding agents. MIT.

- **[MiniMax Code](https://github.com/MiniMax-AI/minimax-code)** — An open-source agentic coding harness with a local runtime: a terminal TUI, a headless CLI, TypeScript and Python SDKs, and an ACP server. MIT.

### 2026-12-16

- **[HyperFrames](https://github.com/heygen-com/hyperframes)** — HeyGen's open-source video editor: write HTML and render MP4, or edit and remake existing footage from Claude Code, Codex or their free Studio app. Apache-2.0.

- **[Trivy](https://github.com/aquasecurity/trivy)** — A scanner that finds vulnerabilities, misconfigurations, secrets and SBOMs across containers, Kubernetes, repositories and clouds. Apache-2.0.

- **[Archify](https://github.com/tt-a1i/archify)** — An agent skill that turns an idea, a plan or a codebase into an interactive diagram or a one-page answer, with ten diagram types and PR walkthroughs. Apache-2.0.

- **[Flectar Mail](https://github.com/flectar/mail)** — A native mail client written in Rust for Windows, macOS, Linux, Android and iOS, with IMAP, JMAP, calendar and contacts; its README says it idles at around 20 MB of private memory. AGPL-3.0.

- **[Skills for Real Engineers](https://github.com/mattpocock/skills)** — A set of small, composable skills for coding agents, written for engineers building real applications instead of handing the whole process to a framework. MIT.

### 2026-12-15

- **[Magnitude](https://github.com/magnitudedev/magnitude)** — An inference engine that splits a model across GPU, RAM and SSD so large models run on an ordinary Mac or PC, on Apple Silicon, NVIDIA, AMD, Intel, or a CPU alone. Apache-2.0.

- **[Unsloth](https://github.com/unslothai/unsloth)** — Now a desktop app for running and training models locally, with support listed for GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4 and FLUX. Apache-2.0.

- **[OpenCLI](https://github.com/jackwener/OpenCLI)** — Turns a website into CLI commands and drives the Chrome you are already signed into for coding agents (Claude Code, Cursor, MCP), with more than 170 site adapters built in. Apache-2.0.

- **[LangBot](https://github.com/langbot-app/LangBot)** — Runs AI bots inside chat platforms: Discord, Slack, Telegram, LINE, WhatsApp, WeChat, Feishu, QQ and Matrix, wired to ChatGPT, DeepSeek, Claude, Gemini, Ollama, Dify or n8n. Apache-2.0.

- **[LibreDesk](https://github.com/abhinavxd/libredesk)** — A self-hosted customer support desk in a single binary: email, live chat and WhatsApp in one inbox, described by its authors as a lighter alternative to Intercom, Zendesk and Chatwoot. AGPL-3.0.

### 2026-12-14

- **[Microsoft Freehand](https://github.com/microsoft/FreeHand)** — Microsoft's open-source agent harness, built on the claim that preset workflows help weaker models and hold back frontier ones. It ships one `bash` tool, a prompt of about 200 words, and lets the model manage its own context. It is alpha and has no sandbox, so commands run with your permissions and nothing asks first; the README says to use a container or VM for code you do not trust. MIT licensed.

- **[Context Mode](https://github.com/mksglu/context-mode)** — A local plugin for coding agents that keeps tool output out of the context window: output goes to a sandbox and is searched with SQLite FTS5 instead of sitting in the conversation. It covers Claude Code, Codex, Gemini CLI, Copilot CLI and several other agents, and the author says it collects no telemetry. Worth knowing before you install: the licence is Elastic 2.0, which is source-available, not OSI open source.

- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — A coding-agent skill that audits a repository in phases with sub-agents that try to reproduce findings in a sandbox, then re-checks each change in CI against that baseline. The README is unusually honest about limits: a medium repository takes about 1 to 2.5 hours and 17 to 51 dollars at medium effort, findings are leads from reading the code rather than proof, and two runs find different defects. MIT licensed.

- **[Android 18 Beta 1](https://developer.android.com/about/versions/18/behavior-changes-18)** — One change that will bite apps opening web content: if you target Android 18 (`targetSdkVersion 38`), WebView now blocks `content://` URIs by default, because `getAllowContentAccess()` flips from true to false. Loading a content URI, or embedding one in HTML, fails with `ERR_ACCESS_DENIED` until the app calls `setAllowContentAccess(true)` itself. The same target level is also set to turn down the legacy Camera1 API.

---

---

## From the maintainer

I build [Piclabs](https://piclabs.app), a set of browser tools that run on your device instead of a server. No relation to the entries above.

## License

MIT, see [`LICENSE`](LICENSE).
