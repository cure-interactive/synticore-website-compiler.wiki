# Synticore Builder Guide

> Published from `wiki/builder.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:50e9524c5581fb6085ab2020a70a43b29111bc1ef4d98a255a92556caa59fd02 -->


Synticore helps you build and ship static websites while keeping direct control over your HTML, CSS, JavaScript, and assets.

This guide is for people using Synticore to build their own sites.

If you need compiler internals, maintenance notes, or full reference material, use the dedicated [Synticore Developer Docs](Synticore-Developer-Docs).

---

## Start Here

1. **[Synticore Builder Guide - Build Your First Site](Synticore-Builder-Guide-Build-Your-First-Site)**
   Use this for the shortest path from install to a successful build.

2. **[Synticore Builder Guide - Setup Guide](Synticore-Builder-Guide-Setup-Guide)**
   Use this when you need prerequisites, dependency install steps, and toolchain validation.

3. **[Synticore Builder Guide - GUI Guide](Synticore-Builder-Guide-GUI-Guide)**
   Use this when you prefer the browser GUI for project selection, tasks, config editing, and local wiki reading.

4. **[Synticore Builder Guide - Project Structure](Synticore-Builder-Guide-Project-Structure)**
   Use this to understand what belongs in your project, what gets generated, and what is safe to delete.

5. **[Synticore Builder Guide - Templates](Synticore-Builder-Guide-Templates)**
   Use this to compare the bundled templates and see how they differ from the separate example project repository.

6. **[Synticore Builder Guide - New Project](Synticore-Builder-Guide-New-Project)**
   Use this to create a fresh project from a bundled template through the GUI or terminal.

7. **[Synticore Builder Guide - Configuration Example](Synticore-Builder-Guide-Configuration-Example)**
   Use this when you want practical snippets before reading the full schema.

---

## Build Your Site

8. **[Synticore Builder Guide - Workflow](Synticore-Builder-Guide-Workflow)**
   Use this for repeatable setup, build, watch, and packaging flows.

9. **[Synticore Builder Guide - Browser And Watch Tools](Synticore-Builder-Guide-Browser-And-Watch-Tools)**
   Use this to understand `build`, `watch`, BrowserSync, and the in-browser dev tools.

10. **[Synticore Builder Guide - Troubleshooting](Synticore-Builder-Guide-Troubleshooting)**
    Use this when build, watch, browser, GUI, or migration flows are failing and you need the fastest diagnosis path.

11. **[Synticore Builder Guide - URL Modes Example](Synticore-Builder-Guide-URL-Modes-Example)**
    Use this to choose how clean URLs and trailing slashes should work for your site.

12. **[Synticore Builder Guide - Title Generation Example](Synticore-Builder-Guide-Title-Generation-Example)**
    Use this to control how Synticore derives page titles from files and headings.

13. **[Synticore Builder Guide - File Include Guide](Synticore-Builder-Guide-File-Include-Guide)**
    Use this to reuse partials and compose pages from shared HTML building blocks.

14. **[Synticore Builder Guide - Font Icon Guide](Synticore-Builder-Guide-Font-Icon-Guide)**
    Use this to learn how icon sets are sourced, named, and emitted in a project.

---

## Ship And Maintain

15. **[Synticore Builder Guide - Packaging Targets Example](Synticore-Builder-Guide-Packaging-Targets-Example)**
    Build deployable outputs for one or more destinations.

16. **[Synticore Builder Guide - Mirrors Example](Synticore-Builder-Guide-Mirrors-Example)**
    Copy extra files and folders into output when your project needs them.

17. **[Synticore Builder Guide - Ignore Behavior Example](Synticore-Builder-Guide-Ignore-Behavior-Example)**
    Control what stays out of builds, navigation, and sitemap output.

18. **[Synticore Builder Guide - Watch Triggers Guide](Synticore-Builder-Guide-Watch-Triggers-Guide)**
    Add project-specific watch trigger rules when normal rebuild behavior is not enough.

19. **[Synticore Builder Guide - Example Project License Guide](Synticore-Builder-Guide-Example-Project-License-Guide)**
    Understand compiler licensing, example-content licensing, and brand restrictions.

---

## Need More Control?

- [Synticore Builder Guide - Configuration Reference](Synticore-Builder-Guide-Configuration-Reference) for the full project config key reference.
- [Synticore Builder Guide - Config Ownership](Synticore-Builder-Guide-Config-Ownership) for a short explanation of which config/state files you usually edit versus ignore.
- [Synticore Builder Guide - Templates](Synticore-Builder-Guide-Templates) for the bundled starter template inventory and intended use cases.
- [Synticore Builder Guide - New Project](Synticore-Builder-Guide-New-Project) for scaffolding a fresh project through the GUI or terminal.
- [Synticore Builder Guide - Terminal Task Reference](Synticore-Builder-Guide-Terminal-Task-Reference) for terminal-driven project usage.
- [Synticore Builder Guide - Browser And Watch Tools](Synticore-Builder-Guide-Browser-And-Watch-Tools) for the browser-side development experience during watch/browser tasks.
- [Synticore Builder Guide - Troubleshooting](Synticore-Builder-Guide-Troubleshooting) for symptom-first recovery when the normal project flow is failing.
- [Synticore Builder Guide - Log Guide](Synticore-Builder-Guide-Log-Guide) for project and compiler log locations during debugging.
- [Synticore Builder Guide - Migration Guide](Synticore-Builder-Guide-Migration-Guide) for upgrading older projects to the current compiler.
- [Synticore Developer Docs](Synticore-Developer-Docs) for compiler internals, maintainer workflows, migration internals, and release notes.
- [Synticore Example Site](https://example.synticore.cureinteractive.com) to inspect a running Synticore-built site.
- [Synticore Website Compiler Example Repository](https://github.com/tempris/synticore-website-compiler-example) for the standalone example project source.
- [Synticore Website Compiler Releases](https://github.com/cureinteractive/synticore-website-compiler/releases) for downloads.
- [Synticore Website Compiler Issue Tracker](https://github.com/cureinteractive/synticore-website-compiler/issues) for bugs and missing features.
