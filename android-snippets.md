# Android (Views) snippets

Copy-paste starting points that match the web demos (`demo-buttons.html`, `demo-settings.html`). Requires `com.google.android.material:material` 1.11.0 or newer (the `colorSurfaceContainer*` attributes need it; Material3 styles need 1.5.0+).

## res/values/colors.xml (light)

Generated from one seed color with the Material 3 baseline tone mapping (primary 40, container 90, surface containers 100/96/94/92/90). Replace with the output of Material Theme Builder for your own brand color.

```xml
<resources>
    <color name="md_theme_primary">#4F54B5</color>
    <color name="md_theme_onPrimary">#FFFFFF</color>
    <color name="md_theme_primaryContainer">#E1E0FF</color>
    <color name="md_theme_onPrimaryContainer">#03006D</color>
    <color name="md_theme_secondary">#5C5D72</color>
    <color name="md_theme_onSecondary">#FFFFFF</color>
    <color name="md_theme_secondaryContainer">#E1E0F9</color>
    <color name="md_theme_onSecondaryContainer">#191A2C</color>
    <color name="md_theme_tertiary">#78536A</color>
    <color name="md_theme_onTertiary">#FFFFFF</color>
    <color name="md_theme_tertiaryContainer">#FFD8ED</color>
    <color name="md_theme_onTertiaryContainer">#2E1125</color>
    <color name="md_theme_error">#BA1A1A</color>
    <color name="md_theme_onError">#FFFFFF</color>
    <color name="md_theme_errorContainer">#FFDAD6</color>
    <color name="md_theme_onErrorContainer">#410002</color>
    <color name="md_theme_surface">#FCF8FD</color>
    <color name="md_theme_onSurface">#1B1B1F</color>
    <color name="md_theme_surfaceVariant">#E4E1EC</color>
    <color name="md_theme_onSurfaceVariant">#46464F</color>
    <color name="md_theme_outline">#777680</color>
    <color name="md_theme_outlineVariant">#C7C5D0</color>
    <color name="md_theme_surfaceContainerLowest">#FFFFFF</color>
    <color name="md_theme_surfaceContainerLow">#F6F2F7</color>
    <color name="md_theme_surfaceContainer">#F0EDF1</color>
    <color name="md_theme_surfaceContainerHigh">#EAE7EC</color>
    <color name="md_theme_surfaceContainerHighest">#E5E1E6</color>
    <color name="md_theme_inverseSurface">#313034</color>
    <color name="md_theme_inverseOnSurface">#F3EFF4</color>
    <color name="md_theme_inversePrimary">#BFC1FF</color>
</resources>
```

## res/values-night/colors.xml (dark)

```xml
<resources>
    <color name="md_theme_primary">#BFC1FF</color>
    <color name="md_theme_onPrimary">#1D2085</color>
    <color name="md_theme_primaryContainer">#363A9B</color>
    <color name="md_theme_onPrimaryContainer">#E1E0FF</color>
    <color name="md_theme_secondary">#C5C4DD</color>
    <color name="md_theme_onSecondary">#2E2F42</color>
    <color name="md_theme_secondaryContainer">#454559</color>
    <color name="md_theme_onSecondaryContainer">#E1E0F9</color>
    <color name="md_theme_tertiary">#E8B9D4</color>
    <color name="md_theme_onTertiary">#46263B</color>
    <color name="md_theme_tertiaryContainer">#5F3C52</color>
    <color name="md_theme_onTertiaryContainer">#FFD8ED</color>
    <color name="md_theme_error">#FFB4AB</color>
    <color name="md_theme_onError">#690005</color>
    <color name="md_theme_errorContainer">#93000A</color>
    <color name="md_theme_onErrorContainer">#FFDAD6</color>
    <color name="md_theme_surface">#131316</color>
    <color name="md_theme_onSurface">#E5E1E6</color>
    <color name="md_theme_surfaceVariant">#46464F</color>
    <color name="md_theme_onSurfaceVariant">#C7C5D0</color>
    <color name="md_theme_outline">#918F9A</color>
    <color name="md_theme_outlineVariant">#46464F</color>
    <color name="md_theme_surfaceContainerLowest">#0E0E11</color>
    <color name="md_theme_surfaceContainerLow">#1B1B1F</color>
    <color name="md_theme_surfaceContainer">#201F23</color>
    <color name="md_theme_surfaceContainerHigh">#2A292D</color>
    <color name="md_theme_surfaceContainerHighest">#353438</color>
    <color name="md_theme_inverseSurface">#E5E1E6</color>
    <color name="md_theme_inverseOnSurface">#313034</color>
    <color name="md_theme_inversePrimary">#4F54B5</color>
</resources>
```

## res/values/themes.xml

```xml
<resources>
    <style name="Theme.App" parent="Theme.Material3.DayNight.NoActionBar">
        <item name="colorPrimary">@color/md_theme_primary</item>
        <item name="colorOnPrimary">@color/md_theme_onPrimary</item>
        <item name="colorPrimaryContainer">@color/md_theme_primaryContainer</item>
        <item name="colorOnPrimaryContainer">@color/md_theme_onPrimaryContainer</item>
        <item name="colorSecondary">@color/md_theme_secondary</item>
        <item name="colorOnSecondary">@color/md_theme_onSecondary</item>
        <item name="colorSecondaryContainer">@color/md_theme_secondaryContainer</item>
        <item name="colorOnSecondaryContainer">@color/md_theme_onSecondaryContainer</item>
        <item name="colorTertiary">@color/md_theme_tertiary</item>
        <item name="colorOnTertiary">@color/md_theme_onTertiary</item>
        <item name="colorTertiaryContainer">@color/md_theme_tertiaryContainer</item>
        <item name="colorOnTertiaryContainer">@color/md_theme_onTertiaryContainer</item>
        <item name="colorError">@color/md_theme_error</item>
        <item name="colorOnError">@color/md_theme_onError</item>
        <item name="colorErrorContainer">@color/md_theme_errorContainer</item>
        <item name="colorOnErrorContainer">@color/md_theme_onErrorContainer</item>
        <item name="android:colorBackground">@color/md_theme_surface</item>
        <item name="colorSurface">@color/md_theme_surface</item>
        <item name="colorOnSurface">@color/md_theme_onSurface</item>
        <item name="colorSurfaceVariant">@color/md_theme_surfaceVariant</item>
        <item name="colorOnSurfaceVariant">@color/md_theme_onSurfaceVariant</item>
        <item name="colorOutline">@color/md_theme_outline</item>
        <item name="colorOutlineVariant">@color/md_theme_outlineVariant</item>
        <item name="colorSurfaceContainerLowest">@color/md_theme_surfaceContainerLowest</item>
        <item name="colorSurfaceContainerLow">@color/md_theme_surfaceContainerLow</item>
        <item name="colorSurfaceContainer">@color/md_theme_surfaceContainer</item>
        <item name="colorSurfaceContainerHigh">@color/md_theme_surfaceContainerHigh</item>
        <item name="colorSurfaceContainerHighest">@color/md_theme_surfaceContainerHighest</item>
        <item name="colorSurfaceInverse">@color/md_theme_inverseSurface</item>
        <item name="colorOnSurfaceInverse">@color/md_theme_inverseOnSurface</item>
        <item name="colorPrimaryInverse">@color/md_theme_inversePrimary</item>
    </style>
</resources>
```

Apply it in the manifest: `<application android:theme="@style/Theme.App" ...>`.

## Buttons (layout XML)

Material3 themes already map plain `Button` to the filled style. The other types use explicit styles.

```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="16dp">

    <!-- Filled -->
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Filled" />

    <!-- Tonal -->
    <Button
        style="@style/Widget.Material3.Button.TonalButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="12dp"
        android:text="Tonal" />

    <!-- Outlined -->
    <Button
        style="@style/Widget.Material3.Button.OutlinedButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="12dp"
        android:text="Outlined" />

    <!-- Text -->
    <Button
        style="@style/Widget.Material3.Button.TextButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="12dp"
        android:text="Text" />
</LinearLayout>

<!-- Elevated with icon -->
<Button
    style="@style/Widget.Material3.Button.ElevatedButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Share"
    app:icon="@drawable/ic_share"
    app:iconGravity="textStart" />

<!-- Filled icon button (48dp touch target is built in) -->
<Button
    style="@style/Widget.Material3.Button.IconButton.Filled"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:contentDescription="Add"
    app:icon="@drawable/ic_add" />

<!-- FAB and extended FAB (use the theme defaults) -->
<com.google.android.material.floatingactionbutton.FloatingActionButton
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:contentDescription="Edit"
    app:srcCompat="@drawable/ic_edit" />

<com.google.android.material.floatingactionbutton.ExtendedFloatingActionButton
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Compose"
    app:icon="@drawable/ic_edit" />
```

Touch target: Material buttons keep a 48dp minimum touch area even though the visible height is 40dp. For custom views set `android:minWidth` / `android:minHeight` to `48dp` or pad up to it.

## Main-switch card (tonal toggle box)

```xml
<com.google.android.material.card.MaterialCardView
    android:id="@+id/mainSwitchCard"
    style="@style/Widget.Material3.CardView.Filled"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="16dp"
    android:minHeight="72dp"
    android:clickable="true"
    android:focusable="true"
    app:cardBackgroundColor="?attr/colorPrimaryContainer"
    app:cardCornerRadius="28dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center_vertical"
        android:minHeight="72dp"
        android:orientation="horizontal"
        android:paddingHorizontal="24dp"
        android:paddingVertical="12dp">

        <LinearLayout
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:orientation="vertical">

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Reminders"
                android:textAppearance="?attr/textAppearanceTitleMedium"
                android:textColor="?attr/colorOnPrimaryContainer" />

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="On - every day at 20:00"
                android:textAppearance="?attr/textAppearanceBodyMedium"
                android:textColor="?attr/colorOnPrimaryContainer" />
        </LinearLayout>

        <com.google.android.material.materialswitch.MaterialSwitch
            android:id="@+id/mainSwitch"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:checked="true"
            app:thumbIcon="@drawable/ic_check" />
    </LinearLayout>
</com.google.android.material.card.MaterialCardView>
```

`paddingHorizontal` / `paddingVertical` need API 26+. With minSdk 24 use `paddingStart`, `paddingEnd`, `paddingTop` and `paddingBottom`.

Make the whole card toggle the switch (Kotlin):

```kotlin
val card = findViewById<MaterialCardView>(R.id.mainSwitchCard)
val sw = findViewById<MaterialSwitch>(R.id.mainSwitch)
card.setOnClickListener {
    sw.toggle()
    it.performHapticFeedback(HapticFeedbackConstants.CONTEXT_CLICK)
}
```

## Slider

```xml
<com.google.android.material.slider.Slider
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:contentDescription="Brightness"
    android:value="62"
    android:valueFrom="0"
    android:valueTo="100" />
```

## Settings with the Preference library

Dependency: `implementation("androidx.preference:preference-ktx:1.2.0")`.

`res/xml/preferences.xml`:

```xml
<PreferenceScreen xmlns:app="http://schemas.android.com/apk/res-auto">

    <PreferenceCategory
        app:key="notifications_category"
        app:title="Notifications and feedback">

        <SwitchPreferenceCompat
            app:key="daily_reminder"
            app:title="Daily reminder"
            app:summary="Every day at 20:00"
            app:icon="@drawable/ic_bell"
            app:defaultValue="true" />

        <SwitchPreferenceCompat
            app:key="haptics"
            app:title="Haptic feedback"
            app:summary="On taps and answers"
            app:icon="@drawable/ic_vibrate"
            app:defaultValue="true" />
    </PreferenceCategory>

    <PreferenceCategory
        app:key="appearance_category"
        app:title="Appearance">

        <ListPreference
            app:key="language"
            app:title="Language"
            app:entries="@array/language_entries"
            app:entryValues="@array/language_values"
            app:defaultValue="en"
            app:icon="@drawable/ic_globe"
            app:useSimpleSummaryProvider="true" />

        <SeekBarPreference
            app:key="brightness"
            app:title="Brightness"
            app:icon="@drawable/ic_sun"
            app:defaultValue="62"
            app:min="0"
            android:max="100" />
    </PreferenceCategory>
</PreferenceScreen>
```

`SettingsFragment.kt`:

```kotlin
class SettingsFragment : PreferenceFragmentCompat() {
    override fun onCreatePreferences(savedInstanceState: Bundle?, rootKey: String?) {
        setPreferencesFromResource(R.xml.preferences, rootKey)

        findPreference<SwitchPreferenceCompat>("haptics")
            ?.setOnPreferenceChangeListener { _, newValue ->
                Log.d("Settings", "Haptics enabled: $newValue")
                true // true = save the new value
            }
    }
}
```

Notes: every Preference has a unique `key`; use `SwitchPreferenceCompat` instead of `CheckBoxPreference`; keep a screen to 10-15 rows; show the current value in the summary.
