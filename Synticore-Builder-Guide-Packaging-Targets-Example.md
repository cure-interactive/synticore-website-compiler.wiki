# Synticore Builder Guide - Packaging Targets Example

> Published from `wiki/builder/example-packaging-targets.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/example-packaging-targets.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:1bb8e94cb586f345bfdb1c172acc8bdfd40455b27ed8341a073385c2e66dd9c2 -->


## Purpose

This page explains how to configure multiple package targets from `out/`.

## Example

```json
{
  "option": {
    "package": {
      "output": {
        "zip": true,
        "directory": true
      },
      "targets": [
        {
          "suffix": "",
          "paths": [
            {
              "source": "out",
              "destination": "",
              "ignore": [],
              "no_ignore": false
            }
          ]
        },
        {
          "suffix": "static",
          "paths": [
            {
              "source": "out/asset",
              "destination": "asset",
              "ignore": ["**/*.map"],
              "no_ignore": false
            }
          ]
        }
      ]
    }
  }
}
```

## Notes

- `targets[]` lets you create multiple package variants.
- `suffix` differentiates package outputs.
- Each target can map multiple source paths.
