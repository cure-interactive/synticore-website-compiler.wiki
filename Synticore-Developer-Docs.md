# Synticore Developer Docs

> Published from `wiki/developer.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/developer.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:2c74dca6267be6744bdac632bee99a56f0ed8699df3c1ca5c15acd6d9d8b6f78 -->


This section is for compiler maintainers and implementation-facing reference material.

If you are trying to build your own website, start with the main [Synticore Builder Guide](Synticore-Builder-Guide).

---

## When To Use This Section

Use these docs when you need to:

- inspect compiler-only behavior
- work on migration or schema internals
- trace implementation-facing package behavior
- track versioned implementation changes in the shipped compiler surface

For normal project authoring, page building, and packaging, go back to the main [Synticore Builder Guide](Synticore-Builder-Guide).

---

## Operations And Maintenance

1. **[Synticore Developer Docs - Maintainer Guide](Synticore-Developer-Docs-Maintainer-Guide)**
   Follow the recommended reading order and day-to-day maintainer workflows.

2. **[📝 Synticore Changelog](Synticore-Changelog)**
   Release notes and shipped version summaries.

3. **[Synticore Developer Docs - Validation](Synticore-Developer-Docs-Validation)**
   Change-type validation matrix for scaffolding, migration, config, browser-tool, packaging, and versioned work.

4. **[Synticore Developer Docs - Maintenance Tasks](Synticore-Developer-Docs-Maintenance-Tasks)**
   Shipped maintainer tasks and upkeep workflows outside normal build/watch use.

---

## Deep Reference

5. **[Synticore Developer Docs - Config Internals](Synticore-Developer-Docs-Config-Internals)**
   Schema-source, task-chain, and compiler-side config behavior notes.

6. **[Synticore Developer Docs - Migration Internals](Synticore-Developer-Docs-Migration-Internals)**
   Migration-registry responsibilities, fixture expectations, and release coordination notes.

7. **[Synticore Developer Docs - Browser Tooling Notes](Synticore-Developer-Docs-Browser-Tooling-Notes)**
   Maintainer-facing notes for BrowserSync, browser GUI internals, dev-panel behavior, and browser-tool state boundaries.

8. **[Synticore Developer Docs - Watch Trigger Notes](Synticore-Developer-Docs-Watch-Trigger-Notes)**
   Compiler-facing behavior notes for config-driven watch task chaining.

9. **[Synticore Developer Docs - File Include Notes](Synticore-Developer-Docs-File-Include-Notes)**
   Evaluation order, integration behavior, and implementation-oriented notes.

10. **[Synticore Developer Docs - Cure Time](Synticore-Developer-Docs-Cure-Time)**
   Shared package behavior used by compiler-side timestamp and duration formatting.
