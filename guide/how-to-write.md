# How to write plans and docs

Short advice on what makes plans and docs useful a year from now. The mechanical rules (fields, statuses, the log, the
index) are in the README.

## Plans

- **Start with the summary.** Two or three sentences that say what the plan does and why. It is the only paragraph
  most people read, and Planshelf shows it in lists.
- **Say what is not in scope.** A plan that names what it leaves out is easier to finish.
- **Write decisions down with their reason.** A table of what was decided and why saves the argument being had again.
- **Make each step checkable.** A step ends in something you can point at, not "improve performance".
- **Keep the log.** One dated line when something meaningful happens: a decision, a merged pull request, a change of
  approach, a surprise. Newest first. The log is how the plan stays true.
- **Change the status when reality changes.** A plan that is finished is `done` and one that was dropped is
  `abandoned`, with a log line saying why. A plan that replaces another names it in `supersedes`.

## Docs

- **A doc is kept current.** When the thing it describes changes, change the doc and its `updated` date. When you stop
  trusting it, mark it `outdated`, and when it is only history, `archived`.
- **Pick the kind.** A `reference` is looked up, a `write-up` is read through, and a `decision` records a choice with its
  options and consequences.
- **Link, do not copy.** Point to the plan, the code or the issue instead of repeating them, so there is one place to
  correct.

## Habits that keep this repository useful

- Add the index row in the same change that adds the file.
- Use real dates in the form `YYYY-MM-DD` everywhere.
- Write pull request and issue references as `#12`, or `owner/name#12` when `repos` lists more than one repository, so
  they link.
- Never put secrets, tokens or personal data in a plan or doc. They stay in the history for good.
