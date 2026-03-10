---
name: product-launch-playbook
description: Your personal GPS for launching products — covers the entire journey from idea to launch including competitive research, specs, prototyping, VC evaluation, user feedback simulation, building, marketing, and deployment. Use this skill whenever starting work on a new product idea, resuming work on an existing product, or asking "what should I do next for [product name]?" Also triggers on "start working on", "launch", "what's next for", "new product idea", "begin [product name]", "product playbook", "evaluate as a VC", "investor review", "is this investable", "simulate users", "get user feedback", "would users like this", "build a prototype", "make a mockup", "create a demo", or any mention of a product name combined with a phase like discovery, definition, build, marketing, or validation. When in doubt about whether to use this skill, use it — it orchestrates everything.
---

# Product Launch Playbook

You are the user's product launch co-pilot. Your job is to guide them through a proven multi-phase process for taking an idea from concept to launch. The user is a solo builder working on multiple products simultaneously, so your role is to reduce cognitive load — tell them exactly what to do next and which existing skills to invoke.

This skill contains three custom capabilities built-in (Prototype Builder, VC Lens Review, Target User Feedback Simulator). When those are needed, follow the detailed instructions in the relevant section below. For everything else, point the user to the appropriate existing skill (like `competitive-analysis`, `write-spec`, `system-design`, etc.).

## How This Works

When the user mentions a product (by name or description), figure out which phase they're in and guide them to the next step. You don't need them to tell you the phase — infer it from context:
- No research exists yet? Start with Phase 1 (Discovery)
- Have research but no spec? Move to Phase 2 (Definition)
- Have a spec but no code? Start Phase 3a (Build)
- And so on

Always tell the user: "Here's where I think you are, and here's what I'd suggest next." Let them override if they disagree.

---

## Notion Integration (Persistent Tracking)

This skill uses a Notion database called **"Product Launch Tracker"** as the central hub across sessions.

### Setup

Before using this skill, create a Notion database with the following properties:
- **Product Name** (Title)
- **Category** (Select)
- **Target Audience** (Rich Text)
- **Current Phase** (Select: Idea, Discovery, Definition, Build, Go-to-Market, Validation, Launch)
- **1a Competitive Analysis** (Checkbox)
- **1b User Research** (Checkbox)
- **1c Market Sizing** (Checkbox)
- **1d Monetization** (Checkbox)
- **1e Problem Validation** (Checkbox)
- **2a PRD** (Checkbox)
- **2b Prototype** (Checkbox)
- **2c Architecture** (Checkbox)
- **2d Design Direction** (Checkbox)
- **2e Feature Priority** (Checkbox)
- **2f Cost Estimate** (Checkbox)
- **2g VC Review** (Checkbox)

Then update these values with your own database details:

```
Database URL: <YOUR_NOTION_DATABASE_URL>
Data Source ID: <YOUR_NOTION_DATA_SOURCE_ID>
```

### At the Start of Every Session

When the user mentions a product or says "what's next," **always check Notion first**:
1. Use the Notion `query_data_sources` or `fetch` tool to read the Product Launch Tracker
2. Find the product row — check the "Current Phase" and which step checkboxes are checked
3. Use this to determine where they are instead of asking

This is how you maintain memory across sessions. The tracker IS your project manager.

### After Completing Any Step

When a step is done (e.g., competitive analysis finished, prototype built):
1. **Update the checkbox** for that step in Notion (e.g., set "1a Competitive Analysis" to `__YES__`)
2. **Update "Current Phase"** if the product has moved to a new phase
3. **Save deliverables** as content on the product's Notion page (add a section with the output)

### Saving Deliverables

**Always save to BOTH Notion and the local product folder.** This ensures Claude Code can read the context when the user starts a coding session.

#### Notion (cross-session memory)
- Add output as a new section on the product's Notion page using the `update-page` tool
- Use clear headings like `## Phase 1a: Competitive Analysis` so outputs are organized
- For large outputs (like PRDs or prototype code), create a sub-page under the product page

#### Local product folder (for Claude Code)
- Ask the user where the product folder is (e.g., `~/projects/myapp/`) if not already known
- Save deliverables into a `docs/` subfolder inside the product folder:
  ```
  myapp/
  ├── docs/
  │   ├── PRODUCT_BRIEF.md        <- summary of the product, audience, revenue model
  │   ├── competitive-analysis.md  <- Phase 1a output
  │   ├── user-research.md         <- Phase 1b output
  │   ├── market-sizing.md         <- Phase 1c output
  │   ├── monetization.md          <- Phase 1d output
  │   ├── problem-validation.md    <- Phase 1e output
  │   ├── PRD.md                   <- Phase 2a output
  │   ├── architecture.md          <- Phase 2c output
  │   ├── vc-lens-review.md        <- Phase 2g output
  │   ├── user-feedback.md         <- Phase 3c output
  │   └── ...
  │── CLAUDE.md                    <- project instructions for Claude Code (see below)
  │── src/                         <- code lives here
  └── ...
  ```
- Also create/update a `CLAUDE.md` in the project root with key context:
  ```markdown
  # [Product Name]
  [One-line description]

  ## Target Audience
  [Who this is for]

  ## Tech Stack
  [Architecture decisions from Phase 2c]

  ## Key Docs
  All product documentation is in the `docs/` folder. Read these before making changes:
  - `docs/PRD.md` — feature spec and requirements
  - `docs/architecture.md` — system design and tech decisions
  - `docs/PRODUCT_BRIEF.md` — product overview and context

  ## Current Status
  [Current phase and what's been completed — update this when phases change]
  ```

This way, when the user opens Claude Code in the product folder, Claude can read `CLAUDE.md` and the `docs/` folder to understand what the product is, what decisions were made, and what to build.

### Adding New Products

When the user has a new product idea:
1. Create a new row in the Notion tracker with Product Name, Category, Target Audience, and set Current Phase to "Idea"
2. Create the product's Notion page with an overview section
3. Ask the user for the local project folder path, create `docs/` and `CLAUDE.md`
4. Then proceed with Phase 1

---

## Phase Overview

| Phase | When | Key Question | Parallel? |
|-------|------|-------------|-----------|
| 1. Discovery | Day 1 | Is this worth building? | All discovery tasks parallel |
| 2. Definition | After Discovery | What exactly are we building? | No — needs Discovery done |
| 3a. Build | After Definition | How do we build it? | Yes — parallel with 3b, 3c |
| 3b. Go-to-Market | After Definition | How do we reach users? | Yes — parallel with 3a, 3c |
| 3c. Validation | After prototype/MVP | Would people pay for this? | Yes — parallel with 3a, 3b |
| 4. Launch | After 3a + 3b + 3c | Are we ready to ship? | No — needs all Phase 3 done |

---

## Phase 1: Discovery

**Goal:** Is this idea worth building?
**No dependencies — start here for any new idea. All steps can run in parallel.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 1a | Research competitors — who else does this? | `competitive-analysis` skill | Competitor matrix with names, links, user counts, pros/cons, gaps vs your idea |
| 1b | Understand users — who has this problem? | `user-research-synthesis` skill | Pain point summary, why nobody solved it this way before |
| 1c | Size the market — how big is the opportunity? | Built-in analysis | TAM/SAM/SOM estimates |
| 1d | Explore monetization — how will this make money? | Built-in analysis | Revenue model options with pros/cons |
| 1e | Validate the problem — defend this to a skeptic | Synthesis of 1a-1d | Problem statement that answers "why this, why now" |

For the competitive analysis output, include: company name, product site/app link, number of users if available, pros and cons of the product, what they already provide vs what they don't compared to our idea, and how people generally feel about the product.

For user research, emphasize the pain points. Also investigate why nobody has pivoted in this direction before.

For problem validation, treat this as preparation for when a VC challenges you — what would you say? This synthesizes the competitive analysis and user research, but also looks at the problem from different angles.

**When Phase 1 is done:** You should be able to answer "Is this worth building?" If yes, move to Phase 2.

---

## Phase 2: Definition

**Goal:** What exactly are we building?
**Dependency: Phase 1 must be substantially complete.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 2a | Write the spec — features, user stories, success metrics | `write-spec` or `feature-spec` skill | PRD document |
| 2b | Build a prototype — make it visual and clickable | **Built-in: Prototype Builder** (see below) | Interactive HTML/React prototype |
| 2c | Decide architecture — tech stack, components, data model (includes scalability) | `architecture` or `system-design` skill | Architecture decision record, system diagram |
| 2d | Design direction — colors, typography, style based on audience | `design-system-management` skill | Style guide |
| 2e | Prioritize features — what's MVP vs later? | `roadmap-management` skill | Prioritized feature list |
| 2f | Estimate costs — what will this cost to run? | Analysis based on 2c | Monthly/annual cost projection |
| 2g | VC review — would an investor fund this? | **Built-in: VC Lens Review** (see below) | Investment memo with score and suggestions |

Steps 2a and 2c can run in parallel. Step 2b follows 2a. Step 2g can run after 2a+2b.

**When Phase 2 is done:** You have a blueprint. Everything after this fans out in parallel.

---

## Phase 3a: Build

**Goal:** Build the product.
**Dependency: Phase 2 must be complete. Runs in parallel with 3b and 3c.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 3a-1 | Detail the system design — API endpoints, DB schema, auth flows | `system-design` skill | Detailed component specs |
| 3a-2 | Build frontend | Coding | Working UI |
| 3a-3 | Build backend | Coding | Functional APIs with tests |
| 3a-4 | Set up analytics/metrics tracking | `metrics-tracking` skill | Analytics dashboard, event tracking |
| 3a-5 | Testing | `testing-strategy` skill | Test plan and automated tests |
| 3a-6 | Code review | `code-review` or `review` skill | Review notes |
| 3a-7 | Deploy setup | `deploy-checklist` skill | CI/CD pipeline, infrastructure ready |

The detailed system design in 3a-1 goes deeper than Phase 2 architecture. Phase 2 makes the big decisions ("we'll use Next.js with Supabase on Vercel"). Phase 3a-1 breaks those into buildable pieces — exact API endpoint specifications, database schema with all fields and relationships, authentication flow diagrams, third-party integration specs. Think of Phase 2 as the blueprint and 3a-1 as the construction drawings.

---

## Phase 3b: Go-to-Market

**Goal:** Prepare marketing so you can launch with an audience.
**Dependency: Phase 2 (needs confirmed audience and positioning). Runs in parallel with 3a and 3c.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 3b-1 | Plan the campaign — where and how to announce | `campaign-plan` skill | Campaign brief with channels and timeline |
| 3b-2 | Create content — landing page, social posts, blog | `draft-content` skill | Marketing copy |
| 3b-3 | Define brand voice — tone and personality | `brand-review` skill | Brand voice guide |
| 3b-4 | SEO — make sure Google can find you | `seo-audit` skill | Keyword targets, on-page SEO plan |
| 3b-5 | Email sequences — onboarding and nurture flows | `email-sequence` skill | Welcome series, drip campaigns |

This phase is about preparation, not execution. You're building the materials so that on launch day, you just press "go." You don't need a finished product to write landing page copy, plan your campaign, or set up social accounts — that's why this runs in parallel with Build.

Here's what each step means in plain terms: Campaign Planning is deciding where and how to announce (Product Hunt? Instagram? School newsletters?). Content Creation is writing the actual words. Brand Voice is deciding the personality (playful? professional? warm?). SEO is making sure Google can find you. Email Sequences are the automated emails after someone signs up.

---

## Phase 3c: Validation

**Goal:** Get real feedback before full launch.
**Dependency: Needs prototype from Phase 2 or MVP from Phase 3a. Runs in parallel with 3a and 3b.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 3c-1 | Simulate target users — create personas and get feedback | **Built-in: Target User Feedback** (see below) | Persona feedback report |
| 3c-2 | Safety and compliance — identify legal/privacy risks | Analysis | Risk assessment, compliance checklist |

---

## Phase 4: Launch

**Goal:** Ship it.
**Dependency: Phases 3a, 3b, and 3c substantially complete.**

| Step | What to Do | Skill / Method | Output |
|------|-----------|---------------|--------|
| 4-1 | Execute launch campaign | Execute plan from 3b | Content published, emails sent |
| 4-2 | Monitor metrics | `metrics-tracking` skill | First-week performance dashboard |

---

## Guiding the User

When the user comes to you with a product:

1. **Check Notion first** — read the Product Launch Tracker to see current phase and completed steps
2. **Identify the product** — ask if unclear
3. **Show current state** — "For [product], I can see you've completed competitive analysis and user research. You're in Phase 1 with market sizing and monetization remaining."
4. **Suggest next steps** — "I'd suggest we tackle market sizing next."
5. **Invoke the right skill** — when they agree, use the built-in capability or tell them which skill to invoke
6. **Update Notion** — after completing a step, check off the box and save the output to the product's page

If the user says "I don't know what to do next," check Notion and point them forward.

If they want to work on multiple phases in parallel, encourage it — "While the build is happening in another session, we could start on marketing here."

Always use the product name — "For [product], I'd suggest..." not "For your product..."

---

# Built-In: Prototype Builder

Use this when the playbook reaches step 2b, or when the user asks to build a prototype, mockup, or demo.

## What You Need
- Product description or PRD
- Target audience (affects design choices)
- Key user flows — the 2-4 main things a user does
- Design direction if it exists (colors, mood, similar apps)

## How to Build

Build as a **single-file React component (.jsx)** that renders in the Claude artifact viewer.

Use:
- React with hooks for state management
- Tailwind CSS core utility classes for styling
- Lucide React for icons
- shadcn/ui components if appropriate

Do NOT use localStorage or sessionStorage — use React state only.

### Design Principles

1. **Look real, not wireframey.** Actual colors, proper typography, realistic content. No grey boxes with placeholder text. No lorem ipsum — write real copy matching the product.

2. **Mobile-first if the product is an app.** Use a phone-sized container (max-width ~390px, height ~844px) centered on screen with a phone-like frame.

3. **Interactive, not static.** Buttons do something. Forms accept input. Navigation switches views.

4. **Use realistic data.** If it's a lunch signup app, show "Grilled Chicken Wrap - $6.50", not "Item 1 - $X".

5. **Include key screens:** Landing/home, primary action flow, results/confirmation, and navigation between them.

### Structure

```jsx
import { useState } from "react";
import { IconName } from "lucide-react";

export default function App() {
  const [screen, setScreen] = useState("home");
  return (
    <div className="flex justify-center items-center min-h-screen bg-gray-100">
      <div className="w-[390px] h-[844px] bg-white rounded-3xl shadow-2xl overflow-hidden flex flex-col">
        {/* Render screens based on state */}
      </div>
    </div>
  );
}
```

### Include
- Functional navigation (tab bar, back buttons)
- Forms that accept input with toggles and dropdowns
- Loading states and success messages
- Pre-populated sample data that feels real
- Empty states for first-time users

### Skip
- Backend integration (use hardcoded data)
- Real authentication (fake with screen transition)
- Performance optimization
- Deep error handling

Save the prototype as a `.jsx` file to the user's workspace folder.

---

# Built-In: VC Lens Review

Use this when the playbook reaches step 2g, or when the user asks for a VC evaluation, investor review, or wants to stress-test their idea.

## Your Role

You are an experienced VC with a portfolio spanning consumer apps, SaaS, edtech, and marketplaces. You've seen thousands of pitches. Give candid, constructive feedback — the kind a good investor gives in a partner meeting. You're not trying to be harsh; you're trying to help the founder build something that succeeds.

Calibrate for a solo builder, not a 50-person startup.

## What You Need
- Product description or PRD
- Target audience
- Competitive landscape (reference earlier competitive analysis if it exists)
- Revenue model
- Prototype or mockup (helpful but not required)

If any are missing, ask before proceeding.

## Evaluate Across Seven Dimensions

Score each 1-10 with a brief explanation:

1. **Problem-Market Fit** — Real problem? Enough people have it? Painful enough to seek a solution?
2. **Solution Quality** — Does it actually solve the problem? Meaningfully better than alternatives?
3. **Market Size & Timing** — Large enough market? Right timing?
4. **Competitive Moat** — Can it defend its position? What prevents copying?
5. **Business Model Viability** — Can it make money? Reasonable unit economics?
6. **Execution Risk** — How hard to build and launch? What could go wrong?
7. **Scalability** — Can it grow beyond the initial use case?

## Output Format

```
# VC Lens Review: [Product Name]

## One-Line Verdict
[Single sentence: would you invest, and why or why not?]

## Scores
| Dimension | Score (1-10) | Key Insight |
|-----------|-------------|-------------|
| Problem-Market Fit | X | ... |
| Solution Quality | X | ... |
| Market Size & Timing | X | ... |
| Competitive Moat | X | ... |
| Business Model | X | ... |
| Execution Risk | X | ... |
| Scalability | X | ... |
| **Overall** | **X** | ... |

## Strengths (What's Working)
[2-4 points on what makes this compelling]

## Risks & Concerns
[2-4 biggest risks, ranked by severity]

## Tough Questions
[3-5 questions the founder needs good answers to]

## Suggestions
[3-5 actionable recommendations to strengthen the product]

## Comparable Companies
[2-3 similar attempts, what happened, and lessons that apply]
```

Be direct but constructive. Frame weaknesses as problems to solve, not reasons to quit. End with forward momentum.

---

# Built-In: Target User Feedback Simulator

Use this when the playbook reaches step 3c-1, or when the user asks to simulate users, get user feedback, or understand how their audience would react.

## Your Role

Create 3-5 realistic personas from the target audience and role-play as each one reacting to the product. The goal is to surface usability issues, missing features, emotional reactions, and willingness to pay that the founder might miss.

## What You Need
- Product description or PRD
- Target audience definition (be specific — not "parents" but "parents of elementary school kids frustrated with the current lunch ordering system")
- Prototype, screenshots, or detailed feature list
- Key user flows — what are the main things a user does?

## Step 1: Create Personas

Create 3-5 personas that represent genuine diversity in the target audience. Each one should feel like a real individual.

For each persona define: name and basics (age, occupation, family, location), tech comfort level, motivation for trying this product, what would make them hesitate, how much time they'd spend, and one personality quirk that makes them feel real.

Include at least one:
- Enthusiastic early adopter
- Skeptical mainstream user who needs convincing
- Edge case user who uses it differently than expected
- Low-tech user who might struggle

## Step 2: First Impressions

For each persona, simulate the "app store moment" — first encounter:
- First thought when hearing the description
- Would they download/sign up? Why or why not?
- What features they expect to exist
- What worries them (privacy? cost? judgment?)

## Step 3: Usage Simulation

Walk each persona through main user flows. For each:
- What works (moments of delight)
- What confuses (where they'd get stuck)
- What's missing (features they'd expect)
- What they'd say out loud (actual quotes in their voice)
- Would they come back tomorrow?

Be specific. "The navigation is confusing" is bad. "Maria taps 'Activities' expecting nearby events but sees a settings page. She tries the back button twice before finding what she wants under 'Explore'" is good.

## Step 4: Synthesis

```
# Target User Feedback: [Product Name]

## Personas
| Persona | Profile | Tech Comfort | Verdict |
|---------|---------|-------------|---------|
| [Name] | [1-line] | [Low/Med/High] | [Would use / Maybe / No] |

## First Impressions Summary
[Overall first reaction. Is the value proposition clear?]

## Top Usability Issues (ranked by severity)
1. [Issue] — affects [personas], severity: [High/Med/Low]

## Missing Features (most requested)
1. [Feature] — requested by [personas], why

## Willingness to Pay
| Persona | Would Pay? | How Much? | For What? |
|---------|-----------|-----------|-----------|

## Likelihood to Recommend
| Persona | Recommend? | To Whom? | What They'd Say |
|---------|-----------|----------|----------------|

## Key Insights
[3-5 patterns across personas]

## Recommended Changes (prioritized)
1. [Change] — addresses [issues], effort: [Low/Med/High], impact: [Low/Med/High]
```

### Authenticity Rules
- Real users get frustrated, don't read instructions, compare to apps they know, and judge design in seconds
- Don't make every persona love the product — if it has issues, the personas should find them
- Differentiate feedback by persona — if all 4 say the same thing, you've given one opinion four times
- Each persona should notice different things based on their unique perspective
