# Phase 1a: Competitive Analysis — Product Launch Playbook Skill

## Overview
Researching what tools, skills, and frameworks exist for guiding product launches — specifically in the AI-assisted / Claude ecosystem.

---

## Competitor Matrix

| Competitor | Type | Users / Stars | Strengths | Weaknesses | Gap vs Our Skill |
|-----------|------|--------------|-----------|------------|-----------------|
| **PM Skills Marketplace** (Paweł Huryn) | Claude skill collection (65+ skills, 36 workflows, 8 plugins) | 1,300+ GitHub stars in 72 hours | Massive scope covering full PM lifecycle; framework-driven (Torres, Cagan, Savoia); open-source MIT; includes `/plan-launch` command | Breadth over depth — no single unified launch journey; requires assembling multiple skills yourself; no persistent state tracking across sessions | Our skill is a **single orchestrator** that guides the entire journey with built-in state (Notion tracker). PM Skills is a toolkit; ours is a GPS. |
| **Product-Manager-Skills** (Dean Peters) | Claude Code skill framework | Early stage (GitHub) | Battle-tested PM methods; compatible with Claude Code, Cowork, Codex | Less comprehensive than PM Skills Marketplace; no launch-specific workflow | No end-to-end launch guidance; no built-in prototyping or VC review |
| **SaaS Launch Checklists** (Orb, GTMBuddy, Storylane, etc.) | Blog posts / static templates | High SEO traffic | Well-structured phase breakdowns; battle-tested by SaaS companies | Static content — not interactive; can't execute steps for you; not AI-powered | Our skill is **executable** — it doesn't just list steps, it does them |
| **Intercom's Launch Framework** | Internal process (documented publicly) | Used by Intercom PM team | Tiered launch levels (P0/P1/P2); good for team coordination | Designed for established teams, not solo builders; not a tool you can use | Our skill is calibrated for solo builders, not 50-person teams |
| **Product Hunt / Launch platforms** | Launch distribution | Millions of users | Built-in audience; social proof | Favors big audiences; disappears in 24 hours; no pre-launch guidance | Our skill covers the entire journey; PH is just one channel in Phase 4 |
| **v0 / Lovable / Bolt** | AI app builders | Growing fast | Fast prototyping; visual output | Only handle the build phase; no market research, validation, or GTM | Our skill orchestrates the full journey including research, validation, AND building |

---

## Key Findings

1. **No direct competitor exists.** Nobody has built a single Claude skill that orchestrates the entire idea-to-launch journey with persistent state tracking. PM Skills Marketplace is the closest, but it's a collection of tools, not a guided journey.

2. **The gap is in orchestration, not individual capabilities.** Tools exist for competitive analysis, spec writing, prototyping, etc. But nothing stitches them together into a coherent sequence with "here's where you are, here's what to do next."

3. **Notion integration is unique.** No other skill maintains cross-session state via a Notion tracker. This solves the "where did I leave off?" problem that plagues solo builders.

4. **Built-in capabilities add differentiation.** The Prototype Builder, VC Lens Review, and Target User Feedback Simulator don't exist as standalone skills elsewhere. They're custom-built for the launch context.

5. **Solo builder calibration matters.** Most launch frameworks assume teams. Ours is explicitly designed for one person juggling multiple products.

## Sentiment

The Claude skills ecosystem is early and enthusiastic. PM Skills Marketplace's rapid star growth (1,300+ in 72 hours) shows strong demand. Users on X and Medium are actively looking for structured PM workflows in Claude. The market is hungry for this.
