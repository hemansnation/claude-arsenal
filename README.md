# claude-arsenal

![Maintained](https://img.shields.io/badge/maintained-yes-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Last Updated](https://img.shields.io/badge/updated-April%202026-orange?style=flat-square)
![Compatible](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI-purple?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

**A curated, open-source index of Claude skills for AI engineers and AI leaders building alone.**

This is not a prompt library. These are skills: reusable, installable instruction files that tell Claude exactly how to do a specific job. You install a skill once. Claude follows it in every session after that. No re-explaining. No re-configuring. Just consistent, high-quality output.

This repo is a living index. It grows. Come back when you hit a new problem.

---

## Table of Contents

- [What Is a Claude Skill](#what-is-a-claude-skill)
- [How to Install a Skill](#how-to-install-a-skill)
- [Compatible Agents](#compatible-agents)
- [Section 1: Meta and Workspace Skills](#section-1-meta-and-workspace-skills)
- [Section 2: Planning and Architecture Skills](#section-2-planning-and-architecture-skills)
- [Section 3: Code Development Skills](#section-3-code-development-skills)
- [Section 4: Security and Safety Skills](#section-4-security-and-safety-skills)
- [Section 5: DevOps and Tooling Skills](#section-5-devops-and-tooling-skills)
- [Section 6: Frontend and Design Skills](#section-6-frontend-and-design-skills)
- [Section 7: Business, Marketing, and Growth Skills](#section-7-business-marketing-and-growth-skills)
- [Section 8: Data, AI, and Research Skills](#section-8-data-ai-and-research-skills)
- [Section 9: Multi-Agent and Automation Skills](#section-9-multi-agent-and-automation-skills)
- [Master Repositories](#master-repositories)
- [The Lone Wolf Install Order](#the-lone-wolf-install-order)
- [Quick Reference by Role](#quick-reference-by-role)
- [Contributing](#contributing)
- [License](#license)

---

## What Is a Claude Skill

A Claude skill is a folder with a file called `SKILL.md` inside it.

That file holds a process. It tells Claude the steps to follow, what rules to enforce, what to never do, and what good output looks like. Think of it like a training manual for a new employee. You write it once. Every time Claude starts a task, it reads the manual first.

Without skills, Claude starts fresh every session. It does not remember your stack, your standards, or your preferences.

With skills, it does.

---

## How to Install a Skill

Most skills install with one command:

```bash
npx skills@latest add AUTHOR/REPO/SKILL-NAME
```

Example:

```bash
npx skills@latest add mattpocock/skills/tdd
```

Some skills use a plugin system:

```bash
/plugin marketplace add REPO-NAME
/plugin install SKILL-NAME@REPO-NAME
```

Some skills are added manually. Clone the repo and copy the skill folder into your `.claude/skills/` directory.

Each entry in this index includes the exact install command and the verified GitHub link.

---

## Compatible Agents

The same `SKILL.md` format works across all major coding agents.

| Agent | Supported |
|---|---|
| Claude Code | Yes |
| Cursor | Yes |
| OpenAI Codex CLI | Yes |
| Gemini CLI | Yes |
| Antigravity IDE | Yes |
| GitHub Copilot | Yes |
| Windsurf | Yes |
| OpenCode | Yes |

---

## Before You Install Anything

Read this once.

Install the **Meta Skills first** (Section 1). They set up the workspace so every other skill works better. If you skip this section, you will spend more time fixing broken skills than using them.

After that, install in this order based on what you are doing today:

- Starting a new project? Go to Sections 1 and 2.
- Writing code? Go to Sections 3 and 4.
- Launching a product? Go to Section 7.
- Stuck on a bug? Go to Skills 24 and 26.
- Building a company alone? Go to Section 9.

---

## Section 1: Meta and Workspace Skills

**Install these first. They make everything else work.**

These skills give Claude the ability to build new skills, manage your workspace, and stay consistent across sessions. Most developers skip this section. That is why they get inconsistent output.

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 1 | Skill Creator | Benchmarks Claude on your task, then helps you write a `SKILL.md` from real test runs | `npx skills@latest add anthropics/skills/skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) |
| 2 | Write a Skill | Cleans up a rough skill draft with proper structure and progressive disclosure so it does not break over time | `npx skills@latest add mattpocock/skills/write-a-skill` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/write-a-skill) |
| 3 | Ubiquitous Language | Extracts a shared glossary from your conversation before any code is written, so every word means the same thing across your codebase, docs, and prompts | `npx skills@latest add mattpocock/skills/ubiquitous-language` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/ubiquitous-language) |
| 4 | Context Engineering Kit | Reduces context size and token cost while keeping the information that matters | Manual install | [muratcankoylan/agent-skills-for-context-engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering) |
| 5 | Skill Seekers | Converts any documentation website, GitHub repo, or PDF into a Claude skill in minutes | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 6 | Find Skills | Community marketplace with thousands of skills sorted by use case. Search before you build. | Browse only | [skillsmp.com](https://skillsmp.com) |
| 7 | Prompt Engineering Patterns | Teaches Claude widely-used prompt engineering techniques and Anthropic best practices | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 8 | Humanizer | Removes AI writing patterns from text and rewrites in a natural human voice | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 9 | CLAUDE.md Cognitive Architecture | A plain-text convention that gives Claude persistent memory and consistent behavior across every session. Zero dependencies. | Manual setup | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |
| 10 | Skill Auditor | Audits your installed skills, finds duplicates, checks for conflicts, and outputs a clean list | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |

---

## Section 2: Planning and Architecture Skills

**Use these before writing a single line of code.**

Most rework happens because someone skipped the planning step. These skills force the right questions upfront so Claude builds what you actually need.

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 11 | Grill Me | Asks relentless clarifying questions about your plan, one at a time, until every edge case is resolved | `npx skills@latest add mattpocock/skills/grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/grill-me) |
| 12 | Write a PRD | Creates a Product Requirements Document through an interactive interview plus codebase exploration, filed as a GitHub issue | `npx skills@latest add mattpocock/skills/write-a-prd` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/write-a-prd) |
| 13 | PRD to Plan | Turns a PRD into a multi-phase implementation plan using vertical slices, ordered to reduce integration risk | `npx skills@latest add mattpocock/skills/prd-to-plan` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/prd-to-plan) |
| 14 | PRD to Issues | Breaks a PRD into independently workable GitHub issues with clear blocking relationships | `npx skills@latest add mattpocock/skills/prd-to-issues` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/prd-to-issues) |
| 15 | Design an Interface | Generates 3 to 5 radically different interface designs using parallel sub-agents so you can pick the right one | `npx skills@latest add mattpocock/skills/design-an-interface` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/design-an-interface) |
| 16 | Request Refactor Plan | Creates a safe, step-by-step refactor plan with atomic commits through a user interview, filed as a GitHub issue | `npx skills@latest add mattpocock/skills/request-refactor-plan` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/request-refactor-plan) |
| 17 | Brainstorming | Turns a raw idea into a detailed flow and architecture through Socratic questioning before implementation begins | Manual install | [obra/superpowers](https://github.com/obra/superpowers) |
| 18 | Software Architecture | Enforces Clean Architecture and SOLID principles when designing any new system | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 19 | YC Office Hours | Runs the six questions Y Combinator uses to pressure-test any product before you build it | `npx skills@latest add garrytan/office-hours` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 20 | CEO Plan Review | Reviews your project plan the way a founder would: scope, risk, resource allocation, and strategic alignment | `npx skills@latest add garrytan/plan-ceo-review` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 21 | Engineering Manager Review | Locks in architecture, data flow, diagrams, edge cases, and test coverage before Claude writes any code | `npx skills@latest add garrytan/plan-eng-review` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 22 | Design Consultation | Builds a complete design system from scratch with creative options and realistic product mockups | `npx skills@latest add garrytan/design-consultation` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |

---

## Section 3: Code Development Skills

**These turn Claude into a disciplined engineering partner, not a code autocomplete toy.**

The gap between a junior and senior engineer is not speed. It is discipline. Tests first. Root cause before fix. Review before merge. These skills enforce that discipline automatically.

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 23 | TDD | Enforces a strict test-first, red-green-refactor loop. Failing tests before code. Always. | `npx skills@latest add mattpocock/skills/tdd` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/tdd) |
| 24 | Triage Issue | Investigates a bug by exploring the codebase, identifies the root cause, and files a fix plan as a GitHub issue | `npx skills@latest add mattpocock/skills/triage-issue` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/triage-issue) |
| 25 | QA | Runs a full quality pass over a feature before every PR and surfaces edge cases with blocking relationships | `npx skills@latest add mattpocock/skills/qa` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/qa) |
| 26 | Systematic Debugging | A four-phase debugging method that forbids random edits. Reproduce, narrow, fix, verify. In that order. | Manual install | [obra/superpowers](https://github.com/obra/superpowers) |
| 27 | Code Review | Systematic review covering security, performance, error handling, and architecture before any merge | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 28 | Auto-Commit Messages | Reads your staged diff and generates a conventional commit message with type, scope, and body | `npx skills@latest add anthropics/skills/auto-commit` | [anthropics/skills](https://github.com/anthropics/skills) |
| 29 | Improve Codebase Architecture | Scans your codebase for structural problems and proposes refactor strategies with risk and effort estimates | `npx skills@latest add mattpocock/skills/improve-codebase-architecture` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/improve-codebase-architecture) |
| 30 | Simplification Cascade | Identifies convoluted logic and rewrites it into smaller, composable pieces. Best for old "god functions" nobody touches. | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 31 | Change Log Generator | Reads your git commits and produces a clean, human-readable change log for releases | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 32 | React Best Practices | Enforces Vercel and Next.js style React patterns across every component Claude writes | `npx skills@latest add vercel-labs/web-interface-guidelines` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 33 | Fullstack Dev Skills | 65 specialized skills for full-stack development with a command that surfaces Claude's hidden assumptions about your project | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 34 | Scaffold Exercises | Creates exercise directory structures with problems, solutions, and explainers. Use for courses and team onboarding. | `npx skills@latest add mattpocock/skills/scaffold-exercises` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/scaffold-exercises) |
| 35 | API Documentation Generator | Reads your API routes and generates OpenAPI and Swagger docs with examples, error codes, and auth requirements | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 36 | Design Review | Audits your UI visually, rates each design dimension from 0 to 10, flags AI-generated patterns, and fixes issues with atomic commits | `npx skills@latest add garrytan/design-review` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 37 | Superpowers | Full suite of battle-tested skills covering TDD, debugging, refactoring, code review, and the full software delivery lifecycle | `/plugin marketplace add obra/superpowers-marketplace` | [obra/superpowers](https://github.com/obra/superpowers) |
| 38 | Compound Engineering | Turns past mistakes into structured lessons that improve Claude's future output on your project | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |

---

## Section 4: Security and Safety Skills

**Security is the thing that kills your reputation overnight. Install these before you ship anything.**

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 39 | Git Guardrails | Blocks dangerous git commands before they run: `push --force`, `reset --hard`, `clean`. Non-negotiable on production repos. | `npx skills@latest add mattpocock/skills/git-guardrails-claude-code` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/git-guardrails-claude-code) |
| 40 | OWASP Security | OWASP Top 10 for 2025 and Agentic AI security guidelines with code review checklists for 20+ languages | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 41 | Varlock | Secure environment variable management. Secrets never appear in Claude sessions, terminal logs, or git commits. | Manual install | [wrsmith108/varlock-claude-skill](https://github.com/wrsmith108/varlock-claude-skill) |
| 42 | Sanitize | Detects and redacts PII from text files across 15 categories including SSNs, credit cards, and API keys. All processing runs locally. | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 43 | Trail of Bits Security Skills | Professional security skills for static analysis with CodeQL and Semgrep, variant analysis, and fix verification | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 44 | Ironclaw Agent Guard | Reviews risky tool calls, detects prompt injection, redacts secrets, and creates audit logs for agentic workflows | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 45 | Dependency Auditor | Scans your `package.json` for outdated, vulnerable, or abandoned packages and outputs a prioritized fix list | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 46 | Setup Pre-Commit | Sets up Husky pre-commit hooks with lint-staged, Prettier, type checking, and tests. Run on every new repo. | `npx skills@latest add mattpocock/skills/setup-pre-commit` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/setup-pre-commit) |
| 47 | Cybersecurity Skills | 753 cybersecurity skills across 38 domains mapped to MITRE ATT&CK including cloud security, red teaming, and threat intelligence | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 48 | Defense in Depth | Multi-layered security framework for production AI applications that handle real user data | Manual install | [obra/superpowers](https://github.com/obra/superpowers) |

---

## Section 5: DevOps and Tooling Skills

**Set these up once and forget them. They run so your attention can go elsewhere.**

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 49 | Git Work Trees | Manages safe feature development on isolated branches without touching your main project | Manual install | [mattpocock/skills](https://github.com/mattpocock/skills) |
| 50 | GitHub Triage | Triages incoming GitHub issues automatically: labels, categorizes, and routes to the right epic | `npx skills@latest add mattpocock/skills/github-triage` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/github-triage) |
| 51 | Playwright | Controls a real browser for UI regression checks, funnel walkthroughs, and end-to-end test automation | Manual install | [microsoft/playwright](https://github.com/microsoft/playwright) |
| 52 | Webapp Testing | Structured toolkit for testing local web applications using Playwright with Claude as the test engineer | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 53 | PostgreSQL Read-Only | Executes safe, read-only SQL queries against PostgreSQL databases with strict validation and row limits | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 54 | MySQL Read-Only | Safe read-only SQL queries for MySQL databases | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 55 | Google Workspace (GWS) | Gives Claude direct access to your Gmail, Drive, Calendar, Docs, and Sheets through a unified MCP server | `npm install -g @googleworkspace/cli` | [googleworkspace/cli](https://github.com/googleworkspace/cli) |
| 56 | Firecrawl | Scrapes structured data from complex or hostile websites that block standard scrapers | Manual install | [mendableai/firecrawl](https://github.com/mendableai/firecrawl) |
| 57 | Session Memory Auto-Capture | Auto-captures everything Claude does, compresses with AI, and injects that context into future sessions | Manual install | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |
| 58 | Claude Code Usage Analytics | Analyzes your Claude Code usage from local files with daily, monthly, and billing-window reports. Offline. Zero API calls. | Manual install | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |

---

## Section 6: Frontend and Design Skills

**The biggest problem with AI-generated UI is that it all looks the same. These skills fix that.**

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 59 | Frontend Design | Anthropic's official skill for guiding Claude to produce modern, non-generic UI. The baseline for all frontend work. | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |
| 60 | Web Interface Guidelines | Reviews your existing UI, enforces Vercel-style design standards, and fixes what does not meet the bar | `npx skills@latest add vercel-labs/web-interface-guidelines` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 61 | Theme Factory | Generates a complete color palette and design tokens from a single text description of your brand | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 62 | Canvas Design | Turns text prompts into social media graphics, posters, and visual covers | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 63 | Web Artifacts Builder | Builds interactive dashboards, calculators, and internal tools from plain language descriptions | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 64 | Brand Guidelines Enforcer | Loads your brand colors, fonts, and spacing rules so every component Claude writes stays on-brand | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 65 | Apple HIG Skills | Apple Human Interface Guidelines as 14 agent skills for iOS, macOS, visionOS, watchOS, and tvOS | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 66 | Algorithmic Art | Uses p5.js for generative and algorithmic visuals | Manual install | [anthropics/skills](https://github.com/anthropics/skills) |
| 67 | Awesome Design MD | Markdown templates for structuring UI thinking before any code is written | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 68 | Doc Coauthoring | Real-time collaborative writing between you and Claude for any structured document | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |

---

## Section 7: Business, Marketing, and Growth Skills

**You are not just an engineer. You are the whole company. Install at least five of these before your next launch.**

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 69 | Marketing Skills | 23 skills covering CRO, copywriting, email flows, ad copy, and growth strategy | Manual install | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 70 | C-Level Skills | 28 C-suite advisor skills: CEO, CTO, CFO, CMO, CPO, and COO decision frameworks in one install | `/plugin install c-level-skills@claude-code-skills` | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 71 | Product Manager Toolkit | Senior PM skill with 6 knowledge domains, 12 templates, and 30+ frameworks for discovery, strategy, and delivery | `/plugin install product-skills@claude-code-skills` | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 72 | Lead Research Assistant | Finds target companies and decision-makers based on your ideal customer profile | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 73 | Content Researcher | Learns your writing style and drafts long-form articles and newsletters with real citations | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 74 | Claude SEO | Full technical SEO audit, schema markup, hreflang, sitemap, and on-page optimization | Manual install | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| 75 | YouTube Idea Mining | Scrapes comments, competitor videos, and niche trends into a weekly idea bank and SWOT summary | `npx skills@latest add AgriciDaniel/claude-youtube` | [AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube) |
| 76 | Stripe Integration | Sets up secure payment flows, webhooks, and subscriptions following Stripe's own best practices | Manual install | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 77 | Edit Article | Restructures arguments, cuts filler, and sharpens every section in your writing | `npx skills@latest add mattpocock/skills/edit-article` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/edit-article) |
| 78 | Landing Page Generator | Scaffolds a conversion-focused landing page in TypeScript and Tailwind from a config file | Manual install | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 79 | SaaS Metrics Coach | Calculates MRR, churn, CAC, and LTV and shows you where your business is leaking | Manual install | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 80 | RICE Prioritizer | Takes a list of features and returns a ranked order based on Reach, Impact, Confidence, and Effort | Manual install | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 81 | Domain Name Brainstormer | Generates product names and checks domain availability | Manual install | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| 82 | Brand Voice Analyzer | Analyzes your existing content, extracts voice patterns, and flags when new writing drifts from your brand | Manual install | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) |
| 83 | Obsidian Vault | Searches, creates, and manages notes in your Obsidian vault with wikilinks and index notes | `npx skills@latest add mattpocock/skills/obsidian-vault` | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/obsidian-vault) |

---

## Section 8: Data, AI, and Research Skills

**This is where you build actual AI products. Not demos. Products.**

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 84 | Claude Scientific Skills | Research, science, engineering, analysis, finance, and writing skills from one of the most thorough AI research skill libraries available | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 85 | AI Research Skills | 77 skills for model training, inference, and MLOps including model architecture and ML paper writing | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 86 | CSV Data Summarizer | Automatically analyzes any CSV file: columns, distributions, missing values, and correlations | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 87 | Kaggle Integration | Full Kaggle workflow: account setup, competition reports, dataset downloads, notebook execution, and submission | Manual install | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) |
| 88 | NotebookLM Integration | Queries and manages Google NotebookLM notebooks with persistent authentication and structured exports | Manual install | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| 89 | PDF Processing | Extracts tables, fills forms, and merges PDF files | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |
| 90 | DOCX Editor | Edits Word documents with tracked changes and formatting intact | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |
| 91 | PPTX | Creates and edits PowerPoint presentations including layouts and speaker notes | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |
| 92 | XLSX | Writes formulas, builds pivot tables, and creates charts from plain English instructions | Bundled with Claude Code | [anthropics/skills](https://github.com/anthropics/skills) |
| 93 | Codebase to Course | Converts any codebase into a clean, interactive single-page HTML course for learning and onboarding | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |

---

## Section 9: Multi-Agent and Automation Skills

**This is where one person becomes a team.**

Multi-agent systems are not a future idea. They work right now. These skills let you run multiple Claude agents in parallel, each doing a different job, coordinated together. One person running a company at company scale.

| # | Skill | What It Does | Install Command | Source |
|---|-------|--------------|-----------------|--------|
| 94 | Stochastic Multi-Agent Consensus | Runs the same problem through multiple sub-agents and aggregates their answers. Variance in outputs shows you how uncertain the real answer is. | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 95 | Model Debate | Puts multiple Claude instances into a structured debate to stress-test ideas and surface weaknesses before you commit | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 96 | Multi-Agent OS | Coordinates 3 to 16 specialized AI agents for Engineering, QA, Growth, and Finance with file-based dispatch, memory, and scheduling. No Python required. | Manual install | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |
| 97 | Remotion | Best practices for generating video and motion graphics programmatically | Manual install | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) |
| 98 | Context Auto-Capture | Auto-captures everything Claude does in a session and injects that context into future sessions automatically | Manual install | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |
| 99 | Everything Claude Code | A well-balanced collection of sub-agents, skills, and commands with a focus on meta-skills like skill auditing and hook creation | Manual install | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) |
| 100 | Antigravity Awesome Skills | 1,400+ installable skills across every engineering domain. Install by role bundle or pick individual skills. | `npx antigravity-awesome-skills` | [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) |

---

## Master Repositories

Bookmark all of these. They are where the best skills live.

| Repository | What Is Inside | Link |
|---|---|---|
| anthropics/skills | Official Anthropic skills. Foundational. Start here. | [Link](https://github.com/anthropics/skills) |
| mattpocock/skills | 17 battle-tested dev workflow skills: PRD, TDD, debugging, guardrails | [Link](https://github.com/mattpocock/skills) |
| obra/superpowers | Full engineering skill suite for TDD, debugging, refactoring, and the full delivery lifecycle | [Link](https://github.com/obra/superpowers) |
| VoltAgent/awesome-agent-skills | 1,000+ skills from official teams including Anthropic, Vercel, Stripe, Garry Tan, and Trail of Bits | [Link](https://github.com/VoltAgent/awesome-agent-skills) |
| alirezarezvani/claude-skills | 232+ skills for engineering, marketing, product, and C-suite advisory with 305 Python tools | [Link](https://github.com/alirezarezvani/claude-skills) |
| sickn33/antigravity-awesome-skills | 1,400+ installable skills with role-based bundles and a CLI installer | [Link](https://github.com/sickn33/antigravity-awesome-skills) |
| rohitg00/awesome-claude-code-toolkit | 135 agents, 35 skills, 42 commands, 176 plugins, 20 hooks, and more | [Link](https://github.com/rohitg00/awesome-claude-code-toolkit) |
| hesreallyhim/awesome-claude-code | Curated skills, hooks, commands, and agents from real engineering teams | [Link](https://github.com/hesreallyhim/awesome-claude-code) |
| ComposioHQ/awesome-claude-skills | Skills for lead research, content writing, API docs, changelog, and more | [Link](https://github.com/ComposioHQ/awesome-claude-skills) |
| BehiSecc/awesome-claude-skills | Security, database, data analysis, and testing skills | [Link](https://github.com/BehiSecc/awesome-claude-skills) |
| coreyhaines31/marketingskills | 23 marketing skills for CRO, copywriting, SEO, paid ads, and growth | [Link](https://github.com/coreyhaines31/marketingskills) |

---

## The Lone Wolf Install Order

If you are building a company alone, install in this exact order.

```bash
# Step 1: Set up your workspace meta layer
npx skills@latest add anthropics/skills/skill-creator
npx skills@latest add mattpocock/skills/write-a-skill
npx skills@latest add mattpocock/skills/ubiquitous-language

# Step 2: Add planning before every new project
npx skills@latest add mattpocock/skills/grill-me
npx skills@latest add mattpocock/skills/write-a-prd
npx skills@latest add mattpocock/skills/prd-to-plan
npx skills@latest add mattpocock/skills/prd-to-issues

# Step 3: Lock in engineering quality
npx skills@latest add mattpocock/skills/tdd
npx skills@latest add mattpocock/skills/triage-issue
npx skills@latest add mattpocock/skills/qa

# Step 4: Add safety rails on every repo
npx skills@latest add mattpocock/skills/git-guardrails-claude-code
npx skills@latest add mattpocock/skills/setup-pre-commit

# Step 5: Add the full engineering base
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

# Step 6: Install the full 1,400+ skill library by role bundle
npx antigravity-awesome-skills
```

---

## Quick Reference by Role

**AI Engineer (Solo Builder)**
Start with Sections 1, 2, 3, and 4. Add Section 9 when you are ready to run at scale.

**AI Leader or Team Lead**
Focus on Sections 2, 7, and 9. Use the C-Level Skills (Skill 70) before every major decision.

**Full-Stack Developer**
Sections 3, 5, and 6. Add Section 7 when you are launching.

**Data Scientist or ML Engineer**
Section 8 first. Then Section 3 for code quality. Then Section 9 for automation.

**Consultant or Freelancer**
Sections 1, 2, 7, and 8. These cover the full client delivery lifecycle.

---

## Contributing

This index grows over time. If you find a skill that belongs here, open a pull request.

**To add a skill:**

1. Fork this repo
2. Add the skill to the correct section table with: name, one-sentence description, install command, and a working GitHub link
3. Verify the link is live and publicly accessible before submitting
4. Open a pull request with a short note on what the skill does and why it belongs here

**Rules for contributions:**

- GitHub link must be active and publicly accessible
- Skill must have a working `SKILL.md` file
- One sentence description only. Clear language. No jargon.
- No duplicates. Check existing tables before adding.
- No self-promotion without a working, tested skill attached.

---

## License

MIT. Use this however you want. If you improve it, share it back.
