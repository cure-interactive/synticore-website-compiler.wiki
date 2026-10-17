# Synticore Builder Guide - Build Your First Site

> Published from `wiki/builder/first-site.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/first-site.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:5e3376baab6bf4e88070a9496862fc48440d672fea54869ab4cd0d8b6f550d9f -->


## Purpose

This page is the shortest path from a ready environment to a working site build.

Finish the [Synticore Builder Guide - Setup Guide](Synticore-Builder-Guide-Setup-Guide) first if you have not already installed dependencies and validated the toolchain.

---

## Step 1: Pick A Project

For the fastest onboarding path, use the standalone example project repository:

- [Synticore Website Compiler Example Repository](https://github.com/tempris/synticore-website-compiler-example)

Check that repository out locally, then use its project root as your project path in the commands below.

Synticore also ships multiple starter templates under `template/`, but those are scaffold sources for creating a new project rather than additional working sample sites. If you want to start from a template instead, use the new-project flow in [Synticore Builder Guide - New Project](Synticore-Builder-Guide-New-Project).

If you use the GUI, select the example project from the project chooser.

If you use the terminal, pass the project path explicitly:

```bash
npm run gulp build -- --project "<example-project-dir>"
```

---

## Step 2: Build Once

Run:

```bash
npm run gulp build -- --project "<example-project-dir>"
```

This compiles the project from `in/` to `out/`.

What to check after the build:

- output files exist under `<project>/out/`
- no unexpected task errors appeared
- your project structure still matches the expectations in [Synticore Builder Guide - Project Structure](Synticore-Builder-Guide-Project-Structure)

---

## Step 3: Start Watch Mode

When you are ready to work interactively:

```bash
npm run gulp watch -- --project "<example-project-dir>"
```

Typical loop:

1. Edit files under `<project>/in/`
2. Let watch rebuild affected output
3. Refresh or inspect the site in the browser
4. Repeat

---

## Step 4: Change Something Real

A good first pass is:

1. change `require.site.title` in `config.json`
2. edit one HTML file under `in/`
3. edit one stylesheet under `in/asset/css/`
4. rebuild or let watch update output

If you need configuration snippets, use the [Synticore Builder Guide - Configuration Example](Synticore-Builder-Guide-Configuration-Example).

---

## Step 5: Package Output

When the site builds the way you want:

```bash
npm run gulp package -- --project "<example-project-dir>"
```

Packaged artifacts are written under `<project>/_package/` unless your config changes the package destinations.

---

## Next Reads

- [Synticore Builder Guide - Setup Guide](Synticore-Builder-Guide-Setup-Guide) for full environment and platform notes
- [Synticore Builder Guide - Templates](Synticore-Builder-Guide-Templates) to compare bundled starter templates
- [Synticore Builder Guide - New Project](Synticore-Builder-Guide-New-Project) to scaffold a fresh project
- [Synticore Builder Guide - GUI Guide](Synticore-Builder-Guide-GUI-Guide) to drive the same flow through the desktop app
- [Synticore Builder Guide - Workflow](Synticore-Builder-Guide-Workflow) for repeatable day-to-day usage
- [Synticore Builder Guide - File Include Guide](Synticore-Builder-Guide-File-Include-Guide) for template composition
- [Synticore Builder Guide - Packaging Targets Example](Synticore-Builder-Guide-Packaging-Targets-Example) for deployment-oriented output setup
