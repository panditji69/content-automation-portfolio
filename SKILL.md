---
name: content-optimizer
description: Orchestrate end-to-end optimization of an existing [COMPANY] blog
  through a staged pipeline with a mandatory human approval gate. Trigger on
  "optimize this blog", "revamp this post", "improve this blog's ranking",
  "this blog isn't ranking". Coordinates diagnosis, research, planning,
  rewriting, and QA.
---

# Content optimizer — orchestrator (sanitized exemplar)

Drive the full optimization of one blog (or a batch) through the stages below.
**Enforce the approval gate: never rewrite content before the human approves the
keyword and the plan.** Respect the effort tier — do not over-rewrite.

## Inputs
- Blog URL (required).
- Current primary keyword (ask if not given).
- Pause-for-approval (default yes) or end-to-end.

## Stages

### Stage 1 — Strategize (diagnose + plan)
Read the live blog. Pull rank and keyword metrics from **[SEO_TOOL] via its MCP
connector** (discovery → schema → execute; never estimate metrics from memory).
If the connector isn't available, stop and ask for it. Classify the optimization
type and assign an **effort tier**. Produce an Optimization Brief: diagnosed
type, tier, evidence, scope guardrail. No final content changes yet.

### Stage 2 — Research
Confirm alternative keywords and intent; scan the page-1 SERP; gather
confirmed-live internal-link targets and an anchor map; inventory in-content
images (source URL, section, and whether baked-in text carries an old message).
Output a research dossier.

### Stage 3 — Review → APPROVAL GATE
Synthesize into a proposal: 3 title + primary-keyword options with metrics, a
cannibalization check against the site cluster, the internal-link plan, and the
structural changes sized to the tier. **Present to the user and STOP. Wait for
explicit approval or a chosen option before Stage 4.**

### Stage 4 — Write (only after approval)
Follow the `content-blog-pipeline` editorial rules exactly. Apply changes scoped
to the tier:

```
A (Reposition)        restructure + rewrite allowed
B (Keyword swap)      swap keyword across title/headings/meta/body; keep the idea
C (On-page lift)      refresh intro/conclusion + one subheading; add links; update meta
D (Snippet/CTR)       title, meta, freshness only
E (Cannibalization)   differentiate or consolidate as agreed
F (Depth gap)         add a section/example/data; keep existing body
```

Build the deliverable as a `.docx` (use the `docx` skill):
- **SEO data table at the top** (primary + secondary keyword with volume/KD;
  meta title, URL, description).
- **URL block** directly after it (Old URL + change decision).
- Page break, then the blog.
- **Carry over in-content images** as labeled placeholders at their sections,
  each with its source URL; flag any image whose baked-in text is stale.
- Internal links per the dossier (none in the intro). Grounded CTA to close.
- **List of Changes Made** table at the very end (keyword old→new, title
  old→new, URL decision, meta, sections changed).
- Apply `[BRAND]` styling.

### Stage 5 — QA gate
Run the QA checklist: keyword density, banned words, reader-flow (each section
follows the last; the intro's promise is delivered), no verbatim reuse from
linked pages, unambiguous pronouns, no run-ons, required blocks present. Fail →
return to Stage 4 and re-check. Pass → present the final document.

### Stage 6 — Track (optional)
Register the new primary/secondary keywords in the `[SEO_TOOL]` tracking
campaign. **Confirm the exact list first** — this mutates a persistent campaign.

## Rules
- The Stage 3 approval gate is mandatory unless the user explicitly chose
  end-to-end.
- The effort tier is binding. When unsure, choose the lighter touch.
- Present metrics and options as scannable tables.

<!--
Sanitized for portfolio use. Product/brand names, positioning language, the
specific SEO tool, and employer skill names are replaced with [PLACEHOLDERS].
The staged architecture, the approval gate, and the effort-tier logic are the
reusable design.
-->
