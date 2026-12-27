# OneHand: new layout for the three-dot menu

**Project goal:** replace the existing three-dot menu appearance with the OneHand design while
retaining all actual Chromium browser functionality. The new appearance applies when the address
bar is at the bottom.

Chromium already has the three-dot menu. This work **changes its layout and
appearance when the address bar is at the bottom**. It does not add a second menu:
the menu, its items and their actions stay Chromium's. With the address bar at the
top, nothing changes.

**Goal:** a bottom address bar shortens the distance a thumb travels, and a tall menu
opening from it undoes that. The new layout keeps the menu low (up to 65% of the
screen) with frequent actions grouped as icons. The logic already exists in
Chromium, so the work is mainly connecting it. Gaps are handled as they appear.

The design reference is [`preview/index.html`](preview/index.html). It is not shipped,
and the menu is not a WebView.

Keep the work in a separate fork, as a patch, with the smallest possible changes to Chromium's
files, so that future Chromium updates stay manageable.

Chromium facts below were checked against **159.0.8154.112**, the version the
`vanadium` submodule pins. Re-check them after a version bump. Nothing here has
been compiled yet.

---

## 1. Scope

| | Version 1 | Version 2 |
|---|---|---|
| Grid menu, default actions, bottom address bar | yes | |
| Light and dark theme | yes | |
| Drag to expand, collapse, close | | yes |
| Top address bar | unchanged | |
| Dark Mode row: shortcut to the existing Theme setting | yes | |
| Night Mode row: darkens all websites, not the browser | yes | |
| Dark style choice: Diamond Black (default) or dark grey (section 5) | yes | |
| Night Mode contrast and grayscale (section 4) | | yes |
| Customize menu entry in Settings > Address bar | | yes |
| Single row layout, page actions | | yes |
| Tablet: floating menu, centred (needs the bottom bar on tablets, section 6) | open | |
| Tablet: Menu position setting (centre or right) | | yes |
| Show names, choose and reorder Quick Actions, top right button | | yes |
| Saving those choices | | yes |

Version 1 uses the preview's defaults:

- **Header:** site icon, page title, host, and a round **Share** button.
- **Quick Actions card:** Bookmarks, History, Downloads, Settings, Desktop mode,
  Translate, Find in page, Zoom.
- **List card:** New Tab, Open in Incognito, Tab groups, Dark Mode, Night Mode, Add to home,
  Copy link, Extensions, Password Management, Devtools.
- **Last card:** Clear Browsing History.

---

## 2. Before you start

### Build machine

Chromium needs a large x86-64 Linux machine: plan for at least 100 GB of free disk
(more for both ABIs), 16 GB of RAM (32 GB or more is better) and many cores.

- `build.sh` builds `arm` and then `arm64`, and needs the signing secrets
  `LOCAL_TEST_JKS` and `STORE_TEST_JKS` in the environment.
- This repository has no `.github/workflows` directory, although the README
  describes a GitHub Actions build. Add a workflow or build on your own machine.

### How this repository builds

`build.sh` downloads Chromium into `chromium/src` (not a submodule; the only
submodule is `vanadium`), applies the Vanadium patches with `git am`, then runs
`patch.sh`. `patch.sh` edits files with `sed` and finally applies:

```text
patches/bottom-controls-pinned-menu-row.patch
```

`foss.sh` sources the same `patch.sh`.

### The existing menu patch

That patch changes `AppMenu.java` and `AppMenuHandlerImpl.java`. When the controls
are at the bottom, it takes Chromium's icon row out of the list and pins it above
the items. **Keep it in version 1.** OneHand takes the same route: for a bottom bar it
lays out the rows itself, so it replaces the pinned icon row with the new header.
The pinned row stays as the fallback if OneHand is switched off.

---

## 3. How it fits into the existing menu

```text
Three-dot button
      |
      v
TabbedAppMenuPropertiesDelegate   builds the ModelList (which items, enabled or not)
      |
      v
AppMenuHandlerImpl                bottom address bar?
      |                              no:  today's rows, unchanged
      |                              yes: arrange the same items as header,
      |                                   Quick Actions card and list cards
      v
AppMenu                           the same popup, with a new OneHand path for its
      |                           shape and position
      |
      v
AppMenuHandlerImpl.onItemClick -> the existing Chromium action
```

**What stays:** opening and closing, back press, click handling, visibility rules,
submenus, highlighting and metrics. None of it is rebuilt.

**What changes, for the bottom bar only:**

- **Grouping:** the items are drawn as a header, a Quick Actions grid and rounded
  cards. New row types are registered in `registerCustomViewBinders`, which the
  delegate already uses.
- **Popup:** on phones, full width (up to 480dp) against the bottom, rounded top corners.
  `AppMenu` needs a new path for this, chosen when the controls position is
  `ControlsPosition.BOTTOM`. **Do not use `isFromBottomBar`:** it belongs to Chromium's separate
  bottom bar, and the toolbar's three-dot button passes `false` even with the address bar at the
  bottom. `show` receives `controlsPosition`; pass the choice on to the width, height and
  `getPopupPosition` code, including the permanent menu key branch. Width now comes from
  `menu_width_min`, `menu_width_max` and `menu_horizontal_margin`, so this path needs its own
  values.
- **Item IDs:** a Quick Action keeps its Chromium ID, so tapping it runs the same code.
  Never copy an action.

**Drag gestures:** the menu is a popup window and the preview is a draggable sheet.
Dragging needs new touch handling in `AppMenu`, so it is in version 2. Version 1
opens at up to 65% of the screen and scrolls.

**Submenus:** `patch.sh` enables `kSubmenusInAppMenu` for desktop-Android builds, and
`args.gn` sets `is_desktop_android = true`. The delegate then uses
`populatePageModeMenuWithSubmenus`, where some actions are children of a parent item.
The lookup must search submenus too.

---

## 4. Action map

All IDs are `R.id.*` in Chromium 159.

| Preview item | Menu ID | Notes |
|---|---|---|
| Share (top button) | `share_menu_id` | Handled in `RootUiCoordinator`. In a submenu under `save_and_share_parent_menu_id`. |
| Bookmarks | `all_bookmarks_menu_id` | Under `bookmarks_parent_menu_id` with submenus. |
| History | `open_history_menu_id` | Under `history_parent_menu_id` with submenus. |
| Downloads | `downloads_menu_id` | |
| Settings | `preferences_id` | |
| Desktop mode | `request_desktop_site_id` | The checkbox form is `request_desktop_site_check_id`. |
| Translate | `translate_id` | Hidden where translation is unavailable. |
| Find in page | `find_in_page_id` | Handled in `RootUiCoordinator`. |
| Zoom | `page_zoom_id` | Handled in `RootUiCoordinator`. |
| New Tab | `new_tab_menu_id` | |
| Open in Incognito | `new_incognito_tab_menu_id` or `new_incognito_window_menu_id` | Use whichever the delegate added. Titanium opens incognito as a window. |
| Tab groups | `tab_groups_parent_menu_id` | A submenu, not a single action. Open its children in the menu. |
| Dark Mode | `onehand_dark_mode_menu_id` | Row only; the feature is Chromium's existing Theme setting. See below. |
| Night Mode | `onehand_night_mode_menu_id` | Darkens websites only, with Chromium's existing setting. See below. |
| Add to home | `universal_install` | `open_webapk_id` when the site is already installed. |
| Copy link | `copy_link_menu_id` | |
| QR code (version 2) | `qr_code_menu_id` | |
| Extensions | `extensions_parent_menu_id` | A submenu (`extensions_menu_menu_id`, `manage_extensions_menu_id`, `extensions_webstore_menu_id`). |
| Password Management | `google_password_manager_menu_id` | Confirm it appears and works in a Titanium build. |
| Devtools | `dev_tools` | Under `more_tools_menu_id` with submenus. |
| Clear Browsing History | `quick_delete_menu_id` | Not always present, for example in incognito. |
| Reload (version 2) | `reload_menu_id` | |

`patch.sh` also adds `incognito_toggle_menu_id` in incognito windows. Show it in the
list card when the delegate adds it, or incognito users lose the way back.

### Dark Mode

Not a new feature: it is Chromium's setting under **Settings > Appearance > Theme**.
The menu row is only a shortcut to it, under
`chrome/browser/ui/android/night_mode/java/src/org/chromium/chrome/browser/night_mode/`:

- `NightModeUtils.setThemeSetting(ThemeType.DARK)` or `ThemeType.LIGHT` saves it.
  `GlobalNightModeStateController` watches the setting and applies it.
- The row shows **On** when
  `GlobalNightModeStateProviderHolder.getInstance().isInNightMode()` is true.
- Tapping it replaces "System default" if that was selected.

### Night Mode

On or off for **every website**. It does not change the browser's theme.

| Row | Darkens the browser | Darkens websites | Saved in |
|---|---|---|---|
| Dark Mode | yes | no | the Theme setting |
| Night Mode | no | yes | Chromium's global "darken websites" setting |

The two are independent: all four combinations work, and neither row changes or disables the
other. This differs on purpose from Kiwi, whose "Night mode" darkens both.

- Use `WebContentsDarkModeController.setGlobalUserSettings(profile, enabled)`, and
  `isGlobalUserSettingsEnabled(profile)` for On/Off. Do not copy Kiwi's painting changes in Blink:
  Chromium's darkening engine does that job.
- Do not use the menu item `auto_dark_web_contents_id`, which changes only the current site.
- **Required change:** Chromium darkens websites only while the browser is dark.
  `isFeatureEnabled` and `getEnabledState` in `WebContentsDarkModeController` both check
  `ColorUtils.inNightMode`; remove that condition. Then confirm that
  `force_dark_mode_enabled` (`chrome_content_browser_client.cc`) turns on in the light theme; the
  rest of that path has not been traced.
- Chromium's "darken websites" checkbox on the Theme screen is the same setting. Check that it
  stays usable in the light theme and agrees with the row.
- Reload the tab only if the page does not update by itself.

**Contrast and grayscale (version 2).** Chromium 159 has no setting for either: its
`DarkModeSettings` holds two brightness thresholds, and `LABColorFilter` in
`dark_mode_color_filter.cc` fixes `fGrayscale = false` and `fContrast = 0.0`. Add only those two
values, passed from the settings to that filter. Kiwi's chain shows the route: `NightModePrefs`,
`night_mode_prefs_android.cc`, `chrome_content_browser_client.cc`, then Blink's settings. Kiwi's
contrast is `-(1 - factor)`, or `-0.03` when the factor is 0; a factor of 1 is Chromium's current
look. The controls are a slider (`NightScalePreference`) and a "Grayscale night mode" checkbox.
Check that images still look right, since 159 decides separately which images to invert.

Both rows need an ID in `chrome/android/java/res/values/ids.xml` and a handler in
`ChromeTabbedActivity.onMenuOrKeyboardAction`.

---

## 5. Theme

Use Chromium's theme attributes (`?attr/colorSurface`, `?attr/colorSurfaceContainerHigh`,
`SemanticColorUtils`, text appearances) so light, dark, incognito and dynamic colour
follow the system. Use the values below to **check** the result, not as hard-coded
colours.

### Dark style

The user chooses how the dark theme looks, under **Settings > Appearance > Theme**:

| Option | Look |
|---|---|
| **Diamond Black** (default) | pure black `#000000` backgrounds, so AMOLED pixels switch off and save battery |
| Dark grey | Chromium's own dark colours |

- The choice applies whenever the browser is dark, whatever turned it dark. It does nothing in the
  light theme.
- It covers the toolbar, the menu, Settings and the other browser screens. It does not change how
  websites are darkened.
- Do not copy Kiwi's screen-by-screen checks. Apply one theme overlay that sets the background and
  surface colours to black, and check each screen for colours that bypass it.
- In the menu, the background is `#000000`. Cards are `#121212` so the groups stay visible (a
  proposal to approve on a device). The dark values in the tables below are for Dark grey.

### Settings pages

Light values are sampled from two Chromium screenshots (Settings, Address bar).
Dark values come from the preview's CSS.

| Role | Light | Dark |
|---|---|---|
| Page background | `#E8E7EF` | `#292A2F` |
| Grouped row / card | `#F9F8FE` | `#38393E` |
| Primary text | `#1B1A20` | `#E3E2E9` |
| Secondary text, headings, icons | `#43434B` | `#C6C6CE` |
| Selected radio | `#2B4273` | `#B0C6FF` |
| Illustration outline | `#485C8F` | `#B0C6FF` |
| Illustration fill | `#EEF0FF` | `#152E60` |

Group shape: 16dp outer corners, 4dp inner corners, 2dp gap between rows.

### Menu

The screenshots do not show the menu, and the preview is dark only. The light column is
**derived** from the Settings surfaces and needs your approval on a device.

| Role | Light (derived) | Dark (preview) |
|---|---|---|
| Menu background | `#E8E7EF` | `#27272A` |
| Cards and round button | `#F9F8FE` | `#1C1C1E` |
| Site icon tile | `#F9F8FE` | `#2D2D30` |
| Primary text and icons | `#1B1A20` | `#EEEEEE` |
| Secondary text | `#43434B` | `#AAAAAA` |
| Quick Action label | `#43434B` | `#BBBBBB` |

The preview shows the dark theme only. In the app, Chromium's theme attributes supply both
themes; these tables are for checking the result.

---

## 6. Layout

Values in CSS px from the preview; use the same numbers in dp (text in sp).

| Part | Value |
|---|---|
| Menu | max width 480, top corners 28, side padding 16 |
| Menu height | up to 65% of the screen (97% when expanded, version 2) |
| Drag handle (version 2) | 44 x 5 |
| Header | site icon 48 (corner 16), title 18 bold, round button 42 |
| Cards | corner 24, 14 apart |
| Quick grid | padding 14 vertical and 4 horizontal, row gap 18, label 12, up to 2 rows |
| Columns | `floor((menu width - 40) / 76)`, limited to 3..5 |
| List row | min height 56, horizontal padding 20, icon gap 16, text 16 |

- The header stays fixed. Quick Actions scroll with the list.
- Wrapped Quick Actions start at the left (start side in right-to-left languages).
- An action shown as a Quick Action or as the top button is not repeated in the list.
- The scrollbar sits on the menu's right edge without moving the cards, and fades as Android's
  scrollbars do.

### Tablet

The preview floats the menu just above the address bar instead of attaching it to the bottom:

| Part | Value |
|---|---|
| Width | up to 480 |
| Position | centred (default), or right (version 2 setting) |
| Gap | 8 from the screen sides and from the address bar |
| Corners | all four 28 |
| Bottom padding | 12 |

The column formula uses this floating width.

**Open point:** Chromium 159 does not offer the bottom address bar on tablets.
`ToolbarPositionController.isToolbarPositionCustomizationEnabled` returns false for them, and
`patch.sh` does not change it. (The Vanadium patches were not checked.) The tablet menu cannot
appear until tablets get the bottom bar, which section 12 adds.

Use Roboto from the system. Do not bundle the preview's `roboto.woff2`.

---

## 7. Files

Paths are relative to `chromium/src/`. `appmenu/` below means
`chrome/browser/ui/android/appmenu/internal/`.

### Existing files to change

| File | Change |
|---|---|
| `appmenu/java/src/org/chromium/chrome/browser/ui/appmenu/AppMenuHandlerImpl.java` | For a bottom bar, group the ModelList into header, Quick Actions and cards. |
| `appmenu/java/src/org/chromium/chrome/browser/ui/appmenu/AppMenu.java` | New path for `ControlsPosition.BOTTOM`: width, height, position and background. |
| `chrome/android/java/src/org/chromium/chrome/browser/tabbed_mode/TabbedAppMenuPropertiesDelegate.java` | Add the Dark Mode and Night Mode rows, supply the header, register new row types. Keep other IDs and visibility rules. |
| `chrome/android/java/src/org/chromium/chrome/browser/ChromeTabbedActivity.java` | Handle Dark Mode and Night Mode. |
| `chrome/browser/ui/android/night_mode/java/src/org/chromium/chrome/browser/night_mode/WebContentsDarkModeController.java` | Darken websites in the light theme too. |
| `chrome/android/java/res/values/ids.xml` | Add the two row IDs. |

### New resources

```text
appmenu/java/res/
    layout/onehand_menu_quick_actions.xml
    layout/onehand_menu_header.xml
    drawable/onehand_menu_card_background.xml
    drawable/onehand_menu_background.xml
    values/onehand_dimens.xml
```

Add them, and any new Java file, to the `BUILD.gn` in `appmenu/`. The app menu module
cannot depend on `chrome/android/java`, so anything from the current tab (title,
host, site icon) is passed in by the delegate.

Reuse Chromium's icons and translated strings.

---

## 8. Make the patch

A plain `git diff` is wrong here for two reasons: `patch.sh` leaves hundreds of its
own edits uncommitted in `chromium/src`, and `git diff` leaves out new files.
Commit a baseline first.

**1. Prepare the source** (from the repository root, on the build machine). `SKIP_ONEHAND=1`
keeps the OneHand patch out of the baseline once step 4 has added it to `patch.sh`. Patches
from section 12 go before it in `patch.sh`, so they are part of its baseline:

```bash
git submodule update --init vanadium
SKIP_ONEHAND=1 bash -c 'source common.sh; fetch_chromium; sync_chromium; source "$SCRIPT_DIR/patch.sh"' ./prepare
```

`fetch_chromium` also renames Vanadium's patch files and rewrites their text. That
shows up as changes inside `vanadium/`; do not commit them.

**2. Commit the baseline** in the Chromium checkout:

```bash
cd chromium/src
git add -A
git commit -qm "baseline: Titanium patches applied"
git tag onehand-base
```

If `patches/onehand-app-menu.patch` already exists (for example after a Chromium update), apply it
now to continue from it, and fix any part that no longer applies:

```bash
git apply --3way ../../patches/onehand-app-menu.patch
```

**3. Implement**, then export everything including new files:

```bash
git add -A
git diff --cached --binary onehand-base > ../../patches/onehand-app-menu.patch
```

Check the file list with `git diff --cached --stat onehand-base` before saving it.
Changes inside nested repositories (`third_party/...`) are not included.

**4. Add it to the end of `patch.sh`**, after the pinned-row patch:

```bash
[ -n "$SKIP_ONEHAND" ] || git apply "$SCRIPT_DIR/patches/onehand-app-menu.patch" || exit 1
```

**5. Prove it applies** to the baseline:

```bash
git reset -q --hard onehand-base && git clean -qfd
git apply --check ../../patches/onehand-app-menu.patch
```

`git reset --hard` discards uncommitted work, so save the patch first.

---

## 9. Build and iterate

A release build of both ABIs:

```bash
./build.sh
```

While developing, do not rerun `build.sh`: it fetches the source again. After step 1
above, run this inside `chromium/src`:

```bash
export SRC_ROOT="$(git -C ../.. rev-parse --show-toplevel)"   # this repository
export PATH="$SRC_ROOT/depot_tools:$PATH"
./build/install-build-deps.sh --no-prompt
mkdir -p out/Default && cp "$SRC_ROOT/args.gn" out/Default/args.gn
sed -i 's/target_cpu = "arm"/target_cpu = "arm64"/' out/Default/args.gn
gn gen out/Default
autoninja -C out/Default chrome_public_apk
```

---

## 10. Phases

1. **Baseline build.** Build the repository unchanged, install it, and confirm the
   current menu works. Do not start OneHand until this passes.
2. **Popup shape.** With a bottom bar, today's menu opens full width with the new
   background when tapped from the toolbar's three-dot button. With a top bar it looks exactly as before.
3. **Layout.** Header, Quick Actions and cards from the existing items (section 4).
   Then submenus and Dark Mode.
4. **Look.** Sizes and both themes, compared with the preview.
5. **Patch.** Section 8, then a clean release build.
6. **Version 2.** Drag gestures, then Customize menu under Settings > Address bar
   (`chrome/browser/ui/android/toolbar/java/src/org/chromium/chrome/browser/toolbar/settings/AddressBarSettingsFragment.java`),
   with choices saved through `ChromePreferenceKeys` (register new keys as that file
   describes).

---

## 11. Test checklist

**Menu**

- [ ] Bottom bar: the three-dot menu shows the new layout.
- [ ] Top bar: the menu is unchanged.
- [ ] Switching the bar position takes effect without a restart.
- [ ] A hardware or keyboard menu key opens the same layout.
- [ ] The header stays put while the rest scrolls.
- [ ] Back press and tapping outside close it.

**Actions**: every row in section 4 that is shown does what its label says.

- [ ] Dark Mode changes the toolbar, menu and Settings, not websites, and survives a restart.
- [ ] Night Mode darkens websites only, in the light and dark theme, and survives a restart.
- [ ] All four combinations of Dark Mode and Night Mode work.

**States**

- [ ] Normal and incognito, including switching back from incognito.
- [ ] New tab page and `chrome://` pages hide what does not apply.
- [ ] Offline.
- [ ] Rotation, small phone, tablet, split screen.
- [ ] Right-to-left language and the largest font size.

**Appearance and accessibility**

- [ ] Light and dark theme.
- [ ] Diamond Black gives `#000000` backgrounds on every browser screen; Dark grey looks like
      Chromium; the choice survives a restart.
- [ ] TalkBack reads every item and its on/off state.
- [ ] Touch targets are at least 48dp (the preview's 42 round button needs padding).
- [ ] Keyboard navigation.

**Build**

- [ ] Both patches apply cleanly in `patch.sh` order.
- [ ] `./build.sh` and, if you release it, `./foss.sh` compile.
- [ ] The APK installs and the menu causes no crashes.

---

## 12. Features from Kiwi Browser

Bring these Kiwi features to Chromium 159, one patch each, and fix what breaks as part of the
same step. Start after the baseline build (section 10, phase 1). The bottom address bar on
tablets comes first, because the tablet menu depends on it.

### Source

[`kiwibrowser/src.next`](https://github.com/kiwibrowser/src.next), tag `14310011181`. The app
version is 137.0.7337.0, but the code is Chromium **105**, so Kiwi's changes will not apply as
patches to 159. Move them by hand. The licence is BSD 3-Clause: keep Kiwi's copyright notice with
copied code and in the app's notices.

**The public source is incomplete.** The code refers to files that the repository does not have:

- `res/layout/main_bottombar.xml` (the screen layout with the address bar at the bottom)
- `NightModeSettings.java`
- `NightScalePreference.java` (an older one is in `kiwibrowser/src`)

They have to be rewritten. An older `main_bottombar.xml` is in
[`kiwibrowser/src`](https://github.com/kiwibrowser/src) at tag `1019022375` (Chromium 77), for
reference only.

### Features

| Order | Feature | Kiwi code | Work on Chromium 159 |
|---|---|---|---|
| 1 | Bottom address bar on tablets | `enable_bottom_toolbar` in `ChromeActivity`, `ToolbarPhone`, `TopToolbarSceneLayer` (and its native side) | Extend 159's own `ToolbarPositionController` to tablets, using Kiwi's behaviour as the reference. Check the tab strip, toolbar, menus and keyboard. |
| 2 | External download manager | `DownloadDialogBridge`, `DownloadSettings`, `download_preferences.xml` | Port the setting and the hand-off. Test on current Android versions. |
| 3 | Night Mode contrast and grayscale | `kiwibrowser/src`, see section 4 | Add the two values to Chromium's darkening filter and two controls in Settings. |

Theme (light, dark, system) is already in Chromium 159, so nothing is ported for it.

For feature 1, do not add Kiwi's second screen layout next to 159's own bottom bar: two ways of
moving the address bar would conflict.

### For each feature

- [ ] Compare Kiwi's files with Chromium 105 to isolate Kiwi's own changes.
- [ ] Implement on 159 and export its own patch as in section 8, with its own skip switch, added to `patch.sh` in order.
- [ ] Build, try it on a phone and on a tablet, and fix what breaks before the next feature.

Add further Kiwi features to the table as they are chosen.

