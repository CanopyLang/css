STATUS: PLANNING

# Package Plan: canopy/styled — Type-Safe Styled Components for Canopy

## Problem Statement

Canopy's existing `canopy/css` package provides type-safe CSS property functions, but the `Css.css` attribute renders everything as **inline `style` attributes**. This means:

- Pseudo-classes (`:hover`, `:focus`, `:active`) are **silently dropped**
- Pseudo-elements (`::before`, `::after`) are **silently dropped**
- Media queries are **silently dropped**
- Keyframe animations cannot be defined
- No CSS scoping (no generated class names)
- No theming system (no design tokens, no theme switching)
- No reusable styled component pattern
- No variant system for component APIs

We need a solution that makes all CSS features work, provides theming, and integrates cleanly with `canopy/html` — ideally without requiring users to switch to a different HTML module.

---

## Research Summary

### Approaches Studied

| Approach | Examples | Core Mechanism |
|----------|----------|----------------|
| **A. Wrapper HTML module** | elm-css `Html.Styled` | Replace `Html` with `StyledHtml` that carries styles; collect at render boundary |
| **B. Virtual-DOM CSS attribute** | (new) | Add `a__1_CSS` fact type to virtual-dom; runtime generates class names + injects `<style>` |
| **C. Middleware/side-channel** | Gleam Sketch + Lustre | Stylesheet cache as middleware; styles collected during render via side channel |
| **D. Compiler-level scoping** | Svelte, Vue SFC | Compiler hashes component CSS, rewrites selectors + elements |
| **E. Compile-time CSS parsing** | styled-ppx (OCaml), Shakespeare (Haskell) | Macro/quasiquoter validates CSS strings at compile time |
| **F. Pure library with explicit wiring** | Current elm-css `toStyleNode` | User manually places a `<style>` node; pure functional, no magic |

### What Canopy's Compiler Supports Today

| Feature | Available | Notes |
|---------|-----------|-------|
| String interpolation | **Yes** | `[i|Hello #{expr}!|]` syntax, desugars to `Basics.append` |
| Quasiquoters/macros | **No** | Only `[glsl\|...\|]` for shaders (hardcoded) |
| Type classes | **No** | No ad-hoc polymorphism |
| Phantom types | **Yes** | Via type parameters (e.g., `Html msg`) |
| Extensible records | **Yes** | Row polymorphism: `{ x : Float \| r }` |
| Custom types with params | **Yes** | `type MyType a = ...` |
| FFI | **Yes** | `foreign import javascript` with JSDoc type contracts |
| Compile-time code gen | **No** | No plugin system |

### Virtual-DOM Fact System (Current State)

Five hardcoded fact types: `a__1_PROP`, `a__1_STYLE`, `a__1_ATTR`, `a__1_ATTR_NS`, `a__1_EVENT`. Adding a new type requires changes to ~10 locations in `virtual-dom.js` (organization, application, diffing, removal) plus new exports in `VirtualDom.can`.

---

## Approach Comparison

### A. Wrapper HTML Module (elm-css pattern)

**How it works:** Define `StyledHtml msg` that wraps `Html msg` + carries `List Css.Style`. Element helpers (`div`, `span`, etc.) mirror `Html` but accept a `css` attribute. At the render boundary, `toUnstyled` traverses the tree, hashes all styles into class names, compiles CSS rules, and injects a `<style>` tag.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support — styles compile to real CSS rules with proper selectors |
| Media queries | Full support |
| Theming | Full support via CSS custom properties |
| Type safety | Same as current `Css.Style` — fully typed |
| Integration with Html | **Requires converting entire view tree** to `StyledHtml` or using `toUnstyled` bridges |
| Learning curve | Medium — new module to learn, but API mirrors `Html` |
| Compiler changes | None |
| Virtual-DOM changes | None |
| Performance | Single `<style>` tag, content-hashed dedup, styles collected once per render |
| Composability | Excellent — styles are values, compose with `batch` |
| Variant support | Via custom types (strongly typed) |

**Pros:**
- Proven pattern (elm-css has been the standard for years)
- Pure Canopy, no FFI needed beyond existing virtual-dom
- Clean separation: styled tree → collected CSS → single `<style>` tag
- Deterministic class names via content hashing

**Cons:**
- Users must use `StyledHtml` instead of `Html` for styled components
- Bridge functions needed to mix styled and unstyled nodes
- Duplicates all element helper functions (`Styled.div`, `Styled.span`, etc.)

---

### B. Virtual-DOM CSS Attribute (new fact type)

**How it works:** Add a new attribute type `a__1_CSS` to virtual-dom. When the vdom applies facts, it hashes the CSS declarations, generates a class name, injects the CSS into a document-level `<style>` sheet, and applies the class to the element. From Canopy code, you use `Css.css [...]` which produces a regular `Html.Attribute msg` — no new HTML module needed.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support — CSS rules injected into stylesheet |
| Media queries | Full support |
| Theming | Full support via CSS custom properties |
| Type safety | Same as current `Css.Style` — fully typed |
| Integration with Html | **Seamless** — `Css.css` returns `Html.Attribute msg`, works with existing `Html.div` etc. |
| Learning curve | Low — just use `Css.css` as before, but now everything works |
| Compiler changes | None |
| Virtual-DOM changes | **Yes** — new fact type in ~10 locations in virtual-dom.js + VirtualDom.can |
| Performance | Styles injected once per unique declaration set; hash-based dedup; cleaned up on element removal |
| Composability | Excellent — same `List Css.Style` API |
| Variant support | Via custom types (strongly typed) |

**Pros:**
- **Best DX** — no new HTML module, no wrapper types, no conversion functions
- Users just use `Css.css` as they already do, but pseudo-classes/media queries now work
- Works with all existing `Html` code unchanged
- Single integration point: the attribute

**Cons:**
- Requires modifying the core virtual-dom (10+ locations)
- Runtime style injection needs lifecycle management (ref counting, cleanup)
- Diff/patch cycle must handle CSS fact changes correctly
- Slightly more complex debugging (styles in document `<style>` instead of inline)

---

### C. Middleware/Side-Channel (Gleam Sketch pattern)

**How it works:** A stylesheet cache object is threaded through the view as middleware. Styled elements register their styles in the cache and receive generated class names. The cache is rendered as a `<style>` tag at the root. Elements accept a `Class` type alongside regular attributes.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support |
| Media queries | Full support |
| Theming | Full support |
| Type safety | Fully typed |
| Integration with Html | **Partial** — needs modified element helpers that accept a `Class` parameter, but returns regular `Html` |
| Learning curve | Medium — cache initialization, middleware pattern |
| Compiler changes | None |
| Virtual-DOM changes | None |
| Performance | Memoized cache, avoids recomputation |
| Composability | Good — class composition via `compose` |
| Variant support | Via custom types |

**Pros:**
- No virtual-dom changes
- Returns regular `Html`, not a wrapper type
- Cache provides natural deduplication and memoization

**Cons:**
- Cache must be threaded through the entire view (extra parameter everywhere)
- Mutable cache state doesn't fit Canopy's pure functional model well
- Middleware pattern is less idiomatic in Elm-like languages

---

### D. Compiler-Level Scoping (Svelte/Vue pattern)

**How it works:** The compiler parses CSS blocks in components, generates a hash, rewrites selectors to add the hash class, and adds the hash class to all matching HTML elements in the component's template.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support |
| Media queries | Full support |
| Theming | Via CSS custom properties |
| Type safety | CSS is a separate language block — no type checking of CSS values |
| Integration with Html | **Seamless** — compiler handles everything |
| Learning curve | Low — write CSS normally, it's auto-scoped |
| Compiler changes | **Major** — new CSS parser, selector rewriting, template rewriting |
| Virtual-DOM changes | None |
| Performance | Static CSS, zero runtime cost |
| Composability | Limited — CSS is per-component, sharing requires extract/import patterns |
| Variant support | Manual (CSS classes + conditionals) |

**Pros:**
- Write standard CSS — no DSL to learn
- Zero runtime overhead (static CSS extraction)
- Automatic scoping prevents conflicts

**Cons:**
- **Massive compiler changes** — need CSS parser, selector rewriter, component boundary detection
- Loses type safety — CSS values are untyped strings
- Doesn't leverage Canopy's existing `Css.Style` type system
- Component-scoped model doesn't fit Canopy's module-based architecture well
- Fundamentally different paradigm from the rest of Canopy

---

### E. Compile-Time CSS Parsing (styled-ppx / Shakespeare)

**How it works:** A macro/quasiquoter system validates CSS string literals at compile time. You write CSS-like syntax in string literals; the macro parses it, type-checks interpolated values, and generates code.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support |
| Media queries | Full support |
| Theming | Via interpolation of theme values |
| Type safety | **Partial** — CSS property names checked, interpolated values type-checked via typeclass |
| Integration with Html | Depends on output — can produce class names or style attributes |
| Learning curve | Low — write CSS syntax with `#{interpolation}` |
| Compiler changes | **Major** — need quasiquoter/macro system (Canopy has none) |
| Virtual-DOM changes | None |
| Performance | Compile-time extraction possible |
| Composability | Via mixin interpolation (`^{mixin}` in Shakespeare) |
| Variant support | Manual |

**Pros:**
- Most familiar syntax for CSS developers
- Compile-time validation catches typos
- Interpolation bridges typed Canopy values into CSS

**Cons:**
- **Requires adding a macro/quasiquoter system to Canopy** — fundamental compiler feature
- Two languages in one file (CSS syntax inside Canopy)
- Less composable than function-based DSL
- Would need a CSS parser in the compiler
- Canopy currently only has `[glsl|...|]` as a hardcoded special case

---

### F. Pure Library with Explicit Wiring

**How it works:** Keep the existing `Css.Style` system. Add a function that compiles styles into CSS text with generated class names. Users manually create a `<style>` node and place it in their view. The `css` function returns a `class` attribute with the generated name.

| Dimension | Assessment |
|-----------|------------|
| Pseudo-classes/elements | Full support |
| Media queries | Full support |
| Theming | Full support |
| Type safety | Fully typed |
| Integration with Html | **Good** — returns regular `Html.Attribute msg` (a class), but requires manual `<style>` node |
| Learning curve | Low-medium — must understand style registration + `<style>` node placement |
| Compiler changes | None |
| Virtual-DOM changes | None |
| Performance | Single `<style>` tag, but must recompile all CSS every render unless cached |
| Composability | Same as current `Css.Style` |
| Variant support | Via custom types |

**Pros:**
- Simplest implementation — pure library code
- No compiler or virtual-dom changes
- Works with existing `Html` module directly

**Cons:**
- Manual wiring is error-prone — forgetting `<style>` node means no styles
- All styles must be known upfront or registered manually
- No automatic deduplication without explicit registry

---

## Decision Matrix

| Criterion (weight) | A. Wrapper Html | B. VDom Attribute | C. Middleware | D. Compiler | E. Macros | F. Pure Library |
|---|---|---|---|---|---|---|
| **DX / Ergonomics** (25%) | Good | **Excellent** | Medium | Good | Good | Medium |
| **Integration with Html** (20%) | Poor (new module) | **Excellent** (same Html) | Medium | Excellent | Medium | Good |
| **Implementation effort** (15%) | Low | Medium | Low | **Very High** | **Very High** | **Very Low** |
| **Type safety** (15%) | Excellent | Excellent | Excellent | Poor | Good | Excellent |
| **Performance** (10%) | Good | Good | Good | **Excellent** | Good | Medium |
| **Future-proofing** (10%) | Good | **Excellent** | Good | Excellent | Excellent | Medium |
| **Composability** (5%) | Excellent | Excellent | Good | Poor | Medium | Excellent |
| **Weighted Score** | 73 | **90** | 68 | 62 | 60 | 63 |

---

## Recommended Approach: B — Virtual-DOM CSS Attribute

### Why This Wins

1. **Zero learning curve for existing users** — `Css.css` already exists and users already use it. We're making it work properly instead of asking them to switch to a new module.

2. **No wrapper types** — Users keep writing `Html.div [ Css.css [...] ] [...]`. No `StyledHtml`, no `toUnstyled`, no bridge functions. Regular `Html msg` everywhere.

3. **All CSS features work** — Pseudo-classes, pseudo-elements, media queries, keyframes — they all "just work" through the same `Css.css` attribute users already know.

4. **Clean integration** — The complexity is contained in virtual-dom.js (one file) and `VirtualDom.can` (one new export). The rest of the ecosystem is unchanged.

5. **The right level of change** — Modifying virtual-dom is a moderate effort (~200 lines of JS), but the payoff is enormous: the entire CSS package goes from "decorative inline styles" to "full CSS-in-Canopy" with no API changes.

### Why Not the Others

- **A (Wrapper Html)**: Forces users to choose between `Html` and `StyledHtml`, duplicates 50+ element helpers, requires bridge functions. Elm-css chose this because Elm can't modify virtual-dom — Canopy doesn't have this constraint.
- **C (Middleware)**: Threading a cache through the view is un-idiomatic and adds noise to every function signature.
- **D (Compiler scoping)**: Massive effort for a CSS solution that loses type safety. Wrong trade-off.
- **E (Macros)**: Requires adding a fundamental language feature. Disproportionate effort.
- **F (Pure library)**: Manual `<style>` wiring is fragile; no automatic lifecycle management.

---

## Detailed Design

### 1. Virtual-DOM Changes

#### New Fact Type: `a__1_CSS`

**In `VirtualDom.can`** — new export:

```canopy
{-| Apply typed CSS styles to an element. Generates a scoped class name
    from the style content and injects the compiled CSS into the document.
    Unlike the `style` attribute, this supports pseudo-classes, pseudo-elements,
    media queries, and keyframe animations.
-}
cssAttribute : List ( String, List ( String, String ) ) -> Attribute msg
```

The argument is a pre-compiled structure: a list of `(selector_suffix, declarations)` pairs, where `selector_suffix` is empty for base styles, `:hover` for hover, `::before` for before, `@media (max-width: 768px)` for media queries, etc.

**In `virtual-dom.js`** — additions:

```javascript
// 1. Style sheet singleton
var _VirtualDom_cssSheet = null;
var _VirtualDom_cssRules = {};  // hash -> { css: string, refCount: int, index: int }

function _VirtualDom_getCSSSheet() {
    if (!_VirtualDom_cssSheet) {
        var style = document.createElement('style');
        style.id = '__canopy-css';
        document.head.appendChild(style);
        _VirtualDom_cssSheet = style.sheet;
    }
    return _VirtualDom_cssSheet;
}

// 2. Murmur3 hash (deterministic class name generation)
function _VirtualDom_murmur3(str) { /* ... */ }

// 3. CSS fact constructor
function _VirtualDom_css(cssData) {
    return { $: 'a__1_CSS', __value: cssData };
}

// 4. CSS fact application
function _VirtualDom_applyCSS(domNode, newCSS, oldCSS) {
    // For each entry in newCSS:
    //   - Hash the declarations to get class name
    //   - If rule doesn't exist, insert into stylesheet
    //   - Increment ref count
    //   - Add class to element
    // For removed entries in oldCSS:
    //   - Decrement ref count
    //   - Remove class from element
    //   - If refCount === 0, remove rule from stylesheet
}
```

**Modifications to existing functions:**
- `_VirtualDom_organizeFacts`: Handle `a__1_CSS` tag (collect CSS data)
- `_VirtualDom_applyFacts`: Dispatch `a__1_CSS` to `_VirtualDom_applyCSS`
- `_VirtualDom_diffFacts`: Diff CSS facts (compare by hash — if hash unchanged, skip)
- Removal handling: Decrement ref counts when elements are removed

### 2. Css Package Changes

#### Updated `css` function

The current `Css.css` function flattens styles and drops pseudo-classes. The new version pre-compiles the full style tree:

```canopy
{-| Apply typed CSS styles to an element. All CSS features are supported:
    pseudo-classes, pseudo-elements, media queries, and animations.

    Html.div
        [ Css.css
            [ Css.backgroundColor (rgb 255 255 255)
            , Css.padding (px 24)
            , Css.hover [ Css.backgroundColor (rgb 240 240 240) ]
            , Css.Media.atMaxWidth (px 768) [ Css.padding (px 16) ]
            , Css.before [ Css.property "content" "\"→ \"" ]
            ]
        ]
        [ Html.text "Fully styled" ]
-}
css : List Style -> Html.Attribute msg
css styles =
    let
        compiled = compileStyleTree "" styles
    in
    VirtualDom.cssAttribute compiled


{-| Compile a style tree into selector-suffix / declaration pairs.
    Base styles get empty suffix. Pseudo-classes get ":hover" etc.
    Media queries get "@media ..." prefix.
-}
compileStyleTree : String -> List Style -> List ( String, List ( String, String ) )
compileStyleTree parentSuffix styles =
    List.concatMap (compileStyleNode parentSuffix) styles


compileStyleNode : String -> Style -> List ( String, List ( String, String ) )
compileStyleNode parentSuffix style =
    case style of
        Property key val ->
            [ ( parentSuffix, [ ( key, val ) ] ) ]

        PseudoClass name nested ->
            compileStyleTree (parentSuffix ++ ":" ++ name) nested

        PseudoElement name nested ->
            compileStyleTree (parentSuffix ++ "::" ++ name) nested

        MediaQuery query nested ->
            -- Media queries stored as special entries
            List.map (\( suffix, decls ) -> ( "@media " ++ query ++ suffix, decls )) (compileStyleTree "" nested)

        Batch nested ->
            compileStyleTree parentSuffix nested
```

#### CSS Variable Support for Theming

Add var() reference constructors to each value type:

```canopy
-- In Css.Value, add to Length:
type Length
    = Px Float
    | Em Float
    -- ... existing constructors ...
    | LengthVar String              -- var(--token-name)
    | LengthVarDefault String String -- var(--token-name, fallback)

-- In Css.Value, add to Color:
type Color
    = Rgba Float Float Float Float
    -- ... existing constructors ...
    | ColorVar String
    | ColorVarDefault String String

-- Helper functions:
varLength : String -> Length
varLength name = LengthVar name

varColor : String -> Color
varColor name = ColorVar name

-- Update toString functions:
lengthToString length =
    case length of
        -- ... existing cases ...
        LengthVar name -> "var(--" ++ name ++ ")"
        LengthVarDefault name fallback -> "var(--" ++ name ++ ", " ++ fallback ++ ")"
```

### 3. Theming System (`Styled.Theme`)

The theming module lives in `canopy/styled` and builds on the CSS variable support added to `canopy/css`.

```canopy
module Styled.Theme exposing
    ( Theme, ThemeTokens
    , defineTheme, applyTheme
    , token
    , provider
    )

{-| A theme is a named collection of CSS custom property values. -}
type Theme =
    Theme
        { name : String
        , variables : List ( String, String )
        }

{-| A theme token reference. Produces a var() CSS value. -}
type ThemeToken = ThemeToken String

{-| Reference a theme token in CSS. Returns a var(--name) string
    usable with Css.property or the typed var constructors.

    Css.color (Css.Value.varColor (Styled.Theme.token "colors-primary"))
-}
token : String -> String
token name = name


{-| Define a theme with a name and CSS custom property values.

    lightTheme : Theme
    lightTheme =
        Styled.Theme.defineTheme "light"
            [ ( "colors-primary", "#3b82f6" )
            , ( "colors-background", "#ffffff" )
            , ( "colors-text", "#0f172a" )
            , ( "spacing-sm", "8px" )
            , ( "spacing-md", "16px" )
            , ( "radii-md", "8px" )
            ]
-}
defineTheme : String -> List ( String, String ) -> Theme


{-| Apply a theme to an element by setting CSS custom properties.
    Returns an Html.Attribute that sets all theme variables on the element.

    Html.div
        [ Styled.Theme.applyTheme lightTheme ]
        [ ... ]
-}
applyTheme : Theme -> Html.Attribute msg


{-| Wrap children in a themed container. Convenience for the common pattern
    of a root div with theme variables applied.

    view model =
        Styled.Theme.provider model.theme
            []
            [ page model ]
-}
provider : Theme -> List (Html.Attribute msg) -> List (Html.Html msg) -> Html.Html msg
```

#### Strongly-Typed Theme Contracts via Records

Instead of stringly-typed token names, we use Canopy's record types to create a compile-time-checked theme contract:

```canopy
module App.Theme exposing (Theme, light, dark, tokens)

import Css
import Css.Value as V

{-| Theme contract as a record type. Adding/removing a field
    causes a compile error in every theme implementation.
-}
type alias ThemeColors =
    { primary : String
    , secondary : String
    , background : String
    , surface : String
    , text : String
    , textSecondary : String
    , border : String
    , error : String
    , success : String
    }

type alias ThemeSpacing =
    { xs : String
    , sm : String
    , md : String
    , lg : String
    , xl : String
    }

type alias ThemeFontSizes =
    { sm : String
    , md : String
    , lg : String
    , xl : String
    }

type alias ThemeRadii =
    { sm : String
    , md : String
    , lg : String
    , full : String
    }

type alias ThemeContract =
    { colors : ThemeColors
    , spacing : ThemeSpacing
    , fontSizes : ThemeFontSizes
    , radii : ThemeRadii
    }

{-| Convert a theme contract record to CSS custom property assignments. -}
toVariables : ThemeContract -> List ( String, String )
toVariables t =
    [ ( "colors-primary", t.colors.primary )
    , ( "colors-secondary", t.colors.secondary )
    , ( "colors-background", t.colors.background )
    , ( "colors-surface", t.colors.surface )
    , ( "colors-text", t.colors.text )
    , ( "colors-textSecondary", t.colors.textSecondary )
    , ( "colors-border", t.colors.border )
    , ( "colors-error", t.colors.error )
    , ( "colors-success", t.colors.success )
    , ( "spacing-xs", t.spacing.xs )
    , ( "spacing-sm", t.spacing.sm )
    , ( "spacing-md", t.spacing.md )
    , ( "spacing-lg", t.spacing.lg )
    , ( "spacing-xl", t.spacing.xl )
    , ( "fontSizes-sm", t.fontSizes.sm )
    , ( "fontSizes-md", t.fontSizes.md )
    , ( "fontSizes-lg", t.fontSizes.lg )
    , ( "fontSizes-xl", t.fontSizes.xl )
    , ( "radii-sm", t.radii.sm )
    , ( "radii-md", t.radii.md )
    , ( "radii-lg", t.radii.lg )
    , ( "radii-full", t.radii.full )
    ]

light : Styled.Theme.Theme
light =
    Styled.Theme.defineTheme "light" (toVariables lightContract)

dark : Styled.Theme.Theme
dark =
    Styled.Theme.defineTheme "dark" (toVariables darkContract)

lightContract : ThemeContract
lightContract =
    { colors =
        { primary = "#3b82f6"
        , secondary = "#8b5cf6"
        , background = "#ffffff"
        , surface = "#f8fafc"
        , text = "#0f172a"
        , textSecondary = "#64748b"
        , border = "#e2e8f0"
        , error = "#ef4444"
        , success = "#22c55e"
        }
    , spacing = { xs = "4px", sm = "8px", md = "16px", lg = "24px", xl = "48px" }
    , fontSizes = { sm = "0.875rem", md = "1rem", lg = "1.25rem", xl = "1.5rem" }
    , radii = { sm = "4px", md = "8px", lg = "16px", full = "9999px" }
    }

{-| Token accessors — these are just var() references.
    Using record types means the compiler checks every field access.

    Css.color (V.varColor tokens.colors.primary)   -- compiles
    Css.color (V.varColor tokens.colors.primmary)   -- COMPILE ERROR: no field 'primmary'
-}
tokens :
    { colors :
        { primary : String
        , secondary : String
        , background : String
        , surface : String
        , text : String
        , textSecondary : String
        , border : String
        , error : String
        , success : String
        }
    , spacing : { xs : String, sm : String, md : String, lg : String, xl : String }
    , fontSizes : { sm : String, md : String, lg : String, xl : String }
    , radii : { sm : String, md : String, lg : String, full : String }
    }
tokens =
    { colors =
        { primary = "colors-primary"
        , secondary = "colors-secondary"
        , background = "colors-background"
        , surface = "colors-surface"
        , text = "colors-text"
        , textSecondary = "colors-textSecondary"
        , border = "colors-border"
        , error = "colors-error"
        , success = "colors-success"
        }
    , spacing = { xs = "spacing-xs", sm = "spacing-sm", md = "spacing-md", lg = "spacing-lg", xl = "spacing-xl" }
    , fontSizes = { sm = "fontSizes-sm", md = "fontSizes-md", lg = "fontSizes-lg", xl = "fontSizes-xl" }
    , radii = { sm = "radii-sm", md = "radii-md", lg = "radii-lg", full = "radii-full" }
    }
```

**Why this is strongly typed:** The `ThemeContract` record type alias enforces that every theme implementation provides every field. The `tokens` record ensures field access is compiler-checked — `tokens.colors.primmary` is a compile error. And since `tokens` and `toVariables` use the same field names, they stay in sync.

### 4. Strongly-Typed Variants via Custom Types

Instead of string-keyed variants (like Stitches), use Canopy's custom types for exhaustive, compiler-checked variants:

```canopy
module Component.Button exposing (view, Size(..), Color(..))

import Css
import Css.Value exposing (px, rem, rgb, rgba)
import Html exposing (Html)
import App.Theme as Theme

{-| Button size variants. Exhaustive pattern matching ensures
    every variant has styles defined.
-}
type Size
    = Small
    | Medium
    | Large

{-| Button color variants. -}
type Color
    = Primary
    | Secondary
    | Danger
    | Ghost

{-| Base styles shared by all button variants. -}
baseStyles : List Css.Style
baseStyles =
    [ Css.borderRadius (Css.Value.varLength Theme.tokens.radii.md)
    , Css.fontWeight Css.Value.Bold
    , Css.cursor Css.Value.CursorPointer
    , Css.border (px 0) Css.Value.BorderStyleNone (rgb 0 0 0)
    , Css.transition "all" (Css.Value.ms 150) Css.Value.Ease (Css.Value.ms 0)
    , Css.focus
        [ Css.outlineOffset (px 2)
        , Css.outline (px 2) Css.Value.Solid (Css.Value.varColor Theme.tokens.colors.primary)
        ]
    ]

{-| Size-specific styles. Adding a new Size constructor without
    a case here causes a compile error.
-}
sizeStyles : Size -> List Css.Style
sizeStyles size =
    case size of
        Small ->
            [ Css.padding4 (px 4) (px 12) (px 4) (px 12)
            , Css.fontSize (rem 0.875)
            ]

        Medium ->
            [ Css.padding4 (px 8) (px 16) (px 8) (px 16)
            , Css.fontSize (rem 1)
            ]

        Large ->
            [ Css.padding4 (px 12) (px 24) (px 12) (px 24)
            , Css.fontSize (rem 1.125)
            ]

{-| Color-specific styles. -}
colorStyles : Color -> List Css.Style
colorStyles c =
    case c of
        Primary ->
            [ Css.backgroundColor (Css.Value.varColor Theme.tokens.colors.primary)
            , Css.color (rgb 255 255 255)
            , Css.hover [ Css.opacity 0.9 ]
            ]

        Secondary ->
            [ Css.backgroundColor (Css.Value.varColor Theme.tokens.colors.secondary)
            , Css.color (rgb 255 255 255)
            , Css.hover [ Css.opacity 0.9 ]
            ]

        Danger ->
            [ Css.backgroundColor (Css.Value.varColor Theme.tokens.colors.error)
            , Css.color (rgb 255 255 255)
            , Css.hover [ Css.opacity 0.9 ]
            ]

        Ghost ->
            [ Css.backgroundColor Css.Value.ColorTransparent
            , Css.color (Css.Value.varColor Theme.tokens.colors.primary)
            , Css.hover
                [ Css.backgroundColor (rgba 59 130 246 0.1) ]
            ]

{-| The button component. Variants are function arguments —
    the compiler enforces valid combinations.

    Button.view Large Primary
        [ Html.Events.onClick Submit ]
        [ Html.text "Submit" ]
-}
view : Size -> Color -> List (Html.Attribute msg) -> List (Html.Html msg) -> Html.Html msg
view size color attrs children =
    Html.button
        (Css.css (baseStyles ++ sizeStyles size ++ colorStyles color) :: attrs)
        children
```

**Why this is better than string keys:**
- Adding a new variant constructor (e.g., `ExtraLarge`) without handling it in `sizeStyles` is a **compile error** (exhaustive pattern matching)
- `Button.view ExtraLrge Primary` is a **compile error** (typo in constructor name)
- No runtime key lookup, no `Dict`, no string comparison
- IDE autocomplete shows all valid variants
- Refactoring a variant name updates all call sites

### 5. Full Usage Example

```canopy
module Main exposing (main)

import Browser
import Html exposing (Html, div, text)
import Html.Events exposing (onClick)
import Css
import Css.Value exposing (px, rem, rgb, rgba)
import Styled.Theme
import App.Theme as Theme
import Component.Button as Button


type alias Model =
    { theme : Styled.Theme.Theme
    , count : Int
    }


type Msg
    = ToggleTheme
    | Increment


init : Model
init =
    { theme = Theme.light
    , count = 0
    }


update : Msg -> Model -> Model
update msg model =
    case msg of
        ToggleTheme ->
            { model
                | theme =
                    if model.theme == Theme.light then
                        Theme.dark
                    else
                        Theme.light
            }

        Increment ->
            { model | count = model.count + 1 }


view : Model -> Html Msg
view model =
    Styled.Theme.provider model.theme
        []
        [ div
            [ Css.css
                [ Css.backgroundColor (Css.Value.varColor Theme.tokens.colors.background)
                , Css.color (Css.Value.varColor Theme.tokens.colors.text)
                , Css.minHeight (Css.Value.vh 100)
                , Css.padding (Css.Value.varLength Theme.tokens.spacing.lg)
                , Css.fontFamily [ "Inter", "system-ui", "sans-serif" ]
                ]
            ]
            [ div
                [ Css.css
                    [ Css.maxWidth (px 600)
                    , Css.margin Css.Value.auto
                    ]
                ]
                [ div
                    [ Css.css
                        [ Css.display Css.Value.Flex
                        , Css.gap (px 12)
                        , Css.marginBottom (px 24)
                        ]
                    ]
                    [ Button.view Button.Medium Button.Primary
                        [ onClick Increment ]
                        [ text [i|Count: #{String.fromInt model.count}|] ]
                    , Button.view Button.Small Button.Ghost
                        [ onClick ToggleTheme ]
                        [ text "Toggle Theme" ]
                    , Button.view Button.Large Button.Danger
                        []
                        [ text "Delete" ]
                    ]
                , div
                    [ Css.css
                        [ Css.backgroundColor (Css.Value.varColor Theme.tokens.colors.surface)
                        , Css.padding (Css.Value.varLength Theme.tokens.spacing.md)
                        , Css.borderRadius (Css.Value.varLength Theme.tokens.radii.md)
                        , Css.hover
                            [ Css.boxShadow
                                [ Css.Value.simpleShadow (px 0) (px 4) (px 12) (rgba 0 0 0 0.1) ]
                            ]
                        , Css.Transition.transitionAll (Css.Value.ms 200) Css.Value.Ease (Css.Value.ms 0)
                        ]
                    ]
                    [ text "This card responds to hover and theme changes." ]
                ]
            ]
        ]
```

**What happens at runtime:**
1. `Styled.Theme.provider` sets CSS custom properties on a wrapper div: `style="--colors-primary: #3b82f6; --colors-background: #ffffff; ..."`
2. Each `Css.css [...]` call compiles the style tree and passes it to virtual-dom as a `a__1_CSS` fact
3. Virtual-dom hashes each unique set of declarations → class name `_c-a1b2c3d4`
4. CSS rules are inserted into a document-level `<style id="__canopy-css">` sheet
5. Elements receive the generated class names
6. When the user clicks "Toggle Theme", only the CSS custom property values change on the provider div — all descendant styles update instantly via CSS cascade, no vdom diff needed for colors/spacing

---

## Module Structure

```
canopy/styled/
├── canopy.json
├── src/
│   └── Styled/
│       └── Theme.can           -- Theme definition, provider, applyTheme
└── tests/
    └── Test/
        └── StyledTheme.can

canopy/css/  (modifications)
├── src/
│   ├── Css.can                 -- Updated css function, compileStyleTree
│   └── Css/
│       └── Value.can           -- Added LengthVar, ColorVar, etc.

canopy/virtual-dom/  (modifications)
├── src/
│   └── VirtualDom.can          -- New cssAttribute export
└── external/
    └── virtual-dom.js          -- New a__1_CSS fact type (~200 lines)
```

## Implementation Phases

### Phase 1: Virtual-DOM CSS Attribute
1. Add Murmur3 hash function to `virtual-dom.js`
2. Add `_VirtualDom_cssSheet` singleton and rule management
3. Add `a__1_CSS` fact constructor, organization, application, diffing, removal
4. Add `cssAttribute` export to `VirtualDom.can`
5. **Test:** Verify class names are generated, CSS injected, elements receive classes

### Phase 2: Css Package Update
1. Add `LengthVar`, `ColorVar` (and other value types) to `Css.Value`
2. Update all `*ToString` functions to handle var references
3. Rewrite `Css.css` to use `compileStyleTree` → `VirtualDom.cssAttribute`
4. Keep old inline-style behavior available as `Css.inlineStyle` for backward compat
5. **Test:** Verify pseudo-classes, pseudo-elements, media queries, and var references all produce correct CSS

### Phase 3: Theming
1. Implement `Styled.Theme` module
2. Implement `defineTheme`, `applyTheme`, `provider`
3. Document the record-based theme contract pattern
4. **Test:** Theme switching, dark mode, token references

### Phase 4: Documentation & Examples
1. Document the variant pattern using custom types
2. Provide example components (Button, Card, Input, Layout)
3. Document theme contract pattern
4. Migration guide from `Css.css` (inline) to `Css.css` (class-based)

## Dependencies

```json
{
    "name": "canopy/styled",
    "summary": "Theming and styled components for Canopy",
    "version": "1.0.0",
    "dependencies": {
        "canopy/core": "1.0.0",
        "canopy/css": "1.0.0",
        "canopy/html": "1.0.0",
        "canopy/virtual-dom": "1.0.0"
    }
}
```

## Estimated Line Count

| Module | Lines |
|--------|-------|
| virtual-dom.js additions | ~200 |
| VirtualDom.can additions | ~20 |
| Css.can (compileStyleTree + updated css) | ~120 |
| Css.Value (var constructors + toString updates) | ~80 |
| Styled.Theme | ~200 |
| Tests | ~600 |
| **Total** | **~1220** |

## Verification Plan

1. **Unit tests for virtual-dom CSS facts:** Create elements with `cssAttribute`, verify class names are deterministic, CSS rules are injected, ref counting works on add/remove
2. **Unit tests for compileStyleTree:** Verify pseudo-classes, pseudo-elements, media queries, and nested combinations produce correct `(suffix, declarations)` pairs
3. **Unit tests for CSS variable values:** Verify `LengthVar`, `ColorVar` produce correct `var(--name)` strings
4. **Integration test:** Render a themed page with hover effects and media queries; verify generated HTML has correct classes and `<style>` tag has correct rules
5. **Theme switching test:** Toggle between light/dark themes; verify only CSS custom properties change (no class name changes)
6. **Deduplication test:** Two elements with identical styles must share the same class name
7. **Existing test regression:** All `canopy/css` tests must continue to pass
