# Nik's Movement Control

[![Latest Downloads](https://img.shields.io/github/downloads/nschoenwald/niks-movement-control/latest/module.zip?label=latest%20downloads)](https://github.com/nschoenwald/niks-movement-control/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/nschoenwald/niks-movement-control/module.zip?label=total%20downloads)](https://github.com/nschoenwald/niks-movement-control/releases)

A lightweight FoundryVTT module that gives GMs simple, effective control over player token movement. Inspired by Monk's TokenBar — stripped down to just movement restrictions, without any token bar, saving throws, XP, or loot features.

---

## Compatibility

- **Foundry VTT**: V14 (for V13, use version 14.5.0)
- **System**: System-agnostic (works with any game system)

---

## Features

### Movement Modes

| Mode | Icon | Behavior |
|---|---|---|
| **Free Movement** | 🏃 `fa-person-running` | All players can move freely |
| **No Movement** | ✋ `fa-hand` | No player tokens can move |
| **Combat Turn** | 🛡️ `fa-shield-halved` | Only the active combatant's tokens can move |

- **GMs are never restricted** — movement restrictions only affect players.
- **Combat Turn** also lets the players who own the active combatant move their other tokens (e.g. familiars, mounts). This can be turned off in settings. The combat on the token's own scene counts; if no combat is running there, the token moves freely.
- When a move is blocked, the player gets a short warning saying why (movement locked, or not their turn). Just clicking a token to select it never shows the warning.
- Moving to another position, elevation or scene level is restricted. Changing a token's size is not.

### Toggle Button

A button is added to the **Token Controls** toolbar (left sidebar) that cycles through movement modes on click:

- **Without active combat:** Free → No Movement → Free → ...
- **With active combat:** Free → No Movement → Combat Turn → Free → ...
- **Shift-click** cycles in reverse order (e.g. Combat Turn → No Movement without passing through Free Movement).

The button icon changes to reflect the current mode for everyone (GMs and players), and hovering it shows the current mode.

- If **Combat Turn** is selected but no combat is running, the button is dimmed and its tooltip says "(no active combat)". Movement is unrestricted until combat starts.
- For players, the button can be a clickable button (announces the current mode), an indicator only, or hidden entirely (see **Player Toolbar Button** setting).

### Keyboard Shortcuts

All GM only, rebindable in Foundry's **Configure Controls**:

| Action | Default |
|---|---|
| Cycle Movement Mode | **Alt+M** |
| Cycle Movement Mode Backwards | **Shift+Alt+M** |
| Set Free Movement / Set No Movement / Set Combat Turn | unbound |

### Macro API

```js
const nmc = game.modules.get("niks-movement-control").api;
nmc.getMovement();                          // "free", "none" or "combat"
await nmc.setMovement("none");              // GM only; { notify: false } skips the notification
await nmc.cycleMovement({ backwards: true });
```

### Combat Automation

Movement modes can be set automatically when combat starts or ends:

| Event | Default |
|---|---|
| Combat starts | Combat Turn |
| Combat ends | No Movement |

Both can be configured to any mode or set to "Don't Change".

### Default on Load

The module sets a configurable default movement mode when the world is launched (default: **No Movement**). Reloading the page (e.g. F5) keeps the current mode. If combat is already running at launch, the "Movement on Combat Start" mode is used instead.

### Player Notifications

When the GM changes the movement mode, all connected players receive a notification. This can be disabled in settings.

## Settings

| Setting | Default | Description |
|---|---|---|
| Notify on Movement Change | ✅ On | Show a notification to players when movement mode changes |
| Warn on Movement Block | ✅ On | Warn a player when they try to move a token while movement is restricted |
| Movement on Combat Start | Combat Turn | Automatically set mode when combat begins |
| Movement on Combat End | No Movement | Automatically set mode when combat ends |
| Allow Owned Tokens in Combat Turn | ✅ On | In Combat Turn mode, players who own the active combatant can also move their other tokens |
| Default Movement on Load | No Movement | Movement mode to apply when the world is launched |
| Player Toolbar Button | Button | How the movement button appears for players: Button, Indicator only, or Hidden |

## Technical Details

- **Dual-layer blocking**: Movement is blocked both at the drag level (`Token._canDrag` patch) and at the movement level (`preMoveToken` hook), which covers dragging, keyboard and API movement as well as elevation and level changes. Token size changes are not restricted.
- **libWrapper support** (recommended): Uses [libWrapper](https://github.com/ruipin/fvtt-lib-wrapper) for the `_canDrag` patch when available, improving compatibility with other modules.
- **Primary GM guard**: Combat automation hooks only fire once when multiple GMs are connected (uses `game.user.isActiveGM`).
- **Socket-based notifications**: Movement change notifications are broadcast to all players via socket and shown in each player's own language.

## Languages

🇬🇧 English · 🇩🇪 Deutsch · 🇫🇷 Français (thanks Kameleau)

Translations into other languages by native speakers are welcome as an issue or pull request.

## Credits

Based on [Monk's TokenBar](https://github.com/ironmonk108/monks-tokenbar) by IronMonk, licensed under GPL-3.0.

---

## Modules by Nik

### 🧩 Nik's Tweaks
* **[Nik's Foundry Tweaks](https://github.com/nschoenwald/niks-foundry-tweaks)** – System-independent quality-of-life tweaks and the shared settings dashboard of Nik's Tweaks modules.

### 🎲 D&D 5e Specific
* **[Nik's DnD5e Tweaks](https://github.com/nschoenwald/niks-dnd5e-tweaks)** – Consolidated collection of quality-of-life enhancements and combat automation tweaks for DnD5e.
* **[Nik's Give & Take](https://github.com/nschoenwald/niks-give-and-take)** – Players hand items and money to other characters and the party, and take them from the party's stash.

### ⚔️ Combat & Token Tools
* **[Nik's Action HUD](https://github.com/nschoenwald/niks-action-hud)** – Sleek, modern canvas-docked Action HUD for quick access to attacks, spells, inventory, and utility rolls.
* **[Nik's Effects Panel](https://github.com/nschoenwald/niks-effects-panel)** – Floating panel next to the sidebar that shows the selected token's active effects, to check, disable or remove them without opening the character sheet.
* **[Nik's Token Tags](https://github.com/nschoenwald/niks-token-tags)** – Automatically numbers duplicate combatant NPCs (A, B, C…) with color-coded letter overlays.
* **[Nik's Shared NPC Initiative](https://github.com/nschoenwald/niks-shared-npc-initiative)** – Groups NPCs of the same type in combat so they share a single initiative roll.
* **[Nik's Movement Control](https://github.com/nschoenwald/niks-movement-control)** – GM controls to toggle player movement and automatically restrict/allow movement on combat start and end.
* **[Nik's Token Motion](https://github.com/nschoenwald/niks-token-motion)** – Tokens hop square by square like miniatures, lift and set down like chess pieces, or glide smoothly, and long moves no longer crawl across the map.
* **[Nik's Tiny Change Logs](https://github.com/nschoenwald/niks-tiny-changelogs)** – Compact, single-line chat messages logging token HP and Temp HP changes.

### 🎨 Visuals & Display
* **[Nik's Dynamic Roll Area](https://github.com/nschoenwald/niks-dynamic-roll-area)** – Dynamically restricts Dice So Nice 3D dice rolling area to exclude the sidebar / chat log across all screen resolutions and window sizes.

### ⚙️ Utilities & System Management
* **[Nik's Settings Locks](https://github.com/nschoenwald/niks-settings-locks)** – Soft-lock and hard-lock client settings and keybindings across all connected players.
* **[Nik's Compendium Search Tweaks](https://github.com/nschoenwald/niks-compendium-search-tweaks)** – Configure which compendium packs are included or excluded from native sidebar search.
* **[Nik's Copy Environment](https://github.com/nschoenwald/niks-copy-environment)** – Copy the list of systems, modules, and versions, and export/import game and player settings.
* **[Nik's Show & Tell](https://github.com/nschoenwald/niks-show-and-tell)** – Share popout images to chat and paste image files directly into chat messages.
* **[Nik's Zoom / Pan Options](https://github.com/nschoenwald/niks-zoom-pan-options)** – Touchpad and scroll wheel pan/zoom controls and canvas navigation enhancements.
* **[Nik's Scene Transformations](https://github.com/nschoenwald/niks-scene-transformations)** – Rotate scenes or add playable space around them, with tokens, walls, lights, tiles and regions moved along so everything stays in place.
* **[Nik's Wall Height](https://github.com/nschoenwald/niks-wall-height)** – Give walls a bottom and top elevation, so tokens, lights and sounds above or below a wall ignore it.
* **[Nik's Scene Defaults](https://github.com/nschoenwald/niks-scene-defaults)** – Set your own defaults for new scenes (grid, vision, fog, lighting, background and more), so you don't have to change them on every scene.
