---
title: Why SQLite
project: example-app
kind: decision
status: current
updated: 2025-12-15
summary: Store the data in a SQLite file, because one writer at a time is enough and there is no server to run.
---

# Why SQLite

## Context

The app stores a few thousand rows and one person writes to it at a time. Running a separate database server would be
more to look after than the data is worth.

## Options

| Option | For | Against |
| --- | --- | --- |
| SQLite in a file | Nothing to run, easy to back up | One writer at a time |
| A database server | Many writers, more tools | Something to run, patch and pay for |

## Decision

Use SQLite in a file.

## Consequences

- Backing up is copying one file.
- If the app ever needs more than one writer, the data moves to a server, and the queries stay the same.
