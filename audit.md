# Material 3 compliance audit

Run this when the user asks to audit, review or score an app against Material 3, or after a restyle as the final check.

## Procedure
1. Identify the target: source files, a running app or a URL. For a URL, inspect computed styles and CSS custom properties, resize for breakpoints, and take screenshots in light and dark theme.
2. Score each category from 0 to 10 using the checks below.
3. Write the report (template at the end). Give file and line references and the concrete fix for every item scoring 6 or less.

## Categories and checks
| Category | What to check |
|---|---|
| Color | Roles used instead of raw hex; correct pairing (`onX` on `X`); dark theme exists; error color only for errors; contrast 4.5:1 text and 3:1 for large text, icons and borders |
| Typography | Type scale roles (Display, Headline, Title, Body, Label); sizes in sp (or rem); Roboto unless intentionally replaced |
| Shape | Shape tokens instead of magic numbers; buttons full, cards 12dp, dialogs 28dp |
| Elevation | Tonal surface roles for depth; shadows only where intended (for example the thin card shadow the owner asked for) |
| Components | Material components or spec-matching markup; right variant for the emphasis (filled, tonal, outlined, text); one dominant button per screen |
| States | Hover, focus, pressed and disabled states with state layers; visible keyboard focus; ripple/touch feedback |
| Layout | Window size classes; 8dp spacing steps; max content width on large screens; fold-aware |
| Navigation | Bar, rail or drawer matching the size class; predictive back where applicable |
| Motion | Appropriate easing/duration; no decoration without purpose; respects reduced-motion |
| Accessibility | Touch targets at least 48x48dp with 8dp gaps; unique `contentDescription` / aria labels; no information by color alone; scales with system font size |
| Platform feel | Edge-to-edge insets handled; predictive back opted in; splash screen API; icons from one family; haptics only where meaningful; RTL-safe start/end; 200% font scale OK (`platform-topics.md`) |
| Settings | Max 10-15 rows per screen; title plus value on each row; switches over checkboxes; groups with dividers |

## Quick checks (adapt paths)
```bash
# Hard-coded colors in Android layouts and code
grep -rnE 'android:(textColor|background|tint)="#' app/src/main/res/layout
grep -rn 'Color(0x' --include='*.kt' app/src

# Hard-coded colors in web CSS (outside the token block)
grep -rnE '#[0-9a-fA-F]{3,8}' --include='*.css' --include='*.html' .

# Old Material Design 2 packages mixed with M3
grep -rn 'Theme.MaterialComponents' app/src/main/res
grep -rn '@material/mdc-' --include='*.js' --include='*.ts' .

# Small touch targets
grep -rnE 'layout_(width|height)="(2|3|4)[0-9]dp"' app/src/main/res/layout
```

## Scoring
9-10 fully compliant; 7-8 minor issues; 4-6 partial, significant gaps; 1-3 major violations; 0 absent. Pass is 7 or more, warn 4-6, fail 0-3. Overall score is the sum of the category scores scaled to 100.

## Report template
```
# Material 3 audit
Target: <path or URL>      Date: <date>      Overall: <n>/100

| Category | Score | Status |
|---|---|---|
| Color | | |
| ... | | |

## Critical (0-3)    -> file:line, fix
## Warnings (4-6)    -> recommendation
## Passing (7-10)    -> what is done well
## Fix order         -> 1. most impactful ...
```
