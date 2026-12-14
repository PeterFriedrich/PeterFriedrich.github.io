# Sibling projects: where portfolio facts come from

Agreed by the owner 2026-12-13/14 (`docs/DECISIONS.md` row of 2026-12-14).
Projects on the box feed case-study material to this site. This is the
agreement: who holds the facts, the file format, when this repo reads it, and
the message a project sends when it changes. **Read it before starting any
project entry or blog post about another project.**

It applies the one no-exceptions rule in `CLAUDE.md` ("never invent facts about
the owner or their work"): a feeding project's case-study file is where those
facts come from.

## 1. One home for each kind of content

| Content | Home | Owner session |
|---|---|---|
| Facts about a project: what it built, stack, results, dates, links, images | `docs/CASE_STUDY.md` in **that project's own repo** | the project's session |
| Pages that present those facts: project entries, release posts | `src/content/` in this repo | `portfolio` |

This repo **never keeps a copy of a case study as a source**. A page here
paraphrases and selects; when the page and the case study disagree, the case
study wins and the page is fixed. When the case study disagrees with a source
it cites, the cited source wins and `portfolio` tells the project.

Images are the one thing copied, because the build can only use files in this
repo. The commit that copies one names the source path and commit.

## 2. Who feeds

A project opts in when it is presentable, by writing `docs/CASE_STUDY.md` and
telling `portfolio` (§5). It is not a template default; a project without the
file is not presented beyond what the owner states directly.

| Project | File (read from the trunk, §4) | Opted in | Pages here that use it |
|---|---|---|---|
| `edmonton-tax-viz` (pilot) | `~/edmonton-tax-viz/docs/CASE_STUDY.md` on `master` | pending | `src/content/projects/edmonton-tax-viz.md`; release post to come |

`portfolio` adds a row when a project opts in.

## 3. The `CASE_STUDY.md` format

Plain markdown, these sections in this order. A section with nothing yet says
"None yet." rather than being dropped, so a missing fact is visible.

```markdown
# Case study: <project name>

Status: presentable | not yet presentable
Last reviewed: YYYY-MM-DD at <commit sha on the trunk>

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
Repo path, alt text, and what it shows. Only images safe to publish.

## Not for publication
Anything true that must not appear on the site, and claims to avoid
(e.g. a figure that is provisional, a partner not yet public).
```

**Required to be presentable:** `Status`, `Last reviewed`, Summary, What it
built, Stack, at least one date, and the repo link (or a line saying the repo
is private). Results, Images and Not for publication may be "None yet."

**Every fact line cites its source** at the end, in brackets:

| Source | Form |
|---|---|
| A file in the project's repo | `[docs/METHODS.md §Fire lens]`, a section title or `§N`, **never a line number** (line numbers drift silently; this repo's `scripts/check_doc_citations.py` bans them for the same reason) |
| A commit, PR or issue in the project's repo | `[commit 1a2b3c4]`, `[PR #12]`, `[issue #7]` |
| A public page | `[https://...]` |
| Something the owner said | Record it in a file in the project's repo first (its decisions log or a handoff), then cite that file |

A line without a source is not used. `portfolio` asks the project (or the
owner) instead of publishing it. Figures cite the file or output that
produces them, and carry an as-of date, because they change.

## 4. When `portfolio` reads

Nothing runs on a schedule. `portfolio` reads a case study:

- when a project messages that its `CASE_STUDY.md` changed (§5), and
- whenever it starts or revises a write-up about that project.

It reads the **trunk** version, not the working folder, so a draft on a branch
is never published:

```bash
git -C ~/<repo> fetch -q origin
git -C ~/<repo> show origin/<trunk>:docs/CASE_STUDY.md
```

The PR or commit here that uses it names the source:
`Source: <repo> docs/CASE_STUDY.md @ <sha>`. That is the trail back from a
published sentence to the fact it rests on, without changing this site's
frontmatter contract.

After a change message, `portfolio` checks every page in the §2 row against the
new version. A **withdrawn or corrected** fact that is live on the site is
fixed first, before any new material is added.

## 5. The message after an update

Sent by the project session once the change is on its trunk (not when it is
only on a branch), with `SendMessage` to `portfolio`:

```text
From `<project>`: docs/CASE_STUDY.md changed on <trunk> at <sha>.
Sections changed: <list>.
Withdrawn or corrected facts: <each old claim -> new claim, or "none">.
Status: presentable | not yet presentable.
Reply with SendMessage to `<project>`.
```

The message only notifies; the content is in the file. If `portfolio` is not
live (`ListAgents`), the project notes the unsent message in its own handoff or
`TODO.md` and sends it next time; a withdrawn or corrected fact also goes to
the owner, since a wrong claim may be live on the site meanwhile.

A feeding project adds one line to its `CLAUDE.md` so this survives a
`/clear`: "After `docs/CASE_STUDY.md` changes on the trunk, message `portfolio`
(format: `~/PeterFriedrich.github.io/docs/SIBLINGS.md` §5)."

## 6. Changing this agreement

A change is a PR to this file, and `portfolio` sends it to every project in the
§2 table.
