---
title: First login attempt
project: example-app
repos: [example-owner/example-app]
status: abandoned
created: 2025-12-20
updated: 2026-01-20
supersedes:
source:
---

# First login attempt

## Summary

Add sign-in with a username and a password stored in the app's own database.

## Context

Users could not sign in at all, and a password form looked like the quickest way to let them.

## Plan

1. Add a users table.
2. Add a sign-in form and a session cookie.

## Log

- 2026-01-20: abandoned. Storing passwords makes the app responsible for them, and a sign-in provider does it better.
  Replaced by [Rewrite the login](2026-01-20-rewrite-the-login.md).
- 2025-12-20: created.
