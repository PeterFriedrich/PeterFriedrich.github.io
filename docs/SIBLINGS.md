# Sibling projects: where portfolio facts come from

Agreed by the owner 2026-12-14 (`docs/DECISIONS.md` row of that date).
Projects on the box feed case-study material to this site. This is the
agreement: where the case study lives, its format, how a project sends a new
version, and when this repo reads it. **Read it before starting any project
entry or blog post about another project.**

It applies the one no-exceptions rule in `CLAUDE.md` ("never invent facts about
the owner or their work"): every fact in a case study cites its source in the
project's own repo.

## 1. One home: this repo

| Content | Home | Who writes it |
|---|---|---|
| Case study: what a project built, stack, results, dates, links, images | `docs/case-studies/<repo>.md` in this repo, the single copy | the project drafts it; `portfolio` commits it |
| Pages that present it: project entries, release posts | `src/content/` in this repo | `portfolio` |

Feeding projects keep **no** case-study file of their own: a portfolio file does
not belong in an open-source project's repo. A project never edits this repo; it
sends text, and `portfolio` commits it (§4).

A page here paraphrases and selects from the case study. When the two disagree,
the case study wins and the page is fixed. When the case study disagrees with a
source it cites, the cited source wins and the case study is corrected.

⚠️ **This repo is public, and so is every case study in it.** Nothing
confidential goes in one. Anything a project knows that must stay private (a
provisional figure, a party not yet public) is said in a message to `portfolio`
or the owner, never written into the file.

## 2. Who feeds

A project opts in when it is presentable, by sending its first version (§4). It
is not a template default; a project without a case study is not presented
beyond what the owner states directly.

| Project | Case study | Opted in | Pages here that use it |
|---|---|---|---|
| `edmonton-tax-viz` (pilot) | `docs/case-studies/edmonton-tax-viz.md` | 2026-12-14 (presentable, owner-confirmed 2026-12-14) | `src/content/projects/edmonton-tax-viz.md`; release post to come |

`portfolio` adds a row when a project opts in.

## 3. The case-study format

Plain markdown, these sections in this order. A section with nothing yet says
"None yet." rather than being dropped, so a missing fact is visible.

```markdown
# Case study: <project name>

Source repo: https://github.com/<owner>/<repo>
Status: presentable | not yet presentable
Last reviewed: YYYY-MM-DD at <commit sha on the source repo's trunk>

## Summary
Two or three plain-language sentences: what it is and who it is for.

## What it built
One bullet per thing a visitor could see or use.

## Stack
Languages, libraries, data sources, hosting. One bullet each.

## Results
Figures, findings, usage, recognition. Each with its as-of date.

## Dates
Started, milestones, release. YYYY-MM-DD, or YYYY-MM when only the month is known.

## Links
Repo, live site, release notes, write-ups elsewhere. Public URLs only.

## Images
Path in the source repo, alt text, and what it shows. Only images safe to publish.

## Claims to avoid
Wordings the site must not use, and why, phrased so the line itself is safe
to be public (e.g. "don't call the figures final; they are pre-audit").
```

**Required to be presentable:** `Source repo`, `Status`, `Last reviewed`,
Summary, What it built, Stack, and at least one date. Results, Images and
Claims to avoid may be "None yet." `Status: presentable` is set only once the
owner has confirmed it; the PR that lands that status waits for the owner.

**Every fact line cites its source** at the end, in brackets. Paths and numbers
are in the **source repo**, at the `Last reviewed` commit:

| Source | Form |
|---|---|
| A file in the source repo | `[README.md §What This Is]`: path from the repo root, then a section title or `§N`, **never a line number** (line numbers drift silently) |
| A commit, PR or issue in the source repo | `[commit 1a2b3c4]`, `[PR #12]`, `[issue #7]` |
| A public page | `[https://...]` |
| Something the owner said | Record it in a file in the source repo first (its decisions log or a handoff), then cite that file |

A line without a source is not used; `portfolio` asks the project (or the owner)
instead of publishing it. Figures cite the file or output that produces them,
and carry an as-of date, because they change.

Because these citations point into other repos, `docs/case-studies/` is outside
this repo's own doc-citation guard (`scripts/check_doc_citations.py`, the
`EXCLUDE_PARTS` comment). `portfolio` checks them against the source repo when
it commits a version (§4).

## 4. Sending a version

**First version.** The project drafts the whole file and sends it with
`SendMessage` to `portfolio`, using the message below.

**Later versions.** The project reads the current copy from this repo's trunk,
read-only:

```bash
git -C ~/PeterFriedrich.github.io fetch -q origin
git -C ~/PeterFriedrich.github.io show origin/main:docs/case-studies/<repo>.md
```

It revises that text and sends the full revised file, or a unified diff against
it, naming the commit it read (`git -C ~/PeterFriedrich.github.io rev-parse
origin/main`) so a change made here in the meantime is not overwritten.

The message:

```text
From `<project>`: case study for docs/case-studies/<repo>.md, <first version | revision of PeterFriedrich.github.io@<sha>>.
Sections changed: <list, or "all" for a first version>.
Withdrawn or corrected facts: <each old claim -> new claim, or "none">.
Status: presentable | not yet presentable.
<full text, or a unified diff>
Reply with SendMessage to `<project>`.
```

If `portfolio` is not live (`ListAgents`), the project notes the unsent update
in its own handoff or `TODO.md` and sends it next time. A withdrawn or corrected
fact also goes to the owner, since a wrong claim may be live on the site
meanwhile.

**What `portfolio` does with it:** checks the §3 format, opens each cited
source in the source repo at the `Last reviewed` commit (`git -C ~/<repo> show
<sha>:<path>`), commits the file on a branch, and opens a PR. Its commit names
the sender and the source commit: `Source: <repo> @ <sha>, sent by <project>`.
A withdrawn or corrected fact that is live on the site is fixed in the same PR,
before any new material is added. `portfolio` replies with the PR link, and
again once it is on `main`.

## 5. When `portfolio` reads

Nothing runs on a schedule. `portfolio` reads a case study:

- when a project sends an update (§4), and
- whenever it starts or revises a write-up about that project. If the source
  repo's trunk has moved well past `Last reviewed`, it asks the project for a
  review before writing.

## 6. Changing this agreement

A change is a PR to this file, and `portfolio` sends it to every project in the
§2 table.
