# android-material3-look

A Claude skill that makes an app (native Views/Compose or a WebView/HTML app) look and feel like standard Android Studio / Material 3: settings screens, buttons, switches, touch feedback, card shadows, color roles, dark theme and accessibility. It is built from the official developer.android.com and source.android.com pages, which are listed as sources inside the skill.

## Examples

Open the HTML files in a browser (hover, press Tab, click; the sun/"Toggle dark" button switches theme).

| Buttons (light) | Settings (light) | Settings (dark) |
|---|---|---|
| ![Buttons](preview-buttons-light.png) | ![Settings light](preview-settings-light.png) | ![Settings dark](preview-settings-dark.png) |

- [`demo-buttons.html`](demo-buttons.html) - filled, tonal, elevated, outlined, text buttons, icon buttons, FABs, segmented button, chips and cards, with Material 3 state layers and ripple. Dark version: [`preview-buttons-dark.png`](preview-buttons-dark.png).
- [`demo-settings.html`](demo-settings.html) - complete settings screen with a main-switch tonal box, M3 switches, slider and grouped rows.
- [`android-snippets.md`](android-snippets.md) - the same design as Android XML and Kotlin: light and night `colors.xml`, `themes.xml`, buttons, `MaterialSwitch`, main-switch card, Slider and a Preference-library settings screen.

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

Claude.ai / Claude app: download this repo as a ZIP (Code > Download ZIP) and upload it under Settings > Capabilities > Skills, if your plan allows custom skills.

Then ask, for example: "Use the android-material3-look skill to restyle my settings screen."

## License

MIT
