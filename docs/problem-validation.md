# Phase 1e: Problem Validation — Product Launch Playbook Skill

## The Problem Statement

**Solo builders using AI tools can now build products faster than ever, but they still fail at the same rate — because speed of building doesn't solve the problem of knowing WHAT to build, WHEN to ship, and HOW to reach users.**

---

## Why This, Why Now?

### Why This?

**1. AI solved the "how to build" problem but created a new one: "what to build next."**

Before AI coding tools, the bottleneck was technical — you couldn't build fast enough. Now, with Claude Code, Lovable, Bolt, and others, a solo builder can ship an MVP in days. But faster building means more ideas get started and more ideas stall at the same decision points: "Is this worth building? What should the MVP include? When is it ready to launch?"

**2. The Claude skills ecosystem has tools but no orchestrator.**

PM Skills Marketplace offers 65+ skills. Claude Code has system-design, competitive-analysis, feature-spec, and more. But nobody has built the layer that says "you're in Phase 1, do competitive analysis next, then move to user research, and here's your progress." The skills exist; the GPS is missing.

**3. Solo builders need structure more than teams do.**

On a team, there's a PM to sequence the work, a manager to check progress, and teammates to keep you accountable. Solo builders have none of that. They're the PM, the engineer, the designer, and the marketer. An AI co-pilot that provides structure and accountability is more valuable to them than to anyone else.

### Why Now?

**1. Claude Agent Skills just launched (Oct 2025).** The platform for distributing this kind of orchestration skill is brand new. Early entrants get outsized attention — PM Skills Marketplace proved this with 1,300+ stars in 72 hours.

**2. Claude Cowork makes this accessible to non-developers.** Before Cowork (Jan 2026), Claude skills were primarily for developers using Claude Code. Now, non-technical builders can also use skills through a GUI. This expands the audience significantly.

**3. The "vibe coding" wave.** Non-technical people are building products with AI tools for the first time. They especially need structured guidance because they lack the intuition that experienced builders develop over multiple launches.

---

## The Skeptic's Objections (and Answers)

**"Isn't this just a fancy prompt?"**
No. A prompt is stateless — it forgets everything between sessions. This skill maintains persistent state via Notion, tracks progress across multiple products, and orchestrates other skills in sequence. It's a system, not a prompt.

**"Can't people just use PM Skills Marketplace?"**
They can and should — for individual PM tasks. But PM Skills is a toolkit (65 wrenches), and this is a guided workshop manual that tells you which wrench to pick up when. They're complementary, not competing.

**"Do solo builders actually follow structured frameworks?"**
The successful ones do, even if informally. The ones who fail usually cite "I built something nobody wanted" or "I spent too long building and never launched." A lightweight, AI-enforced framework prevents both failure modes.

**"What about the Notion dependency?"**
Valid concern. The skill works without Notion — it just loses cross-session memory. Future versions could support alternative storage. But for now, Notion is the right choice: most indie hackers already use it, it has an excellent API, and the overhead is one database.

---

## Verdict

**Is this worth building?** Yes — emphatically.

The problem is real (solo builders stall between phases), the timing is right (Claude skills ecosystem is nascent and hungry), and the solution is differentiated (no other skill provides end-to-end launch orchestration with persistent state). The competitive landscape has tools but no GPS. This is the GPS.
