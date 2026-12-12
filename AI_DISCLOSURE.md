# Artificial Intelligence Disclosure

**Project:** APEX GO
**Last updated:** December 12, 2026

This document describes where AI tools may be used in the project and whether
the app itself makes decisions using AI.

## 1. Development assistance

Generative AI tools may assist with parts of software development,
documentation, translation, and refactoring. Project decisions, review, and
release responsibility remain with the human maintainer. AI-generated output
is subject to review and testing; this statement is not a guarantee that every
change is error-free.

## 2. AI at runtime

APEX GO does not run a generative AI model or conversational assistant on the
device as part of its navigation experience. Route planning is provided by an
external routing service. Route progress, rerouting triggers, turn selection,
spoken guidance, and obstacle-check behavior are implemented through
conventional application logic and configured service data; they are not
autonomous AI decisions.

## 3. Human judgment

APEX GO guidance can be incomplete or wrong and is not a safety decision
system. Riders must independently assess traffic, route legality, surface
conditions, and hazards. Read [DISCLAIMER.md](DISCLAIMER.md) before using the
app.

This disclosure describes the current app behavior and is not a legal
assessment or claim of regulatory certification.