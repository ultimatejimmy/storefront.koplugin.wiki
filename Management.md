# Managing Installed Plugins and Patches

The Storefront plugin provides built-in tools to **disable**, **delete**, and **match with repositories** for installed plugins and patches directly from the update dialogs.

## Disable/Enable

- **Plugins**: Uses KOReader's native disable mechanism. Disabled plugins appear with a `[DISABLED]` label and sync with the Tools → Plugin management screen.
- **Patches**: Renames the file with a `.disabled` suffix (e.g., `2-patch.lua` → `2-patch.lua.disabled`). Disabled patches are shown with a `[DISABLED]` label.

## Delete (Uninstall)

- **Linked items** (matched with a repository): Can always be deleted.
- **Unlinked items** (not matched): Can only be deleted if the "Allow delete unlinked plugins/patches" setting is enabled.

## Repository Matching

Link installed plugins/patches with GitHub repositories to enable update tracking:

- **Match from List**: Opens the repository browser with automatic filtering by plugin/patch name for quick matching.
- **Match with URL**: Manually enter GitHub owner and repository name to link items not found in search results.
- **Unlink the repo**: Remove repository association from linked items to return them to unlinked state.

## Ignore Release

Temporarily hide specific plugin updates from the update notifications:

- **How it works**: When you ignore a release (e.g., v1.8.2), it won't appear in "Check Updates" or "Check All Updates" lists until a newer version is released.
- **Ignore a release**: Open the Download Options dialog for the latest release and tap **Ignore this release**.
- **Visual indicators**: Ignored releases are marked with `[Ignored]` in both the Download Options title and the release list.
- **Automatic cleanup**: The ignore status is automatically cleared when:
  - A newer version is released
  - You install the ignored version
  - You unlink the repository
- **Manual access**: You can still see and install ignored releases by tapping **Update plugin** → **Other releases…** from the plugin's action menu.

## Accessing Management Options

1. Open **Check plugin updates** or **Check patch updates**.
2. Tap any installed item to open its action dialog.
3. Use **Disable/Enable** buttons to toggle the item's state.
4. Use **Delete** button to permanently remove the item (confirmation required).
5. Use **Match from List** or **Match with URL** for unlinked items to enable update tracking.
6. Use **Unlink the repo** for linked items to remove repository association.
7. Access the **gear icon** (⚙️) to enable deletion of unlinked items.

**Note**: All disable/enable/delete operations require a KOReader restart to take effect.

## Include 0-Star Forks Setting

By default, the Storefront plugin **excludes** repositories that are forks with zero stars from search results.

### How It Works

- **Default behavior (off)**: The plugin skips the `fork:only stars:0` query at the GitHub API level, so 0-star forks never reach your device. This reduces noise and speeds up browsing.
- **When enabled**: The plugin includes an additional `fork:only stars:0` query, bringing all forks into the search results regardless of star count.

### Accessing the Setting

1. Open the **Plugins** or **Patches** browser.
2. Tap the **gear icon** (⚙️) in the top-left corner of the title bar.
3. Toggle **Include 0-star forks** on or off.
4. The setting takes effect immediately and applies to all future cache refreshes.

**Note**: Changing this setting does not automatically refresh the cache. Use the **Refresh cache** action from the toolbar to apply the new filter scope to your current results.
