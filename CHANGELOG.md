# Changelog

## Unreleased

## 0.4.1 (2027-01-01)

- fix: A wrong option that does not stop the render no longer makes Quarto 2 end with an error. Both versions of Quarto now show a warning and write the page. (#18)
- fix: With `crossref.chapters: true` and `number-sections: true`, Quarto 2 now numbers figures, tables, listings, equations, callouts and theorems by chapter, as Quarto 1 does. (#19)

## 0.4.0 (2026-12-04)

- feat: Add the `math-alt-fallback` option. With `tex`, a formula with no alternative text gets its TeX source, so the PDF passes PDF/UA-1.
- fix: Keep the `fig-alt` text of an image with `fig-align` and no caption, which Quarto drops in Typst.

## 0.3.0 (2026-12-02)

- feat: Add the `enabled` switch. (#12)

## 0.2.0 (2026-12-01)

- feat: Check the attributes of every Div and Span against the extension schema.

## 0.1.3 (2026-11-28)

- build: Update the vendored Lua modules to 2.14.0.

## 0.1.2 (2026-11-16)

### Documentation

- docs: Document the `typst-extras-part` state key, so that templates can read the part of the document. (#4)

## 0.1.1 (2026-11-16)

### Bug Fixes

- fix: Leave the chapter prefix out before the first numbered level-1 heading, so a template without heading numbers no longer gives `Figure 0.1`. (#2)

## 0.1.0 (2026-11-16)

### New Features

- feat: Initial release.
