# Installation

1. Download the latest release from the releases page or clone this repository.
2. Copy the `storefront.koplugin` folder to your KOReader's `plugins` directory:
   - **Kobo/Kindle**: `koreader/plugins/`
   - **Android**: `/sdcard/koreader/plugins/`
   - **Desktop (Linux)**: `~/.config/koreader/plugins/`
3. Restart KOReader.
4. Access via **Tools** → **Storefront**.

## Using a custom plugin folder (`extra_plugin_paths`)

If you've pointed KOReader's `extra_plugin_paths` setting at a different folder (to keep third-party plugins separate from the default location), Storefront follows it automatically: it looks in every directory KOReader itself would load plugins from, not just the default one.

When installing a *new* plugin (not updating one already installed):
- If exactly one custom folder is configured, new plugins install there.
- If you have more than one custom folder and haven't set `plugin_install_path` in `storefront_configuration.lua`, you'll be asked once which folder to use, with a "don't ask again" checkbox to remember your choice for next time. `plugin_install_path` is matched against the real, resolved directory of each lookup path, so set it to an absolute path pointing at one of your actual `extra_plugin_paths` entries.
- Updating an already-installed plugin always writes back to wherever that plugin currently lives, regardless of any of the above.

Every plugin Storefront finds (including KOReader's own bundled built-in plugins) is fully manageable by default. If you'd rather not see some of them in the installed/updates list — most commonly the bundled built-ins — open **Installed Plugins Settings → Manage plugin paths** and uncheck any folder you don't want Storefront to track. Hiding a folder only affects what Storefront shows here; KOReader still loads plugins from it normally. A hidden folder is also skipped when picking where to install a brand-new plugin.

## Requirements

1. KOReader nightly or 2024.12+ with LuaSocket, Archiver, SHA2, and SQLite dependencies (bundled in default releases).
2. Network connectivity for refreshing caches, fetching README files, and downloading plugin or patch archives.
3. (Optional) A GitHub PAT with `public_repo` scope to avoid unauthenticated rate limits (~10 requests/minute shared across the device).
