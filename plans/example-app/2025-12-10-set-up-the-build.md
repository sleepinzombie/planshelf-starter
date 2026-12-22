---
title: Set up the build
project: example-app
repos: [example-owner/example-app]
status: done
created: 2025-12-10
updated: 2025-12-18
supersedes:
source:
---

# Set up the build

## Summary

Make one command build, test and package the app, so that every change is checked the same way on a laptop and in
CI.

## Context

Builds were run by hand, and each person had a slightly different recipe. A broken release came from a step one
person forgot.

## Goals and non-goals

- Goal: one command that runs the whole pipeline.
- Goal: the same command in CI.
- Not in scope: deploying. That is a separate plan.

## Plan

1. Write the build script and document it in the README.
2. Call it from the CI workflow.
3. Remove the old manual steps from the contributing guide.

## Log

- 2025-12-18: all three steps are done and #4 is merged. The plan is finished.
- 2025-12-12: the script runs in 40 seconds, which is fast enough to leave as it is.
- 2025-12-10: created.
