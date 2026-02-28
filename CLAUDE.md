# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Star Assault** — a single-file browser-based top-down shoot 'em up. No build tools, no dependencies, no server required. Open `index.html` directly in Chrome or Firefox.

## Git & GitHub Workflow

- Remote: https://github.com/mvisanu/star-assault (branch: `master`)
- **Every change must be committed locally and pushed to GitHub immediately after.**
- Commit messages: imperative mood, describe the "why" not just the "what".
- Always append `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>` to commit messages.
- Never commit `.claude/` or unrelated files.

## Architecture

Everything lives in `index.html` inside a single `<script>` block, organized in 18 numbered sections (marked with `// ─── N.` banner comments):

| # | Section | Key contents |
|---|---|---|
| 1 | Constants & Config | `W`/`H` (480×640), speeds, cooldowns, `COLORS`, `STATE` enum, `WEAPON` enum |
| 2 | Input | `keys` / `keyJustPressed` maps; `isDown()` / `justPressed()` helpers |
| 3 | Utilities | `rand`, `randInt`, `clamp`, `aabb`, `drawText`, `drawTextStroke` |
| 4 | Parallax Star Field | Two-layer star arrays; `initStars`, `updateStars`, `drawStars` |
| 5 | Particle System | Shared `particles[]` array; `spawnExplosion`, `spawnHitSpark`, update/draw |
| 6 | `Bullet` class | Shared for player and enemy bullets; `isPlayer` flag distinguishes them |
| 7 | `PowerUp` class | Drops with bobbing animation; `type` = `'weapon'` or `'bomb'`; `weaponType` 0=spread / 1=laser |
| 8 | `Player` class | Movement, fire cooldown, laser timer, `shoot()`, `die()`, `drawLaser()` |
| 9 | `Enemy` class | Covers `scout`, `zigzagger`, `tank` via `type` string switch in constructor |
| 10 | `Boss` class | Phase 1/2 transitions at 50 HP; horizontal sweep; minion spawning in phase 2 |
| 11 | Level Wave Definitions | `LEVELS[]` array — each entry has `hasBoss` flag and `waves[]` of spawn groups |
| 12 | Game State Variables | Global mutable state: `score`, `lives`, `currentLevel`, `player`, `bullets[]`, `enemies[]`, `boss`, wave controller vars |
| 13 | Screen Draw Functions | `drawMenu`, `drawHUD`, `drawLevelComplete`, `drawBossWarning`, `drawGameOver`, `drawVictory`, `drawPaused` |
| 14 | `update()` | Master game logic: state-machine dispatch, player input, wave controller, collision detection, pickup collection |
| 15 | `draw()` | Master render: clears canvas, routes to correct screen, z-orders all entities |
| 16 | Game Loop | `loop()` — calls `update()` then `draw()` then schedules itself via `requestAnimationFrame` |
| 17 | Input Event Listeners | `keydown` / `keyup` — prevents default scroll on arrow keys and space |
| 18 | `init()` | Seeds stars, creates `player`, kicks off the loop |

## State Machine

```
MENU → PLAYING → LEVEL_COMPLETE → PLAYING (next level) → … → WIN
                                                         ↘ BOSS_WARNING → PLAYING
              → GAME_OVER → MENU (retry)
PLAYING → PAUSED → PLAYING
```

`gameState` is a module-level `let` read/written by `update()`. All screen transitions happen inside `update()`.

## Adding Content

- **New enemy type**: add a `case` branch in the `Enemy` constructor switch and in `Enemy.update()` / `Enemy.shoot()` / `Enemy.draw()`.
- **New level**: append an entry to `LEVELS[]` in section 11. Set `hasBoss: true` to trigger the boss warning + spawn the `Boss` after all waves clear.
- **New weapon**: add a value to the `WEAPON` enum (section 1), handle it in `Player.shoot()`, and add a pickup label in `PowerUp.draw()`.
- **Tune difficulty**: adjust constants at the top of section 1 (`PLAYER_SPEED`, `ENEMY_BULLET_SPEED`, `FIRE_COOLDOWN`, etc.).

## Persistence

High score only — stored in `localStorage` under key `starAssaultHS`.
