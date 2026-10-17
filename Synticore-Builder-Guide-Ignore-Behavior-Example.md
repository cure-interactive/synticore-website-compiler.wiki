# Synticore Builder Guide - Ignore Behavior Example

> Published from `wiki/builder/example-ignore-behavior.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/example-ignore-behavior.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:971a0aaa705ebb9504018f8bda813f7051b1e8594897c1e83b559092e256f43f -->


## Purpose

This page explains path ignore behavior used by compilation and sitemap generation.

## Example

```json
{
  "option": {
    "path": {
      "ignore_prefix": "_",
      "ignore_sitemap": ["404", "503"]
    }
  }
}
```

## Notes

- Files and folders with `ignore_prefix` are excluded from normal page processing.
- `ignore_sitemap` excludes selected routes from generated sitemap output.
- Use these settings for internal partials and non-indexable pages.
