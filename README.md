# Claude Skills for Product Marketing, Positioning & GTM

**24 Agent Skills I built** to run real product marketing work with Claude Code, plus two third-party packs I keep installed alongside them.

These are not prompt templates. Each skill is a facilitation system: it asks the questions a consultant would ask, applies a named framework, refuses to answer when the input is too thin, and tells you which other skill to use instead when you picked the wrong one.

---

## The problem this solves

Ask a general-purpose AI for "positioning for my B2B SaaS" and you get a plausible paragraph that fits any company. It doesn't know April Dunford's five steps, it doesn't ask what customers would buy if you didn't exist, and it will never tell you that your problem isn't the copy.

A skill fixes that by encoding the method. When you invoke `b2b-positioning-diagnostic`, Claude walks the actual Dunford sequence, one step at a time, and refuses to skip to the answer. The output is the output of the framework, not of a language model guessing what positioning sounds like.

I use these daily as a fractional Product Marketing consultant across early-stage B2B SaaS, growth-stage startups, and Italian SMEs.

---

## What is an Agent Skill?

A folder with a `SKILL.md` file inside. Claude Code reads the description, and when your request matches, it loads the full instructions and follows them.

You don't call it like a command. You just describe what you need in plain language, and the right skill activates:

```
> analizza il positioning di questo prodotto, perdiamo deal contro competitor sbagliati
  → loads b2b-positioning-diagnostic

> scrivi l'H1 della homepage
  → loads b2b-h1-writer
```

Some skills are 5 KB. Some are 26 KB with eleven supporting reference files. The depth is in the `references/` folder, loaded only when the task needs it.

---

## Skills I built

### Positioning & messaging

| Skill | What it does | Framework |
|---|---|---|
| `b2b-positioning-diagnostic` | Guided facilitation through the 5-step positioning framework: competitive alternatives → differentiated value → target customers → market category → canvas. Handles multi-product architecture. | April Dunford, *Obviously Awesome* |
| `positioning-framework-estner` | Faster, more prescriptive alternative: pick a Primary Anchor (Activity / Use Case / Product Category / Competitive Alternative), then a Secondary Angle. Built for pre-PMF founders who need a bet now, not perfect data later. | Alex Estner |
| `b2b-h1-writer` | Writes and scores homepage H1s. Two valid formulas only: Category + Differentiation, or JTBD + Differentiation. Generates 3-5 variants, scores them on 4 criteria. | Fletch (Anthony Pierri + Rob Kaminsky) |
| `saas-homepage-analyzer` | Two modes: build a homepage from raw material (anchor, UVP canvas, structure, copy drafts), or audit an existing one section by section. | none |
| `pricing-teardown` | Conversion audit of a SaaS pricing page across 10 dimensions, 7 on buyer UX and 3 on AI-agent readiness. Scores 1-4 per dimension, outputs a letter grade. | none |

### Go-to-market & demand

| Skill | What it does | Framework |
|---|---|---|
| `gtm-icp-definition` | Builds or pressure-tests an ICP from actual customer data. Covers market energy segments, ECP vs ICP, winning indicators, buying triggers, buying committee, negative ICP. | none |
| `inbound-how-to-start-albanese` | Maps inbound onto four surfaces (existing vs latent demand × your surface vs borrowed), runs the twenty-requests test, sequences quadrants by ticket size, and closes with a measurement pact. Covers non-digital channels too: trade shows, showrooms, direct mail. | Albanese (Build with Cez) |
| `demand-gen-campaign-brief` | Full campaign brief in 12 sections with the SCOPE framework, 3 messaging pillars with proof points, channel mix with budget split, KPIs calibrated on real benchmarks. | none |
| `sales-demo-estner` | Prepares B2B SaaS demo calls with a 10-step golden structure and SPICED discovery. Second mode diagnoses demos that don't convert against six anti-patterns. | Alex Estner |
| `sales-deck-creator` | Turns a raw product description into a narrative sales deck, ready for Gamma. | none |
| `case-study-creator` | Structures a B2B case study that speaks to the *next* buyer in the segment, not a retelling of the work done. | none |

### Strategy & business

| Skill | What it does | Framework |
|---|---|---|
| `strategic-advisor` | Sparring partner for company strategy. Three modes: reverse-engineer an existing business, audit a formulated strategy, or build one from zero. | Roger Martin, Richard Rumelt, Patel |
| `pmi-strategy-advisor` | Same job for established SMEs: diagnoses the organizational forces that drive real decisions, not the stated strategy. Five-force radar plus stated-vs-revealed strategy. | Martin, Rumelt |
| `business-case-builder` | Four steps: draft the central assumption, break it into value drivers, evaluate confidence/impact/effort, connect to value capture. Outputs upside as a range with a risk-adjusted view and a kill threshold. | Leah Tharin (ProducTea) |
| `how-small-brands-growth` | Diagnoses the growth strategy of challenger consumer brands through five disruption vectors. | Kinner, Pauwels |
| `brand-culture-b2c-analyst` | Reads B2C brands, campaigns and trends across three layers: operating playbook, strategic framework, cultural intelligence. | Ana Andjelic, Jasmine Bina |
| `okr-hybrid` | OKR + NCT hybrid: Narrative, Commitments with leading/lagging indicators, health metrics, tasks. Creates, validates, or cascades. | none |

### Content & product

| Skill | What it does |
|---|---|
| `linkedin-viral-post-writer` | LinkedIn posts in a defined personal voice, for B2B SaaS founders |
| `linkedin-carousel-creator` | 15-24 slide carousels from articles, notes or frameworks |
| `newsletter-writer` | Long-form newsletter articles, classified across 10 editorial categories |
| `infographic-creator` | Infographics as React/JSX artifacts plus a prompt for external AI image tools, 18 layouts |
| `content-radar` | Biweekly radar: monitors reference authors and core-theme conversations, maps them onto your POVs, outputs prioritized content angles |
| `prd-writer` | PRDs for traditional and AI features, with behavior contracts and rollout plans |
| `skill-builder` | Builds new Agent Skills through a five-phase workflow. The skill that made most of the others. |

---

## Included third-party packs

Kept in this repo because I use them alongside mine, and because cloning the whole folder is easier than cherry-picking. **I did not write these**, and they are noticeably shallower than the skills above.

| Pack | Count | What it covers |
|---|---|---|
| `pm-*` | 64 | General product management: discovery, execution, market research, product strategy, analytics, toolkit |
| `n8n-*` | 7 | n8n workflow automation: node config, expression syntax, code nodes, validation |

---

## Install

You need [Claude Code](https://claude.com/claude-code) installed. Then clone this repo into the folder where Claude Code looks for skills:

**macOS / Linux**
```bash
git clone https://github.com/stefanomartiradonna/claude-skills.git ~/.claude/skills
```

**Windows**
```bash
git clone https://github.com/stefanomartiradonna/claude-skills.git %USERPROFILE%\.claude\skills
```

If `~/.claude/skills` already exists, clone somewhere else and copy in only the folders you want. Each skill is self-contained, so you can take one and ignore the rest.

Restart Claude Code. That's it, there is nothing to configure.

### Check it worked

Open Claude Code in any folder and type:

```
scrivi l'H1 della homepage per un tool di scheduling per team sales
```

If `b2b-h1-writer` activates and starts asking you about category and differentiation instead of immediately producing five headlines, the install is good.

---

## A note on languages

Most skills are written in Italian and produce Italian output by default, because that is the language I consult in. The frameworks, the structure and the skill names are in English, and every skill will produce English output if you ask it to. If you want a skill permanently in English, edit the language rule at the top of its `SKILL.md`.

---

## Attribution

These skills codify other people's frameworks. The thinking is theirs, the implementation is mine, and it is worth reading the original work rather than only running the skill:

**April Dunford** (*Obviously Awesome*) · **Alex Estner** · **Anthony Pierri & Rob Kaminsky** (Fletch) · **Roger Martin** (*Playing to Win*) · **Richard Rumelt** (*Good Strategy / Bad Strategy*) · **Leah Tharin** (ProducTea) · **Albanese** (Build with Cez) · **Ana Andjelic** · **Jasmine Bina** · **Clayton Christensen & Bob Moesta** (Jobs to Be Done)

---

## Author

**Stefano Martiradonna**, Fractional Product Marketing

I work with early-stage and growth B2B SaaS on positioning, messaging, GTM motion and business models, and occasionally with Italian SMEs on the same problems in a very different organizational context.

- Newsletter: [da 0 al PMF](https://daozeroalpmf.substack.com): positioning and product marketing, in Italian
- LinkedIn: [stefanomartiradonna](https://linkedin.com/in/stefanomartiradonna)
- Site: [stefanomartiradonna.com](https://stefanomartiradonna.com)

Related repos: [System-content-flywheel](https://github.com/stefanomartiradonna/System-content-flywheel) (editorial system with persistent memory) · [claude-brain](https://github.com/stefanomartiradonna/claude-brain) (portable Claude Code config)
