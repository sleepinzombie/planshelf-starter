# Plans and docs

This repository holds the plans and docs for a set of projects, written in Markdown and read with
[Planshelf](https://github.com/sleepinzombie/planshelf). Planshelf shows this file under **Conventions**, so it is
where the people who write here learn how things are laid out.

Everything in `plans/` and `docs/` is example content. Delete it and keep the structure, or edit it as you go.

## What is a plan, and what is a doc

- A **plan** is a proposal to carry out: a migration, a feature, a clean-up. It is dated, it moves from draft to
  active to done, and it keeps a log of what happened.
- A **doc** is written down once and kept up to date: a write-up, a reference note or a decision record. It is not
  dated in its name. It is current, outdated or archived.

## Layout

```text
README.md                          this file, shown as Conventions
INDEX.md                           one row for every plan and doc
plans/<project>/<date>-<slug>.md   a plan
docs/<project>/<slug>.md           a doc
templates/                         starting points for a plan, a doc and a decision
guide/                             how to write them
```

A project is a folder name. Use lower-case words joined by hyphens, such as `example-app`. Only Markdown files exactly
one folder below `plans/` or `docs/` count; Planshelf ignores everything else, so `templates/` and `guide/` are for
people.

## Front matter

Every plan and doc starts with a block between two `---` lines:

```yaml
---
title: Add a cache
project: example-app
repos: [your-name/your-repo]
status: active
created: 2026-01-02
updated: 2026-01-05
supersedes:
source:
---
```

| Field | For | Meaning |
| --- | --- | --- |
| `title` | both | The name shown everywhere |
| `project` | both | The folder it is in. Keep the two the same |
| `status` | both | See below |
| `kind` | docs | `write-up`, `reference` or `decision` |
| `created` | plans | The day it was started, as `YYYY-MM-DD` |
| `updated` | both | The day of its last change, as `YYYY-MM-DD` |
| `repos` | both | The repositories it is about, as `[owner/name]`. A bare `#12` links only when exactly one is listed |
| `supersedes` | both | The path of the older entry it replaces |
| `related` | docs | A list of paths of related entries |
| `source` | both | Where another copy lives |
| `summary` | both | One or two sentences for lists. Without it, the first paragraph under a `Summary` heading is used, so a doc with no such heading needs the field |

Statuses:

- Plans: `draft`, `active`, `done`, `abandoned`.
- Docs: `current`, `outdated`, `archived`.

## The log

A plan ends with a `Log` section: a bullet list, newest first, one bullet for each thing worth remembering.

```markdown
## Log

- 2026-01-05: decided to start with a size limit of 100 entries.
- 2026-01-02: created.
```

Start each bullet with a real date and a colon. Planshelf draws the list as a timeline, and tags an entry that says it
decided something, merged a pull request or released a version.

## The index

`INDEX.md` has a row for every plan and doc, with its status as a badge. Planshelf compares it with the files and lists
every disagreement on its drift page: a file with no row, a status that differs, a row for a file that is gone. Keep it
in step when you add a file or change a status. The editor in Planshelf does this for you.

## Starting a new one

Copy a file from `templates/`, put it in the right folder, fill in the front matter and add a row to `INDEX.md`. The
guide in `guide/how-to-write.md` says what makes a good plan and a good doc.

## The format in full

What Planshelf reads, down to each field, is written in
[its repository format page](https://github.com/sleepinzombie/planshelf/blob/main/docs/repository-format.md).
