# Migrating an existing app to Material 3

## Views / XML app
1. Update Material Components to a current release (1.5.0 or higher for Material 3) and the `Compile SDK` to the current stable.
2. Theme: `Theme.Material3.DayNight.NoActionBar` (or `Theme.Material3.DynamicColors.DayNight`). Remove `Theme.MaterialComponents.*` and `Widget.MaterialComponents.*` styles; they look different and mixing them is the most common reason an app feels "almost right".
3. Define the brand color roles in `colors.xml` (light) and `values-night/colors.xml`, then map them in `themes.xml` (`colorPrimary`, `colorOnPrimary`, `colorPrimaryContainer`, `colorSecondaryContainer`, `colorSurface`, `colorSurfaceContainer*`, `colorOutline`, `colorOutlineVariant`, `colorError`). See `android-snippets.md`.
4. Replace hard-coded colors in layouts with `?attr/colorPrimary`-style attributes. Replace custom switches, buttons and bottom bars with the Material widgets one screen at a time.
5. Settings: use the AndroidX Preference library (`androidx.preference`) and style it through the theme; see section 6 of `SKILL.md`.
6. Verify light, dark, 200% font size and a tablet or foldable window.

## Adding Compose to a Views app
- Add Compose dependencies and use `ComposeView` inside XML for new screens; set `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` in fragments.
- Wrap Compose content in `AppTheme { ... }` (see `compose-snippets.md`) so both worlds use the same colors. Keep one source of truth for the palette where possible.
- Migrate screen by screen, starting with settings or a simple list; do not rewrite navigation first.

## WebView / HTML app
- Introduce one `:root` token block with the Material 3 color roles, shape, elevation and spacing; map existing classes onto it instead of deleting them (`demo-tokens.html`, section 9 of `SKILL.md`).
- Align the native wrapper: theme `Theme.Material3.DayNight.NoActionBar`, status and navigation bar color equal to the page background, edge-to-edge insets via `env(safe-area-inset-*)`.

## Flutter
- Set `useMaterial3: true` and build the scheme with `ColorScheme.fromSeed`, or paste Material Theme Builder output; do not set per-widget colors for roles that the scheme already provides.

## Material 3 Expressive
- Optional visual update (larger corner steps, more shape variety, spring motion, new button sizes). Adopt only when the owner asks. Compose gets it first; the Views library added Expressive support in 1.14.0; Material Web has no Expressive components.
- Do not mix Expressive and baseline shapes inside one component group.
