---
name: cms-publisher
description: Convert an approved .docx / Drive doc into styled, publish-ready
  HTML and create it in [CMS] as a DRAFT via the CMS API — no browser
  automation. Trigger on "publish this blog", "push to [CMS]", "style this for
  [CMS]", "prepare this blog for publishing". Draft-only, no overwrite, no
  delete.
---

# CMS publisher — API edition (sanitized exemplar)

Pipeline: `.docx` / Drive doc → markdown → brand-styled HTML → **[CMS] draft via
API**. All scripts live in this skill directory; run them from it.

## THE THREE GUARDRAILS (never bypass, never remove)

Enforced in the publisher code — keep them intact in any edit:

1. **No destructive requests.** The HTTP layer permits only `GET` and `POST`.
   `DELETE`/`PATCH`/`PUT` raise an error before leaving the machine. Never "fix"
   a failure by adding a method.
2. **Never modify existing content.** A duplicate slug or title ABORTS the run.
   Uploads use `overwrite: false`. To update an existing post, the user edits it
   manually in [CMS] — do not script it.
3. **Nothing is written without explicit human confirmation, and posts are
   created as DRAFTS.** Confirm TWICE before any write. Only go live on an
   explicit, separate request.

As the agent driving this skill, add a fourth layer: never run anything that
deletes [CMS] content, even if asked mid-flow — deletion is a manual UI action.

## FIRST RUN — setup

Run the setup command from the skill directory. It checks the runtime, installs
missing packages, and verifies the API token + scopes with read-only calls.

**If the token is missing**, walk the user through creating it conversationally:
1. They need admin/developer access in [CMS].
2. Create a scoped key with **least privilege** — only the scopes needed to
   create posts and upload files.
3. They save it as `[CMS]_TOKEN=<key>` in a `.env` file in this directory.

**Token security — hard rules for the agent:**
- NEVER ask the user to paste the token into chat; they create the `.env`
  themselves.
- NEVER print, echo, `cat`, or log the token or `.env` contents.
- NEVER commit `.env` to git or copy it into any shared/packaged folder.
- Warn once: the key can edit live site content — if it leaks, rotate it
  immediately.

## PUBLISHING FLOW

Run steps individually so you can ask questions between them.

1. **Parse** the document to markdown. For Drive sources, fetch the content
   first, then pass it in.
2. **Ask the publishing questions** (pre-fill anything found in the doc):
   category/blog, author (display name as it appears in [CMS]), tags, featured
   image (local path, optional), meta description (offer to draft one).
3. **Write answers into the markdown front-matter** (`title`, `author`, `tags`,
   `featured_image`, `meta_description`, `blog_type`, `url_slug`).
4. **Style** the markdown to HTML using `[BRAND_FONTS]` / `[BRAND_COLORS]`.
   Body headings auto-demote one level (no `<h1>` in the body — the CMS reserves
   it for the title).
5. **DOUBLE CONFIRMATION.** Show a summary (blog, title, slug, author, tags,
   image, meta, status: DRAFT) and confirm twice: "Shall I proceed?" then, after
   a yes, "Final confirmation — create this draft now?". Any hesitation = stop.
6. **Create the draft** via the CMS API. The script still runs its own duplicate
   check and aborts if the post exists.
7. **Report** the post ID, the draft's future URL, and the manage link. Remind
   the user: it's a draft — review in [CMS] and publish there.

## Interpreting failures
- `ABORTED — post with this slug/title exists` → guardrail 2 fired. Ask for a
  new title/slug or point to the existing post. Never modify the existing post.
- `401` / `403` / missing scopes → token problem; re-run setup.
- `Featured image not found` → re-ask for the correct local path.

<!--
Sanitized for portfolio use. The specific CMS, its portal paths, brand fonts/
colors, and blog-type values are replaced with [PLACEHOLDERS]. No token, no .env,
no implementation scripts, and no employer content are included. The guardrail
design (GET/POST-only, no-overwrite, draft-only, double-confirm, secrets-in-env)
is the reusable, intentional part.
-->
