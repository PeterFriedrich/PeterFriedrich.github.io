# Session State & Handoff: tax-viz corrections live, review set up, open-data-landscape next

## 0. Session Metadata
- **Model:** Opus 5.6 (`claude-opus-5-6`). No mid-session `/model` switch seen.
- **Effort:** `high` (from `$CLAUDE_EFFORT`, checked at handoff time).
- **Date / session #:** 2026-12-23 → 2026-12-24, S8 of this repo. Session name:
  `portfolio`.

⚠️ The 2026-11-27 handoff (content-source inventory, stopped on an open
question) moved to `session-summary/archive/` to keep three at top level.

## 1. Goal
- Project: the owner's portfolio + blog, a static Astro site on GitHub Pages.
- This session: settle what the edmonton-tax-viz release post is for. That
  turned into case-study corrections and a longer review with the owner.

## 2. Current State
### ✅ Completed
- **PR #28 merged and deployed** (`ac06313`): case study corrected from
  `edmonton-tax-viz` @ `b4a962f`. Five published reports, not four. The 2,448
  accounts are missing from the 2025 slice, nearly all of them from 2024 too.
  Two since-fixed consequences and two "Claims to avoid" lines were added.
  The live project page got the same wording and the fifth report.
- **PR #29 merged** (`7658623`): placeholder post at
  `src/content/blog/edmonton-revenue-per-acre.md`, `draft: true`.
- **`TODO.md`:** the owner named `edmonton-open-data-landscape` as the next
  project for the portfolio (2026-12-24).

### ⚠️ In Progress
- **Tax-viz post.** The angle "the map was the easy part" is not supported by
  that repo's history. The angle it does support: the data looked fine, and the
  project's own checks agreed with it. The owner has not signed off on a core.
  They want the final summary to come out of a longer conversation about what
  went wrong on the engineering and human sides.
  - Private notes for that conversation exist outside this repo. The path is in
    this repo's auto-memory (`tax-viz-retrospective-notes`). Never name or
    quote them here.
  - The owner talks to whichever repo session is relevant. Sessions share the
    notes file, and message each other about it only when the owner asks.
  - The first question (the human side of the wrong-year error) was asked and
    not answered yet.
- **`edmonton-open-data-landscape`.** Nothing drafted. Checked at its `53ec3f9`:
  the README is still the data template's, there is no GitHub Pages site (the
  API returns 404), and `docs/SIBLINGS.md` has no row for it. The owner was not
  yet asked where the public version will live. That session was not messaged.

### ❌ Blocking Issues
- None technical.

## 3. Technical Learnings
- **Modelled, not collected:** the $69.5M was an error in the project's modelled
  levy. The City lost nothing, and its rows were sound; only the label was wrong.
- **Two figures to handle with care:** it is 342 of 406 identical
  neighbourhoods, not 343. Don't quote the July dollar or percent figures for
  the Downtown decline; they treated the 2026 roll as 2025.
- **Trunk names differ:** both `edmonton-tax-viz` and
  `edmonton-open-data-landscape` use `master`; this repo uses `main`.

## 4. Next Steps (prioritized)
1. `edmonton-open-data-landscape`: get the owner's answer on where its public
   page will live. Then that project writes its README and sends a first
   case-study version (`docs/SIBLINGS.md` §3–§4). Commit it, add the §2 table
   row, then propose the project entry.
2. Tax-viz review: when the owner raises it, read the private notes file and
   record their words there. Write the post only from lines they agreed.
3. Still waiting on the owner:
   - whether the City gets the defect reports before the tax-viz post;
   - whether to add the neutral "other projects read this path" line to
     `docs/SIBLINGS.md` (2026-12-18 handoff §2);
   - whether the content-source inventory is still wanted
     (`session-summary/archive/2026-11-27-owner-actions-and-sources.md`).
4. The project page still makes claims the case study doesn't cite (2026-12-18
   handoff §2). `edmonton-tax-viz` has not been asked about them.

## 5. Restoration Procedure
- `npm ci && npm run build && npm test`, then `npm run guards`.
  `git config core.hooksPath .githooks` on a fresh clone.
- State not in this repo: the private notes file above. No Pages, DNS or repo
  settings were touched.
