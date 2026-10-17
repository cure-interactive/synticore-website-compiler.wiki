# Synticore Builder Guide - URL Modes Example

> Published from `wiki/builder/example-url-modes.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/example-url-modes.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:6d0e4f4338ab77a6bf4f42dd3b5996a1062869ac82cbfe81f5714940b7971829 -->


## Purpose

This page shows how `option.url.clean` and `option.url.trailing_slash` affect generated links.

## Example

```json
{
  "option": {
    "url": {
      "clean": true,
      "trailing_slash": true
    }
  }
}
```

## Behavior

- `clean: true` generates links without `.html`.
- `trailing_slash: true` emits directory-style URLs.
- For mixed hosting setups, make sure server rewrite rules match the generated URL style.
