# Component catalog (Material 3)

One entry per component. Use the same names in conversation. Compose = `androidx.compose.material3`; Views = Material Components for Android (`com.google.android.material`); CSS = the class names used in `demo-buttons.html`, `demo-settings.html` and `demo-app.html`. Dimensions are Material 3 spec values; verify against m3.material.io when exactness matters.

Global rules: 48dp minimum touch target, 8dp gaps between targets, one primary (filled) action per screen, labels in sentence case, `contentDescription` on every icon-only control.

## Actions
| Component | Use when | Compose | Views | CSS | Key dimensions / notes |
|---|---|---|---|---|---|
| Filled button | The single most important action | `Button` | `Widget.Material3.Button` | `.btn.filled` | 40dp high, full corners, 24dp side padding (16dp with leading icon), icon 18dp |
| Filled tonal button | Important but secondary action | `FilledTonalButton` | `Widget.Material3.Button.TonalButton` | `.btn.tonal` | Uses secondaryContainer |
| Elevated button | Needs separation on a patterned or busy background | `ElevatedButton` | `Widget.Material3.Button.ElevatedButton` | `.btn.elevated` | Elevation level 1 |
| Outlined button | Medium emphasis, such as Cancel next to a filled Save | `OutlinedButton` | `Widget.Material3.Button.OutlinedButton` | `.btn.outlined` | 1dp `outline` border |
| Text button | Lowest emphasis, in dialogs and cards | `TextButton` | `Widget.Material3.Button.TextButton` | `.btn.text` | 12dp side padding |
| Icon button | A toolbar or row action with a clear icon | `IconButton`, `FilledIconButton`, `FilledTonalIconButton`, `OutlinedIconButton` | `Widget.Material3.Button.IconButton` | `.ib` | 40dp visual, 48dp target, 24dp icon |
| FAB / Extended FAB | The one key action of a screen | `FloatingActionButton`, `ExtendedFloatingActionButton` | `FloatingActionButton`, `ExtendedFloatingActionButton` | `.fab.m`, `.fab.ext` | 56dp (extended 56dp high), 16dp corners, 16dp from edges; at most one per screen |
| Segmented button | Pick 2-5 related options, or a multi-select set | `SingleChoiceSegmentedButtonRow`, `MultiChoiceSegmentedButtonRow` | `MaterialButtonToggleGroup` | `.seg` | 40dp high; check icon on selected |

## Selection and input
| Component | Use when | Compose | Views | CSS | Notes |
|---|---|---|---|---|---|
| Switch | An on/off setting that applies immediately | `Switch` | `MaterialSwitch` | `.sw` / `.msw` | 52x32dp track, thumb 16dp off / 24dp on, check icon on the thumb when on; whole row is the touch target |
| Checkbox | Pick any number from a list, or accept terms | `Checkbox`, `TriStateCheckbox` | `MaterialCheckBox` | `.cb` | 18dp box in a 40dp state layer, 2dp corner |
| Radio button | Pick exactly one from a short list | `RadioButton` | `MaterialRadioButton` | - | Group in a column with 48dp rows |
| Slider | Pick a value in a range, with live effect | `Slider`, `RangeSlider` | `Slider` | `.slider` | Active track `primary`, inactive `secondaryContainer`; show the value |
| Text field | Free text | `OutlinedTextField` (default), `TextField` (filled) | `TextInputLayout` | `.tf` | 56dp high, outlined has 4dp corners and a floating label; show errors in `error` plus text, not color alone |
| Chip | Filter, assist, input or suggestion | `FilterChip`, `AssistChip`, `InputChip`, `SuggestionChip` | `Chip` | `.chip` | 32dp high, 8dp corners; selected uses secondaryContainer plus a check |
| Menu / dropdown | A short list of actions or one choice | `DropdownMenu`, `ExposedDropdownMenuBox` | `MaterialAutoCompleteTextView`, `PopupMenu` | - | Item 48dp high |
| Date / time picker | A date or time with a calendar or dial | `DatePicker`, `TimePicker` | `MaterialDatePicker`, `MaterialTimePicker` | - | Prefer modal on phones |
| Search bar | Search with suggestions | `SearchBar`, `DockedSearchBar` | `SearchBar`, `SearchView` | `.search` | 56dp high, full corners |

## Containment and layout
| Component | Use when | Compose | Views | CSS | Notes |
|---|---|---|---|---|---|
| Card | Group related content | `Card`, `ElevatedCard`, `OutlinedCard` | `MaterialCardView` | `.card.elev/.fill/.out` | 12dp corners, 16dp padding; whole card clickable only if it has one action |
| List item | Rows of text with optional leading and trailing content | `ListItem` | `MaterialListItem`, `RecyclerView` rows | `.task`, `.row` | One line 56dp, two lines 72dp, three lines 88dp |
| Dialog | A decision that blocks progress | `AlertDialog` | `MaterialAlertDialogBuilder` | - | 28dp corners, 24dp padding, title 24sp; buttons right-aligned, text buttons |
| Bottom sheet | Secondary actions or short forms | `ModalBottomSheet`, `BottomSheetScaffold` | `BottomSheetDialogFragment` | `.sheet` | 28dp top corners, 32x4dp drag handle, scrim 32% |
| Side sheet | Details beside content on large windows | `ModalNavigationDrawer` style layouts | `SideSheetDialog` | - | Medium and larger windows |
| Divider | Separate groups in a list | `HorizontalDivider` | `MaterialDivider` | `.divider` | 1dp, color `outlineVariant`; inset 16dp or 20dp for lists |
| Carousel | Browse a visual collection | `HorizontalMultiBrowseCarousel` | `CarouselLayoutManager` | - | Use for images, not for text lists |

## Communication
| Component | Use when | Compose | Views | Notes |
|---|---|---|---|---|
| Snackbar | Brief feedback after an action, with an optional undo | `SnackbarHost` | `Snackbar` | 4-10 s, one action max, do not stack |
| Progress indicator | Loading or progress | `CircularProgressIndicator`, `LinearProgressIndicator` | `CircularProgressIndicator`, `LinearProgressIndicator` | Determinate when the amount is known |
| Badge | Count or unread marker on an icon | `BadgedBox`, `Badge` | `BadgeDrawable` | Small dot 6dp, with number 16dp high |
| Tooltip | Name an icon-only control | `TooltipBox` | `TooltipCompat` | Not a substitute for a label on touch |

## Navigation
| Component | Use when | Compose | Views | CSS | Notes |
|---|---|---|---|---|---|
| Top app bar | Title, navigation icon and actions | `TopAppBar`, `CenterAlignedTopAppBar`, `MediumTopAppBar`, `LargeTopAppBar` | `MaterialToolbar`, `AppBarLayout` | `.top` | 64dp small; scrolled state raises to surfaceContainer |
| Navigation bar | 3-5 top-level destinations on compact windows | `NavigationBar` | `BottomNavigationView` | `.nav` | 80dp high, 64x32dp active indicator pill, labels always visible |
| Navigation rail | 3-7 destinations on medium windows | `NavigationRail` | `NavigationRailView` | - | 80dp wide |
| Navigation drawer | Many destinations on expanded windows | `PermanentNavigationDrawer`, `ModalNavigationDrawer` | `NavigationView` | - | 360dp wide |
| Tabs | Switch between sibling views of the same content | `PrimaryTabRow`, `SecondaryTabRow` | `TabLayout` | - | 48dp high; do not mix with a navigation bar for the same level |

## Which component for which job
- Confirm a destructive action: dialog with a text-button pair. Undo a quick action: snackbar.
- 2-5 mutually exclusive options: segmented button (inline) or radio buttons (in a form).
- Binary setting: switch. Binary choice inside a form that is submitted later: checkbox.
- Navigation level 1: bar, rail or drawer by window class. Level 2: tabs, or screen push with a back arrow.
- Empty state: icon or illustration, one sentence, one filled or tonal button.
