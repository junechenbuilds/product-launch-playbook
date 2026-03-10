# Target User Feedback: Product Launch Playbook Skill

## Personas

| Persona | Profile | Tech Comfort | Verdict |
|---------|---------|-------------|---------|
| Alex | 28, full-stack dev, 3 side projects, uses Claude Code daily | High | Would use |
| Priya | 35, ex-PM turned indie hacker, building her first SaaS | High | Would use enthusiastically |
| Marcus | 42, teacher building an edtech app on weekends, uses Cowork | Medium | Maybe — needs simpler onboarding |
| Sofia | 24, "vibe coder" using Lovable + Claude, no coding background | Low | Maybe — Notion setup is a barrier |

---

## Persona Details

### Alex — The Serial Side-Project Builder
- **Background:** Full-stack developer at a mid-size company. Codes side projects nights and weekends. Has 3 repos going: a habit tracker, a meal planning app, and a community tool for runners.
- **Tech comfort:** High. Lives in the terminal. Uses Claude Code for everything.
- **Motivation:** "I start too many things and finish none. I need something to keep me accountable."
- **Hesitation:** "Is this going to slow me down with bureaucratic frameworks when I just want to ship?"
- **Quirk:** Skips README files. Figures things out by reading source code.

### Priya — The PM-Turned-Founder
- **Background:** Spent 8 years as a product manager at two startups. Left to build her own B2B SaaS for teacher scheduling. First time doing everything herself.
- **Tech comfort:** High. Comfortable with Claude Code, Notion power user, knows PM frameworks cold.
- **Motivation:** "I know the process — I just need AI to execute the research and analysis parts faster."
- **Hesitation:** "Is this going to teach me things I already know, or actually accelerate my workflow?"
- **Quirk:** Creates a Notion doc for everything. Already has her own launch tracker.

### Marcus — The Weekend Builder
- **Background:** High school math teacher. Had an idea for an app that helps students track homework and get hints. Uses Claude Cowork because he's not a developer.
- **Tech comfort:** Medium. Can follow instructions, uses Notion for lesson plans, but not a power user.
- **Motivation:** "I don't know what I don't know. I need someone to tell me what steps to take."
- **Hesitation:** "This seems like it's built for developers. Am I the right person for this?"
- **Quirk:** Reads every line of documentation before starting.

### Sofia — The Vibe Coder
- **Background:** Graphic designer who started building web apps 3 months ago using Lovable and Claude. Has shipped one simple tool (a color palette generator) and wants to build something real.
- **Tech comfort:** Low. Can use a GUI but panics at terminal commands. Knows Figma better than VS Code.
- **Motivation:** "I can make things look good but I have no idea about market research or business models."
- **Hesitation:** "Notion database setup? Data source IDs? This already sounds too technical."
- **Quirk:** Screenshots everything. Communicates in voice notes.

---

## First Impressions

### Alex
> "A product launch GPS? Okay, interesting. I've seen a million launch checklists... *reads SKILL.md*... wait, this actually tracks state across sessions? And it integrates with Notion? That's not a checklist, that's a system. Let me try it."

**Would install:** Yes, immediately. The cross-session memory is the hook.
**Expected features:** Integration with his existing Claude Code workflow. Ability to skip phases he doesn't need.
**Worry:** "Is it going to be too prescriptive? I don't want to do a full VC review for a side project."

### Priya
> "Oh this is basically what I built manually in Notion, but with AI actually doing the work. The VC Lens Review alone would save me hours of self-doubt. And it references skills I already use like feature-spec and system-design. This feels like it was built for me."

**Would install:** Yes, enthusiastically. Might even contribute improvements.
**Expected features:** Customizable phases, ability to weight different steps, integration with her existing Notion workspace.
**Worry:** "Will it conflict with my existing Notion setup?"

### Marcus
> "Hmm, 'skill for Claude'... I use Cowork, so I think this works for me? *reads README*... okay, I need to create a Notion database with these properties... set up a data source ID... what's a data source ID?"

**Would install:** Hesitant. The Notion setup instructions feel technical.
**Expected features:** A one-click template. Step-by-step setup wizard. Plain language.
**Worry:** "I'm going to mess up the Notion configuration and nothing will work."

### Sofia
> "This sounds amazing — I literally don't know what to do after I build something. But *reads setup*... 'data source ID', 'query_data_sources tool'... I don't understand any of this. Is there a video?"

**Would install:** Probably not without help. The concept appeals to her but the setup is intimidating.
**Expected features:** Visual guides, a template she can duplicate, simpler language.
**Worry:** "Am I too junior for this? Maybe this is for real developers."

---

## Usage Simulation

### Alex — Using the Playbook for His Habit Tracker App

**Flow:** Opens Claude Code, says "what's next for habit tracker?"

- **Works:** Claude checks Notion, says "You've done competitive analysis. I'd suggest user research next." Alex loves this — no catching up needed.
- **Confuses:** The skill suggests the `user-research-synthesis` skill, but Alex has that installed with a slightly different name. He has to figure out the mapping.
- **Missing:** A "quick mode" where he can say "skip everything, just build." Sometimes he doesn't want the process, he just wants to code.
- **Quote:** "The Notion integration is slick. I can switch between three projects and it always knows where I am. This is actually the accountability partner I needed."
- **Come back tomorrow?** Yes. The persistent state is the killer feature for him.

### Priya — Running a VC Lens Review on Her Scheduling SaaS

**Flow:** Says "evaluate my teacher scheduling app as a VC"

- **Works:** The VC Lens Review output is thorough and well-structured. The seven dimensions match how she thinks about product evaluation. The "Tough Questions" section surfaces things she hadn't considered.
- **Confuses:** Nothing — she's a PM, this is her language.
- **Missing:** Ability to compare VC reviews across her products. "Show me which of my ideas scores highest."
- **Quote:** "This is better than the feedback I got from actual VCs at a pitch event. And it's instant. I want to run this on every idea I have."
- **Come back tomorrow?** Absolutely. She'll run every new idea through this.

### Marcus — Starting Discovery for His Homework App

**Flow:** Opens Cowork, says "I have an idea for a homework tracking app for students"

- **Works:** The playbook adds a new row to Notion and starts with competitive analysis. Marcus finds it helpful that it tells him exactly what to do.
- **Confuses:** The skill says to invoke `competitive-analysis` skill. Marcus doesn't know what that means. He types "do the competitive analysis" and it works, but the indirection is confusing.
- **Missing:** Inline explanations of what each phase IS, not just what skill to use. "Phase 1a: Competitive Analysis — this means we'll research what other homework apps already exist and what they do well or poorly."
- **Quote:** "I love that it told me the exact next step. But sometimes it uses words I don't know, like 'TAM/SAM/SOM.' It'd be nice if it explained those."
- **Come back tomorrow?** Yes, but he'll need to re-read the docs each time until the vocabulary becomes familiar.

### Sofia — Trying to Launch Her Design Tool Idea

**Flow:** Opens Cowork, says "I want to build a tool that generates social media templates from a brand kit"

- **Works:** The concept of phases is helpful. She likes that it starts with research, not building — she'd been about to jump straight into Figma.
- **Confuses:** When the skill references saving to a "local product folder" and creating a `CLAUDE.md` file. She doesn't have a project folder. She doesn't know what CLAUDE.md is.
- **Missing:** A "designer mode" that adapts the language and skips developer-specific steps. Also, the Prototype Builder outputs React — she'd prefer a Figma-first or visual approach.
- **Quote:** "The User Feedback Simulator blew my mind — I got fake users to critique my idea and they caught things I hadn't thought of. But I almost didn't get to that point because the setup scared me."
- **Come back tomorrow?** If someone helped her set up Notion, yes. Otherwise she'll abandon it.

---

## Top Usability Issues (ranked by severity)

1. **Notion setup is too technical for non-developers** — affects Marcus, Sofia. Severity: **High**. This is the biggest adoption barrier. Need a one-click Notion template and simpler language.

2. **No "skip ahead" or "quick mode"** — affects Alex. Severity: **Medium**. Experienced builders want to skip phases they've already done mentally. The skill should allow "jump to Phase 3a."

3. **Jargon without explanation** — affects Marcus, Sofia. Severity: **Medium**. Terms like "data source ID", "TAM/SAM/SOM", "CLAUDE.md" need inline explanations or a glossary.

4. **Skill-to-skill handoff is opaque** — affects Marcus. Severity: **Medium**. When the playbook says "use the `competitive-analysis` skill," non-power-users don't know how to invoke it. Need clearer instructions or auto-invocation.

5. **Local file system assumptions** — affects Sofia. Severity: **Low-Medium**. Not all users have a project folder or understand file system concepts. Cowork users may need a different workflow.

## Missing Features (most requested)

1. **One-click Notion template** — requested by Marcus, Sofia. Users should be able to duplicate a pre-built template, not manually create properties.

2. **Cross-product comparison** — requested by Priya. "Which of my 4 ideas has the best VC score?" would be powerful for prioritization.

3. **Phase skip / fast-forward** — requested by Alex. "I already validated this, skip to Build."

4. **Plain language mode** — requested by Marcus, Sofia. Toggle between "PM speak" and "explain it like I'm new to this."

5. **Progress visualization** — requested by all. A visual dashboard showing completion % across phases, ideally in Notion.

## Willingness to Pay

| Persona | Would Pay? | How Much? | For What? |
|---------|-----------|-----------|-----------|
| Alex | Maybe | $10-20/mo | If it saved him 2+ hours/week on context-switching between projects |
| Priya | Yes | $15-30/mo | Premium templates, cross-product analytics, priority support |
| Marcus | No (for now) | Free tier only | Might pay $5/mo once he sees results from his first launch |
| Sofia | No | Free or nothing | Doesn't pay for developer tools; might pay for a course version |

## Likelihood to Recommend

| Persona | Recommend? | To Whom? | What They'd Say |
|---------|-----------|----------|----------------|
| Alex | Yes | Developer friends with side projects | "It's like having a PM that remembers everything across sessions. Install it." |
| Priya | Enthusiastically | PM community, indie hackers | "Finally, a launch framework that's not a static checklist. The VC review alone is worth it." |
| Marcus | Cautiously | Other teachers building apps | "It's really helpful once you get past the setup. Ask a tech friend to help configure Notion." |
| Sofia | Maybe | Designer friends | "The ideas inside are great but it's built for developers. I wish there was a simpler version." |

## Key Insights

1. **The Notion setup is the biggest bottleneck for adoption.** Two of four personas struggled with it. A duplicatable template would solve 80% of this problem.

2. **The skill's value increases with the number of products tracked.** Alex (3 projects) and Priya (multiple ideas) get the most value. Single-product users get less benefit from the cross-session tracking.

3. **The built-in capabilities (VC Review, User Feedback) are the "wow" moments.** Every persona responded most positively to these. They should be featured prominently in marketing.

4. **There's a language gap between developer users and non-developer users.** The skill currently speaks developer. Adding inline explanations or a "beginner mode" would significantly expand the audience.

5. **Experienced PMs want customization; beginners want hand-holding.** The skill needs both modes — "guide me" for Marcus/Sofia and "just track me" for Alex/Priya.

## Recommended Changes (prioritized)

1. **Create a one-click Notion template** — addresses setup barrier, effort: Low, impact: **High**
2. **Add inline explanations for PM jargon** — addresses accessibility, effort: Low, impact: **High**
3. **Support "skip to phase" commands** — addresses flexibility, effort: Medium, impact: **Medium**
4. **Feature VC Review and User Feedback in README** — addresses discoverability, effort: Low, impact: **Medium**
5. **Add a "Notion-free" mode with local markdown tracking** — addresses Notion dependency, effort: Medium, impact: **Medium**
