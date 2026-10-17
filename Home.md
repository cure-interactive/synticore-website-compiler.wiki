# Synticore Website Compiler

> Published from `README.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=README.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:9ac60fe2a3b1cec66dcf0bf76cca1c6bc25fbb77dbea59f6664218d619ed7746 -->


On Windows, double-click `gui.vbs` to run the GUI server and its supervisor without a console window. `gui.cmd` remains available for an interactive diagnostic launch.


Synticore is a static-site build pipeline for HTML, CSS/SCSS, JavaScript, and assets.

This repository contains the compiler itself, the browser GUI, bundled resources, project templates, and the documentation source.

## Documentation

- Builder docs: [Synticore Builder Guide](Synticore-Builder-Guide)
- Developer docs: [Synticore Developer Docs](Synticore-Developer-Docs)
- Changelog: [Synticore Changelog](Synticore-Changelog)

Use the builder docs if you are trying to get a site running.

Use the developer docs if you are maintaining or extending the compiler itself.

## Quick Entry Points

Repository root commands:

```bash
./setup.sh
setup.cmd
```

After dependencies are installed:

- GUI-first usage: [Synticore Builder Guide - GUI Guide](Synticore-Builder-Guide-GUI-Guide)
- First successful build: [Synticore Builder Guide - Build Your First Site](Synticore-Builder-Guide-Build-Your-First-Site)
- Terminal task reference: [Synticore Builder Guide - Terminal Task Reference](Synticore-Builder-Guide-Terminal-Task-Reference)

Node-only browser GUI entry points:

```bash
npm run gui:web
./gui.sh
gui.cmd
```

For browser GUI usage, start with [Synticore Builder Guide - GUI Guide](Synticore-Builder-Guide-GUI-Guide).

For browser GUI internals and maintainer-facing details, use [Synticore Developer Docs - Browser Tooling Notes](Synticore-Developer-Docs-Browser-Tooling-Notes) and [Synticore Internal Docs - GUI](Synticore-Developer-Docs-Browser-Tooling-Notes).

## Repository Layout

- `gulpfile.js` - compiler pipeline and task registration
- `gui.cmd` / `gui.sh` - browser GUI launchers
- `setup.cmd` / `setup.sh` - repository npm setup helpers
- `config/` - compiler defaults and app settings
- `source/` - bundled resources, custom modules, migration/test data
- `template/` - starter templates and shared scaffold content
- `wiki/builder/` - builder-facing documentation pages
- `wiki/developer/` - developer-facing documentation pages

## Related

- [Synticore Example Site](https://example.synticore.cureinteractive.com)
- [Synticore Website Compiler Releases](https://github.com/cureinteractive/synticore-website-compiler/releases)
- [Synticore Website Compiler Issue Tracker](https://github.com/cureinteractive/synticore-website-compiler/issues)

## Historical Documentation

The old internal GUI link `/_development/wiki/gui.md` no longer exists in this public checkout. Its navigation now points to the current browser tooling notes. The original Staticus wiki pages remain available as historical references:

- [Config](Staticus-Website-Compiler-Comprehensive-Project-Configuration).
- [GUI](Staticus-Website-Compiler-GUI).
- [Home](Welcome-to-Staticus-Website-Compiler).
- [Setup](Staticus-Website-Compiler-Setup-Guide).
- [Terminal](Staticus-Website-Compiler-Tasks).

### Original Home Sections

### Welcome to Staticus Website Compiler

[Continue to the original section](Welcome-to-Staticus-Website-Compiler#welcome-to-staticus-website-compiler).

### 🚀 What Can Staticus Do?

[Continue to the original section](Welcome-to-Staticus-Website-Compiler#-what-can-staticus-do).

### 📚 Where to Begin

[Continue to the original section](Welcome-to-Staticus-Website-Compiler#-where-to-begin).

### 🧠 Philosophy

[Continue to the original section](Welcome-to-Staticus-Website-Compiler#-philosophy).

### 🏁 Ready to Compile?

[Continue to the original section](Welcome-to-Staticus-Website-Compiler#-ready-to-compile).

### Documentation Preservation Attribution

- Original Staticus wiki content and attribution remain in the archive and Git history.
- Current Synticore application documentation paths and bodies are unchanged.
- **Codex on behalf of `leviscustempris`:** Preserved historical URLs and section navigation and prepared publication from existing application documentation.
