# Product Launch Playbook

A Claude skill that guides solo builders through the entire product launch journey — from idea to ship.

## Why I Built This

I was building 4+ products at the same time and kept hitting the same wall — every new idea meant repeating the same steps: competitive research, spec writing, prototyping, getting feedback, figuring out marketing. Same process, different product, over and over.

So I stopped building products for 1.5 hours and built this skill instead. It encodes the entire launch process once so I never have to remember "what comes next?" again. Now when I switch between projects, the playbook picks up where I left off and tells me exactly what to do.

If you're juggling multiple ideas and tired of repeating yourself, this is for you.

## What It Does

This skill acts as your product launch co-pilot, orchestrating a proven multi-phase process:

1. **Discovery** — Competitive research, user research, market sizing, monetization analysis, problem validation
2. **Definition** — PRD/spec writing, interactive prototyping, architecture decisions, VC-style review
3. **Build + Go-to-Market + Validation** — Development, marketing prep, and user feedback (in parallel)
4. **Launch** — Campaign execution and metrics monitoring

It includes three built-in capabilities:

- **Prototype Builder** — Generates interactive React/HTML prototypes from your spec
- **VC Lens Review** — Evaluates your idea across 7 investment dimensions with scores and actionable feedback
- **Target User Feedback Simulator** — Creates realistic personas and simulates their reactions to your product

## Installation

### In Claude Desktop (Cowork mode)

1. Copy the `SKILL.md` file to your skills directory
2. The skill will be automatically available in your next session

### In Claude Code

1. Place `SKILL.md` in your `.claude/skills/` directory (or wherever your skills are configured)
2. The skill triggers automatically on keywords like "launch", "new product idea", "what's next for [product]", etc.

## Setup

### Notion Integration (Recommended)

This skill works best with a Notion database for persistent tracking across sessions.

1. Create a Notion database called "Product Launch Tracker" with the properties listed in the **Notion Integration** section of `SKILL.md`
2. Update the placeholder values in `SKILL.md` with your actual Notion database URL and data source ID

Without Notion, the skill still works — it just won't remember progress between sessions.

### Complementary Skills

This playbook orchestrates other skills. For the full experience, you'll also want:

- `competitive-analysis` — Deep competitor research
- `feature-spec` / `write-spec` — PRD writing
- `system-design` — Architecture decisions
- `roadmap-management` — Feature prioritization
- `campaign-plan` — Marketing campaign planning
- `brand-review` — Brand voice definition
- `metrics-tracking` — Analytics setup

The playbook works without these (it has built-in fallbacks), but they enhance the output quality.

## Usage Examples

```
"I have a new product idea — a school lunch signup system"
"What's next for my project?"
"Evaluate this as a VC — would you invest?"
"Simulate target users for my app"
"Build a prototype of this"
```

## How It Tracks Progress

The playbook uses a checkbox system in Notion to track which steps are complete for each product. When you start a session, it reads your tracker to pick up where you left off. After completing each step, it updates the tracker and saves deliverables both to Notion and to a local `docs/` folder in your project directory.

## Example Output: The Playbook on Itself

The `docs/` folder contains real output from running this skill on itself — a meta-demo of what each phase produces:

| File | Phase | What It Shows |
|------|-------|---------------|
| [competitive-analysis.md](docs/competitive-analysis.md) | 1a | Competitor matrix — PM Skills Marketplace, SaaS checklists, launch platforms |
| [user-research.md](docs/user-research.md) | 1b | Pain points, user quotes, and why nobody solved this before |
| [market-sizing.md](docs/market-sizing.md) | 1c | TAM/SAM/SOM estimates for the Claude skills ecosystem |
| [monetization.md](docs/monetization.md) | 1d | Revenue model comparison (open-source → freemium → ecosystem) |
| [problem-validation.md](docs/problem-validation.md) | 1e | "Why this, why now?" defense against a skeptic |
| [vc-lens-review.md](docs/vc-lens-review.md) | 2g | 7-dimension investor evaluation with scores and tough questions |
| [user-feedback.md](docs/user-feedback.md) | 3c | 4 simulated personas testing the skill, with usability findings |
| [PRODUCT_BRIEF.md](docs/PRODUCT_BRIEF.md) | — | One-page product summary |

This is exactly the kind of output the skill generates for any product you run through it.

## License

MIT
