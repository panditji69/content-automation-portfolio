# Content Automation Portfolio — Claude Skills for a Marketing Pipeline

> A portfolio case study describing a set of AI "skills" (structured, reusable
> workflows for Claude) that I designed to automate a B2B marketing content
> pipeline end to end: brief → draft → editorial QA → SEO optimization with a
> human approval gate → publish-to-CMS as a reviewable draft.
>
> This repo contains (1) this writeup, (2) a reusable method for rebuilding this
> class of skill at any company, and (3) three sanitized exemplar skills that
> show the architecture without any employer-specific configuration or
> credentials.

---

## What I built

I designed a connected set of Claude skills that turned a manual, multi-person
content process into a guided, repeatable pipeline. Instead of starting each
blog, optimization, or publish from scratch, the team could trigger a skill in
plain language ("optimize this blog", "publish this doc") and Claude would run a
defined workflow — applying the brand style guide, coordinating sub-steps,
pausing for human sign-off at the right moment, and pushing the result to the
CMS as a draft for final review.

The pipeline had three stages, each a skill (or cluster of skills):

| Stage | What the skill does | Why it mattered |
|---|---|---|
| **Create** | Takes a blog idea, produces an outline, then a draft within a word cap, applying the full editorial style guide (voice, banned words, capitalization, punctuation, linking rules) | Every draft started on-brand and on-spec, so reviewers edited substance instead of style nits |
| **Optimize (with approval gate)** | Orchestrates a five/six-stage pipeline for an existing post: pull live ranking/keyword data, diagnose the optimization type, size the effort, propose a plan — **then stop and wait for human approval** before any rewrite; QA the result against hard editorial rules | Prevented over-rewriting and kept a human in control of keyword/strategy decisions, while automating the slow research and QA parts |
| **Publish** | Converts the approved document to styled HTML and creates it in the CMS **as a draft via API**, with strict guardrails: read/create only (no delete/overwrite), duplicate-abort, double human confirmation, secrets kept out of chat and out of git | Removed manual copy-paste-and-format publishing while making it impossible to accidentally overwrite or delete live content |

## My role

I designed the workflows: the stage sequencing, where the human approval gate
sits, the effort-tier logic that controls how much a post may change, the QA
checklist that gates publishing, and the safety guardrails around the CMS
integration. I wrote and iterated the skill definitions and their editorial
rules, and tested them against real content until the output was review-ready.

## Design decisions worth calling out

These are the choices that make the system trustworthy, which is usually what
separates a demo from something a team will actually run:

- **A mandatory human approval gate, by default.** The optimizer never rewrites
  content before a person approves the keyword and the plan. Automation does the
  research and the drafting; the human keeps the strategy decision.
- **Effort tiers instead of "always rewrite."** The optimizer classifies what a
  post actually needs (a keyword swap vs. a full restructure) and binds the
  rewrite to that tier, so a light-touch fix stays light.
- **Publish as a draft, never straight to live.** The publisher creates drafts
  and requires two separate confirmations; going live is a deliberate, separate
  action a human takes in the CMS.
- **Least-privilege, no-destructive-ops integration.** The CMS layer permits
  only read and create calls; delete/update are blocked at the code level. A
  duplicate title or slug aborts the run rather than overwriting anything.
- **Secrets handled correctly.** The API key lives in a local `.env`, is never
  pasted into chat, never printed or logged, and never committed to git.

## Results

> Fill these in with your real numbers before you share this — I didn't want to
> invent metrics. Examples of what to quantify:
>
> - Blog turnaround time: from ~`[X hours/days]` to ~`[Y]`.
> - Editorial review load: `[e.g., style corrections per draft dropped from A to B]`.
> - Volume: `[e.g., N posts created / M posts optimized over the period]`.
> - Consistency: `[e.g., style-guide adherence on first draft]`.

## How this maps to the files here

- **`building-content-skills.md`** — the exact, reusable method for building this
  class of skill at any company. This is the "don't rebuild from scratch"
  asset: feed it to Claude at a new job, fill in the new company's specifics,
  and regenerate the pipeline.
- **`exemplars/`** — three sanitized skill definitions showing the real
  architecture (create, optimize-with-approval, publish) with all
  employer-specific config and credentials replaced by placeholders.

---

*Note on provenance: these skills were built during my employment as marketing
content work. This repository deliberately contains only the reusable
architecture and my own design writeup — no employer style guide, client data,
strategy, or credentials. The exemplars are genericized demonstrations.*
