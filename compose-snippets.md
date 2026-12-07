# Jetpack Compose snippets (Material 3)

Compose with `androidx.compose.material3` is the recommended path for new Android work; the Views-based Material Components library is in maintenance mode. These snippets mirror the web demos (`demo-buttons.html`, `demo-settings.html`) and use the same palette. They were written against recent Material 3 releases and were **not compiled here**, so check the signatures against your BOM version.

```kotlin
// build.gradle.kts
dependencies {
    val composeBom = platform("androidx.compose:compose-bom:<latest>")
    implementation(composeBom)
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-core")
}
```

## Theme.kt

Replace the palette with the output of Material Theme Builder for your own brand color. Dynamic color (Android 12+) is optional; leave `dynamicColor = false` to keep brand colors fixed.

```kotlin
import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext

private val LightColors = lightColorScheme(
    primary = Color(0xFF4F54B5),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFFE1E0FF),
    onPrimaryContainer = Color(0xFF03006D),
    secondary = Color(0xFF5C5D72),
    onSecondary = Color(0xFFFFFFFF),
    secondaryContainer = Color(0xFFE1E0F9),
    onSecondaryContainer = Color(0xFF191A2C),
    tertiary = Color(0xFF78536A),
    onTertiary = Color(0xFFFFFFFF),
    tertiaryContainer = Color(0xFFFFD8ED),
    onTertiaryContainer = Color(0xFF2E1125),
    error = Color(0xFFBA1A1A),
    onError = Color(0xFFFFFFFF),
    errorContainer = Color(0xFFFFDAD6),
    onErrorContainer = Color(0xFF410002),
    background = Color(0xFFFCF8FD),
    onBackground = Color(0xFF1B1B1F),
    surface = Color(0xFFFCF8FD),
    onSurface = Color(0xFF1B1B1F),
    surfaceVariant = Color(0xFFE4E1EC),
    onSurfaceVariant = Color(0xFF46464F),
    outline = Color(0xFF777680),
    outlineVariant = Color(0xFFC7C5D0),
    inverseSurface = Color(0xFF313034),
    inverseOnSurface = Color(0xFFF3EFF4),
    inversePrimary = Color(0xFFBFC1FF),
    surfaceContainerLowest = Color(0xFFFFFFFF),
    surfaceContainerLow = Color(0xFFF6F2F7),
    surfaceContainer = Color(0xFFF0EDF1),
    surfaceContainerHigh = Color(0xFFEAE7EC),
    surfaceContainerHighest = Color(0xFFE5E1E6),
)

private val DarkColors = darkColorScheme(
    primary = Color(0xFFBFC1FF),
    onPrimary = Color(0xFF1D2085),
    primaryContainer = Color(0xFF363A9B),
    onPrimaryContainer = Color(0xFFE1E0FF),
    secondary = Color(0xFFC5C4DD),
    onSecondary = Color(0xFF2E2F42),
    secondaryContainer = Color(0xFF454559),
    onSecondaryContainer = Color(0xFFE1E0F9),
    tertiary = Color(0xFFE8B9D4),
    onTertiary = Color(0xFF46263B),
    tertiaryContainer = Color(0xFF5F3C52),
    onTertiaryContainer = Color(0xFFFFD8ED),
    error = Color(0xFFFFB4AB),
    onError = Color(0xFF690005),
    errorContainer = Color(0xFF93000A),
    onErrorContainer = Color(0xFFFFDAD6),
    background = Color(0xFF131316),
    onBackground = Color(0xFFE5E1E6),
    surface = Color(0xFF131316),
    onSurface = Color(0xFFE5E1E6),
    surfaceVariant = Color(0xFF46464F),
    onSurfaceVariant = Color(0xFFC7C5D0),
    outline = Color(0xFF918F9A),
    outlineVariant = Color(0xFF46464F),
    inverseSurface = Color(0xFFE5E1E6),
    inverseOnSurface = Color(0xFF313034),
    inversePrimary = Color(0xFF4F54B5),
    surfaceContainerLowest = Color(0xFF0E0E11),
    surfaceContainerLow = Color(0xFF1B1B1F),
    surfaceContainer = Color(0xFF201F23),
    surfaceContainerHigh = Color(0xFF2A292D),
    surfaceContainerHighest = Color(0xFF353438),
)

@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = false,
    content: @Composable () -> Unit,
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColors
        else -> LightColors
    }
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography(), // default M3 type scale, Roboto
        shapes = Shapes(),         // default M3 shape scale
        content = content,
    )
}
```

## Buttons

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Check
import androidx.compose.material.icons.filled.Edit
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun ButtonShowcase() {
    Column(Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
            Button(onClick = {}) { Text("Filled") }
            FilledTonalButton(onClick = {}) { Text("Tonal") }
            ElevatedButton(onClick = {}) { Text("Elevated") }
            OutlinedButton(onClick = {}) { Text("Outlined") }
            TextButton(onClick = {}) { Text("Text") }
        }

        // Leading icon: 18dp icon, 8dp gap (SpacerSize/IconSize come from ButtonDefaults)
        Button(onClick = {}) {
            Icon(Icons.Filled.Add, contentDescription = null, modifier = Modifier.size(ButtonDefaults.IconSize))
            Spacer(Modifier.size(ButtonDefaults.IconSpacing))
            Text("Add")
        }

        Button(onClick = {}, enabled = false) { Text("Disabled") }

        // Destructive action uses the error role
        Button(
            onClick = {},
            colors = ButtonDefaults.buttonColors(
                containerColor = MaterialTheme.colorScheme.error,
                contentColor = MaterialTheme.colorScheme.onError,
            ),
        ) { Text("Delete data") }

        Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
            IconButton(onClick = {}) { Icon(Icons.Filled.Edit, contentDescription = "Edit") }
            FilledIconButton(onClick = {}) { Icon(Icons.Filled.Add, contentDescription = "Add") }
            FilledTonalIconButton(onClick = {}) { Icon(Icons.Filled.Edit, contentDescription = "Edit") }
            OutlinedIconButton(onClick = {}) { Icon(Icons.Filled.Check, contentDescription = "Done") }
        }

        Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
            FloatingActionButton(onClick = {}) { Icon(Icons.Filled.Edit, contentDescription = "Edit") }
            ExtendedFloatingActionButton(
                onClick = {},
                icon = { Icon(Icons.Filled.Edit, contentDescription = null) },
                text = { Text("Compose") },
            )
        }

        var selected by remember { mutableStateOf(true) }
        FilterChip(
            selected = selected,
            onClick = { selected = !selected },
            label = { Text("Filter") },
            leadingIcon = if (selected) {
                { Icon(Icons.Filled.Check, contentDescription = null, modifier = Modifier.size(FilterChipDefaults.IconSize)) }
            } else null,
        )
    }
}
```

Compose buttons keep a 48dp minimum touch target by default. Custom clickable surfaces need `Modifier.minimumInteractiveComponentSize()` or `sizeIn(minWidth = 48.dp, minHeight = 48.dp)`.

## Settings screen with a main-switch box

```kotlin
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.selection.toggleable
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material.icons.filled.Check
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.semantics.Role
import androidx.compose.ui.unit.dp

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SettingsScreen(onBack: () -> Unit) {
    var reminders by remember { mutableStateOf(true) }
    var haptics by remember { mutableStateOf(true) }
    var details by remember { mutableStateOf(false) }
    var brightness by remember { mutableFloatStateOf(0.62f) }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Settings") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back")
                    }
                },
            )
        },
    ) { padding ->
        Column(Modifier.padding(padding).verticalScroll(rememberScrollState())) {
            // Main-switch box: the whole card is the toggle target
            Card(
                colors = CardDefaults.cardColors(
                    containerColor = if (reminders) MaterialTheme.colorScheme.primaryContainer
                                     else MaterialTheme.colorScheme.surfaceContainerHighest,
                    contentColor = if (reminders) MaterialTheme.colorScheme.onPrimaryContainer
                                   else MaterialTheme.colorScheme.onSurface,
                ),
                shape = RoundedCornerShape(28.dp),
                modifier = Modifier
                    .padding(horizontal = 16.dp, vertical = 8.dp)
                    .fillMaxWidth()
                    .toggleable(value = reminders, role = Role.Switch, onValueChange = { reminders = it }),
            ) {
                Row(
                    Modifier.heightIn(min = 72.dp).padding(horizontal = 24.dp, vertical = 12.dp),
                    verticalAlignment = Alignment.CenterVertically,
                ) {
                    Column(Modifier.weight(1f)) {
                        Text("Reminders", style = MaterialTheme.typography.titleMedium)
                        Text(if (reminders) "On - every day at 20:00" else "Off", style = MaterialTheme.typography.bodyMedium)
                    }
                    Switch(
                        checked = reminders,
                        onCheckedChange = null, // the Card handles the toggle
                        thumbContent = if (reminders) {
                            { Icon(Icons.Filled.Check, contentDescription = null, modifier = Modifier.size(SwitchDefaults.IconSize)) }
                        } else null,
                    )
                }
            }

            SectionHeader("Notifications and feedback")
            SettingSwitchRow("Haptic feedback", "On taps and answers", haptics) { haptics = it }
            SettingSwitchRow("Show details", "In lists and cards", details) { details = it }

            HorizontalDivider(Modifier.padding(vertical = 8.dp))
            SectionHeader("Appearance")
            ListItem(
                headlineContent = { Text("Brightness") },
                supportingContent = { Slider(value = brightness, onValueChange = { brightness = it }) },
            )
        }
    }
}

@Composable
private fun SectionHeader(text: String) {
    Text(
        text,
        style = MaterialTheme.typography.titleSmall,
        color = MaterialTheme.colorScheme.primary,
        modifier = Modifier.padding(start = 24.dp, top = 16.dp, bottom = 8.dp),
    )
}

@Composable
private fun SettingSwitchRow(title: String, summary: String, checked: Boolean, onChange: (Boolean) -> Unit) {
    ListItem(
        headlineContent = { Text(title) },
        supportingContent = { Text(summary) },
        trailingContent = {
            Switch(
                checked = checked,
                onCheckedChange = null,
                thumbContent = if (checked) {
                    { Icon(Icons.Filled.Check, contentDescription = null, modifier = Modifier.size(SwitchDefaults.IconSize)) }
                } else null,
            )
        },
        modifier = Modifier.toggleable(value = checked, role = Role.Switch, onValueChange = onChange),
    )
}
```

Notes: show the current value under each title; keep a screen to 10-15 rows; use the error role only for destructive actions; verify 4.5:1 text contrast after customizing colors.

## Window size classes (adaptive layout)

```kotlin
val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass // androidx.compose.material3.adaptive
// Compact (<600dp): NavigationBar | Medium (600-839dp): NavigationRail | Expanded (840dp+): permanent drawer or rail + list-detail
```
