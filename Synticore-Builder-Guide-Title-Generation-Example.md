# Synticore Builder Guide - Title Generation Example

> Published from `wiki/builder/example-title-generation.md` at source commit `aee62109aa0b8e1fa9530b72a06ba8835a493861`. Do not edit this generated page directly.
<!-- paf-wiki-output source=wiki/builder/example-title-generation.md commit=aee62109aa0b8e1fa9530b72a06ba8835a493861 digest=sha256:94784019ee90d324015749e11ed0bfdf5b9898180930d0c8c7af433c897795da -->


## Purpose

This page explains automatic page-title generation from filenames or headers.

## Example

```json
{
  "option": {
    "title": {
      "source": "filename",
      "compose": {
        "dirDepth": -1,
        "dirOrder": "leafToRoot",
        "dirJoiner": " - ",
        "titleJoiner": " - "
      }
    }
  }
}
```

## Notes

- `source: filename` derives titles from file names.
- `source: header` uses the first `<h1>`.
- Word handling is controlled via `option.title.name.word` lists such as `acronyms`, `lowercases`, and `propercases`.
