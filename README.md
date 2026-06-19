<h1 align="center">Awesome Claude Code Skills</h1>

<p align="center">
  <img width="1280" alt="Claude Code Skills Banner" src="https://img.shields.io/badge/⚡_Claude_Code_Skills-Plugins_Hooks_Workflows-blue?style=for-the-badge&labelColor=1a1a2e&color=16213e">
</p>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome" />
  </a>
  <a href="https://makeapullrequest.com">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  </a>
  <a href="https://creativecommons.org/publicdomain/zero/1.0/">
    <img src="https://img.shields.io/badge/License-CC0_1.0-blue.svg?style=flat-square" alt="License: CC0" />
  </a>
</p>

<p align="center">
  <a href="https://twitter.com/composio">
    <img src="https://img.shields.io/badge/Follow on X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X" />
  </a>
  <a href="https://www.linkedin.com/company/composiohq/">
    <img src="https://img.shields.io/badge/Follow on LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="Follow on LinkedIn" />
  </a>
  <a href="https://discord.com/invite/composio">
    <img src="https://img.shields.io/badge/Join Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" />
  </a>
</p>

A curated list of the best skills, plugins, hooks, slash commands, and agent orchestrators for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

> **Unlike other lists that dump 1000+ links, this one is selectively curated.** Every entry has been reviewed for quality, maintenance, and real-world usefulness.

---

## Contents

- [What Are Claude Code Skills?](#what-are-claude-code-skills)
- [Skills](#skills)
  - [Full-Stack Development](#full-stack-development)
  - [Security & Code Auditing](#security--code-auditing)
  - [Scientific & Research](#scientific--research)
  - [DevOps & Infrastructure](#devops--infrastructure)
  - [Content & Writing](#content--writing)
  - [Domain-Specific](#domain-specific)
- [Plugins](#plugins)
  - [Context & Memory](#context--memory)
  - [Orchestration & Multi-Agent](#orchestration--multi-agent)
  - [Monitoring & Status](#monitoring--status)
  - [IDE Integrations](#ide-integrations)
  - [Utility](#utility)
- [Hooks](#hooks)
- [Slash Commands](#slash-commands)
- [Workflows & Knowledge Guides](#workflows--knowledge-guides)
- [Marketplaces & Collections](#marketplaces--collections)
- [Getting Started](#getting-started)
- [Official Resources](#official-resources)
- [Contributing](#contributing)

## What Are Claude Code Skills?

Claude Code Skills are model-controlled configurations (files, scripts, resources) that enable Claude Code to perform specialized tasks. Skills let you teach Claude Code how to handle specific workflows — from security auditing to DevOps to scientific research — in a repeatable, standardized way.

## Skills

### Full-Stack Development

- [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) - Performance optimization system with skills, instincts, memory, security. Works across Claude Code, Codex, Gemini CLI, Cursor.
- [Superpowers](https://github.com/obra/superpowers) - Core competencies for software engineering — planning, reviewing, testing, debugging. Well-organized and adaptable.
- [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin) - Agents, skills, commands built around turning past mistakes into lessons. Pragmatic, well-designed. *11K+ stars*
- [Claude Codex Settings](https://github.com/fcakyon/claude-codex-settings) - Well-organized plugins for GitHub, Azure, MongoDB, Tavily, Playwright. Clear and not overly-opinionated.
- [Fullstack Dev Skills](https://github.com/jeffallan/claude-skills) - 65 specialized skills covering full-stack development. Includes `/common-ground` command for surfacing hidden assumptions.
- [Claude Code Agents](https://github.com/undeadlist/claude-code-agents) - E2E development workflow with parallel auditors, automated fix cycles, and browser-based QA.
- [AgentSys](https://github.com/avifenesh/agentsys) - Workflow automation — PR management, code cleanup, drift detection, multi-agent review. Thousands of tests.
- [Context Engineering Kit](https://github.com/NeoLabHQ/context-engineering-kit) - Advanced context engineering techniques with minimal token footprint.
- [TÂCHES Resources](https://github.com/glittercowboy/taches-cc-resources) - Balanced sub-agents, skills, and commands with strong meta-skills like skill-auditor and hook creation.
- [GSD (Get Shit Done)](https://github.com/gsd-build/get-shit-done) - Lightweight meta-prompting and spec-driven development system by TÂCHES.

### Security & Code Auditing

- [Trail of Bits Security Skills](https://github.com/trailofbits/skills) - Professional security-focused skills — CodeQL, Semgrep, variant analysis, fix verification, differential review.
- [Trail of Bits Curated](https://github.com/trailofbits/skills-curated) - Community-vetted Claude Code plugin marketplace by Trail of Bits.
- [Parry](https://github.com/vaporif/parry) - Prompt injection scanner for Claude Code hooks. Scans inputs/outputs for injection attacks, secrets, exfiltration.
- [Dippy](https://github.com/ldayton/Dippy) - Auto-approve safe bash commands via AST parsing, prompt for destructive ops. Works with Claude Code, Gemini CLI, Cursor.

### Scientific & Research

- [Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills) - Ready-to-use skills for research, science, engineering, analysis, finance, writing. Remarkably thorough.
- [Claude Mountaineering Skills](https://github.com/dreamiurg/claude-mountaineering-skills) - Automates mountain route research — aggregates from 10+ sources with weather, avalanche, and trip reports.
- [Equity Research Plugin](https://github.com/quant-sentiment-ai/claude-equity-research) - Institutional-grade equity research directly from Claude Code. *388+ stars*

### DevOps & Infrastructure

- [HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills) - Official HashiCorp skills and plugins for Terraform, Vault, Consul, Nomad. *484+ stars*
- [cc-devops-skills](https://github.com/akin-ozer/cc-devops-skills) - Detailed DevOps skills — validations, generators, shell scripts for IaC on any platform.
- [pg-aiguide](https://github.com/timescale/pg-aiguide) - MCP server + Claude plugin for Postgres skills and documentation. *1.6K+ stars*
- [Golang Skills](https://github.com/samber/cc-skills-golang) - Collection of Golang agentic skills for Claude Code. *268+ stars*

### Content & Writing

- [Book Factory](https://github.com/robertguss/claude-skills) - Pipeline replicating traditional publishing infrastructure for nonfiction book creation.
- [Web Assets Generator](https://github.com/alonw0/web-asset-generator) - Generate favicons, PWA icons, social media meta images. Handles resizing, text-to-image, HTML meta tags.

### Domain-Specific

- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Design intelligence for building professional UI/UX across multiple platforms.
- [MCP Unity](https://github.com/CoderGamester/mcp-unity) - MCP plugin to connect with Unity Editor — for Cursor, Claude Code, and other AI tools. *1.5K+ stars*
- [Notion Plugin](https://github.com/makenotion/claude-code-notion-plugin) - Connect Claude Code to Notion. Official from Notion. *274+ stars*
- [read-only-postgres](https://github.com/jawwadfirdousi/agent-skills) - Read-only PostgreSQL query skill with strict validation, timeouts, and row limits.
- [E-commerce Skills](https://github.com/nexscope-ai/eCommerce-Skills) - Product research, marketing automation, supply chain optimization.
- [Nano Banana 2](https://github.com/kingbootoshi/nano-banana-2-skill) - AI image generation CLI powered by Gemini 3 Pro with green screen, reference images, style transfer. *252+ stars*
- [NotFair](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for [SEO](https://github.com/nowork-studio/NotFair/tree/main/seo), [Google Ads](https://github.com/nowork-studio/NotFair/tree/main/google-ads), and [Meta Ads](https://github.com/nowork-studio/NotFair/tree/main/meta-ads). Connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP. *2.9K+ stars*

## Plugins

### Context & Memory

- [claude-mem](https://github.com/thedotmack/claude-mem) - Auto-captures everything Claude does, compresses with AI, injects context into future sessions. *40K+ stars*
- [Ars Contexta](https://github.com/agenticnotetaking/arscontexta) - Generates individualized knowledge systems from conversations. *2.8K+ stars*
- [Homunculus](https://github.com/humanplane/homunculus) - Watches how you work, learns patterns, and evolves itself to match your style.
- [Claudian (Obsidian)](https://github.com/YishenTu/claudian) - Embeds Claude Code as an AI collaborator in your Obsidian vault. *5K+ stars*

### Orchestration & Multi-Agent

- [Claude Octopus](https://github.com/nyldn/claude-octopus) - Multi-LLM orchestration — 8 providers (Codex, Gemini, Claude, Perplexity, OpenAI, and more). *2K+ stars*
- [Cartographer](https://github.com/kingbootoshi/cartographer) - Maps and documents codebases of any size using parallel AI subagents. *524+ stars*
- [Adversarial Spec](https://github.com/zscole/adversarial-spec) - Iteratively refines product specs by debating between multiple LLM personas. *513+ stars*
- [Smart Ralph](https://github.com/tzachbon/smart-ralph) - Spec-driven development with smart compaction, combining Ralph Wiggum loop with intelligent context management.
- [Ruflo](https://github.com/ruvnet/ruflo) - Agent orchestration platform — multi-agent swarms, RAG, distributed swarm intelligence.

### Monitoring & Status

- [Claude HUD](https://github.com/jarrodwatts/claude-hud) - Shows context usage, active tools, running agents, and cost tracking in real-time. *12.8K+ stars*
- [Claude Dashboard](https://github.com/uppinote20/claude-dashboard) - Comprehensive status line with context usage, API rate limits, and cost tracking.
- [Claude ESP](https://github.com/phiat/claude-esp) - Go-based TUI streaming Claude Code's hidden output (thinking, tool calls, subagents) to a separate terminal.
- [Claude Notifications](https://github.com/777genius/claude-notifications-go) - Cross-platform smart notifications — 6 types, click-to-focus, 1-line install. *379+ stars*

### IDE Integrations

- [IDEA Claude Code GUI](https://github.com/zhukunpenglinyutong/idea-claude-code-gui) - JetBrains IDEA plugin for Claude Code GUI integration. *2.1K+ stars*
- [CC Switch](https://github.com/farion1231/cc-switch) - Cross-platform desktop tool for Claude Code, Codex, OpenCode, OpenClaw & Gemini CLI.
- [OpenCode Claude Auth](https://github.com/griffinmartin/opencode-claude-auth) - Use your existing Claude Code credentials in OpenCode — no separate login. *458+ stars*

### Utility

- [Call Me](https://github.com/ZeframLou/call-me) - Minimal plugin that lets Claude Code call you on the phone when it needs attention. *2.5K+ stars*
- [Claude TMUX](https://github.com/nielsgroen/claude-tmux) - Manage Claude Code within tmux — popup for all instances, quick switching, status monitoring.
- [Serena](https://github.com/oraios/serena) - Coding agent toolkit with semantic retrieval and editing (MCP server + integrations).
- [Sudocode](https://github.com/sudocode-ai/sudocode) - Lightweight agent orchestration dev tool. Lives in your repo, integrates with spec frameworks.

## Hooks

- [Claude Code Infrastructure Showcase](https://github.com/diet103/claude-code-infrastructure-showcase) - Innovative approach using hooks for intelligent skill activation based on context.
- [Parry](https://github.com/vaporif/parry) - Prompt injection scanner — detects attacks, secrets, and data exfiltration in tool inputs/outputs.

## Slash Commands

- [Claude Code Plugins Plus Skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) - 340 plugins + 1367 agent skills with CCPI package manager. *1.7K+ stars*
- [Claude Code PM](https://github.com/automazeio/ccpm) - Project management workflow — numerous specialized agents, slash-commands, strong docs.
- [Codex Skill](https://github.com/skills-directory/skill-codex) - Prompt Codex from Claude Code — infers model, reasoning effort, sandboxing from your prompt.

## Workflows & Knowledge Guides

- [Claude Code Tips](https://github.com/ykdojo/claude-code-tips) - 45 tips for getting the most out of Claude Code, basics to advanced. *6.7K+ stars*
- [AB Method](https://github.com/ayoubben18/ab-method) - Spec-driven workflow transforming large problems into focused, incremental missions using subagents.
- [Agentic Workflow Patterns](https://github.com/ThibautMelen/agentic-workflow-patterns) - Comprehensive collection of agentic patterns from Anthropic docs with Mermaid diagrams.
- [Claude Code Best Practice](https://github.com/shanraisshan/claude-code-best-practice) - Practice made Claude perfect — best practices collection.
- [Claude Code Docs Mirror](https://github.com/ericbuess/claude-code-docs) - Mirror of Anthropic documentation, updated every few hours.
- [Learn Claude Code](https://github.com/shareAI-lab/learn-claude-code) - Build a nano Claude Code–like agent harness from scratch.

## Marketplaces & Collections

- [awesome-claude-code (hesreallyhim)](https://github.com/hesreallyhim/awesome-claude-code) - The OG curated list — selectively curated with editorial reviews. *32K+ stars*
- [Antigravity Awesome Skills](https://github.com/sickn33/antigravity-awesome-skills) - 1,304+ installable skills for Claude Code, Cursor, Codex CLI, Gemini CLI, and more.
- [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official) - Official Anthropic-managed directory of high quality plugins. *14.5K+ stars*
- [Awesome Agent Skills (VoltAgent)](https://github.com/VoltAgent/awesome-agent-skills) - 1,000+ skills from official dev teams and community.
- [Awesome Claude Code Subagents (VoltAgent)](https://github.com/VoltAgent/awesome-claude-code-subagents) - 127+ specialized subagents covering a wide range of development use cases.
- [Awesome Claude Plugins (Composio)](https://github.com/ComposioHQ/awesome-claude-plugins) - Curated list of plugins — commands, agents, hooks, MCP servers. *1.2K+ stars*
- [Awesome Claude Skills (Composio)](https://github.com/ComposioHQ/awesome-claude-skills) - The original awesome skills list with 78 Composio app automations. *40K+ stars*
- [BuildWithClaude](https://github.com/davepoon/buildwithclaude) - Hub for Skills, Agents, Commands, Hooks, Plugins, and Marketplace collections.
- [Claude Skills (alirezarezvani)](https://github.com/alirezarezvani/claude-skills) - 192+ skills & agent plugins compatible with 8+ coding agent platforms. *6.8K+ stars*
- [N-Skills](https://github.com/numman-ali/n-skills) - Curated plugin marketplace for Claude Code, Codex, and openskills.
- [Superpowers Skills (Community)](https://github.com/obra/superpowers-skills) - Community-editable skills for the Superpowers plugin. *578+ stars*

---

## Getting Started

### Using Skills in Claude Code

1. Place the skill in your project's `.claude/skills/` directory:
   ```bash
   mkdir -p .claude/skills/
   cp -r skill-name .claude/skills/
   ```

2. Or install globally:
   ```bash
   mkdir -p ~/.config/claude-code/skills/
   cp -r skill-name ~/.config/claude-code/skills/
   ```

3. Start Claude Code — skills load automatically.

### Installing Plugins

```bash
claude plugin marketplace add author/plugin-name
claude plugin install plugin-name
```

---

## Official Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) — Official Anthropic docs
- [Claude Code Skills Spec](https://docs.anthropic.com/en/docs/claude-code/skills) — How to build skills
- [Claude Code Plugins Spec](https://docs.anthropic.com/en/docs/claude-code/plugins) — Plugin development guide
- [Claude Code Hooks Spec](https://docs.anthropic.com/en/docs/claude-code/hooks) — Hook development guide
- [Agent Skills Blog Post](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) — Engineering deep dive

---

## Contributing

Contributions welcome!

### Criteria

- ✅ Well-documented and maintained
- ✅ Does something unique (not already covered)
- ✅ Updated within last 3 months (exceptions for stable tools)
- ✅ Generally 50+ stars (exceptional new projects accepted)
- ❌ No abandoned projects
- ❌ No forks with no meaningful changes

### How to Submit

1. Fork this repo
2. Add your entry: `[Name](url) - Description.`
3. Submit a PR

---

<p align="center">
  <b>Build skills that ship, not skills that demo</b>
</p>

<p align="center">
  <a href="https://platform.composio.dev/?utm_source=Github&utm_content=ClaudeCodeSkills">
    <img src="https://img.shields.io/badge/Get_Started_Free-4F46E5?style=for-the-badge" alt="Get Started"/>
  </a>
</p>

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
