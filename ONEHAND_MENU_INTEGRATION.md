
# Titanium Browser – OneHand Menu Integration

## Project Goal

Integrate the custom OneHand menu design from:

https://github.com/fgod78870-web/titanium-onehand/blob/main/preview/index.html

into Titanium Browser for Android.

The objective is to replace the existing three-dot menu appearance with the OneHand design while retaining all actual Chromium browser functionality.

### Requirements

- Recreate the HTML preview using native Android UI.
- Preserve Chromium's existing menu functionality.
- Connect every menu item to its real browser action.
- Avoid using WebView for the menu.
- Maintain changes as patches.
- Keep implementation in a separate Git fork.
- Make future Chromium updates manageable.

---

## 1. Integration Architecture

```text
OneHand HTML Preview
        |
        v
Native Android XML Layouts
        |
        v
OneHand Menu Coordinator
        |
        v
Chromium App Menu System
        |
        v
Existing Chromium Browser Actions
```

The HTML preview is the design reference, not the runtime UI.

The final menu should use native Android Views and Chromium's existing menu infrastructure.

---

## 2. Existing Chromium Source Files

All paths below are relative to `chromium/src/`, unless otherwise specified.

### A. Menu Content and Functionality

**File:**

```text
chrome/android/java/src/org/chromium/chrome/browser/tabbed_mode/TabbedAppMenuPropertiesDelegate.java
```

This is a primary file to investigate.

Responsibilities:

- Menu item definitions.
- Menu item visibility.
- Menu item ordering.
- Browser-state-dependent menu properties.
- Existing menu item identifiers.

Recommended changes:

- Preserve existing item IDs.
- Preserve existing click handlers.
- Rearrange menu items to match OneHand.
- Add or modify menu sections.
- Preserve conditional visibility.

Do not replace working Chromium actions with dummy custom buttons.

### B. Menu Rendering Engine

**File:**

```text
chrome/browser/ui/android/appmenu/internal/java/src/org/chromium/chrome/browser/ui/appmenu/AppMenuHandlerImpl.java
```

Responsibilities:

- Menu view registration.
- Menu rendering infrastructure.
- Menu component integration.

Recommended changes:

- Integrate custom menu components.
- Preserve existing menu lifecycle.
- Preserve menu dismissal and positioning behavior.

### C. Menu Item Adapter

**File:**

```text
chrome/browser/ui/android/appmenu/internal/java/src/org/chromium/chrome/browser/ui/appmenu/AppMenuAdapter.java
```

Responsibilities:

- Menu item rendering.
- Item binding.
- View type handling.

Modify only when the OneHand design requires additional rendering behavior.

### D. Menu Appearance Resources

Investigate:

```text
chrome/browser/ui/android/appmenu/internal/java/res/layout/
```

Search for:

```text
menu_item.xml
menu_item_start_with_icon.xml
icon_row_menu_item.xml
title_button_menu_item.xml
```

Verify actual filenames and resource locations in the pinned Chromium revision.

These resources control:

- Item height.
- Icon placement.
- Text positioning.
- Spacing.
- Backgrounds.
- Button arrangements.

### E. Menu Interfaces

Investigate:

```text
chrome/browser/ui/android/appmenu/java/src/org/chromium/chrome/browser/ui/appmenu/
```

Important files:

```text
AppMenuPropertiesDelegate.java
AppMenuClickHandler.java
```

Preserve existing interfaces wherever possible.

---

## 3. Proposed New OneHand Files

Create a separate implementation rather than placing the entire design inside Chromium's existing menu delegate.

### Java files

Proposed directory:

```text
chrome/android/java/src/org/chromium/chrome/browser/onehand/
```

Create:

```text
OneHandMenuCoordinator.java
OneHandMenuMediator.java
OneHandMenuItem.java
OneHandMenuActionHandler.java
```

Responsibilities:

| File | Responsibility |
|---|---|
| OneHandMenuCoordinator.java | Creates and displays the menu |
| OneHandMenuMediator.java | Updates the menu according to browser state |
| OneHandMenuItem.java | Represents menu items |
| OneHandMenuActionHandler.java | Connects menu interactions to Chromium actions |

### Android XML resources

Proposed directory:

```text
chrome/android/java/res/
```

Create:

```text
layout/
    onehand_menu.xml
    onehand_menu_header.xml
    onehand_menu_section.xml
    onehand_menu_item.xml
    onehand_menu_bottom_bar.xml

drawable/
    onehand_menu_background.xml
    onehand_menu_item_background.xml
    onehand_menu_separator.xml

values/
    onehand_colors.xml
    onehand_dimensions.xml
    onehand_strings.xml
```

These are proposed new files, not existing Chromium resources.

Register new Java and resource files in the appropriate GN build target.

---

## 4. Connecting Real Chromium Actions

Every OneHand menu item must connect to existing Chromium functionality.

| Menu item | Existing functionality |
|---|---|
| New tab | Existing new-tab action |
| New incognito tab | Existing incognito action |
| History | Existing history action |
| Downloads | Existing download manager |
| Bookmarks | Existing bookmark manager |
| Settings | Existing settings action |
| Desktop site | Existing desktop-site toggle |
| Find in page | Existing find-in-page action |
| Share | Existing share action |
| Translate | Existing translate action |

### Important implementation rule

Preserve Chromium's existing menu item identifiers and action handlers whenever possible.

Illustrative pseudocode:

```java
private void onMenuItemClicked(int itemId) {
    // Forward to Chromium's existing menu action handler.
    mExistingMenuClickHandler.onItemClick(itemId);
}
```

This is illustrative only. Use the actual method signature and ownership in the pinned Chromium revision.

For state-dependent actions, use Chromium's existing browser state and action APIs.

For example, desktop-site mode must actually change the tab's desktop-site setting rather than simply changing its icon.

---

## 5. Recommended UI Architecture

Use a native Android implementation.

```text
OneHandMenuCoordinator
        |
        v
OneHandMenuMediator
        |
        v
OneHandMenu Views
        |
        v
Existing Chromium Menu Action Handler
```

Recommended principles:

1. Keep the existing Chromium menu lifecycle.
2. Preserve existing browser action dispatch.
3. Use native Android layouts.
4. Reuse Chromium icons and resources where appropriate.
5. Support light and dark themes.
6. Preserve accessibility labels.
7. Support different Android screen sizes.
8. Handle incognito and normal browsing states.
9. Preserve menu dismissal behavior.
10. Avoid duplicating browser functionality.

---

## 6. Git Fork and Patch Workflow

Create a separate fork and feature branch.

```bash
git clone --recurse-submodules \
https://github.com/YOUR_USERNAME/android-titanium-browser.git

cd android-titanium-browser

git checkout -b feature/onehand-menu
```

Check the Chromium checkout:

```bash
git submodule status
```

Find the existing menu implementation:

```bash
find . -name "TabbedAppMenuPropertiesDelegate.java"

find . -name "AppMenuHandlerImpl.java"

find . -name "AppMenuAdapter.java"
```

Find menu layouts:

```bash
find . -iname "*app*menu*.xml"
```

Inspect modifications:

```bash
git status

git diff
```

Generate the patch from the appropriate Chromium source repository:

```bash
git diff > ../onehand-app-menu.patch
```

Integrate the patch into Titanium's existing patch application workflow.

Do not apply the same patch twice if the build process already applies it.

Keep the Chromium submodule revision pinned.

---

## 7. Recommended Patch Organization

Maintain a separate OneHand patch.

```text
android-titanium-browser/
│
├── patches/
│   └── onehand-app-menu.patch
│
├── res/
│
├── patch.sh
│
├── build.sh
│
└── chromium/
    └── src/
        └── chrome/
            └── android/
                └── java/
                    └── src/
                        └── org/chromium/chrome/browser/
                            └── onehand/
```

The directory structure is illustrative. Confirm the actual Chromium checkout layout and patch conventions before implementation.

---

## 8. Build Process

After modifying the source:

```bash
cd android-titanium-browser

./build.sh
```

Follow the repository's documented build environment requirements.

Chromium builds require substantial disk space, memory, and compilation time.

### Project references

- Titanium Browser:
  https://github.com/jqssun/android-titanium-browser

- Titanium build script:
  https://github.com/jqssun/android-titanium-browser/blob/main/build.sh

- Titanium patch script:
  https://github.com/jqssun/android-titanium-browser/blob/main/patch.sh

- OneHand preview:
  https://github.com/fgod78870-web/titanium-onehand/blob/main/preview/index.html

---

## 9. Testing Checklist

### Menu appearance

- [ ] Menu opens from the three-dot button.
- [ ] Menu matches the OneHand HTML preview.
- [ ] Icons and labels are correctly aligned.
- [ ] Sections and separators render correctly.
- [ ] Menu fits different screen sizes.
- [ ] Light theme works.
- [ ] Dark theme works.

### Browser functionality

- [ ] New tab works.
- [ ] Incognito tab works.
- [ ] History opens.
- [ ] Downloads opens.
- [ ] Bookmarks opens.
- [ ] Settings opens.
- [ ] Desktop-site toggle works.
- [ ] Find in page works.
- [ ] Share works.
- [ ] Translate works where supported.

### Browser states

- [ ] Normal browsing.
- [ ] Incognito browsing.
- [ ] No open tabs.
- [ ] Multiple open tabs.
- [ ] Offline state.
- [ ] Different device sizes.

### Accessibility

- [ ] TalkBack labels.
- [ ] Touch target sizes.
- [ ] Keyboard navigation where applicable.
- [ ] Menu dismissal.
- [ ] Screen reader announcements.

### Build

- [ ] Chromium compiles.
- [ ] Titanium patch applies cleanly.
- [ ] APK installs.
- [ ] No menu-related crashes.
- [ ] Existing browser functionality remains intact.

---

## 10. Implementation Strategy

### Phase 1: Inspect the preview

Analyze the HTML, CSS and JavaScript.

Identify:

- Header.
- Menu sections.
- Buttons.
- Icons.
- Colors.
- Dimensions.
- Typography.
- Interactive controls.
- Responsive behavior.

### Phase 2: Inspect Chromium

Find the exact existing menu layouts, delegates, adapters and action handlers in the pinned source revision.

Understand how the existing menu is opened, rendered and dismissed.

### Phase 3: Create native OneHand UI

Implement:

- Native menu layouts.
- Custom backgrounds.
- Colors and dimensions.
- Icons.
- Section headers.
- Custom item views.

### Phase 4: Connect functionality

Connect each item to existing Chromium menu actions.

Preserve browser-state-dependent behavior.

### Phase 5: Integrate

Connect the OneHand UI to Chromium's existing menu infrastructure.

Avoid replacing the entire menu engine.

### Phase 6: Patch and maintain

Generate the patch, integrate it into Titanium's build process, and commit the implementation to the fork.

### Phase 7: Test and build

Test menu appearance, browser functionality, accessibility and different browsing states.

Build the final APK.

---

## 11. Final Architecture Recommendation

The preferred solution is:

**OneHand native Android UI + existing Chromium menu engine + existing Chromium browser actions.**

Do not implement the preview as a WebView.

Do not replace existing browser action handlers.

Do not duplicate Chromium features.

Keep the custom appearance isolated in OneHand-specific Java and XML resources, with the smallest necessary changes to Chromium's existing menu integration.

This provides a maintainable implementation that can be updated alongside future Titanium and Chromium revisions.

---

## Implementation Prerequisite

Obtain the actual `preview/index.html` source and any external CSS, JavaScript, fonts or image assets.

The exact visual mapping and final resource definitions must be based on those files rather than assumptions about the preview.
