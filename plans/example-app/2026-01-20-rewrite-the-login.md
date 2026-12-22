---
title: Rewrite the login
project: example-app
repos: [example-owner/example-app]
status: draft
created: 2026-01-20
updated: 2026-01-20
supersedes: plans/example-app/2025-12-20-first-login-attempt.md
source:
---

# Rewrite the login

## Summary

Let people sign in with an existing account from a sign-in provider, instead of keeping passwords in the app.

## Context

The first attempt kept passwords itself and was dropped. Its notes are in the plan this one replaces.

## Goals and non-goals

- Goal: nobody types a password into the app.
- Goal: the session lasts a working day.
- Not in scope: roles and permissions.

## Decisions

| # | Topic | Decision | Why |
| --- | --- | --- | --- |
| 1 | Provider | One provider to start | Each provider adds setup, and one is enough to learn from |

## Open questions

1. Which provider do the first users already have an account with?

## Log

- 2026-01-20: created, as the replacement for the first attempt.
