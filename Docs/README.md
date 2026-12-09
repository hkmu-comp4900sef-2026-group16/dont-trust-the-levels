# Documentation index

Guides for the systems in *Don't Trust The Levels*. Each file describes one
system: what it does, how it is built, and how it was tested. Start with
`Structure.md` if you are new to the project.

## Project foundations

| Document | What it covers |
|---|---|
| [Structure.md](Structure.md) | Folder layout, naming standard, ownership rules, interfaces, rendering and automation notes |
| [LfsLocking.md](LfsLocking.md) | Git LFS file locking - required setup for everyone editing assets |
| [Paper2DArt.md](Paper2DArt.md) | Sprite/texture import settings and the Paper2D asset chain |

## Player, weapon and combat

| Document | What it covers |
|---|---|
| [DashAiming.md](DashAiming.md) | Cursor-aimed dash: range, cooldown, air-dash, movement mode |
| [DashDamage.md](DashDamage.md) | Dash damage and the invincibility window |
| [CrosshairAiming.md](CrosshairAiming.md) | Cursor-to-world aiming on the 2D plane |
| [DeathRespawn.md](DeathRespawn.md) | `BPI_Killable` path, death and level reload |
| [PlayerDust.md](PlayerDust.md) | Run/dash/land dust effects |
| [GunAiming.md](GunAiming.md) | Gun rotation toward the crosshair |
| [ProjectileShooting.md](ProjectileShooting.md) | `BP_Projectile`, the effect port, fire chain |
| [InverseShot.md](InverseShot.md) | Rear-spawned shot variant |
| [EffectSwitchOnKill.md](EffectSwitchOnKill.md) | Per-kill re-roll of the gun effect |
| [AmmoHUD.md](AmmoHUD.md) | Ammo counter, shot cost and ammo pickups |

## Traps

| Document | What it covers |
|---|---|
| [TrapTriggers.md](TrapTriggers.md) | Trap contract: player-only damage, enemies and bullets are trap-neutral |
| [SawTrap.md](SawTrap.md) | Configurable saw trap: rail sweep between two gizmos |
| [FakeFloorTrap.md](FakeFloorTrap.md) | Paintable collapsing floor (Construction Script build) |
| [FireBlockTrap.md](FireBlockTrap.md) | Timed fire block |
| [TrampolineTrap.md](TrampolineTrap.md) | Player-only bounce pad |

## Enemies

| Document | What it covers |
|---|---|
| [Enemies.md](Enemies.md) | `BP_EnemyBase`, shared behaviour and the enemy roster |
| [EnemyAI.md](EnemyAI.md) | Patrol, aggro, chase, rescue and the platform marker |
| [EnemyPlacement.md](EnemyPlacement.md) | Where and how to place enemies in a level |

## UI and progression

| Document | What it covers |
|---|---|
| [UI.md](UI.md) | Menu router (`WBP_RootUI`), pages, settings popup and HUD |
| [LevelTimer.md](LevelTimer.md) | Level timer, result popup and best-time records |

## Archive

[`Archive/`](Archive/) holds internal records kept for reference: the enemy
work log, UI backlog, graph dumps and scratch notes. They are not needed to
build or play the game.
