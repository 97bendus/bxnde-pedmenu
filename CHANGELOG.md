# Changelog

## [0.2.1] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.2.0] - 2026-12-20

### Added
- Short tutorial in the player menu (15 languages).

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `locales/*.json`
- `web/*`

## [0.1.0] - 2026-12-19

### Added
- First release.
- Player menu (`/pedmenu`): the given peds, put one on, back to the own character, clothes editor, personal theme.
- Creator (`/pedmenucreator`): give base game or add-on peds to online or offline players, for a number of days or for good, extend, take back, put on or off a player, catalog, model check, preview.
- Settings panel (`/pedmenuconfig`) with permissions per action, Discord logs, security and appearance.
- Timed peds expire by themselves. The last worn ped comes back after reconnecting.
- New server exports: GetPeds, HasPed, GivePed, RevokePed, GetActivePed, SetPed, OpenMenu, OpenCreator, OpenSettings, GetCatalog, GetSettings.
- New client exports: OpenMenu, IsUsingPed, GetActivePed, UsePed, RevertPed, IsOpen, Close.
- New events: `bxnde-pedmenu:server:pedGiven`, `bxnde-pedmenu:server:pedRevoked`, `bxnde-pedmenu:server:pedChanged`, `bxnde-pedmenu:server:settingsSaved`, `bxnde-pedmenu:client:pedChanged`.
- New tables: `bxnde_pedmenu_settings`, `bxnde_pedmenu_peds`, `bxnde_pedmenu_catalog`, `bxnde_pedmenu_active`, `bxnde_pedmenu_log` (created automatically).

### Files
- `.github/workflows/release.yml` (new)
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `fxmanifest.lua` (new)
- `locales/*.json` (new)
- `server/*` (new)
- `shared/*` (new)
- `types/pedmenu.lua` (new)
- `web/*`
