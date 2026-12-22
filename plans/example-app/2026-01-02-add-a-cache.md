---
title: Add a cache
project: example-app
repos: [example-owner/example-app]
status: active
created: 2026-01-02
updated: 2026-01-12
supersedes:
source:
---

# Add a cache

## Summary

Keep recent lookups in memory so that repeat requests are fast and the database is asked less often.

## Context

The same few lookups make up most of the traffic, and each one costs a database round trip. How the cache works once
it is built is described in [How the cache works](../../docs/example-app/how-the-cache-works.md).

## Goals and non-goals

- Goal: a repeat lookup answers in under 5 milliseconds.
- Goal: a stale answer is never kept for longer than a minute.
- Not in scope: sharing the cache between servers.

## Plan

### Phase 1: an in-memory cache (done)

- [x] Add the cache with a size limit.
- [x] Drop the oldest entry first when it is full.

### Phase 2: expiry

- [ ] Give every entry a time to live of one minute.
- [ ] Measure the hit rate for a week and write the result in the log.

## Risks

| Risk | Mitigation |
| --- | --- |
| A stale answer is shown after the data changed | The time to live is one minute, and a write removes the entry |
| The cache uses too much memory | A size limit of 100 entries |

## Log

- 2026-01-12: phase 1 is done and #7 is merged. The hit rate in the first test run was 70 percent.
- 2026-01-05: decided to start with a size limit of 100 entries, and to look at the numbers before making it larger.
- 2026-01-02: created.
