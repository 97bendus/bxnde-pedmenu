<div align="center">

# bxnde-pedmenu

**Give base game or add-on peds to players — they switch from their own menu and go back any time.**

![version](https://img.shields.io/badge/version-0.2.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Ped menu for FiveM: staff give base game or add-on peds to players, players put them on from their own menu and go back to their character any time. There is no config file: everything is set in game on the `/pedmenuconfig` panel.

## Features

- **Player menu** (`/pedmenu`, optional key, optional radial entry): the given peds as cards with pictures, search and base / add-on filter, put one on, back to the own character
- **Clothes editor**: players change the variations (parts and accessories) of the worn ped and save them per ped
- **Creator** (`/pedmenucreator`): online players and offline owners, give a ped from the catalog or any model name, permanent or for a number of days, note, put it on the player right away
- **Extend, make permanent, take back** one ped or all peds of a player; put a ped on or off another player
- **Catalog**: ready peds with label, category, type and own picture; a default list of 25 base game peds on the first start
- **Model check**: the creator checks whether a model exists in the game files (base game or streamed add-on)
- **Preview**: staff try any ped on themselves (not saved)
- **Expiry**: timed peds are removed automatically and taken off the player
- **Owner**: per character (framework identifier) or per license (every character)
- **Rules**: wait between changes, no change in a vehicle, while down, fighting or swimming; health and armour kept; progress bar and screen fade
- **Keeping the ped**: the last worn ped comes back after reconnecting and after a respawn; optional own character on death
- **Way back to the own character**: clothing script through bxnde-bridge (`ReloadSkin`), the look saved before the first change, or your own hook
- **Permission per action**: settings, give, take back, catalog, change other players, preview. Each rule takes ACE permissions, framework groups and jobs (`police` or `police:2`)
- **Several Discord webhooks**, each with its own name, colour and categories
- **Server side security**: session token on every request, rate limit, payload checks, violations are logged and can kick
- 6 layouts, accent colours and a custom logo, personal theme of the player
- 15 languages (missing keys fall back to English)

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.27.0 or newer (client export `ReloadSkin` for the exact way back to the own character)
- A framework: QBCore, Qbox, ESX or qs-core
- OneSync

With an older bridge the look saved right before the first change is used.

## Installation

1. Put the folder in your resources, for example `resources/[bxnde]/bxnde-pedmenu`. Keep the folder name.
2. `server.cfg`, after the framework and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-pedmenu
   ```
3. Open `/pedmenuconfig` in game. The tables are created by the script: `bxnde_pedmenu_settings`, `bxnde_pedmenu_peds`, `bxnde_pedmenu_catalog`, `bxnde_pedmenu_active`, `bxnde_pedmenu_log`.

Add-on peds: stream them as usual (their own resource), then give them by model name or add them to the catalog as "Add-on".

## Commands

| Command | What it does |
|---|---|
| `/pedmenu` | Player menu: own peds, clothes, theme |
| `/pedmenucreator` | Creator: give, extend, take back, catalog, preview |
| `/pedmenuconfig` | Settings |
| `bxnde-pedmenu:resetperms` | Server console: resets the permissions |

The commands and the menu key can be changed in the panel. The `bxnde-pedmenu.admin` ACE always allows everything.

## Permissions

| Action | What it allows |
|---|---|
| `config` | Open and save the settings panel |
| `give` | Give peds, change their time |
| `revoke` | Take peds back |
| `catalog` | Add, edit and remove catalog entries |
| `force` | Put a ped on another player or take it off |
| `preview` | Try any ped on yourself |

## Security

Every request goes through `server/security.lua`: session token, rate limit, smallest gap per request, payload checks. The client only sends the id of one of its own peds; the server checks owner, expiry, wait and vehicle / death before it answers with the model. Violations are logged (console and the `security` Discord category) and kick after the set number.

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

- Server: `CanUse(src, ped)`, `CanGive(src, owner, model)`, `OnPedChanged(src, ped)`, `OnSecurityViolation(src, kind, detail, count)`
- Client: `RestoreSkin(snapshot)` (return `true` when you restored the character), `OnPedApplied(ped)`

## Server exports

```lua
exports['bxnde-pedmenu']:GetPeds(target)                 -- peds of a player (server id or owner identifier)
exports['bxnde-pedmenu']:HasPed(target, model)           -- boolean
exports['bxnde-pedmenu']:GivePed(target, model, opts)    -- opts: { label, kind = 'base'|'addon', days (0 = permanent), note, apply }
exports['bxnde-pedmenu']:RevokePed(target, idOrModel)    -- take a ped back
exports['bxnde-pedmenu']:GetActivePed(src)               -- worn ped or nil
exports['bxnde-pedmenu']:SetPed(src, idOrModel | false)  -- put one of his peds on / take it off
exports['bxnde-pedmenu']:OpenMenu(src)
exports['bxnde-pedmenu']:OpenCreator(src)                -- permission checked
exports['bxnde-pedmenu']:OpenSettings(src)               -- permission checked
exports['bxnde-pedmenu']:GetCatalog()
exports['bxnde-pedmenu']:GetSettings()
```

The worn ped is also in the state bag `Player(src).state.bxndePed` (`{ id, model, label }` or nil).

## Client exports

```lua
exports['bxnde-pedmenu']:OpenMenu()
exports['bxnde-pedmenu']:IsUsingPed()
exports['bxnde-pedmenu']:GetActivePed()   -- { id, model, label, temp } or nil
exports['bxnde-pedmenu']:UsePed(id)
exports['bxnde-pedmenu']:RevertPed()
exports['bxnde-pedmenu']:IsOpen()
exports['bxnde-pedmenu']:Close()
```

## Events

```lua
-- server
AddEventHandler('bxnde-pedmenu:server:pedGiven', function(owner, ped, actor) end)
AddEventHandler('bxnde-pedmenu:server:pedRevoked', function(owner, ped, actor) end)   -- actor 0 = expired
AddEventHandler('bxnde-pedmenu:server:pedChanged', function(src, ped) end)            -- ped nil = own character
AddEventHandler('bxnde-pedmenu:server:settingsSaved', function(settings) end)
-- client
AddEventHandler('bxnde-pedmenu:client:pedChanged', function(ped) end)
AddEventHandler('bxnde-pedmenu:client:menuOpened', function(view) end)
AddEventHandler('bxnde-pedmenu:client:menuClosed', function(view) end)
AddEventHandler('bxnde-pedmenu:client:refresh', function(first) end)                  -- settings synced
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
