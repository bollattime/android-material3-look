---
name: android-material3-look
description: Make an app (native Views/Compose or a WebView/HTML app) look and feel like standard Android Studio / Material 3 - settings screens, buttons, switches, touch feedback, card shadows, color roles, dark theme, accessibility. Includes platform paths (Compose, Views, Flutter, web), token tables, anti-patterns and an audit mode. Based on developer.android.com pages.
---

# Android Studio / Material 3 look and feel

Goal: the app should look and feel like "standard Android" while keeping the owner's own colors, artwork, mascot and flat/pastel style. Keep answers short and direct. Reply in the user's language.

## 0. Before you start
1. Identify the app type: **native (Views/Compose)** or **WebView + HTML**. A WebView app has no native widgets, so the same look is reproduced with CSS (see section 9).
2. Ask or confirm scope. Default scope: settings screen, buttons, touch effects, color roles, shadow. Do **not** change the bottom/floating navigation bar except for adding the thin card-style shadow. Do not change layout, artwork or the owner's brand colors unless asked.
3. Apply to the home screen and settings screen first, get approval, then roll out. Back up the file before large edits.
4. When a fact may have changed, re-read the linked developer.android.com page. Numbers below come from those pages unless marked "M3 spec".

## 0a. Decision tree (what to read for which request)
| Request | Do this |
|---|---|
| "Make my settings screen look like Android" | Section 6, `demo-settings.html`, `android-snippets.md` (Views) or `compose-snippets.md` |
| "Which component / what size?" | `components.md`, then `reference-tokens.md` |
| "Restyle the whole app" | Scope in section 0, then `migration.md`; start with home and settings screens |
| "It does not feel like Android" (even though colors are right) | `platform-topics.md`: insets, predictive back, font scale, icons, haptics |
| WebView or HTML app | Section 9 plus the CSS in `demo-*.html` |
| New screen design | `demo-app.html` as the reference layout, then pick components from `components.md` |
| Audit / score | Section 9c and `audit.md` |

## 0b. Choose the platform path
| Target | Preferred path |
|---|---|
| New or modern Android app | **Jetpack Compose** with `androidx.compose.material3` (`compose-snippets.md`). Compose is where new Material work lands. |
| Existing XML/Views app | Material Components for Android (1.5.0+ for Material 3; 1.14.0+ adds Expressive). The library is in maintenance mode, so keep changes small (`android-snippets.md`). |
| Flutter | `useMaterial3: true` and `ColorScheme.fromSeed(seedColor: ...)`; do not hand-roll colors. |
| WebView / HTML / web app | CSS custom properties from `demo-*.html` (section 9). `@material/web` is in maintenance mode and has no Expressive components; bundle locally if used. |
Look up exact values in `reference-tokens.md` (shape, elevation, type, state layers, motion, window size classes, component name mapping) instead of guessing.
Material 3 Expressive (larger shapes, springs, more emphasis) is optional: use it only when the owner asks, and only where the platform supports it.

## 1. Library and theme (Material Components getting-started, Material for Android)
- Views: `com.google.android.material:material`. Material3 themes need **1.5.0+**; Material3 Expressive needs **1.14.0+**. Never mix with `com.android.support:design`.
- Use a `Theme.Material3.*` parent (recommended `Theme.Material3.DayNight.NoActionBar`). Material3 themes auto-swap `Button`, `CheckBox`, `RadioButton`, `TextView`, `AutoCompleteTextView` for Material versions.
- Use `AppCompatActivity`. If the theme is `Theme.AppCompat` or `Theme.MaterialComponents`, missing attributes (`colorPrimaryContainer`, `colorOutline`, `colorSurface`, `textAppearanceDisplayLarge`, ...) cause `ThemeEnforcement` errors.
- Since 1.13.0-alpha12 R classes are non-transitive: write `com.google.android.material.R.attr.colorOnPrimary`.
- Current requirements on that page: compileSdk 36.1+, minSdk 23+, Gradle 8.13, AGP 8.13.0. Set the Gradle JDK to 17 or 21.
- Note: the Views-based MDC-Android library is in **maintenance mode** and Android recommends Jetpack Compose with Material 3 for new work. Mention this in one sentence; do not force a migration.

## 2. Styles and themes (Styles and Themes)
- A style applies to one View; a theme applies to an app, activity or view tree. Styles use semantic names (`colorPrimary`); real colors live in the theme, so night mode only swaps the theme.
- Always derive from a `parent`. Use dot notation (`MyStyle.Large`) only to extend your own styles; if both are given, `parent` wins.
- Never hard-code colors. Use `?attr/colorSurface`, `?attr/colorOnSurface`, `?android:attr/textColorPrimary`, `?attr/colorControlNormal`.
- One widget: `style=`. All buttons: `buttonStyle` in the theme. Precedence (high to low): text span, code-set attributes, direct attributes, `style`, default style, theme, `textAppearance`.
- `TextAppearance` works at character level only (no `lineHeight`, `lines`, `breakStrategy`).

## 3. Color roles (Themes design guide, Dynamic Color, M3 color system)
- A color scheme maps tones to roles. Five key colors (Primary, Secondary, Tertiary, Neutral, Neutral variant), each a **13-tone** palette. Use semantic tokens: `colorPrimary`, `colorOnPrimary`, `colorPrimaryContainer`, `colorOnPrimaryContainer`, `colorSecondaryContainer`, `colorSurface`, `colorOnSurface`, `colorOutline`, `colorError`.
- Light theme tone mapping (M3 spec, not on developer.android.com): primary = tone 40, onPrimary = tone 100, primaryContainer = tone 90, onPrimaryContainer = tone 10. Generate light/dark schemes from the owner's brand color with Material Theme Builder.
- Pick one primary theme source (dynamic **or** custom). Avoid many theme combinations.
- Dynamic Color (Android 12+): `DynamicColors.applyToActivitiesIfAvailable(this)` in `Application.onCreate()`, theme parent `ThemeOverlay.Material3.DynamicColors.DayNight`. Unsupported devices fall back to the theme's own colors. If brand colors must not change, do not enable dynamic color, or keep brand colors separate / harmonize them with `HarmonizedColors.applyToContextIfAvailable()`.
- Palette API (`androidx.palette:palette:1.0.0`) extracts colors from images; swatches can be `null`, cache for lists, do not run on the main thread.

## 4. Shape, icons, type
- Corner radius sets the app's character. Keep the owner's existing roundness. M3 defaults (spec): small 8dp, cards 12dp, large containers 16-28dp, buttons and switches fully rounded.
- Icons: one style only (Filled, Outlined, Sharp, Rounded, Two Tone). Android Studio: **res > New > Vector Asset > Clip art**. Default 24x24dp, vector max 200x200dp, draw icons black (`#FF000000`) and tint them. Decorative icons get no `contentDescription`.
- Font: Roboto by default. Use **sp** for text so system font scaling works.

## 5. Shadow and cards (Material for Android, CardView, Shadows and clipping)
- Every View has a Z: **Z = elevation + translationZ** (dp). Higher Z = larger, softer shadow and drawn on top. The parent draws the shadow and may clip it, so leave margin.
- The background drawable (outline) defines the shadow shape and the ripple area. `setClipToOutline` only supports rect, circle, rounded rect and is expensive; do not animate the clip shape.
- Cards: `MaterialCardView` (CardView page: `cardElevation`, `cardCornerRadius`, `cardBackgroundColor`; real elevation needs API 21+).
- Web/CSS equivalent (thin natural card shadow, approximate M3 elevation 1 and 2):
  - `--shadow-1: 0 1px 2px rgba(0,0,0,.30), 0 1px 3px 1px rgba(0,0,0,.15);` (cards, buttons)
  - `--shadow-2: 0 1px 2px rgba(0,0,0,.30), 0 2px 6px 2px rgba(0,0,0,.15);` (bottom bar, floating items)

## 6. Settings screens (Settings, Organize, Components and attributes, Customize, Use saved values, Android settings design guidelines)
**Native architecture**
- `androidx.preference:preference-ktx:1.2.0`. Hierarchy in `res/xml/preferences.xml` (`PreferenceScreen`), loaded in `PreferenceFragmentCompat.onCreatePreferences()`. Every Preference needs a **unique `key`**. `android.preference` is deprecated. Nested `<PreferenceScreen>` is no longer supported; use `app:fragment` plus `OnPreferenceStartFragmentCallback` for sub-screens.
- Components: `SwitchPreferenceCompat` (booleans; **preferred over CheckBox**), `ListPreference` (radio dialog, the "dropdown"), `MultiSelectListPreference`, `SeekBarPreference`, `EditTextPreference`, `Preference` (plain link). `entries` and `entryValues` must have equal length. `dependency` disables a child when its switch is off. With `initialExpandedChildrenCount`, give the `PreferenceCategory` a `key`. Use `app:useSimpleSummaryProvider="true"` or a `summaryProvider` for live summaries.
- Storage: `SharedPreferences` by default, `PreferenceDataStore` for cloud / per-user data. `OnPreferenceChangeListener` fires **before** the value is saved, `OnSharedPreferenceChangeListener` **after**; the latter is held weakly, so keep it in a field and register in `onResume`, unregister in `onPause`.

**Design rules (Android settings design guidelines)**
- Max **10-15** items per screen; frequently used first; move extras to a sub-screen. "Advanced" only when **3+** items are hidden; its summary is one line, truncated with an ellipsis.
- Short, meaningful titles, key word first, negatives rephrased neutrally. Avoid vague titles ("General settings"), generic verbs (set, change, manage, use) and jargon. Show the **current value/status under the title**.
- Prefer switches; checkboxes only for negative actions (restrict, block) or to reduce the number of switches. Radio buttons never next to sliders, menus or switches. Prefer dialogs/radios over dropdown menus.
- **Main setting**: a top switch that turns a whole feature on/off; when off, related settings are disabled. For a setting reachable from several places, use one separate screen with multiple entry points.
- Dividers separate **groups**, not single items; a group header needs a divider; a footer sits below a divider. Avoid links (if needed: accent color, no underline). No menus on long press. Avoid overflow menus; search and help live in the toolbar. Positive screen buttons use the theme color, negative ones gray.
- Row sizes (M3 list spec; developer pages give no dp): 56dp one line, 72dp two lines, 88dp three lines; 16dp horizontal padding; 24dp icons.
- **Main-switch box** (tonal toggle card): full width, ~28dp radius, min height 72dp, `primaryContainer` background with `onPrimaryContainer` text, M3 switch 52x32dp on the right, a check icon on the thumb when on. The whole box is the tap target.

## 7. Buttons, touch feedback, accessibility (Accessibility, Material for Android, animation overview)
- Button types: filled (primary action), tonal, outlined, text. One dominant filled button per screen. Visible height ~40dp, but the **touch target is at least 48x48dp** with 8dp+ between targets. For small visuals, pad up to 48dp (`minWidth`/`minHeight` or padding sum).
- Touch feedback (ripple) is built into standard views; custom views use `?attr/selectableItemBackground` (or `...Borderless`). On the web use an `:active` overlay of `onSurface`/`primary` at ~8-12% plus `-webkit-tap-highlight-color: transparent`.
- Contrast: text under 18sp (or bold under 14sp) needs **4.5:1**, other text **3:1**; M3 also expects 3:1 for icons and control outlines. Never rely on color alone. Give every interactive element a unique `contentDescription` describing the action ("Submit", not "Submit button"). Test with Accessibility Scanner.
- Animation: guide the eye, do not overdo it; prefer physics-based (spring) animations.

## 8. Dark theme (Dark theme, WebView dark theme)
- Use a `DayNight` theme, no hard-coded light colors or icons, `values-night` resources. In-app options: Light / Dark / **System default (recommended)**. API 31+: `UiModeManager.setApplicationNightMode`; older: `AppCompatDelegate.setDefaultNightMode`. Splash backgrounds use `?android:attr/colorBackground`.
- Force Dark is only a compatibility fallback; ship a real dark theme.
- WebView: write dark styles with `prefers-color-scheme` and `<meta name="color-scheme" content="dark light">`. On Android 13+ targets call `WebSettingsCompat.setAlgorithmicDarkeningAllowed(settings, true)`; if you ship your own dark CSS use `DARK_STRATEGY_WEB_THEME_DARKENING_ONLY`. Algorithmic darkening can wreck pastel artwork, so test images.

## 9. Applying it to a WebView / HTML app
1. Create one `:root` token block: color roles, `--shadow-1/2`, radii, 48px touch targets, row heights. Do not delete old classes; map new tokens onto existing ones so changes are reversible.
2. Rebuild the settings screen per section 6 (grouped rows, title plus value, main-setting tonal boxes, M3 switch).
3. Buttons and cards: sections 5 and 7. Touch feedback: ripple-like layer plus `:active`.
4. If Material Web components are wanted, **bundle them locally** (esbuild, pinned version, no CDN, keep a CSS fallback). `@material/web` is in maintenance mode, so plain CSS is a fine choice for critical pieces.
5. In the native wrapper use `Theme.Material3.DayNight.NoActionBar`; match status/navigation bar colors to the page background; configure WebView dark mode per section 8.
6. After each step, report a short change list and wait for approval before moving to the next screen.

## 9b. Anti-patterns (do not do these)
- Mixing Material Design 2 and 3 (`Theme.MaterialComponents.*` with Material 3 widgets, `@material/mdc-*` with `@material/web`).
- Hard-coded hex colors in components. Use color roles and keep the `X` / `onX` pairing (never `primary` text on `primaryContainer`).
- Using `outline` for dividers (use `outlineVariant`) or `outlineVariant` for text-field borders (use `outline`).
- Magic corner radii instead of shape tokens; unequal radii inside one component group.
- Touch targets under 48dp, or relying on color alone to show state.
- Ignoring large screens: stretching text to full width, or phone layouts on tablets/foldables (use window size classes).
- Adding shadows everywhere. Material 3 shows depth with tonal surface roles first. Shadows are allowed here only where the owner asks for them (the thin card shadow) or where a surface sits on a busy background; do not add them to buttons, app bars or the bottom bar.
- Several filled (primary) buttons competing on one screen.

## 9c. Audit mode
When asked to audit, review or score an app, follow `audit.md`: score each category 0-10, give file and line references, list fixes in priority order. Run the quick grep checks there before writing the report.

## 10. Finish checklist
- Contrast ratios actually computed (4.5:1 text, 3:1 controls)?
- Touch targets >= 48dp, gaps >= 8dp?
- Settings: <= 15 items per screen, every row has title plus status?
- Bottom bar layout, artwork and brand colors untouched (only the shadow added)?
- No item from the anti-pattern list (9b) left in the changed files?
- Edge-to-edge insets, predictive back and 200% font size checked (`platform-topics.md`)?
- Light and dark screenshots checked?
- Report: what changed, in which files, how to roll back.

## Reference examples (in this repo, next to SKILL.md)
Use these as the source of truth for look, sizes and states instead of inventing values:
- `demo-buttons.html` - filled, tonal, elevated, outlined and text buttons (with and without icon, disabled, destructive), icon buttons, FABs, segmented button, chips, three card types. Includes state layers (hover 8%, focus/pressed 10%), ripple, light and dark theme.
- `demo-settings.html` - a full settings screen: main-switch tonal box, grouped rows with title plus value, M3 switches (52x32dp, check icon on the thumb), slider, theme color dots, dividers, footer. Rows are 72dp two-line with 24dp icons.
- `android-snippets.md` - the same design for Android Views: `colors.xml` (light and night), `themes.xml` with all Material 3 color roles, button/FAB/slider/MaterialSwitch layouts, the main-switch `MaterialCardView`, and a Preference-library settings screen with its Kotlin fragment.
- `components.md` - catalog of about 35 components: when to use each, Compose / Views / CSS names, key dimensions, and a "which component for which job" list.
- `platform-topics.md` - what makes an app feel native beyond components: edge-to-edge, splash screen, predictive back, font scaling, icons, haptics, RTL, notifications and widgets, dynamic vs brand color, testing.
- `migration.md` - step-by-step moves from Material Components / MD2 to Material 3, adding Compose to a Views app, WebView alignment, Flutter, and when to use Expressive.
- `demo-app.html` - two complete example app screens (a task-tracker home screen and an add-task bottom sheet): top greeting, search bar, filter chips, progress card, stat cards with thin shadow, 72dp list rows with checkboxes, extended FAB, navigation bar with pill indicator, outlined text fields, bottom sheet with scrim. Light and dark.
- `demo-tokens.html` - a visual token sheet: all color roles for light and dark, elevation levels 0-5 (tonal overlay plus shadow), shape scale, type scale, state layers, and window size classes.
- `compose-snippets.md` - Jetpack Compose version of the same design: `AppTheme` with the full light/dark `ColorScheme`, button gallery, FABs, chips, settings screen with a main-switch card, and window size classes.
- `reference-tokens.md` - lookup tables for shape, elevation, type, state layers, color pairing, motion and window size classes, plus a component name mapping (web, Flutter, Compose).
- `audit.md` - the Material 3 audit procedure, scoring rubric, quick grep checks and report template.
- `preview-*.png` - screenshots of the demos in light and dark theme.
When the app is a WebView/HTML app, copy the CSS custom properties and the `.btn`, `.sw`, `.msw`, `.row`, `.slider` rules from the demo HTML and map them onto the app's existing classes.

## Sources
developer.android.com: develop/ui/views/components/settings (+ organize-your-settings, customize-your-settings, components-and-attributes, use-saved-values), design/material, design/ui/mobile/guides/styles/themes, develop/ui/views/theming/themes, dynamic-colors, darktheme, guide/webapps/dark-theme, guide/topics/ui/layout/cardview, training/material/shadows-clipping, training/material/palette-colors, guide/topics/ui/accessibility/apps, studio/write/vector-asset-studio, training/animation/overview. Also source.android.com/docs/core/settings/settings-guidelines and the material-components-android getting-started doc. M3 component dimensions come from the m3.material.io specification. Compose guidance follows developer.android.com/develop/ui/compose/designsystems/material3 and the Material 3 token tables in `reference-tokens.md`.

Ideas for the component catalog, anti-pattern list and audit rubric were informed by other open-source Material 3 skills (hamen/material-3-skill, ehmo/platform-design-skills, wshobson/agents); all text here is written independently from the official sources above.
