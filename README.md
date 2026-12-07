# android-material3-look

![Android Material 3 look - a Claude skill](social-preview.png)

**Install in one line (Claude Code):**

```bash
git clone https://github.com/bollattime/android-material3-look.git ~/.claude/skills/android-material3-look
```

Prepared by a graphic designer from hands-on experience restyling a real app and from studying the official Android documentation, and shared openly so that everyone can benefit. Free to use, copy and improve (MIT).

A Claude skill that makes an app (native Views/Compose or a WebView/HTML app) look and feel like standard Android Studio / Material 3: settings screens, buttons, switches, touch feedback, card shadows, color roles, dark theme and accessibility. It covers Compose, Views, Flutter and web paths, lists anti-patterns, and has an audit mode. It is built from the official developer.android.com and source.android.com pages, which are listed as sources inside the skill.

## Examples

Open the HTML files in a browser (hover, press Tab, click; the sun/"Toggle dark" button switches theme).

| Buttons (light) | Settings (light) | Settings (dark) |
|---|---|---|
| ![Buttons](preview-buttons-light.png) | ![Settings light](preview-settings-light.png) | ![Settings dark](preview-settings-dark.png) |

| Token sheet (light) | Token sheet (dark) |
|---|---|
| ![Tokens light](preview-tokens-light.png) | ![Tokens dark](preview-tokens-dark.png) |

![Example app screens: home screen and add-task bottom sheet](example-app-screens.png)

| Example app screens (light) | Example app screens (dark) |
|---|---|
| ![App light](preview-app-light.png) | ![App dark](preview-app-dark.png) |

- [`demo-buttons.html`](demo-buttons.html) - filled, tonal, elevated, outlined, text buttons, icon buttons, FABs, segmented button, chips and cards, with Material 3 state layers and ripple. Dark version: [`preview-buttons-dark.png`](preview-buttons-dark.png).
- [`demo-settings.html`](demo-settings.html) - complete settings screen with a main-switch tonal box, M3 switches, slider and grouped rows.
- [`android-snippets.md`](android-snippets.md) - the same design as Android XML and Kotlin: light and night `colors.xml`, `themes.xml`, buttons, `MaterialSwitch`, main-switch card, Slider and a Preference-library settings screen.

- [`demo-app.html`](demo-app.html) - two example app screens built with the skill: a home screen (search, chips, progress card, stat cards, list rows, extended FAB, navigation bar) and an add-task bottom sheet.
- [`components.md`](components.md) - catalog of about 35 components with Compose, Views and CSS names and key dimensions.
- [`platform-topics.md`](platform-topics.md) - edge-to-edge, predictive back, splash, font scale, icons, haptics, RTL, widgets.
- [`migration.md`](migration.md) - migrating Views, Compose, WebView or Flutter apps to Material 3.
- [`demo-tokens.html`](demo-tokens.html) - visual token sheet: color roles, elevation levels, shape scale, type scale, state layers and window size classes, light and dark.
- [`compose-snippets.md`](compose-snippets.md) - Jetpack Compose theme, buttons and settings screen (not compiled here; check against your Compose BOM).
- [`reference-tokens.md`](reference-tokens.md) - Material 3 token lookup tables and a web/Flutter/Compose component name mapping.
- [`audit.md`](audit.md) - audit mode: scoring rubric, grep checks and report template.

The color palette comes from one seed color using the Material 3 baseline tone mapping (primary 40, containers 90, surface containers 100/96/94/92/90; dark: 80/30/6 and so on). Replace it with the output of Material Theme Builder for your own brand color. Icons are simplified Material-style glyphs.

## Install

Claude Code (personal skill, all projects):

```bash
git clone https://github.com/bollattime/android-material3-look.git ~/.claude/skills/android-material3-look
```

Claude Code (one project only):

```bash
git clone https://github.com/bollattime/android-material3-look.git .claude/skills/android-material3-look
```

Other agents (Codex, Cursor and others that read `SKILL.md` repos), using the open `skills` CLI:

```bash
npx skills add bollattime/android-material3-look
```

The skills CLI documents that it looks for a `SKILL.md` in the repository root, so this layout should work; it was not run in the build environment.

Claude.ai / Claude app: download this repo as a ZIP (Code > Download ZIP) and upload it under Settings > Capabilities > Skills, if your plan allows custom skills.

Then ask, for example: "Use the android-material3-look skill to restyle my settings screen."

## How it differs from other Material 3 skills

Other open-source skills are mostly Compose-first catalogs for building new apps. This one targets **making an existing app feel like standard Android**: a WebView/HTML path, XML Views and Preference-library settings screens, platform-feel checks (insets, predictive back, font scale), a migration guide, and runnable example screens in light and dark. It is Compose-ready too (`compose-snippets.md`), and it points to those projects for broad Compose coverage.

Related projects: [hamen/material-3-skill](https://github.com/hamen/material-3-skill), [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills), [wshobson/agents](https://github.com/wshobson/agents).

## Verification status

HTML demos were rendered and checked in light and dark theme. Kotlin (Compose) and XML snippets were written against the documented APIs but **not compiled** (no Android build environment was available); treat them as starting points and check them against your library versions.

## Credits

Created by [bollattime](https://github.com/bollattime) together with Claude (Anthropic), which is credited as co-author on commits.

## License

MIT
