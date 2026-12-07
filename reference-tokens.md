# Material 3 token reference

Quick lookup tables. Prefer tokens over raw numbers; never hard-code hex colors in components.

## Shape scale
| Token | dp | Typical use |
|---|---|---|
| none | 0 | full-bleed surfaces |
| extra-small | 4 | snackbars, small chips (older) |
| small | 8 | text fields, menus, chips |
| medium | 12 | cards |
| large | 16 | FABs, navigation drawer |
| large-increased* | 20 | Expressive |
| extra-large | 28 | dialogs, bottom sheets, main-switch box |
| extra-large-increased* | 32 | Expressive |
| extra-extra-large* | 48 | Expressive |
| full | 9999 | buttons, badges, switches |

*Added by M3 Expressive; not available in Material Web.

## Elevation
M3 shows depth mainly with **tonal surface color** (a primary tint over the surface), not shadows. Shadows are optional extra separation, for example over busy backgrounds, or when the product owner asks for a thin card shadow.

| Level | Height | Tonal overlay | Typical use |
|---|---|---|---|
| 0 | 0dp | 0% | flat surfaces, components at rest |
| 1 | 1dp | +5% primary | elevated cards, modal sheets |
| 2 | 3dp | +8% | menus, navigation bar, scrolled app bar |
| 3 | 6dp | +11% | FAB, dialogs, search, pickers |
| 4 | 8dp | +12% | hover/focus increase |
| 5 | 12dp | +14% | hover/focus increase |

Shadow tokens used in the demos (CSS):
```css
--elev-1: 0 1px 2px rgba(0,0,0,.30), 0 1px 3px 1px rgba(0,0,0,.15);
--elev-2: 0 1px 2px rgba(0,0,0,.30), 0 2px 6px 2px rgba(0,0,0,.15);
--elev-3: 0 1px 3px rgba(0,0,0,.30), 0 4px 8px 3px rgba(0,0,0,.15);
```

## Type scale (size/line-height in sp, weight, tracking)
| Role | Display | Headline | Title | Body | Label |
|---|---|---|---|---|---|
| Large | 57/64, 400, -0.25 | 32/40, 400, 0 | 22/28, 400, 0 | 16/24, 400, 0.5 | 14/20, 500, 0.1 |
| Medium | 45/52, 400, 0 | 28/36, 400, 0 | 16/24, 500, 0.15 | 14/20, 400, 0.25 | 12/16, 500, 0.5 |
| Small | 36/44, 400, 0 | 24/32, 400, 0 | 14/20, 500, 0.1 | 12/16, 400, 0.4 | 11/16, 500, 0.5 |

Default typeface: Roboto (Android) or Roboto Flex (web). Buttons, chips and tabs use Label Large; list titles use Body Large; supporting text uses Body Medium.

## State layers
Hover 8%, focus 10%, pressed 10%, dragged 16% of the content color over the container. Disabled: container onSurface 12%, content onSurface 38%. Never rely on opacity changes alone for focus; show a visible focus ring or layer.

## Color role pairing
Use `X` with `onX` only: primary/onPrimary, primaryContainer/onPrimaryContainer, secondaryContainer/onSecondaryContainer, surface and its containers/onSurface, error/onError. Secondary text uses onSurfaceVariant. Boundaries use `outline` (text field borders); dividers use `outlineVariant`. Error colors are static and do not change with dynamic color. Surface roles: surface, surfaceDim, surfaceBright, and surfaceContainerLowest/Low/(default)/High/Highest.

## Motion
Springs are used for component motion in Compose Material 3 (`MotionScheme`). Transitions still use easing and duration:
| Easing | Duration | Use | CSS approximation |
|---|---|---|---|
| Emphasized | 500ms | begin and end on screen | cubic-bezier(0.2, 0, 0, 1) |
| Emphasized decelerate | 400ms | entering | cubic-bezier(0.05, 0.7, 0.1, 1) |
| Emphasized accelerate | 200ms | exiting | cubic-bezier(0.3, 0, 0.8, 0.15) |
| Standard | 300ms | utility | cubic-bezier(0.2, 0, 0, 1) |
| Standard decelerate | 250ms | utility enter | cubic-bezier(0, 0, 0, 1) |
| Standard accelerate | 200ms | utility exit | cubic-bezier(0.3, 0, 1, 1) |

## Window size classes
| Class | Width | Navigation | Layout |
|---|---|---|---|
| Compact | < 600dp | navigation bar | single pane |
| Medium | 600-839dp | navigation rail | one or two panes |
| Expanded | 840-1199dp | rail or drawer | list-detail, supporting pane |
| Large | 1200-1599dp | drawer | constrain content to 840-1040dp |
| Extra-large | 1600dp+ | drawer | constrain content, multi-pane |

Keep interactive content away from fold and hinge areas on foldables; do not stretch text lines to the full width of a large window.

## Component name mapping
| Concept | Web (@material/web) | Flutter | Compose |
|---|---|---|---|
| Filled button | md-filled-button | FilledButton | Button |
| Tonal button | md-filled-tonal-button | FilledButton.tonal | FilledTonalButton |
| Outlined button | md-outlined-button | OutlinedButton | OutlinedButton |
| Switch | md-switch | Switch | Switch |
| Slider | md-slider | Slider | Slider |
| Text field | md-outlined-text-field | TextField / OutlinedTextField | OutlinedTextField |
| FAB | md-fab | FloatingActionButton | FloatingActionButton |
| Navigation bar | md-navigation-bar | NavigationBar | NavigationBar |
| List item | md-list-item | ListTile | ListItem |
