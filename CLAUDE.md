# Legend of Ezra

A top-down adventure game for kids. Levels are often designed by the owner's son from hand-drawn maps.

## Layout

- The whole game is `index.html`: CSS, overlay HTML, and one inline `<script>` (canvas 2D, no libraries, no build step).
- `assets/*.js` are old Phaser bundles. Nothing uses them, and they are not deployed.
- `CNAME` is the custom domain `legend-of-ezra.chrisbeard.io`.

## Deploy

- `.github/workflows/deploy.yml` runs on every push to `main`. It syntax-checks the inline script with `node --check`, then publishes `index.html` and `CNAME` to GitHub Pages.
- Pages is set to "GitHub Actions" (build_type `workflow`), not branch deploys.
- To watch a run: `gh run list --workflow deploy.yml`, then `gh run watch <id> --exit-status`.

## How the game is organised (inside the `<script>`)

- **Screens:** 640×480, made of 32px tiles (20 cols × 15 rows). Each room is one screen. `rooms[i]` is a 2D tile array, and room indexes run in order across all levels.
- **Levels:** the `LEVELS` table sets each level's `firstRoom`/`lastRoom`, its start position, its intro overlay id and its intro message. `levelForRoom()` finds the level for a room. Per-level effects (fog, bubbles, spores, vignettes, message colours) key off this. Never check room-number ranges directly.
- **Level flow:** `startLevel(n)` shows the overlay. `continueToLevel(n)` enters the level. A boss's death calls `setTimeout(() => startLevel(n+1), …)`. The final boss sets `gameWon`.
- **Doors:** the `connections` table maps `'room-dir'` to `[toRoom, dir, x, y]`. Doors sit at the edge midpoints: cols 9–10 on top/bottom, rows 6–7 on left/right. Every connection needs a matching one back.
- **Locked doors:** `T.LOCKED`. One key opens the whole door (`unlockDoor` flood-fills).
- **Secret rooms:** `T.CRACKED_WALL` pairs at door spots, opened by a bomb (`breakCrackedWall` turns them into `T.DOOR`). Secret rooms sit after the last level's rooms (36+) and are listed in their level's `secretRooms`, which `levelForRoom()` checks.
- **Teleporters (Level 5):** `TELEPORTER_PAIRS`, two-way. Each pad is 2 tiles wide. `padLock` stops Ezra bouncing straight back after arriving.
- **Tiles:** new tile types go in `T`, `drawTile`, and `SOLID_TILES` if they block movement.
- **Enemies:** each needs three parts: drawing (`drawEnemy`, whose `state` argument carries per-enemy animation data), AI (the `update()` enemy loop), and spawns (`spawnRoomEntities` switch).
  - Bosses go in `BIG_BOSSES`, which sets the bigger hitbox, 2 damage and the HP bar.
  - Use `moveEnemyWithWalls()` so enemies don't walk through walls.
  - Hurt the player through `hurtPlayer()`, which handles death and respawn.
- **Weapons:** sword, bow (`arrows`) and bombs (`bombs`, `blasts`), both unlimited. All damage goes through `damageEnemy(e, dmg)`, which handles boss phases and boss defeat. Bombs never hurt Ezra. `clearWeapons()` runs on every room change and reset.
- **Items:** crystal types and their pickup colours live in `CRYSTAL_COLORS`. Hearts heal 2, keys add to `player.keys`.
- **Room maps:** Level 5 rooms are text maps (`ANCIENT_CITY_MAPS` + `parseRoomMap`). That is the easiest way to match a hand drawing, so use it for new levels.
- **HUD room names:** the `ROOM_NAMES` array, one entry per room index.
- **Input:**
  - Keyboard: arrows/WASD move, Space/X sword, C bow, Z bomb, Enter confirms.
  - Touch: the on-screen D-pad plus ATK, BOW and BOMB buttons.
  - Gamepad: `pollGamepad()` runs once per frame and fills `padInput` (A/X/RT sword, B bow, Y bomb). `confirmPressed()` handles start, continue and restart for every input type.
- **Timing:** the game loop is fixed-timestep at 60 Hz, so frame counters (`e.timer % 90` and similar) are safe to use.

## Adding a level: checklist

1. Add the rooms to `buildRooms()`'s return list, in index order.
2. Add the `connections` entries (and teleporter pairs, if any).
3. Add a `LEVELS` entry, and an overlay `<div id="levelTransitionN">` plus its CSS. Overlay click handlers are wired up from `LEVELS` automatically.
4. Add spawns, room names, and any new tiles, enemies and items.
5. Point the previous final boss at `startLevel(N)`, and move `gameWon` plus the victory text to the new boss.

## Design rules

- The players are kids: keep enemies cute, not scary. Prefer gentle penalties, like slowing Ezra or sending Ezra back to the room entrance, over harsh ones.
- Enemies named after other games (Zelda, Minecraft, Mario and so on) get their own original look. Don't copy the original art.
- Ezra is the player character.

## Testing

- `index.html?level=N` jumps straight to level N after starting the game.
- This machine has Node and Edge but no Python. For browser tests, install `playwright-core` in a scratch folder (not the repo) and launch Edge with `chromium.launch({ channel: 'msedge' })`.
- Fake a controller with `navigator.getGamepads` in `addInitScript`.
- `page.evaluate` can reach the game's globals (`currentRoom`, `enterRoom`, `update`, …) directly.
- Syntax check: extract the `<script>` body and run `node --check` on it, the same way the workflow does.
