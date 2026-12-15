<p align="center">
  <img src="assets/banner.jpg" alt="SuperSkills by James Can't Code" width="100%">
</p>

# SuperSkills: Progressive Disclosure for AI Agents

> **12 Production SuperSkills for AI coding agents (Claude Code, Google Antigravity, Gemini, Cursor) built on 40-year-old Human-Computer Interaction principles.**  
> Curated by **James Can't Code** ([jamescantco.de](https://jamescantco.de) | [@JamesCantCode](https://x.com/JamesCantCode)).

---

## Why "More Skills" Is A Trap

When builders discover agent skills, the immediate instinct is to install everything: a skill for React performance, a skill for API security, a skill for database queries, a skill for smart contracts.

Before long, your skills folder has 50, 80, or 150+ micro-skills sitting in it.

Then you look under the bonnet, and you hit two massive walls:
1. **Context Budget Drops**: Agent runtimes enforce strict context limits on session boot. When your skill descriptions exceed that budget, **dozens of skills are silently discarded**.
2. **Attention Dilution ("Lost in the Middle")**: When an agent must evaluate 100 candidate tools for every turn, its attention degrades. It confuses overlapping tools and hallucinates instructions.
3. **Micro-Management**: Instead of delegating an outcome, you have to remember which hyper-specific micro-skill to trigger.

---

## The Solution: Progressive Disclosure

In the 1980s and 90s, software pioneers like **Jakob Nielsen (Nielsen Norman Group)** and the creators of the **Apple Human Interface Guidelines (HIG)** formalised **Progressive Disclosure**:

> *Show only the essential information needed for the primary task upfront. Defer advanced, specialised, or secondary details until the user explicitly requests them.*

SuperSkills translates this 40-year-old design rule into a 3-tier architecture for LLM context windows:

```text
┌─────────────────────────────────────────────────────────────┐
│             LEVEL 1: SYSTEM REGISTRY (~30 tokens)           │
│   Lean YAML frontmatter description in system prompt on boot│
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│             LEVEL 2: WORKFLOW ROUTER (<150 lines)           │
│  Master SKILL.md outlines phases & Quick vs Full audit modes│
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│        LEVEL 3: DEEP REFERENCES (Loaded Just-In-Time)       │
│  Checklists in references/ loaded dynamically only on demand│
└─────────────────────────────────────────────────────────────┘
```

---

## The 12 SuperSkills Catalogue

| SuperSkill | Natural Language Triggers | What It Executes on Demand |
| :--- | :--- | :--- |
| **`security-audit`** | *"security audit"*, *"vulnerability scan"*, *"audit auth"* | Complete threat model: auth boundaries, exposed endpoints, secret leakage, OWASP Top 10, agent spend caps. |
| **`performance-review`** | *"performance review"*, *"speed audit"*, *"profile this"* | Core Web Vitals (LCP/CLS/INP), React re-render profiling, database query latency, and connection pools. |
| **`quality-engineering`** | *"verify"*, *"test suite"*, *"debug this"*, *"pre-merge check"* | GateGuard investigation, TDD red-green loops, systematic root-cause debugging, and 80%+ test coverage gates. |
| **`design-polish`** | *"polish UI"*, *"design review"*, *"make it look better"* | Design engineering: 60-30-10 colour hierarchy, 44px touch targets, physical compression states, and Apple optical glass. |
| **`motion-engineering`** | *"animate this"*, *"add motion"*, *"page transition"* | Standardised spring physics tokens (Snappy, Smooth, Gentle), layout transitions, and reduced-motion accessibility. |
| **`database-ops`** | *"database design"*, *"migration plan"*, *"optimise queries"* | Normalised schema design, foreign key B-Tree indexing, zero-downtime expand-contract migrations. |
| **`cloud-data-pipelines`** | *"data pipeline"*, *"BigQuery pipeline"*, *"ETL job"* | High-throughput data ingestion, BigQuery SQL partitioning/clustering, automated data quality, and Beam pipelines. |
| **`fullstack-mobile`** | *"iOS architecture"*, *"mobile build"*, *"Swift review"* | Native iOS (SwiftUI @Observable, Swift 6.2 approachable concurrency, actor persistence) and KMP architecture. |
| **`social-content-engine`** | *"draft social"*, *"crosspost this"*, *"publish update"* | Platform-native content adaptation (X, Bluesky, LinkedIn), British English anti-cliché voice, direct API staging. |
| **`programmatic-video`** | *"generate video"*, *"render reel"*, *"create animation"* | Code-driven video generation: React Remotion compositions, Manim technical diagrams, and deterministic FFmpeg stitching. |
| **`commercial-revops`** | *"commercial review"*, *"investor memo"*, *"lead intelligence"* | Product Lens (pre-build validation), pricing models, investor update memos, and B2B lead intelligence. |
| **`agent-orchestration`** | *"parallel agents"*, *"agent council"*, *"rfc pipeline"* | Multi-agent swarms, parallel Git worktrees via DevFleet, and 4-Voice Decision Councils (Architect, Pragmatist, Adversary, Operator). |

---

## Quickstart Installation

### Option 1: Global Installation (All Projects)
Clone into your global agent skills directory:
```bash
# For Claude Code / Google Antigravity / Gemini CLI:
git clone https://github.com/jamescantco-de/superskills.git ~/.agents/skills/superskills
```

### Option 2: Project Installation
Copy specific SuperSkills directly into your repository's `.agent/skills/` or `skills/` folder:
```bash
mkdir -p .agent/skills
cp -r path/to/superskills/skills/security-audit .agent/skills/
cp -r path/to/superskills/skills/quality-engineering .agent/skills/
```

---

## The Companion Foundation: Agent Starter Kit
SuperSkills represents **Tier 2** of our agent architecture. For the complete foundation—including single-source-of-truth configuration (`AGENTS.md`), self-healing correction rules (`Correction Rules.md`), and CLI token savings with RTK—check out the **[Agent Starter Kit](https://github.com/jamescantco-de/agent-starter-kit)**.

---

## Licence
MIT © [James Can't Code](https://jamescantco.de). Free for personal and commercial use.

<!-- JCC_STOREFRONT_BANNER:START -->
## Complete Commercial Agent Stack → [jamescantco.de](https://jamescantco.de/?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront)

This repository is part of the free **MIT Open-Source** foundation behind **James Can't Code**. Want the full standalone, self-tested production templates used to ship **6 live apps + 2 launching on [Nunlimited.com](https://www.nunlimited.com/apps?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront)** with zero hand-written code?

| Stage | Packaged `jcc-*` Agent Kit | Price (GBP Base) | Inspect |
| :--- | :--- | :--- | :--- |
| **01 · Build Mobile** | **JCC Universal App Foundry Kit (v2)** - Swift 6 `JCCMotion`, StoreKit 2, 15 compliance & 3-store scripts | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-app-foundry](https://jamescantco.de/kits/jcc-app-foundry?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |
| **02 · Build Desktop** | **JCC Mac App Foundry Kit** - `JCCMacAppShell` Swift 6 starter, HIG auditor & notarised `.dmg` script | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-mac-app-foundry](https://jamescantco.de/kits/jcc-mac-app-foundry?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |
| **03 · Launch & ASO** | **JCC App Launch & ASO Growth Kit** - 50-locale ASO validator, SEO/IndexNow & ASC review sentinel | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-app-launch-aso](https://jamescantco.de/kits/jcc-app-launch-aso?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |
| **04 · Distribute Social** | **JCC Social Foundry Agent Kit** - Brand-agnostic 6-stage social OS, Hook Scorer & hard USD spend caps | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-social-foundry](https://jamescantco.de/kits/jcc-social-foundry?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |
| **05 · Operate & Decide** | **JCC Founder Ops & Advisory Kit** - Demo Mode Next.js 15 cockpit, multi-currency maths & customisable 8-seat advisory skills | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-founder-ops](https://jamescantco.de/kits/jcc-founder-ops?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |
| **06 · Pitch & Raise** | **JCC Founder Pitch Deck Architect** - Zero-bullet Python `.pptx` compiler, 17 vector layouts & WCAG AA gates | £39 *(£29 Follower Rate)* | [jamescantco.de/kits/jcc-pitch-deck-architect](https://jamescantco.de/kits/jcc-pitch-deck-architect?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) |

- **Flagship Offer - [Full-Stack Vibecoder Bundle](https://jamescantco.de/?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront#bundle):** All 6 standalone `jcc-*` Agent Kits (63 compiled Swift 6 source files · 28/28 automated self-tests) + all 3 unbranded Visual Studio Packs (£248 combined value) - **£99 Tier 1 (First 100)** → **£149 Tier 2 (Next 100)** → **£199 Standard**.
- **Free 7-Chapter Field Manual:** Read [**The Non-Coder's Production Handbook**](https://jamescantco.de/handbook?utm_source=github&utm_medium=readme&utm_campaign=jcc_storefront) free on-site - 1.13B+ tokens distilled into rules, architecture, and verification gates.
- **Compatible With:** Claude Code · Cursor · Antigravity · Codex · Commercial Single-Founder Licence (Unlimited End Projects) on paid kits; MIT Licence on our 3 public GitHub repos.
<!-- JCC_STOREFRONT_BANNER:END -->
