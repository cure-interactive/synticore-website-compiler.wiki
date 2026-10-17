# Synticore Developer Docs - Watch Trigger Notes

> Published from `wiki/developer/watch-triggers.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/developer/watch-triggers.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:85392503078355593d03094698bc731b72ca52bfa7df8d6af954a0e07560e7f1 -->


This page covers the compiler-facing view of config-driven watch triggers.

If you only need a practical configuration example, use the builder-facing [Synticore Builder Guide - Watch Triggers Guide](Synticore-Builder-Guide-Watch-Triggers-Guide).

---

## Purpose

Watch triggers let projects enqueue additional task chains when matched files emit certain filesystem events during watch mode.

This page is for maintainer-facing behavior notes, not for first-time configuration walkthroughs.

---

## Maintainer View

- The user-facing config surface is `option.watch.triggers`.
- Each entry can declare `match`, `events`, and `tasks`.
- The builder docs should own syntax examples and project-side usage guidance.

Use this page when you need to reason about how the compiler should interpret or schedule those triggers.

---

## Scheduling Notes

- `tasks` must resolve to real registered task IDs.
- Triggered tasks still go through the normal watch scheduler and queue behavior.
- Trigger matching should stay narrow so changed files do not enqueue disproportionately expensive rebuild chains.
- Watch triggers are an extension point for gaps in normal dependency handling, not a substitute for core dependency-aware rebuild behavior.

---

## When To Use This Page

Use this page when you need to:

- reason about compiler-side watch scheduling behavior
- inspect how project trigger rules should interact with the queue
- decide whether a behavior belongs in core dependency logic or in optional trigger config

---

## Related

- [Synticore Builder Guide - Watch Triggers Guide](Synticore-Builder-Guide-Watch-Triggers-Guide)
- [Synticore Developer Docs - File Include Notes](Synticore-Developer-Docs-File-Include-Notes)
- [Synticore Developer Docs - Migration Internals](Synticore-Developer-Docs-Migration-Internals)
