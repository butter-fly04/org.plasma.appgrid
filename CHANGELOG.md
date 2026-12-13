# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2026-12-13

### Added

- Application context menus now include the selected application's own actions
  (jump list entries, recent files, pinning, editing and similar) above the
  launcher's layout actions.
- Search now matches application descriptions in addition to names.

### Changed

- Application actions are loaded lazily when a context menu is opened, so the
  launcher does not query recent files or AppStream data for every installed app
  at startup.

### Fixed

- The launcher now closes when a context-menu action opens an application or
  another window, instead of staying open behind it.

## [0.7.1] - 2026-11-25

### Fixed

- Preserve saved layouts, groups and ordering on Plasma versions where Kicker
  prefixes application ids with `applications:` (seen on Plasma 6.8).
- Normalise app ids when loading the layout, publishing the app catalogue and
  exporting or importing backups.
- Accept backups saved with the legacy `org.example.appgrid.settings` format.

## [0.7.0] - 2026-11-24

### Added

- Fullscreen application grid with search and keyboard navigation.
- Custom app ordering, groups and hidden apps stored per widget.
- GNOME-style and system colour themes, plus custom colour overrides.
- Configurable icon size and automatic or fixed grid spacing.
- Optional power actions in the search bar.
- Settings pages for layout, appearance, general options and backup/restore.
- Configurable panel icon with icon chooser and custom image support.
- `.plasmoid` release package and installation instructions.
