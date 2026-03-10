# Phase 1b: User Research — Product Launch Playbook Skill

## Target Audience

**Primary:** Solo builders and indie hackers who use Claude (Code or Cowork) to build and launch products.

**Secondary:** Small startup teams (2-5 people) who want a structured launch process without hiring a PM.

---

## Pain Points

### 1. "I don't know what to do next"
Solo builders frequently stall between phases. They finish competitive research and then don't know whether to write a spec, build a prototype, or start marketing. The cognitive load of deciding the sequence is often worse than the actual work.

### 2. "I keep restarting from zero"
Without persistent tracking, every Claude session starts fresh. Builders end up re-explaining their product, re-doing research, or losing outputs from previous sessions. There's no continuity.

### 3. "I spend too long on the wrong phase"
Builders who love coding spend months building before validating. Builders who love research never ship. Without a framework pushing them forward, they get stuck in their comfort zone.

### 4. "Launch frameworks are built for teams, not me"
Intercom's P0/P1/P2 framework, Notion templates with 15 stakeholder columns, and SaaS playbooks that assume a dedicated marketing team — none of these fit a solo builder shipping from their kitchen table.

### 5. "I'm juggling multiple ideas"
Many indie hackers have 3-6 product ideas in various stages. Switching between them means losing context. They need a system that remembers where each product stands.

### 6. "I know AI can help, but I don't know which tool to use"
The Claude skills ecosystem is growing fast, but discovering and chaining the right skills together is its own challenge. Users want an orchestrator, not a menu.

---

## Why Nobody Has Solved This Before

1. **Claude skills are brand new.** The Agent Skills feature launched October 2025. The ecosystem is only ~5 months old. Most skill creators are building individual capabilities, not orchestration layers.

2. **Persistent state is hard.** Most skills are stateless — they do one thing per session. Integrating Notion as a cross-session memory store requires a design decision most skill authors haven't made.

3. **It requires domain breadth.** Building a launch orchestrator means understanding competitive analysis, spec writing, prototyping, VC evaluation, marketing, and deployment. Most skills are deep on one topic, not broad across many.

4. **Solo builders are a new audience for PM tools.** Traditional PM tools (Jira, ProductBoard, Aha!) target teams. The indie hacker community has been underserved by structured frameworks — until AI made single-person product development viable at scale.

---

## User Quotes (synthesized from community research)

> "I can build the thing. What I can't do is figure out if anyone wants it before I've spent 3 months coding." — Indie Hackers community

> "Every time I open Claude Code, I spend the first 10 minutes catching it up on where I left off." — Solo builder on X

> "Launching as a solo founder is unfairly hard. Platforms favor big audiences." — Indie Hackers post

> "Pick the idea that solves your biggest pain point first, so even if it doesn't sell, you've automated something annoying." — Dev.to community wisdom

---

## Implications for the Skill

1. The "what's next?" guidance is the core value proposition — not the individual capabilities
2. Notion integration isn't a nice-to-have, it's essential for the multi-product, multi-session workflow
3. The skill should actively push users out of their comfort zones (e.g., "You've been in Discovery for 2 weeks — time to move to Definition")
4. Messaging should emphasize "GPS" not "toolkit" — users want direction, not options
