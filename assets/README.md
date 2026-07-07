# TacticsForge — Custom Art (drop PNGs here)

Any PNG you place in these folders **overrides the game's generated art**. Anything missing
falls back to the built-in art automatically, so you can replace things one at a time.
After adding/changing a file, just refresh the game (Ctrl+Shift+R).

Use **transparent PNGs**. Character/class IDs are the keys used in `index.html`
(ROSTER ids and CLASSES ids — see the tables below).

| Folder | File name | Overrides | Recommended size |
|---|---|---|---|
| `tokens/` | `<characterId>.png` (e.g. `lyra.png`) | that character's **map token** | ~40×48, feet at bottom edge |
| `icons/` | `<classId>.png` (e.g. `general.png`) | the **map token for every unit of that class** (when no character token exists) **and the class icon** in the roster bar / info card | ~40×40 |
| `portraits/` | `<characterId>.png` | the **dialogue portrait** | 150×185 |
| `battle/` | `<characterId>.png` or `<classId>.png` | the **battle-scene fighter** (a standee driven by the strike choreography) | full-body, feet at bottom, background removed |
| `terrain/` | `<terrainName>.png` (e.g. `forest.png`) | that **terrain type's map tile** (falls back to the programmatic tile art) | 40×40, opaque, top-down |

Terrain names: `plain grass forest hill mountain water bridge road fort gate throne village wall pillar`.
Walk sheets (`walk/`) may be keyed by **`<classId>`** too (e.g. `brigand.png`) — generic enemies of that
class then animate with it; a per-character sheet still wins over the class one.

Priority for map tokens: `tokens/<characterId>.png` → `icons/<classId>.png` → generated art.

## Character IDs
`lyra garrett kael senna elwyn tobin roland mira aria finn bryce dorian`
(villains/NPCs for portraits: `varkas morwen garrok rhys selka draven vorn aldric villager`)

## Class IDs
Base: `lord mercenary myrmidon fighter soldier knight cavalier archer mage cleric pegasus thief brigand dark_mage`
Promoted: `great_lord hero swordmaster warrior sentinel general paladin sniper sage bishop falcon assassin berserker sorcerer vanguard duelist marshal dragoon bow_knight valkyrie rogue storm_knight`

## Animated walk sheets (`walk/`)
A character can have a full walking sprite: `walk/<characterId>.png`, a grid of frames.
Rows = facings, columns = the walk cycle. The game plays the matching row while the unit
moves (down/up/left, with right mirrored unless a dedicated right row exists) and shows the
first down-frame when idle. Register the layout in `index.html` (search `const SHEETS=`):
`id:{cols,rows,map:{down,up,left,right},mirror:{right:1},seq:[...]}` (`seq` is an optional
column-order gait, e.g. `[1,0,2,0]` for walk1→stand→walk2→stand). Currently registered:
`lyra` (6×4), `kael` (3×4, true right row), `garrett`/`tobin`/`elwyn`/`senna`/`mira` (3×3, mirror right).

**Sprites are pre-downscaled to `SPRITE_H` px (48) tall and drawn 1:1 with smoothing off, so
they stay crisp.** If you drop in a new full-res sheet, it must be processed to that size —
ask the assistant (the pipeline chroma-keys the background, clears grid lines, splits the
grid, box-downscales, and repacks). Raw source sheets (any background, even labeled/JPEG)
go in `sheets/`; the processed result lands in `walk/` + `tokens/`.

**Best source sheets:** a plain grid of frames (no labels) on a **grass/solid-green or
transparent** background, PNG (not JPEG). Stone/busy backgrounds that share colors with the
character are much harder to key cleanly.

## Battle-scene fighters (`battle/`)
Drop a full-body sprite as `battle/<characterId>.png` (preferred) or `battle/<classId>.png`. It
replaces the programmatic fighter in the combat arena and is **animated by the game**: it lunges and
tilts on the strike, pops + flashes white on impact, and (for lords) gets a low-HP ember aura.

**Draw them in side profile FACING RIGHT** (the player always stands on the left facing the enemy on
the right; the game mirrors automatically for the enemy side). Full-body, feet at the bottom, on a
**removable background** (grass / solid-green / transparent). Per-character `flip:` in `BATTLE_META`
(in `index.html`) mirrors the art if you draw it facing left.

### Attack sheets (the arm actually swings)  ← recommended
Instead of one pose, draw a **horizontal row of frames** — this makes the arm/sword swing frame by
frame during combat. Recommended 4 frames, equal width, in this order:
`0 idle · 1 wind-up (arm/blade raised back) · 2 swing (arm forward-down) · 3 hit (follow-through)`.
The game picks the frame from the strike phase automatically. Draw the character **weaponless** with
an empty gripping hand (the weapon is a separate layer, below). Register in `BATTLE_META`:
`lyra:{ cols:4, frames:{idle:0,windup:1,swing:2,hit:3}, flip:false }`. `BATTLE_META` may be keyed by
**`<classId>`** too (e.g. `brigand`), so every generic enemy of that class animates its attack; a
per-character key still wins. **Author facing right** (`flip:false`) — the game mirrors the defender side.
`flip:true` only if drawn facing left. Keep any glow/spell FX a colour **other than the green key**.

### Swappable weapons (`weapons/`)
Draw one pixel weapon per weapon-ID: `weapons/iron_sword.png`, `weapons/killing_edge.png`,
`weapons/fenrir.png`, … (IDs are the `WEAPONS` keys). Draw the weapon **pointing right, blade toward
the right, grip at the left end**, on a removable background. The game shows whichever weapon the
unit has equipped, socketed into the hand and swung through the frames. The hand position for each
frame is set per-character in `BATTLE_META` via `hands:[{x,y,a}, …]` (one entry per frame; x/y are
fractions of the sprite, a is the weapon angle) — drop your art in and the assistant calibrates
these anchors to it in one pass.

## Cache-busting when you replace art
Overwriting a file in `assets/` doesn't automatically refresh in the browser (it caches by
URL). After the assistant reprocesses assets, the `ASSET_VER` constant in `index.html` is
bumped so everything reloads. If you swap a file yourself, hard-refresh with **Ctrl+Shift+R**.

## Notes
- The game stays fully offline — images load from this folder with no network.
- HP bars, faction shape badges, boss stars, pins, and acted-graying are drawn **on top of**
  your art automatically, so gameplay readability is preserved.
- Two placeholder test images ship in `tokens/lyra.png` and `icons/knight.png` — replace or
  delete them (deleting simply restores the generated art).
- Want to go back to a single self-contained file? Convert a PNG to a base64 data-URI and
  paste it into the `ASSET_DATA` table in `index.html` (search "SECTION 11.7") — same keys,
  e.g. `'tokens/lyra.png':'data:image/png;base64,...'`.
