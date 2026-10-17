# Synticore Builder Guide - Watch Triggers Guide

> Published from `wiki/builder/example-watch-triggers.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/example-watch-triggers.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:10f167d62a393ff4e0e10704a8c6897c620c51db0476c6da4ed6e5739f420c43 -->


## Purpose

This page shows how to use project-level watch triggers when a source change should force additional rebuild work during `watch`.

Use watch triggers sparingly. They are for project-specific dependencies that the normal compiler dependency rules do not already cover.

---

## Example

```json
{
  "option": {
    "watch": {
      "triggers": [
        {
          "match": [
            "in/LICENSE",
            "in/**/LICENSE",
            "in/**/LICENSE_*"
          ],
          "events": ["add", "change", "unlink"],
          "tasks": ["rebuild_html"]
        }
      ]
    }
  }
}
```

---

## Notes

- `match` supports glob patterns.
- `events` filters filesystem event types.
- `tasks` must match registered gulp task IDs.
- Prefer narrow `match` patterns so one file change does not trigger an unnecessarily large rebuild chain.

---

## When To Use This

Typical use cases:

- license or policy files that should force HTML rebuilds
- shared nonstandard inputs that should trigger a specific rebuild task
- project-side content dependencies that sit outside the compiler's built-in watched relationships

If you need the compiler-internal scheduler view of watch triggers, use the developer-facing [Synticore Developer Docs - Watch Trigger Notes](Synticore-Developer-Docs-Watch-Trigger-Notes).
