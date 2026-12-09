# Don't Trust The Levels

**A 2D action deception platformer.** The level lies to you.

COMP 4900SEF — Creative Programming for Games · Group Project
Hong Kong Metropolitan University · Autumn 2026

- Engine: **Unreal Engine 4.27.2** (Paper2D)
- Start map: `L_Menu` → Levels
- Playable levels: `L_Level_01` … `L_Level_05`
- In-engine root: `/Game/DontTrustTheLevels/`

## Play it

**From the editor**

1. Install Unreal Engine **4.27** (Epic Games Launcher).
2. Open `DontTrustTheLevels.uproject`.
3. Press **Play**. The game starts in `L_Menu`.

**From a packaged build**

Run `Build\WindowsNoEditor\DontTrustTheLevels.exe`. See
[Building a package](#building-a-package) if that folder is missing.

## Controls

| Action | Input |
|---|---|
| Move | `A` / `D` or arrow keys |
| Jump | `W` / `Up` / gamepad bottom face button |
| Dash (toward the cursor) | `Space` |
| Fire | Left mouse button |
| Aim | Mouse cursor |
| Pause / settings | In-game menu (top-right) or `Esc` |

Debug keys `1`–`4` switch the gun effect in the editor build only.

## What is in the game

- **Player** — Paper2D character with run/jump/fall animation, cursor-aimed
  dash with i-frames, and a level reload on death.
- **Weapon** — one projectile class driven by an "effect port": Basic,
  Ricochet, Heavy, Inverse and Jammed. Killing an enemy re-rolls the effect.
  Limited ammo with pickups.
- **Traps** — spikes, configurable rail saw, fake floor, fire block,
  trampoline, kill volume. All traps are player-only; enemies are trap-neutral.
- **Enemies** — walker, flyer, shooter and hazard families with patrol, aggro,
  chase and knock-off recovery.
- **UI** — title, level select, records, settings, gameplay HUD, level timer
  and result popup.
- **Audio** — music and SFX buses with persisted volume settings.

## Project layout

| Path | Contents |
|---|---|
| `Content/DontTrustTheLevels/Core/` | Game mode, player controller, interfaces, save data |
| `Content/DontTrustTheLevels/Player/` | `BP_Player`, sprites, animations |
| `Content/DontTrustTheLevels/Traps/` | `BP_TrapBase` and trap children |
| `Content/DontTrustTheLevels/Enemies/` | `BP_EnemyBase` and enemy children |
| `Content/DontTrustTheLevels/Weapons/` | Effects, projectile, ammo pickup |
| `Content/DontTrustTheLevels/Environment/` | Terrain, backgrounds, tile sets/maps |
| `Content/DontTrustTheLevels/Levels/` | `L_Menu`, `L_Level_01` … `L_Level_05` |
| `Content/DontTrustTheLevels/UI/` | Widget blueprints, fonts, textures |
| `Content/DontTrustTheLevels/Audio/` | Sound classes, cues, mix |
| `Config/` | Engine, game, input and packaging settings |
| `Docs/` | System guides and the documentation index |
| `Build/` | Packaged builds (not tracked by git) |
| `Scripts/` | Local editor tooling (not tracked by git) |

## Building a package

1. Open **Project Settings → Packaging** and confirm the map list contains
   `L_Menu` and `L_Level_01` … `L_Level_05` (it is stored in
   `Config/DefaultGame.ini` as `+MapsToCook=`).
2. **Platforms → Windows → Package Project (64-bit)**, or run:

   ```powershell
   & "C:\Program Files\Epic Games\UE_4.27\Engine\Build\BatchFiles\RunUAT.bat" `
     BuildCookRun -project="<path>\DontTrustTheLevels.uproject" `
     -noP4 -platform=Win64 -clientconfig=Shipping `
     -build -cook -stage -pak -archive -archivedirectory="<path>\Build"
   ```

3. Run `Build\WindowsNoEditor\DontTrustTheLevels.exe`.

> **Do not judge map loading with *Launch On Device*.** It only cooks the map
> named on its command line, so buttons to other levels appear broken. Use
> *Package Project* or *Standalone Game* instead.

## Documentation

[`Docs/README.md`](Docs/README.md) is the index. The most useful starting
points are [`Docs/Structure.md`](Docs/Structure.md) (folder, naming and
interface rules) and [`Docs/LfsLocking.md`](Docs/LfsLocking.md) (the Git LFS
lock workflow every teammate needs before editing assets).

## Team workflow

Six ownership pillars — player, traps, weapons, enemies, levels/environment,
UI/audio — each with its own folder. One file has exactly one owner, and
`.uasset` files are locked through Git LFS while they are edited, because
Unreal binaries cannot be merged. Levels reference Blueprint **classes**, so a
fix in a Blueprint never requires touching a map.

## Credits

- Art: [Pixel Adventure](https://pixelfrog-assets.itch.io/pixel-adventure-1)
  by Pixel Frog (CC0)
- Fonts: Silkscreen and VT323 (SIL Open Font License)
- Engine: Unreal Engine 4.27, Epic Games
