---
title: How the cache works
project: example-app
kind: reference
status: current
updated: 2026-01-12
related: [plans/example-app/2026-01-02-add-a-cache.md]
---

# How the cache works

## Summary

The cache keeps the last 100 lookups in memory and drops the oldest first. It belongs to one server and is empty when
the server starts.

## Behaviour

- A lookup is answered from the cache when its key is there.
- A miss asks the database, stores the answer and returns it.
- When the cache is full, the entry that was stored longest ago is dropped.

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `CACHE_SIZE` | 100 | The most entries it holds |

## Diagram

```mermaid
flowchart LR
  A["Lookup"] --> B{"In the cache?"}
  B -->|"yes"| C["Answer"]
  B -->|"no"| D["Ask the database"]
  D --> E["Store the answer"]
  E --> C
```
