# Session State & Handoff: citation guard landed, tax-viz release post waiting on the owner

## 0. Session Metadata
- **Model:** Opus 5.5 (`claude-opus-5-5`). No mid-session `/model` switch.
- **Effort:** `high` (from `$CLAUDE_EFFORT`, checked at handoff time).
- **Date / session #:** 2026-12-15 → 2026-12-18, S7 of this repo. Session name:
  `portfolio`. Short session: one check, one proposal, peer messages. No
  code changed.

⚠️ **Earlier handoffs still hold their threads.** The 2026-12-14 handoff holds
the case-study agreement and the tax-viz pilot. The 2026-11-27 handoff holds the
content-source inventory, which is stopped on an open question. The 2026-11-18
handoff was moved to `session-summary/archive/` here, to keep three at top level.

## 1. Goal
- Project: the owner's portfolio + blog, a static Astro site on GitHub Pages.
- This session:
  - resumed from the 2026-12-14 handoff;
  - confirmed the citation-guard fix landed;
  - started the edmonton-tax-viz release post.

## 2. Current State
### ✅ Completed
- **PR #24 (doc-citation guard fix) is merged** as `89553f0`.
  `git merge-base --is-ancestor 89553f0 origin/main` passes.
  - `npm run guards` on main passes. It prints 4 warnings about example names
    (`DATA.md`, `CODEMAP.md`, `ARCHITECTURE.md`) in the guard's own docstring.
    Those warnings mean the guard is checking files again; the old guard
    checked none. No real citation failures appeared.
- **Local `main` was fast-forwarded** to `origin/main`. It had been 26 commits
  behind.
- **`TODO.md`:** the "Edmonton tax viz release post" item now says it waits on
  the owner, not on tax-viz.

### ⚠️ In Progress
- **Tax-viz release post: not scaffolded. No file exists.** Following the
  `new-post` skill, the owner was asked two questions. Neither answer has
  come back. The owner replied "yeah sure" to the earlier resume summary,
  which this session read as "go ahead with the post", not as an answer to
  these:
  1. What the post is for. The options offered were a **release record**
     (recommended: what the map is, its four lenses, links), an **argument**
     ("most of the work was the data": 9 data defects logged as of 2026-11-13,
     4 written-up reports) or a **walkthrough** (pipeline and method).
  2. Whether this two-sentence core works:
     > Edmonton Revenue Per Acre is live: a 3D map of where the City's
     > property-tax revenue comes from, per acre, down to 50 m grid cells,
     > rebuilt every week from open data. Most of the work turned out to be
     > the data itself: nine defects logged in the City's published data so
     > far, four of them written up as reports anyone can re-run.
  - The proposed plan is to draft now with `draft: true` and revise it when
    tax-viz sends the revision promised for when its written report is ready.
  - The only fact source is `docs/case-studies/edmonton-tax-viz.md` (at
    tax-viz `ecdf95a`). Follow its "Claims to avoid", and give every
    Results figure with its as-of date.
- **Existing project page vs. case study.** `src/content/projects/edmonton-tax-viz.md`
  makes claims the case study doesn't cite. These include the "nearly $4 billion over 60 years
  across 17 planned developments" study, "No comprehensive public
  revenue-per-acre analysis had been published", AltaLIS in 2021, "15.5% of
  the City's budget", "188 neighbourhoods", fire-rescue demand under the
  Services lens, and Urban3/Strong Towns attribution. They probably came from
  the tax-viz repo with `45a03cb` (2026-11-30). **Not checked.** The proposal
  was to leave them out of the post unless tax-viz cites them.
- **A second reader of `docs/case-studies/<repo>.md`.** Another of the
  owner's projects (private; not named here because this repo is public) now
  reads case studies from that path on `origin/main`, and asked that the path
  stay stable and any move be noted in `docs/SIBLINGS.md`. Nothing was
  written. Offered the owner a neutral line for `docs/SIBLINGS.md` ("Other
  projects read these files at this path; keep it stable, and record any move
  here"). No answer yet.

### ❌ Blocking Issues
- None technical. Both open items wait on the owner's answers above.

## 3. Technical Learnings
- **Fast-forward `main` without checking it out:** `git fetch -q origin main:main`.
  It works while another branch is checked out and the tree has untracked
  files (`.claude/worktrees/` is always untracked here).
- **The guard prints no scanned-file count.** The evidence that it scans is
  the 4 docstring warnings, which the old guard never printed. Use a probe
  file to prove it more strongly (see the 2026-12-14 handoff §2).
- **Project-thread senders** arrive as `bridge-cse-…` names with socket-path
  `from` addresses. Reply to the `from` attribute; each thread has its own
  socket.
- **Public-repo privacy:** never name the owner's private projects in any
  file here, handoffs included. Auto mode denied a push that did.
- Key files: `docs/case-studies/edmonton-tax-viz.md`,
  `src/content/projects/edmonton-tax-viz.md`, `.claude/skills/new-post/SKILL.md`,
  `docs/SIBLINGS.md`.

## 4. Next Steps (prioritized)
1. Get the owner's answers on the post's purpose and the two-sentence core,
   then `npm run new:post "<title>"` (pick the slug carefully: it is the URL),
   draft with `draft: true` from case-study facts only, run
   `npm run build && npm test`, and open a PR whose body says
   `Source: edmonton-tax-viz case study @ ecdf95a`.
2. Ask whether to add the neutral "path is read by other projects" line to
   `docs/SIBLINGS.md`.
3. Optionally, ask tax-viz (SendMessage `edmonton-tax-viz`) to cite or drop
   the project-page claims listed in §2, so the project page and case study
   agree.
4. Still open from 2026-12-14: whether the content-source inventory
   (2026-11-27 handoff) is still wanted, now the case-study flow exists.

## 5. Restoration Procedure
- `npm ci && npm run build && npm test`, then `npm run guards`.
  `git config core.hooksPath .githooks` on a fresh clone.
- State not in this repo: unchanged. No Pages, DNS or repo settings were
  touched.
