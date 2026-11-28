# Changelog

All notable changes to VSTManager. Download installers from
[Releases](https://github.com/K0D1M/VSTManager/releases); the app also offers
updates itself (Settings → About → Check for updates).

## [1.8.5] - 2026-11-28

### Added
- **Removed from Scanning** list in Settings → Scanning: every file you removed
  from a plugin's Files tab or marked as "Not a plugin", each with a Restore
  button that puts it back and rescans.
- Clickable info chips in the header (installed, updates, remembered,
  "N shown · Clear"); counts of zero are hidden. The Remembered chip filters to
  exactly what it counts.

### Changed
- Toolbar redesigned into one row: search fills the space (× button and Esc
  clear it), All / Legit / Cracked, Filter with an active-filter count, Sort
  and reverse, and a View menu for Layout and Card size. Labels shrink to icons
  on narrow windows.
- Search boxes keep the app's surface colour on hover and focus.
- The old WPF version is retired; VSTManager is now a single Avalonia app.

### Fixed
- A plugin whose name merely ends in a catalog name is no longer filed under it
  (Valhalla Supermassive was listed as Native Instruments Massive).

## [1.8.4] - 2026-10-18

### Added
- Product bundles: 5+ plugins sharing a vendor and first word show as one card.
  Favourite, hidden, Legit/Cracked, category and tags apply to every member;
  versions stay per plugin, and search reaches members. The detail window lists
  the instances with Open / Split out; the context menu has Merge into Bundle
  and Split Bundle.

### Changed
- New Plugins window: no Save button. Once every plugin is fully set it asks
  "Apply changes?", and asks again on closing if the answer was no. Unfinished
  plugins write nothing.
- Launching the app while it is already running brings the running window back
  (from the tray or minimized) instead of showing "already running".

## [1.8.3] - 2026-10-18

### Changed
- New Plugins Found: the picked category chip is highlighted (also in the plugin
  detail window); Legit/Cracked toggles use their own colours.
- A plugin with a category and every copy marked Legit/Cracked is saved at once
  and leaves the list after a short pause; the window closes when empty.
- Instrument and Effect have vector icons (piano keys, knob) everywhere;
  custom categories keep their emoji.

### Fixed
- Classify choices apply to that plugin only, never widened by a main-window
  multi-selection.

## [1.8.1] - 2026-10-11

### Added
- Collapsible left sidebar with views (All, Favourites, Updates, Hidden) and the
  folder tree, Settings and collapse at the bottom, and an icon rail on narrow
  windows.
- New app icon (plug on orange gradient).

### Changed
- Saving plugin details pins only the edited versions; Re-detect Version clears
  the pin.

[1.8.5]: https://github.com/K0D1M/VSTManager/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/K0D1M/VSTManager/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/K0D1M/VSTManager/compare/v1.8.1...v1.8.3
[1.8.1]: https://github.com/K0D1M/VSTManager/releases/tag/v1.8.1
