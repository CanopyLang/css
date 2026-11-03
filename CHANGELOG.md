# Changelog

## Unreleased

### Fixed

- `nested` inside `css` (scoped class styles) now treats a leading `&` as
  the element itself. `nested "& > li" [...]` used to compile to
  `.cls & > li`, which matches nothing; it now compiles to `.cls > li`, and
  `nested "&:focus-within td" [...]` to `.cls:focus-within td`. Selectors
  without `&` still match descendants. Stylesheets built with `compile` /
  `toStylesheet` were already correct (they emit native nesting).
  Migration: none; code that worked around it by omitting `&` keeps working.

## 1.0.0

- Initial release.
