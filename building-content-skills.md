# Building a Content-Automation Skill Pipeline — Reusable Method

This is the exact method for rebuilding the create → optimize → publish pipeline
at a new company, without starting from scratch. The architecture is the
reusable asset; everything company-specific is a labeled placeholder you fill in
once. Hand this file to Claude at a new job, answer the "fill these in" prompts,
and it can regenerate the pipeline for that company's brand, CMS, and tools.

Placeholders to resolve for a new employer:

| Placeholder | What it is | Where to get it |
|---|---|---|
| `[COMPANY]` | Company / brand name | — |
| `[PRODUCT]` | Product(s) you write about | — |
| `[BRAND_STYLE_GUIDE]` | Voice, banned words, capitalization, punctuation, linking rules | The company's own style guide |
| `[BRAND_COLORS]` / `[BRAND_FONTS]` | Heading/body fonts and hex colors | Brand guidelines |
| `[SEO_TOOL]` | Ranking/keyword data source (Semrush, Ahrefs, GSC…) | Available MCP connector |
| `[CMS]` | Where posts are published (WordPress, HubSpot, Webflow, Contentful…) | The company's stack |
| `[CMS_API]` | The CMS's create-post API + auth model | CMS API docs |
| `[REFERENCE_POSTS]` | 3–5 recent published posts to pattern-match | The live site |

---

## 0. Anatomy of a skill (what "a skill" actually is)

A skill is a folder with a `SKILL.md` file. The file has two parts:

1. **Frontmatter** — YAML at the top with a `name` and a `description`. The
   `description` is the most important line in the whole file: it's what makes
   Claude *trigger* the skill. Write it to name the task plus the phrases a user
   would actually say ("optimize this blog", "publish this doc"). If triggering
   is unreliable later, the fix is almost always a sharper description, not a
   different workflow.
2. **Body** — the instructions: inputs, the step sequence, the rules, and any
   scripts the skill calls.

```markdown
---
name: my-skill-name
description: One sharp sentence on what it does + the exact trigger phrases a
  user would type. Name the task, not the mechanism.
---

# Title
Inputs → numbered steps → rules → related skills.
```

Scripts (Python, etc.) live in the same folder and are called from the body.
Keep secrets out of the folder — see §4.

---

## 1. The CREATE skill

**Goal:** idea in → on-brand draft out.

**Build steps:**

1. **Capture the brand rules once.** Paste `[BRAND_STYLE_GUIDE]` into the skill
   body (or, better, reference a `style-guide.json`/`style-guide.md` the skill
   reads). A complete style guide covers: voice principles, words/phrases to
   avoid, one-term-per-concept vocabulary, capitalization, punctuation,
   headings, emphasis rules, and linking rules.
2. **Give it patterns to match.** List `[REFERENCE_POSTS]` so drafts inherit the
   house structure.
3. **Set hard constraints.** Word cap, required sections (intro → body → CTA),
   US/UK spelling, acronym handling.
4. **Define the output shape.** Outline first, then the full draft. If drafts
   feed a publishing step, output a `.docx` (use the `docx` skill) so formatting
   survives.

**Reusable template:**

```markdown
---
name: content-blog-pipeline
description: Generate an on-brand blog for [COMPANY] from an idea — outline
  first, then a draft within [WORD_CAP] words, applying the [COMPANY] style
  guide and matching recent published posts. Trigger on "write a blog",
  "draft a post about…", "create blog content".
---

Create an outline, then a draft of no more than [WORD_CAP] words for [COMPANY],
following the style guide and the pattern of recent posts.

Reference posts: [REFERENCE_POSTS]

Style guide: [BRAND_STYLE_GUIDE]
  # voice principles, banned words, capitalization, punctuation, headings,
  # emphasis, linking rules, QA checklist — the company's own values go here

Rules:
- Outline first; get a nod; then draft.
- Stay within the word cap. One term per concept. US/UK spelling: [CHOOSE].
- Close on the standard CTA: [CTA].
```

---

## 2. The OPTIMIZE skill (orchestrator + approval gate)

**Goal:** improve an existing post safely, with a human owning the strategy call.
This is the strongest automation-design showcase, because it coordinates several
sub-steps and deliberately pauses.

**The stage pattern (the reusable core):**

1. **Strategize** — read the live post; pull ranking + keyword data from
   `[SEO_TOOL]` via its MCP connector (never estimate metrics from memory; if
   the connector is missing, stop and ask for it). Classify what the post needs
   and assign an **effort tier**.
2. **Research** — confirm alternative keywords and intent, scan the SERP, gather
   internal-link targets from live site pages, inventory existing images.
3. **Review → APPROVAL GATE** — synthesize into a proposal (title/keyword
   options with metrics, a cannibalization check, the link plan, the structural
   changes sized to the tier). **Present it and STOP. Wait for explicit
   approval or a chosen option.** This gate is the point of the whole design.
4. **Write** — *only after approval.* Apply changes **bound to the effort tier**
   (a keyword swap stays a swap; a full restructure is only for posts that need
   it). Reuse the CREATE skill's editorial rules. Produce the deliverable (e.g.
   `.docx`) with an SEO data table, a change log, and image placeholders.
5. **QA gate** — run a hard checklist (keyword density, banned words,
   reader-flow, no verbatim reuse from linked pages, required blocks present).
   Fail → return to step 4. Pass → present the final doc.
6. **Track** (optional) — register new keywords in the `[SEO_TOOL]` campaign,
   confirming first since it mutates a persistent campaign.

**The two rules that make it trustworthy:**
- The approval gate is mandatory unless the user explicitly chose end-to-end.
- The effort tier is binding; when unsure, choose the lighter touch.

**Effort-tier template (adapt the letters/labels to your taxonomy):**

```
Tier A (Reposition)  → restructure + rewrite allowed
Tier B (Keyword swap)→ swap keyword across title/headings/meta/body; keep the idea
Tier C (On-page lift)→ refresh intro/conclusion + one subheading; add links; update meta
Tier D (Snippet/CTR) → title, meta, freshness only
Tier E (Cannibalization) → differentiate or consolidate, as agreed
Tier F (Depth gap)   → add a section/example/data; keep existing body
```

---

## 3. The PUBLISH skill (API, draft-only, guarded)

**Goal:** approved document → CMS draft, fast, with zero chance of clobbering
live content.

**The guardrail pattern (keep all of it; this is what makes it safe to run):**

1. **Non-destructive by construction.** The HTTP layer permits only `GET` and
   `POST`. `DELETE`/`PATCH`/`PUT` raise an error before leaving the machine.
   Never "fix" a failure by adding a method.
2. **Never modify existing content.** A duplicate slug/title *aborts*. Uploads
   use `overwrite: false`. Updating an existing post is a manual action the
   human does in the CMS.
3. **Draft + double confirmation.** Posts are created as drafts. Ask the user to
   confirm twice before any write. Going live is a separate explicit step.

**Secret handling (hard rules):**
- The API key lives in a local `.env` (`[CMS]_TOKEN=…`), created by the user
  themselves — never pasted into chat.
- Never print, echo, `cat`, or log the token or `.env`.
- Never commit `.env` to git or copy it into any shared/packaged folder.
- Use least-privilege scopes (only what create-post needs).

**Flow:** parse doc → markdown → ask publishing questions (category, author,
tags, featured image, meta description) → write front-matter → style to HTML
with `[BRAND_COLORS]`/`[BRAND_FONTS]` → **double-confirm** → create draft via
`[CMS_API]` → report the post ID + manage link and remind the user it's a draft.

**Reusable template:**

```markdown
---
name: cms-publisher
description: Convert an approved .docx/markdown doc into styled HTML and create
  it as a DRAFT in [CMS] via API. Trigger on "publish this blog", "push to
  [CMS]", "prepare this for publishing". Draft-only, no overwrite, no delete.
---

# THREE GUARDRAILS (never remove)
1. GET/POST only — destructive methods are blocked in code.
2. Duplicate slug/title ABORTS; uploads overwrite:false; updates are manual.
3. Create as DRAFT; confirm twice before any write; --publish only on explicit ask.

# Secrets
Token in local .env as [CMS]_TOKEN. Never paste in chat, never print, never commit.

# Flow
parse → front-matter → style ([BRAND_COLORS]/[BRAND_FONTS]) → DOUBLE CONFIRM →
create draft via [CMS_API] → report post ID + manage link + "it's a draft".
```

---

## 4. Tooling checklist (everything the pipeline relies on)

- **`docx` skill** — for `.docx` deliverables that carry formatting into publish.
- **An MCP connector for `[SEO_TOOL]`** — for live ranking/keyword data. The
  optimizer should refuse to guess metrics and ask for the connector if absent.
- **The CMS's create-post API** (`[CMS_API]`) + a least-privilege token in
  `.env`.
- **An ask-the-user mechanism** — to run the approval gate and the publishing
  questions as explicit, answerable prompts.
- **A branding/styling step** — fonts + colors applied at publish time.

## 5. Rebuild order at a new job

1. Resolve the placeholder table at the top (one short discovery pass).
2. Build CREATE first; validate output against `[REFERENCE_POSTS]`.
3. Build PUBLISH next; test on a throwaway draft; verify guardrails fire
   (try a duplicate, confirm it aborts).
4. Build OPTIMIZE last; it reuses CREATE's rules and the `[SEO_TOOL]` connector.
5. Keep the approval gate and the draft-only/no-overwrite guardrails intact —
   they're what make people trust it enough to actually use it.
