# canopy/css — TODO

## Status: Production Ready (v1.0.0)

Type-safe CSS-in-Canopy. 150+ property functions, phantom-typed values, pseudo-classes/elements, media queries, container queries, cascade layers, CSS nesting, animations, transitions, resets, shapes, columns, masks, blend modes, writing modes, containment, counters, fragmentation, font variants, text emphasis, and more.

---

## Completed

- [x] Container queries (@container) — `containerQuery`, `containerType`, `containerName`
- [x] Cascade layers (@layer) — `layer`, `layerOrder`
- [x] CSS nesting — `nested`
- [x] Scoped styles (@scope) — `scope`
- [x] CSS custom properties — `setVariable`, `setTypedVariable`, `variable`, `var`, `varValue`, `varWithDefault`
- [x] `Css.Grid` — grid-template, areas, auto-flow, auto-columns/rows
- [x] Logical properties — margin/padding/inset/border inline/block variants
- [x] Style extraction — `toStylesheet`, `compile`
- [x] Font variant properties — caps, numeric, ligatures, shorthand
- [x] Font feature settings — `featureTag`, `featureTagOn`, `featureTagOff`
- [x] Font kerning — typed `fontKerning`
- [x] Text emphasis — style, color, position, shorthand
- [x] Counter properties — `counterReset`, `counterIncrement`, `counterSet`
- [x] Fragmentation — `breakBefore`, `breakAfter`, `breakInside`, `orphans`, `widows`
- [x] Image rendering — `imageRendering` with `crispEdges`, `pixelated`
- [x] Tab size — `tabSize` with length and integer support
- [x] Typed `willChange` — `scrollPosition`, `willChangeContents`, `willChangeProperty`
- [x] Typed `colorScheme` — `light`, `dark`, `lightDark`
- [x] Typed `listStyle` shorthand
- [x] Typed `content` — quotes, attr, counter, counters, url, string

---

## Remaining Work

- [ ] `Css.Flexbox` — Higher-level flexbox helper functions (layout combinators)
- [ ] `Css.Print` — Print media style helpers
- [ ] Critical CSS extraction for SSR
- [ ] Fix `VirtualDom.cssAttribute` dependency in `css` function

---

## Test Improvements

- [x] Good coverage — maintain for new additions
