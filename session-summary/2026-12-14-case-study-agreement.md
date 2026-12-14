# Session State & Handoff: case-study agreement, tax-viz pilot landed

## 0. Session Metadata
- **Model:** Opus 5.5 (`claude-opus-5-5`), one model throughout, no mid-session switch
- **Effort:** `medium` (from `$CLAUDE_EFFORT`, checked not recalled)
- **Date / session #:** 2026-12-14, S6 of this repo. The session was started
  by a message from `server`, not by the owner. Session name: `portfolio`.

⚠️ **The earlier handoffs still hold their threads.** The 2026-11-27 handoff
owns the content-source inventory, which stopped on an open question. The
Google Docs pipeline plan is in
`session-summary/archive/2026-10-14-template-sync-and-gdocs.md` §2–§4. That
file was moved to the archive here, to keep three handoffs at top level. The
backlog is in `TODO.md`.

**Commits from earlier sessions that no handoff records.** They were made
2026-11-30 → 2026-12-01, and their sessions are out of context. Known here
by subject line only:
- `45a03cb` publishes edmonton-tax-viz as the first project entry.
- `6e65e8b` adds a TODO owner action for the failing legacy Jekyll Pages build.
- `a9437fb` adds a screenshot to the tax-viz project page.
- `fc5fbe7` adds optional project-card thumbnails (DECISIONS row 2026-11-30).
- `93f20c0` updates the homepage intro lede (PR #22).

## 1. Goal
- Project: the owner's portfolio + blog, a static Astro site on GitHub Pages.
- This session:
  - drafted and landed the agreement for how other projects on the box feed
    case-study facts to this site;
  - landed the first case study, from edmonton-tax-viz.

## 2. Current State
### ✅ Completed
- **PR #23, merged:** the case-study agreement. `docs/SIBLINGS.md`, a
  DECISIONS row dated 2026-12-14, a Key Files pointer in `CLAUDE.md`, and a
  TODO line for the tax-viz release post. Its commits `dbcb1ae` and `60ba80d`
  are confirmed on `origin/main` with `git merge-base --is-ancestor`.
  - **The owner's design changed mid-PR, relayed by `server`.** The first draft
    put `docs/CASE_STUDY.md` in each feeding project's own repo. The owner
    rejected that: a portfolio file doesn't belong in an open-source repo.
  - **What landed:** one copy per project, kept here at
    `docs/case-studies/<repo>.md`.
    - The project drafts it and sends the full text, or later a unified diff
      against this repo's `origin/main`, by SendMessage. `portfolio` checks it
      and commits it in a PR. The project never edits this repo.
    - Each fact line cites its source in the project's repo (file §section,
      commit, PR or URL; never a line number), at the `Last reviewed` commit.
    - This repo is public, so every case study is public. The last section is
      "Claims to avoid", and anything confidential is sent by message only.
  - `scripts/check_doc_citations.py` excludes `docs/case-studies`, because those
    citations point into other repos.
- **PR #25, merged by the owner (`ff16a42`):**
  `docs/case-studies/edmonton-tax-viz.md`, Status: presentable.
  - The source is edmonton-tax-viz at `ecdf95a`.
  - Every citation was checked against that commit with
    `git -C ~/edmonton-tax-viz show ecdf95a:<path>`. Three lines weren't
    supported by their cited source. tax-viz revised them in `ee63329`.
  - The owner's "presentable" confirmation was relayed by tax-viz. A PR
    comment asked the owner to treat merging as confirmation, and they merged.
  - Commits `7c217ac`, `ee63329` and `25323e2` are confirmed on `origin/main`.
  - `docs/SIBLINGS.md` §2 marks the pilot presentable.
- **Messages:**
  - `server` was told the PR links and about the guard bug (below), with a
    suggestion to tell `template`.
  - tax-viz was told the path, the format, the review result, and each step
    as its revisions were applied.
- **Box `CLAUDE.md`** (owned by `server`, not edited here) now lists
  `portfolio` as a standing session with a `portfolio-threads` listener, and
  describes the case-study arrangement.

### ⚠️ In Progress
- **PR #24 is open and waiting for the owner:** the doc-citation guard fix
  (branch `claude/citation-guard-scans-nothing`).
  - **The bug:** `scan_paths()` matched `EXCLUDE_PARTS` as substrings of the
    *absolute* path, and `.git` is inside `PeterFriedrich.github.io`. So the
    guard scanned **0 files**, here and in CI, and every "Doc-citation guard OK"
    so far meant nothing.
  - **The fix:** match whole components of the repo-relative path. Scanned:
    0 → 39.
  - **Verification:** a probe `[README.md:12]` in `docs/` passes the old guard
    and exits 5 on the fixed one. The real tree gives 0 failures and 4
    warnings, all from example names in the guard's own docstring.
  - After it merges, `docs/case-studies/` relies on the exclusion from #23.
    That exclusion was verified against a simulated fixed scanner: a probe in
    `docs/case-studies/` failed without the exclusion and passed with it.
- **The tax-viz release post** is the TODO item "Edmonton tax viz release
  post". The case study it waited on is now on main. tax-viz will send a
  revision once its written report is ready (owner's expectation, relayed).
- **The content-source inventory** (2026-11-27 handoff §2) is still stopped
  on the open question of where it lives. The case-study flow may now cover
  part of it; that hasn't been discussed with the owner.

### ❌ Blocking Issues
- None from this session. The owner actions listed in `TODO.md` under
  "Waiting on the owner" are unchanged.

## 3. Technical Learnings
- **Don't chain `git checkout <file>` into a probe cleanup.** One cleanup
  ran `git checkout -q docs/SIBLINGS.md` to restore a probe edit, and it would
  have discarded the uncommitted rewrite. Auto mode denied it. Put probes in
  their own temp files and `rm` them by name.
- **The repo doesn't delete branches on merge** (`deleteBranchOnMerge: false`).
  A stacked PR whose base is another PR's branch stays based on that dead
  branch after the first merges. Base stacked PRs on `main` and say "merge #N
  first".
- **Reading another repo at a commit:** `git -C ~/<repo> show <sha>:<path>`,
  after `git -C ~/<repo> fetch -q`. Check the commit is on the trunk with
  `git merge-base --is-ancestor`. tax-viz's trunk is `master`.
- **Sessions:** `ListAgents` names this one `portfolio`. Peers' `from`
  addresses are socket paths. Reply to the `from` attribute.
- **Pronouns:** the owner's pronouns aren't stated anywhere this session saw.
  Write "the owner" (two outbound messages used "him"; avoid that).
- Key files: `docs/SIBLINGS.md` (the agreement: §3 format, §4 sending, §5
  when to read), `docs/case-studies/edmonton-tax-viz.md`, and
  `scripts/check_doc_citations.py` (`EXCLUDE_PARTS`, `scan_paths`).

## 4. Next Steps (prioritized)
1. Check PR #24's state (`gh pr view 24 --json state`). If it merged, confirm
   with `git merge-base --is-ancestor <landed sha> origin/main`, then run
   `npm run guards` on main and read the scanned-file result. A newly visible
   citation failure is real, not noise.
2. **Tax-viz release post.** Load the `new-post` skill. Read
   `docs/case-studies/edmonton-tax-viz.md` from `origin/main` and use only its
   cited facts, respecting "Claims to avoid". Draft with `draft: true`. Name
   the source in the PR (`Source: edmonton-tax-viz case study @ <sha>`).
   Cross-check the existing `src/content/projects/edmonton-tax-viz.md` against
   the case study at the same time.
3. When a project messages a case-study update, follow `docs/SIBLINGS.md` §4:
   check the format, open every cited source at its `Last reviewed` commit,
   commit on a branch, open a PR, and reply with the link.
4. Ask the owner whether the content-source inventory (2026-11-27 handoff) is
   still wanted, given the case-study flow.

## 5. Restoration Procedure
- `npm ci && npm run build && npm test`, then `npm run guards`.
  `git config core.hooksPath .githooks` on a fresh clone.
- Until PR #24 merges, `npm run guards` passing proves nothing about
  citations (0 files scanned).
- State not in this repo: unchanged. No Pages, DNS or repo settings were
  touched.
