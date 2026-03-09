# canopy/css

Type-safe CSS-in-Canopy. Define stylesheets using Canopy functions and types instead of raw CSS strings. The compiler catches invalid CSS at build time: you cannot set `color` to a length value, or `padding` to a color.

## Install

```
canopy install canopy/css
```

## Quick Start

```canopy
module Page.Home exposing (view)

import Css
import Css.Value exposing (px, pct, rem, rgb)
import Html exposing (Html, div, h1, text)


view : Html msg
view =
    div
        [ Css.css
            [ Css.maxWidth (px 800)
            , Css.margin Css.Value.auto
            , Css.padding (px 24)
            , Css.fontFamily [ "Inter", "system-ui", "sans-serif" ]
            ]
        ]
        [ h1
            [ Css.css
                [ Css.fontSize (rem 2.5)
                , Css.color (rgb 30 30 30)
                ]
            ]
            [ text "Welcome to Canopy" ]
        ]
```

## Modules

| Module | Description |
|--------|-------------|
| `Css` | Core property functions, style composition, and HTML integration |
| `Css.Value` | Value types: Length, Color, Angle, Time, Transform, etc. |
| `Css.Selector` | CSS selectors and combinators |
| `Css.Media` | Media queries for responsive design |
| `Css.Animation` | `@keyframes` definitions and animation properties |
| `Css.Transition` | CSS transition helpers |
| `Css.Global` | Global stylesheet generation |
| `Css.Reset` | CSS reset/normalize utilities |

## Features

- **Type-safe CSS properties**: Every CSS property function accepts only compatible value types
- **Comprehensive value types**: Length (px, em, rem, %, vh, vw, etc.), Color (rgb, rgba, hsl, hsla, hex), Angle, Time, and more
- **Pseudo-classes**: `hover`, `focus`, `active`, `visited`, `firstChild`, `nthChild`, etc.
- **Pseudo-elements**: `before`, `after`, `placeholder`, `selection`, etc.
- **Media queries**: Typed media features (`atMinWidth`, `prefersDark`, `prefersReducedMotion`, etc.)
- **Animations**: Typed `@keyframes` definitions with `from`, `to`, and `at` helpers
- **Flexbox & Grid**: Full typed support for modern layout
- **CSS Variables**: `setVariable` and `variable` for custom properties
- **Calc expressions**: `calcAdd`, `calcSub`, `calcMul`, `calcDiv` for runtime arithmetic
- **Global stylesheets**: `Css.Global.global` and `Css.Reset.normalize` for base styles
- **Composition**: `batch` for combining styles, `property` escape hatch for uncovered properties

## Responsive Design

```canopy
import Css
import Css.Media
import Css.Value exposing (px, rem)

cardStyles : List Css.Style
cardStyles =
    [ Css.padding (px 24)
    , Css.borderRadius (px 8)
    , Css.Media.atMaxWidth (px 768)
        [ Css.padding (px 16) ]
    , Css.Media.prefersDark
        [ Css.backgroundColor (Css.Value.rgb 30 30 30) ]
    ]
```

## Animations

```canopy
import Css
import Css.Animation
import Css.Value exposing (deg, sec, turn)

spinAnimation : Css.Animation.Keyframes
spinAnimation =
    Css.Animation.keyframes "spin"
        [ Css.Animation.from [ Css.transform [ Css.Value.rotate (deg 0) ] ]
        , Css.Animation.to [ Css.transform [ Css.Value.rotate (turn 1) ] ]
        ]
```

## License

BSD-3-Clause
