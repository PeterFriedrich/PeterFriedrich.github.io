# TODO

The source of truth for what's left. Read first every session; update in place.

**Format contract** (`tools/todo_archive.py` depends on it): top-level items are
`- [ ]` / `- [x]` lines directly under `## Open work`; `###` sub-headings may
group them; closed items are moved to `docs/TODO_archive.md` by the tool, which
leaves a one-line stub under `## Done`. An open item can be stale — reproduce
the symptom before acting on it.

## Open work

### Waiting on the owner

- [ ] **Owner runs:** `Settings → Pages → Build and deployment: make sure Source is "GitHub Actions" (or turn off the branch build)` — GitHub's own Jekyll "pages build and deployment" run still fires on every push to main and has failed on every one since 2026-09-21, so the repo shows a red X even though `deploy.yml` publishes fine. If that Jekyll build ever succeeded it would publish the raw repo over the site. Do NOT add `.nojekyll` as a fix: under a branch source it would make that build succeed · confirm: the next push to main shows no "pages build and deployment" run · medium · since 2026-11-30
- [ ] **Owner runs:** `Create one Google Drive folder for portfolio writing and share it as Viewer with the server's service account (its email is client_email in ~/.config/server-ops/gdocs-sa.json)` — unblocks the Google Docs content pipeline below · confirm: `gdocs.py` can list the folder · low, no deadline · since 2026-10-14

### Content

- [ ] **Next portfolio project: `edmonton-open-data-landscape`** (owner,
      2026-12-24). It feeds a case study first (`docs/SIBLINGS.md` §4), then a
      project entry. As of 2026-12-24 its README is still the template's, and
      it has no GitHub Pages site for the entry to link to.
- [ ] **Google Docs as the content source of truth** (owner decision
      2026-10-03). Blocked on owner: a Drive folder shared with the server's
      service account, a private content-repo name, and approval of a daily
      export cron. Plan, export quirks and tooling:
      `session-summary/archive/2026-10-14-template-sync-and-gdocs.md` §2–§4. Needs a
      `docs/DECISIONS.md` row and edits to `CLAUDE.md`/`docs/CONTENT.md` once
      the shape is settled.
- [ ] **Port the five v1 project write-ups** from `archive/v1-2022/index.html`,
      one entry each, checking every claim and link before it goes live:
      Omdena/DriQ Health IoT monitoring, Omdena/Azolla soil organic carbon,
      machine reliability from sound, AMII solar power capstone, UAIS skin
      cancer webapp. ⚠️ Several link to Google Drive and Omdena pages from
      2021 — **verify each still resolves**; link rot is the likely finding.
- [ ] **Add entries for the recent work** that post-dates v1:
      `alberta-regional-viz`, `noise-complaint-map`,
      `cc-data-project-template`. These are the strongest portfolio pieces.
      (`edmonton-tax-viz` is done, 2026-11-30.)
- [ ] **Edmonton tax viz release post** — the case study is on main
      (`docs/case-studies/edmonton-tax-viz.md`). A general placeholder is
      drafted at `src/content/blog/edmonton-revenue-per-acre.md`
      (`draft: true`). The final summary comes out of a review with the owner
      and `edmonton-tax-viz` of what went wrong on the engineering and human
      sides; don't publish the placeholder as the post. Also the owner's call:
      whether the City gets the defect reports first.
- [ ] **Rewrite `src/pages/about.astro` in your own voice** — the current text
      is stitched from the v1 About section and is deliberately thin.
- [ ] **Write the first real post, or delete `how-this-site-works.md`** — it is
      a draft template masquerading as a colophon. Decide which it is.

### Site

- [ ] **Decide on tag pages** — tags are displayed but not browsable. Either
      build `/tags/[tag]` or stop rendering them as if they were links.
- [ ] **Add an OG image** — link previews are currently text-only. A single
      static image is enough; per-post generated images are not worth the build
      complexity yet.
- [ ] **Check contrast in dark mode** against WCAG AA, specifically
      `--fg-muted` on `--bg` and `--accent` on `--bg`. Untested, asserted by
      eye only.

### Workflow apparatus

- [ ] **Extract `.claude/` into a plugin** once a workflow fix has to be
      hand-copied between this repo and `cc-data-project-template` a second
      time. The `/handoff` skill, `handoff_gap.py`, `.githooks/pre-push` and
      `todo_archive.py` now exist in two places and will drift.
- [ ] **Decide whether `tools/retrieval_report.py` is worth porting** — the
      Read/Grep/Glob logging hook was deliberately left out of
      `.claude/settings.json` as overkill for a repo this size. Revisit if
      context pressure ever becomes real here.

## Done

Closed items moved out of `## Open work` live in **`docs/TODO_archive.md`** — one line each below, reasoning there.

- [x] **The live site is currently EMPTY** — CLOSED 2026-11-30 · `docs/TODO_archive.md`

- [x] **Rename the repo to `PeterFriedrich.github.io`** — DONE 2026-09-21 · `docs/TODO_archive.md`
- [x] **Set Pages source to "GitHub Actions"** · `docs/TODO_archive.md`
