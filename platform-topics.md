# Android platform topics for a convincing "standard Android" feel

Look and feel is more than components. Check these when restyling an existing app. Facts below come from developer.android.com; when something may have changed, re-read the page linked in the skill's Sources.

## Edge-to-edge and system bars
- Draw behind the status and navigation bars and handle insets. Use `enableEdgeToEdge()` from `androidx.activity` in the Activity, and `Modifier.windowInsetsPadding(...)`, `Scaffold` insets or `ViewCompat.setOnApplyWindowInsetsListener` for content.
- Apps targeting Android 15 (API 35) and higher are edge-to-edge by default, so unhandled insets show as overlapped content.
- Pick light or dark system-bar icons to match the page background. Do not paint a solid bar over a scrolling screen unless the design needs it.
- WebView apps: set `viewport-fit=cover`, use `env(safe-area-inset-*)` in CSS and keep the native bar color equal to the page background.

## Splash screen
- Use the `androidx.core:core-splashscreen` library with `Theme.SplashScreen`, an app icon animation (optional) and `postSplashScreenTheme` pointing at the normal app theme. Android 12+ shows the system splash anyway, so a custom full-screen splash activity looks out of place.
- Keep the splash background equal to the first screen's background to avoid a flash.

## Predictive back
- Opt in with `android:enableOnBackInvokedCallback="true"` in the manifest. Compose: `BackHandler` / `PredictiveBackHandler`. Views: `OnBackPressedCallback`; do not override `onBackPressed()`.
- Material components (bottom sheets, side sheets, search, navigation drawer) have predictive-back support in recent versions; check the version before building a custom animation.

## Font scaling and text
- All text in `sp` (Compose `sp`, XML `sp`, CSS `rem`). Never fix a text container height; let rows grow.
- Test at 200% font size and the largest display size. Truncate with an ellipsis only secondary text; titles may wrap to 2 lines.
- Keep Roboto (or Roboto Flex) unless the brand font is a deliberate choice. If you use a brand font, set it through the theme's typography, not per view.

## Icons
- Use Material Symbols (outlined, weight 400, optical size 24) or `material-icons-extended`. Do not mix filled and outlined styles in one bar; filled marks the selected state in navigation bars.
- Icons are 24dp in a 40-48dp touch target. Decorative icons get `contentDescription = null`.

## Haptics and sound
- Use the platform constants rather than custom vibration patterns: `HapticFeedbackConstants.CONTEXT_CLICK`, `CONFIRM`, `REJECT` (newer API levels), Compose `LocalHapticFeedback`. Haptics on toggles and long-press only; never on every tap.
- Respect the system's touch-feedback settings; do not play click sounds that the OS already provides.

## Right-to-left and localization
- Use `start` / `end` instead of `left` / `right` (`paddingStart`, `Arrangement.Start`, CSS logical properties such as `margin-inline-start`).
- Mirror directional icons (back arrows) but not clocks, media controls or logos. Allow 30-40% longer strings.

## Notifications, widgets and other surfaces
- Notifications: a monochrome small icon, a clear title, and channels with user-visible names; the accent color follows the theme.
- App widgets: Glance with `GlanceTheme` uses the same color roles and supports dynamic color on Android 12+; keep corner radius close to the system's widget radius.
- Other surfaces (Wear OS, Auto, tablets, foldables) have their own Material guidance; use window size classes and do not scale the phone UI up.

## Dynamic color vs brand color
- Default for brand-led apps: a fixed light and dark scheme generated from the brand seed (Material Theme Builder). Offer dynamic color (Android 12+) as an opt-in setting, with the brand scheme as fallback.
- Error colors stay constant across schemes. Do not tint a brand mascot or artwork with dynamic color.
- Contrast: aim for 4.5:1 body text, 3:1 large text and controls. Check the three contrast levels (standard, medium, high) when the app supports them.

## Testing the result
- Screenshot tests (for example Paparazzi or Roborazzi) for light, dark and 200% font scale.
- TalkBack walk-through for focus order and labels; Accessibility Scanner for target size and contrast.
