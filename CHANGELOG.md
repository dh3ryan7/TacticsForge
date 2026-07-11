# Changelog

## [M0] Design & scaffold
- Wrote DESIGN.md (architecture, formulas, milestones).
- Single-file `index.html` shell: CSS UI, canvas, HUD, dialogue/title/world/modal scaffolds.

## [M1] Vertical slice — one chapter end to end (verified)
- Core engine: seedable RNG + 2RN hit, Web Audio SFX.
- Data tables: terrain, weapon & magic triangle, 35 weapons/staves/items, 11 skills, 28 classes with caps/promotions/movement types.
- Unit model: per-class bases & growths, derived stats, weapon ranks, equip, EXP, level-up, promotion.
- Combat module: GBA-authentic damage/hit/avoid/crit/AS-doubling, weapon triangle, effective damage, skill procs (Sol/Luna/Pavise/Vantage/Wrath/Adept/Renewal/Charm/Lethality), supports, terrain, EXP/staff.
- Pathfinding (Dijkstra by movement type), move/attack/threat ranges, fliers ignore terrain.
- Enemy AI: action scoring (kill potential, triangle, terrain, target value, self-preservation); behaviors aggressive/guard/boss/healer; pathfinding approach.
- Renderer: camera, programmatic terrain & unit tokens, HP bars, overlays, tween/particle/damage-number system, screen shake, crit flash, portrait generator.
- Battle controller: player/enemy/ally phases, cursor + selection state machine, action menu (Attack/Staff/Talk/Trade/Item/Seize/Wait), forecast panel, target select, undo move, objectives, win/lose, reinforcements.
- Scenes: dialogue runner w/ portraits & typewriter, title, world map, prep/deploy, inventory & convoy management, results, game-over/retry, options, how-to-play.
- Save/load: file export/import (.tfsave), localStorage autosave/continue, mid-battle resume.
- QA harness `window.TF`: headless AI-vs-AI battle simulation; `R.instant` fast-forward.
- Chapter 1 authored (Rout) with story dialogue; map redesigned for a turn-1 safe buffer & deep bridge chokepoint.

### Verified in M1
See TESTING.md. Built & ran in a real browser (no console errors); validated pathfinding,
forecast, combat, promotion, weapon triangle, effective damage, supports, talk-recruit,
full enemy-phase AI, real select→move→attack flow, and 200-turn stability with no soft-lock.

## [M2] Progression systems (folded into the engine, verified)
- Promotion via Seals (Lv10+) from prep, convoy, and in-battle Item menu.
- Inventory management + shared convoy + stat boosters + weapon equip/trade.
- Weapon-rank growth with use; per-unit growth-rate level-ups with stat-roll display.

## [M3] Full campaign
- Six connected chapters covering every objective type: Rout, Seize, Defend, Escape/Escort,
  Survive, and Seize-throne/Boss finale; rising difficulty; reinforcement waves; village rewards.
- Narrative: lord (Lyra), 12 recruitable units, villain arc (Varkas + Morwen), opening & ending,
  pre/post-battle dialogue with generated portraits & typewriter text.
- World map / chapter select with progress, army management, and replay.
- Recruitment: story `joins` (Roland), talk-recruits (Bryce, Mira, Dorian, Finn), and a
  mid-battle defecting flier (Aria).
- Support pairs (auto-linked by template) with bonuses + support conversations at C/B/A.
- Escort/escape logic: escortee death = defeat; lord on escape tile wins.

## [M4] Polish & accessibility
- Colorblind-safe faction badges (triangle = ally, square = enemy, diamond = NPC) in addition to colour.
- Title screen, how-to-play panel, options (sound/danger-zone), pause/field menu, restart-chapter.
- Screen shake + crit flash + floating damage + death fade + level-up panel juice.
- Danger-zone overlay default option; immediate info-card on battle start.

## [M5] FE-style battle scene (combat animations)
- Combat now cuts to a side-view **battle arena** (like the GBA Fire Emblem games), then returns to the map.
- Terrain-themed backdrops (meadow/forest/fort/water/mountain) with parallax hills, ground texture, and motifs.
- Programmatic animated **chibi fighters** built from shapes, colored by faction + each character's portrait
  palette, with class-specific weapons (sword/lance/axe/bow/tome/staff) and helmet/hood/circlet/wing headgear.
- Full strike choreography: wind-up → dash-in melee swing (or nocked **arrow** / cast **spell orb** for ranged/magic)
  → impact. Misses trigger a **dodge hop**; hits flash the target, drain the HP bar, and spawn floating damage.
- **Critical hits**: zoom-in, white flash, red vignette, heavy screen shake, big "pop" damage number.
- EFFECTIVE / skill-proc (Sol, Luna…) / heal labels, death **collapse-and-fade**, and intro/outro fades.
- FE-style HP panels (name, class, Lv, weapon, ticking HP gauge with segment marks) for both combatants.
- Default **on**, with an Options toggle ("Battle animations") that falls back to the quick on-map effects.

## [M5.1] Battle-scene refinement pass
- **Hit-stop**: the action freezes for ~70ms on a hit / ~130ms on a crit (with the frame still rumbling) — the single biggest game-feel upgrade.
- **Per-class attack motions**, dispatched by weapon: swords/axes do windup→swing (axes heavier, with extra shake); **lances thrust** straight forward; **cavalry charge** further; **bows** draw the string back then loose; **mages** raise their hands as a glow builds, then cast.
- **Per-element spells**: Fire = flying fireball → ground flames; Thunder = a lightning bolt struck from above; Light = a radiant pillar; Dark = a swirling purple vortex.
- **Weapon trails**: a fading motion-blur ribbon follows the blade through melee swings.
- **Knockback** on the struck unit, scaled up on crits.
- **HP "damage ghost"**: the lost HP chunk shows as a lagging white trail before settling (FE-style).
- **Crit close-up**: stronger zoom toward the attacker, white flash, red vignette, and radial speed-lines.
- **Multi-slash flourish** for myrmidon/swordmaster-type units and on crits; **dodge-hop** on a miss.
- **Dramatic death**: white flash + particle burst + knockback collapse-and-fade.
- Fighters got stance/stride shifts, cape sway, a polished bow with a nocked arrow, and clearer weapon art.
- New synthesized SFX: weapon whoosh, bow draw/release, spell charge, and per-element cast sounds.

## [M5.2] Battle-scene cinematics
- **Terrain platforms**: each combatant now stands on a platform matching *their own* map tile — stone parapet on a fort, grassy mound + brush in forest, rocky crag on a mountain, wooden planks on a bridge, grassy field by default.
- **Camera push-in on engage**: the scene cuts in slightly zoomed and pulls back to frame both fighters as they take stance.
- **Boss intro flourish**: the first time you fight a named commander, a red banner sweeps across with their name and an ominous stinger (shown once per boss).
- **Low-HP tremble**: badly wounded fighters breathe heavier and shake while they can still stand.

## [M6] Mouse usability & UI refinement
- **Fixed the "clicks don't work" bug**: the unit info card overlapped the bottom-left tiles and was
  swallowing clicks meant for units beneath it. It is now `pointer-events:none` (click-through).
- **Persistent HUD buttons** (top-right): **End Turn**, **☰ Menu**, **⚠ Danger** — the game is now fully
  playable with the mouse alone, no keyboard required. Buttons grey out on the enemy phase.
- **One-click attacking**: in target mode, click a foe to attack, hover to preview its forecast, or click
  away to go back. The forecast panel also has explicit **Attack / Back** buttons (and **Heal / Back** for staves).
- **Click off an open menu** now cancels it (like right-click/Esc).
- Attacking a foe directly now pre-selects *that* foe in the forecast (not just the first in range).
- **Redesigned stats card**: faction-colored class chip, name/level/EXP, big HP, an 8-tile stat grid,
  a weapon line with a weapon-type color dot, and skill tags — clearer and more readable.

## [M6.1] More UI polish
- **Roster column** (right edge): a clickable chip per deployed unit (class glyph, name, HP bar) — click to
  jump the camera and select that unit, hover to inspect it, with acted/selected states shown. Auto-hides
  during the battle scene, dialogue, and cutscenes. (Every map is 16 wide, so it sits in the margin and
  never covers the board.)
- **Passive hover forecast**: with a unit selected, hovering a reachable foe shows the full combat preview
  (damage, hit%, crit%, doubling, both directions) without committing — just like FE — and hides when you move off.
- Bigger action-menu / list targets for easier mouse clicking.

## [M6.2] Menu click reliability
- **Fixed a real overlap bug**: opening **Item**/**Trade** then **Back** left the item panel (higher z-index)
  sitting on top of the action menu, so clicks landed on the invisible panel instead of menu rows like **Wait**.
  Menus now hide any other open panel before showing, and entering Attack/Staff targeting clears them too.
- Action menu no longer rebuilds its DOM on hover (which could drop an in-flight click); it just re-highlights.
- Bigger action-menu targets; click isolation on menu rows.
- Added a **build version stamp** ("build v1.3") on the title screen so it's obvious whether a copy is current.

## [M7] Aggressive AI + cooler characters
- **AI attacks far more reliably.** The old decision gate refused any attack scoring below a threshold,
  so enemies often declined winnable trades and looked passive. Now an enemy attacks whenever it can deal
  real damage (or score a kill) and the move isn't pure suicide-for-nothing — and "guard" units spring as
  soon as you come within their reach. In a clustered test, 6 of 7 enemies chose to attack (the 7th was
  repositioning to reach). It still focuses the best target (wounded/squishy/kills) and avoids throwing
  its life away for a scratch.
- **Cooler battle-scene characters (class-distinct bodies):**
  - **Cavaliers/Paladins** ride an animated **warhorse** (galloping legs, mane, tail, faction barding).
  - **Pegasus/Falcon Knights** ride a **winged pegasus** that hovers with flapping wings.
  - **Mages/Sages/Clerics/Bishops** wear flowing **robes** instead of legs, with a hood/hat and tome glow.
  - **Archers/Snipers** carry a **quiver of arrows** on the back.
  - **Knights/Generals** are bulkier with bigger pauldrons; all classes got gradient-shaded armor, face
    shading, and a two-tone cape for depth.

## [M7.1] Individual characters & boss designs
- **Bosses now look the part.** Commanders use their portrait palette in the battle scene (Varkas in his
  blood-red crown, Morwen in her dark hood, Garrok with his orange trim) and radiate a pulsing **red aura**.
- **Per-enemy variety**: generic foes get varied hair/skin (by unit id) and class-appropriate headgear, so a
  squad of bandits isn't a row of clones — while named recruits/lords keep their authored colors.
- **Map tokens read by movement type**: cavalry tokens get a little **mount base + legs**, fliers get
  **wings**, so you can spot horses and pegasi at a glance on the board.
- Added a portrait for Aldric (the chancellor) and Captain Vorn.

## [M7.2] Critical AI turn bug
- **Enemies now act every turn, not just turn 1.** `runFactionAI` skips units whose `acted` flag is set and
  set it on all enemies at the end of their phase, but only *player* units were being reset at the start of a
  turn — so from turn 2 on, every enemy was still flagged "acted" and got skipped. The phase runner now clears
  `acted` for its faction at the start of every enemy/ally phase. (The headless sim had masked this because it
  used its own loop that reset the flag.) Verified: enemies pre-flagged `acted=true` still attack after the fix.

## [M8 / v1.5] Multi-agent pass: cleanup, stat screens, test loadouts
Built with a 4-agent workflow (cleanup audit, item design, stat-screen build, improvement review);
all outputs integrated in a single verified pass (55/55 patches applied, zero failures).

- **Codebase cleanup (28 patches):** removed dead functions (`expToNext`, `isFlier`, `weaponRange`,
  `placedRosterEnemy`), no-op statements (`SFX.move&&0`, empty if-blocks), unused variables
  (`wasLast`, `wasScene`, `lv`), the vestigial gold system (`G.gold`, `#goldText`), orphaned/duplicate
  CSS rules, a dead `itemmenu` state test, and an always-true defend guard. Fixed two real bugs:
  the start-of-turn heal floating text could show the wrong amount (computed after clamping), and the
  escort defeat message typo ("you sworn"→"you swore"). `showLevelUp` now takes a named `gains` param.
- **Stat screens (new):**
  - **Class Compendium** — browse all 28 classes grouped base/promoted: movement type, MOV/CON, weapon
    types, class crit/avoid, promotion path (with the exact seal named, clickable to jump), traits, and
    base stats vs caps vs growth% as bars. Open via title menu, world-map "Class Guide", the battle menu,
    or the **C** key.
  - **Unit Report** — FE-style inspect for any live unit: HP/EXP bars, all 8 stats as bars against class
    caps (capped = gold, boosted = green), growths (player units only), weapon ranks with progress-to-next,
    inventory with EQ badge/uses, skills with descriptions, and support ranks with points-to-next.
    Open via **C** on a unit, right-click a roster chip, "Info" in the unit list, "Inspect" in army manage,
    or the battle menu.
- **Test loadouts:** all 12 characters now start with 4-5 items covering every system — weapon tiers,
  killer/crit weapons (Killing Edge, Wo Dao, Killer Lance/Bow), effective weapons (Armorslayer, Hammer,
  Horseslayer), 1-2 range (javelins/hand axe/tomes), 2-3 range (Longbow), full staff kit (Heal/Mend/Physic),
  consumables, and Finn's door key. The convoy starts with a 20-item kit: all 6 promotion seals, 6 stat
  boosters, elixirs, silver weapons, and light tomes for post-promotion testing.

## [M9 / v1.6] Music, in-combat stats, and class character models
Built by a 5-agent workflow (music engine, combat-stats/log, and three model artists each owning a
disjoint class set via the new `BA.classBody` per-class renderer dispatcher); integrated in one pass
(30 patches, 1 predicted anchor collision merged by hand).

- **Procedural chiptune music (Web Audio, no assets):** five looping tracks — noble *title*, marching
  *map/player phase*, tense *enemy phase*, driving *battle arena*, ominous *boss* — played by a
  lookahead scheduler over square lead / triangle bass / noise percussion, with ~0.25s crossfades,
  autoplay-policy unlock on first input, a Music toggle in Options, and on/volume persisted to
  localStorage. Victory/defeat hand off to the existing jingles.
- **Combat stats during combat (GBA-style):** the battle-scene panels grew to show **HIT / DMG / CRT**
  for both sides (×2 marker when doubling; em-dashes when a side can't counter), captured *before*
  combat resolution so broken weapons can't skew them. Player is always the left panel.
- **Combat log:** every battle records turn/phase headers, each strike ("Kael → Archer: CRIT 36!"),
  procs, deaths ("☠ Archer falls"), heals, EXP and level-ups, and reinforcement notices into a
  scrollable, color-coded panel — toggled with **L** or the new **≡ Log** HUD button.
- **Class character models:** all 11 battle-scene archetypes replaced with distinct designs —
  regal coat-and-cuirass **Lord**; bandolier duelist **Mercenary**; hulking bare-armed **Axe** fighter;
  masked **Thief/Assassin**; plumed kettle-helm **Pikeman** with mail rows; wall-like **General**
  (tower pauldrons, glowing visor slit); hooded **Ranger** with fletched quiver that leans into the
  draw; rune-robed **Mage** with orbiting cast-motes; stole-and-cowl **Cleric**; and proper stirrup-
  posture **Cavalry/Pegasus riders** with streaming scarves. Each reacts to swing/lunge/draw/cast
  animation state and keeps the shared shoulder/head anchors for the weapon arm and hit flash.

## [v1.6.1] Animation crash-proofing
Investigated a report of walking + battle animations disappearing. Frame-by-frame verification of
v1.6 (manual-pumped frames in a headless window) shows both work end-to-end: walk tween interpolates
smoothly, and a full arena combat runs fade-in → windup → dash → impact (with live HIT/DMG/CRT
panels) → HP drain → outro → clean handback with zero errors. However, the audit exposed a real
fragility matching the reported symptom class:
- **The rAF loop had no error guard** — a single exception in any draw call would permanently kill
  the animation chain (walking AND battle scenes) while the DOM UI kept half-working. `loop()` now
  catches per-frame errors, logs them, and keeps the chain alive.
- **`BA.play` is now wrapped** in performAttack — if the battle scene ever throws mid-fight, combat
  recovers (restores HUD, clears hit-stop, toasts a notice) instead of soft-locking on 'animating'.

## [M10 / v1.7] Ten-agent pass: range pins, anim speed, full supports, Hard mode+, docs
A 10-agent workflow (4 adversarial animation bug-hunters, 4 builders, balance analyst, docs auditor);
5 builders/auditors completed before the session's subagent quota capped the hunters/balance (they can
be resumed later — the workflow caches completed agents). Integrated in one pass (37 patches) plus one
integration-ordering fix (support-convo assignments must run after the base literal) and hand-built polish.

- **Enemy range pins (chosen update):** click any enemy (or press T) to pin its attack range in
  **orange**, persisting across your whole turn while you plan; pin multiple enemies; a marker shows on
  pinned foes; pins auto-clear when they die. The red danger-zone toggle (D) remains independent.
- **Animation speed & persistent options:** Options now has **Anim speed 1×/1.5×/2×**; holding
  **Shift/Space fast-forwards the enemy phase (3×)** without affecting your own inputs; sound/battle-anims/
  danger-zone/speed settings persist across sessions.
- **Support conversations complete:** all **8 pairs** now have full C/B/A arcs (15 new scenes from the
  content agent + the Lyra–Kael lord arc hand-written), each with a build from banter to bond.
- **Hard mode identity:** the dormant **Pursuit** skill now works (follow-up on any AS lead); on Hard,
  bosses gain a signature skill (Garrok gets Wrath, etc.), promoted generics get sharper, and every
  chapter fields **one extra aggressive enemy** via a data-driven `hardExtra` hook.
- **In-combat stat cues (hand-built):** the arena HIT/DMG/CRT strips now show the **weapon-triangle
  arrow** (▲ advantage / ▼ disadvantage), tint **DMG orange when effective**, **CRT red when ≥20%**, and
  **HIT green when ≥90%** — the whole matchup readable at a glance mid-fight.
- **Docs refreshed** (11 surgical patches): README controls/features, DESIGN architecture (battle scene,
  MUSIC, classBody dispatcher, stat screens), skills list, milestone history, and a new
  "Implemented vs intentionally deferred" section.

## [M11 / v1.8] Crit cinematics, branching promotions, promotion cutscene
One workflow agent delivered the killer-weapon loadouts (12 verified patches); the other three agents hit
the monthly subagent spend cap, so the crit animation, branching promotions, and promotion cutscene were
built inline by the lead.

- **Crit cinematics:** before a critical strike, a **cut-in interstitial** — letterbox bars snap in, a
  diagonal accent-colored banner sweeps across with the attacker's name and light streaks, and a rising
  stinger plays; the impact adds a **double shockwave ring**, **8 flying shards**, and **ground cracks**
  under the target, with longer hit-stop (190ms) and heavier shake — on top of the existing zoom, flash,
  vignette, and speed-lines.
- **Killer weapons everywhere (crit testing):** Lyra +Killing Edge, Garrett +Killer Lance, Roland/Bryce/
  Dorian/Finn killer swaps, and a new **Rune Edge** killer tome (30 crit anima) for Tobin; Garrok, Rhys,
  and CH1's aggressive brigands carry Killer Axes so incoming crits happen too.
- **Branching promotions:** every starter class now has **3 promotion options** (Mercenary→Hero/Vanguard/
  Duelist, Cavalier→Paladin/Dragoon/Bow Knight, Pegasus→Falcon/Storm Knight/Valkyrie, …), backed by
  **8 new classes**: Vanguard, Duelist, Marshal, Dragoon, Bow Knight, Valkyrie, Rogue, Storm Knight —
  full caps/bases, Compendium lists all three paths as clickable links (36 classes total).
- **Promotion cutscene:** using a seal opens a **"Choose a destiny"** picker (3 paths with movement,
  weapons, blurb, and key caps; Cancel keeps the seal), then plays a class-change scene — the unit's
  actual fighter model stands under a descending light pillar, whites out, and **emerges as the new
  class's model** with gold rings, rising sparkles, and the class-name reveal, before the stat-gains panel.
- **Seals in hand for testing:** every eligible character now carries their matching seal (Hero Crest,
  Knight Crest, Orion Bolt, Guiding Ring, Elysian Whip, Master Seal) alongside the convoy's full set.

## [M12 / v1.8.1] Three-artist pass: map tokens, Lord showcase, Knight showcase
Three dedicated art agents, each delivering a pure override (no anchor conflicts).

- **Chibi-bust map tokens** (replaces the flat capsules): faction-armored shoulders and pauldrons with
  highlight gradients + accent rivets, cloth tabard with accent stripe, layered two-tone hair with jaw
  shading, class headgear hints (helm for armored/mounted, hood for casters, wing clip for fliers), a
  **weapon silhouette over the shoulder** matching the equipped weapon (sword/lance/axe/bow/tome/staff),
  rim-light on the facing side, and a subtle idle bob for units that can still act. Every functional layer
  preserved: HP bars, colorblind shape badges, boss star, pin markers, recruit heart, mount/wing hints,
  acted-graying, death fade.
- **Lyra, showcase model** ("the last ember of Valden"): double-layer royal cape (badge outer, satin
  accent lining with sheen) that ripples in the wind and streams back on a charge; cinched engraved
  cuirass with gold filigree and a white swan crest; layered flowing hair + glinting circlet; a golden
  **ember aura with rising sparks that intensifies below half HP** and burns brighter as Great Lord.
- **The Knights, showcase model** ("the anvil"): widened segmented plate wall with rivets and a tabard
  panel, twin tower pauldrons (spiked for Generals, crowned + a **waving battle-standard pennant** for
  Marshals), piston legs with wedge sabatons that slam wide on the charge, and a **pulsing faction-colored
  visor slit** that flares in combat.
- **Bug fixed (latent since M7.1, exposed by the new art):** `enemyPort()` used a signed shift (`h>>4`)
  for the hair index — negative for large uid hashes → `hair: undefined`. The old flat token silently
  swallowed the invalid color; the new one shaded it and threw. Fixed with an unsigned shift + defensive
  fallbacks. (The error-guarded loop from v1.6.1 contained the damage exactly as designed.)

## [M13 / v1.9] Unique class icons + promotion-scene bug fixes
Both agents for this pass died at the monthly subagent spend cap mid-run, so the work was
built inline by the lead.

- **Every class icon is now unique on the map.** A per-archetype identity layer on the chibi-bust
  tokens: Lord (gold circlet with glinting gem, swan collar, cape edge) · Mercenary-line (accent
  headband with flying tails, bandolier) · Soldier (kettle helm + plume) · Fighter (wild spiked hair,
  bare shoulder, fur trim) · Archer (raised hood, quiver fletchings) · Mage (wide-brim pointed hat —
  dark hood for dark mages — with an orbiting rune) · Cleric (cowl + gold halo) · Cavalry (plumed
  half-helm, cheek guard, saddle blanket) · Knight (full-face helm with pulsing faction visor slit,
  oversized pauldrons, crest ridge — no visible face) · Pegasus (silver winged band, fluttering scarf)
  · Thief (face mask, spiky hair, dark scarf, dagger held low). All functional layers preserved.
- **Bug: world-map promotions played an invisible cutscene.** The `#world` DOM overlay covers the
  canvas, so promoting from Manage Army showed a frozen screen for ~3s. The chooser now hides the
  world screen during the cutscene and restores it before the stat-gains panel; in battle it also
  clears the HUD/roster/log/topbar so the scene plays clean.
- **Bug: input could leak over the cutscene** — pressing `C` (or other keys) during it opened modals
  on top. All keyboard input is now swallowed while the class-change scene plays.
- **Bug: anim-speed desync in the crit cut-in** — the banner's timer ran on real time while its
  motion was speed-divided, so at 2× it lingered into the strike. Its duration now scales too.

## [v1.9.1] Bug: equipped weapon was silently overridden on attack
Manually equipping a weapon in the Item menu worked, but starting an attack re-picked the
"best" weapon by raw might and equipped that instead — so a selected Killer Lance (Mt 10)
lost the tie to Steel Lance (Mt 10, earlier in inventory) and the crit build never fired.
Fix: the attack flow and the hover forecast now **respect the player's equipped weapon**
whenever it can reach the target, falling back to another usable weapon only when the
equipped one is out of range (e.g. a 1-range killer vs a target at range 2 still auto-uses
the Javelin). AI weapon optimization unchanged.

## [v1.9.2] Roster at Lv10 (promotion testing)
All 12 characters (and the talk-recruit spawns) now start at level 10 with stats scaled to
match, so every promotion seal is usable from the first turn of a new game.

## [M14 / v1.9.3] Every weapon has its own look in the combat arena
A dedicated art agent built a `WEAPON_ART` table covering all **36 weapons** — fighters now
visibly hold the specific weapon they attack with: slim rapier vs broad steel vs the curved
**Killing Edge with crimson edge-shimmer**; blue-steel chisel Armorslayer; white-sheen Wo Dao;
glowing Silvers; Lyra's **gold Valden Blade with blue gem pommel**; dart Javelin, barbed red
**Killer Lance**, hooked Horseslayer; compact Hand Axe, jagged **Killer Axe**, and a Hammer
that's finally a **blunt maul**; taller Longbow and red-tipped recurve **Killer Bow** (draw-string
animation preserved); per-school tome covers with sigils (flame/bolt/rune/sun/void); and
distinct staff orbs (blue Heal, green Mend, **winged gold Physic** — staff-only healers now
show their actual staff). Motion trails track each weapon's true tip length; unknown ids fall
back to the generic per-type look.

## [M15 / v2.0] Per-weapon projectiles & impacts + normal level curve restored
- **PROJ_ART**: projectiles and impact effects now match the weapon, wrap-and-delegate over the
  stock effects (double strikes, Adept procs, and Vantage counters preserved; unstyled weapons
  unchanged). Arrows per bow (heavy steel head, **red-fletched Killer Bow with a red trail**,
  long Longbow shafts, **twinkle-glinting Silver arrows**); Elfire as a larger fireball with
  orbiting embers; Thunder vs Lightning bolts (thickness/color/forks); **Rune Edge fires a spinning
  rune square** trailing rune dots; Shine's pillar bursts with radiating rays; **Fenrir hurls a
  void bolt — a black comet with violet corona and wisps that implodes on arrival**; staff heal-ring
  tints per staff. Melee impact identity: red-tinted sparks for Killers/Killing Edge, **white glint
  bursts for Silvers/Wo Dao**, gray dust chunks for the Hammer, blue-white metal shards for the
  Armorslayer/Horseslayer, gold motes for the Valden Blade.
- **Level curve restored** after the promotion-testing build: all 12 characters and the talk-recruit
  spawns are back at their original levels (Lyra 1, Garrett 6, …). Seals and killer weapons remain
  in inventories.

## [v2.0.1] Thrown weapons actually fly
User report: "no difference for the javelin." Root cause: the battle scene routed ALL lances
(and axes) to the melee thrust animation regardless of engagement range — a javelin at range 2
never left the wielder's hand. Now: the scene stores the engagement distance, and 1-2-range
lances/axes at range 2 use a new **throw animation** — windup, hurl, the in-hand weapon vanishes,
and the actual weapon (styled from WEAPON_ART) **flies across the arena**: javelins point-first
along an arc with a motion streak; hand axes spin end-over-end. Range-1 attacks still thrust/swing.
Verified: flight positions tracked across frames, arrival resolves combat, range-1 routing
unchanged, hand-axe spin observed, full sim sweep clean.

## [M16 / v2.1] Custom art pipeline — bring your own PNGs
The player can now hand-author art without touching code: drop transparent PNGs into
`assets/` and they override the generated art, per piece, with automatic fallback.
- `assets/tokens/<characterId>.png` — a character's map token
- `assets/icons/<classId>.png` — the map token for a whole class + the class icon in the
  roster bar and info card
- `assets/portraits/<characterId>.png` — dialogue portraits
- `assets/battle/<classId>.png` — battle-scene standees (animated weapon arm/effects still play)
HP bars, faction shape badges, boss stars, pins, and acted-graying are drawn on top of custom
art so gameplay readability is preserved. `ASSET_DATA` accepts base64 data-URIs for those who
want to stay single-file. Ships with two placeholder test images and `assets/README.md`
documenting names, sizes, and all character/class IDs. Verified: image tokens route per
character → per class → generated fallback; portraits/standees fall back cleanly; sims clean.

## [v2.1.1] First user art landed + pipeline polish
The player added hand-made pixel portraits for Lyra and Garrett. Pipeline fixes from that
first real use: renamed `Garret.png`→`garrett.png` (ids must match exactly), user portraits
now crop anchored to the top (tall art no longer clips heads), and **all user-art slots
preload at boot** so the very first dialogue line shows custom art instead of falling back
once per session.

## [M17 / v2.2] Animated walk sheets — Lyra's hand-made sprite is in
The player supplied a 6×4 walk sheet for Lyra (2814×1536, grass background baked in). Built a
stdlib PNG pipeline (decode/unfilter, chroma-key the grass, clear the gray grid lines via a
per-frame border band, re-encode) producing a transparent `walk/lyra.png` + a tight-cropped
front-idle `tokens/lyra.png`. The map renderer gained **animated sheet support**: registered
sheets (`SHEETS` table: cols/rows/facing-row map/mirror) draw the facing-matched walk cycle
while a unit moves (down/up/left rows; right mirrored) and the idle frame at rest; facing is
tracked per path segment in `animateMovePath`. Priority: walk sheet → character token → class
icon → generated art. Verified: facing flipped right→up across an L-shaped move with frames
advancing, clean idle return, sims clean.

## [v2.2.1] Kael: portrait + animated walking sprite from a hostile source sheet
Player-supplied art: `portraits/kael.png` (wired automatically) and a labeled reference sheet
on a stone background (dark masonry ≈ his hair/armor palette — the worst case for color keying).
Extraction took a multi-technique pipeline: thin-separator band detection (96/703/1311/1956),
border flood-fill with an outline barrier, masonry/mortar color families, edge-scans that tunnel
thin mortar but stop at hair-mass/steel/saturation, a surgical wall-rect clear with protected
head/sword regions, largest-component filtering, and a final stats-guided blob pass. Result:
clean 3×4 walk sheet (530×604 frames) with a TRUE right-facing row (no mirroring) + tight token.
Added per-sheet gait sequences (`seq`) — Kael walks a proper 4-beat walk1→stand→walk2→stand.
Trace remnants (1-2px at map scale) remain near his hair where wall pixels exactly matched it.
Verified: sheet routes, right→up move animates with his real right row, sims clean.
Lesson for future sheets: grass/green or transparent backgrounds key perfectly (like Lyra's);
stone + JPEG (Garrett's pending re-export) fight every technique.

## [M18 / v2.3] Crisp HD sprite rendering + three more walking heroes
The player chose "keep the detailed style, just make it sharp" for their AI-generated character
art. Two things shipped:
- **Crisp rendering pipeline.** The map tokens/walk sheets were being smooth-shrunk from ~500px
  sources down to a 37px tile every frame (image smoothing on) — the cause of the soft, washed
  look. Now every user sprite is **pre-downscaled offline to 48px frame height with a high-quality
  alpha-weighted box filter**, and drawn **1:1 with `imageSmoothingEnabled=false`** (a new
  `SPRITE_H=48` constant governs both), so there's zero runtime smearing. On-map sprites render at
  ~1.2x tile (slight HD-2D overhang) to show the detail. Added `ASSET_VER` cache-busting to the
  asset loader so overwriting an art file actually refreshes instead of serving the stale cache.
- **Garrett, Tobin, Elwyn now walk.** Processed their supplied sheets: Garrett's green-screen sheet
  (bright-chroma key + global sliver clear + mirror his left row for "right", since the generator
  drew "east" as a rear view); Tobin's and Elwyn's mid/light sage-green sheets needed a calibrated
  per-sheet green key (g>r+18 & g>b+15) and fixed geometric panel-A splitting (the auto-detector
  failed on sage, keeping the label text and dropping the wizard). Elwyn's white robe and olive
  stole survived the key. All three registered as 3-row (down/up/left, mirror right) with a 4-beat
  gait sequence.
- Verified: 5/5 walk sheets load at correct downscaled sizes, all route + draw without error, a
  full board renders with the party correctly placed/sized, walk animation cycles facings + mirror,
  and the 6-chapter sim sweep passes.

## [M19 / v2.4] Lyra's battle-scene art, animated on the strike
The player supplied a full-body battle illustration of Lyra (`battle/lyra.jpg`, grass background +
a stray corner token). Processing (in-browser, since no JPEG decoder on the box): jpg→png, flood
chroma-key the grass from the borders, largest-connected-component to drop the corner token and the
sparkle, tight bbox crop, box-downscale → a clean transparent `battle/lyra.png` (138×230).
Battle-scene wiring:
- **Per-character battle standees.** `drawFighter` now prefers `battle/<characterId>.png` over
  `battle/<classId>.png`, and preloads character battle art at boot.
- **`BA.drawStandee`** drives the image with the existing strike choreography instead of drawing it
  flat: the art is **mirrored to face the enemy** (authored facing-left → +x); `f.arm` adds a
  **swing tilt** (windup tips back, chop tips forward); impact adds a **scale-pop + white hit-flash**
  (via a cached silhouette mask); lunge/lean/idle-bop already applied by the fighter transform carry
  through; a **ground shadow** and Lyra's **low-HP ember aura + rising sparks** round it out. The
  blade trail works (`f._melee`/`f._tip` set for the standee).
- **No double weapon.** The programmatic `drawArm` and the phantom-torso hit-flash are skipped for
  image standees (their art already includes the weapon).
Verified: standee loads (138×230), routes as Lyra's battle sprite, renders across idle/windup/chop/
impact without error, a real end-to-end combat plays clean, and the 6-chapter sim sweep passes.
Note: the stray `battle/24ea3a0c-….png` (a different blue-haired lord) and the source `battle/lyra.jpg`
are ignored by the loader (wrong name / not .png).

## [v2.4.1–2.4.2] Battle-art facing fix + attack-sheet/weapon pipeline
Feedback on Lyra's battle sprite: facing was wrong and the arm didn't move. Honest cause — a single
front-facing illustration can't turn sideways with a flip, and a flat image has no frames for the arm
to swing. Fixes + groundwork for player-authored battle art:
- **Facing is now a per-character toggle** (`BATTLE_META[id].flip`); Lyra set to flip:false.
- **Attack-sheet playback:** `battle/<id>.png` may be a horizontal row of frames; `BATTLE_META` gives
  `cols` + a phase→frame map (`idle/windup/swing/hit`). `drawStandee` picks the frame from the live
  strike phase (arm angle + impact flash), so a drawn arm/sword swings frame-by-frame. Single-frame
  art still works unchanged; sheet bodies get a gentler body-tilt since the frames carry the swing.
- **Swappable weapon layer:** `weapons/<weaponId>.png` is drawn socketed to a per-frame hand anchor
  (`BATTLE_META.hands:[{x,y,a}]`), so the arena shows the actually-equipped weapon (Iron Sword vs
  Killing Edge vs Fenrir) held and swung; weapon PNGs preload at boot.
- Verified with synthetic art: phase→frame maps idle/windup/swing/hit exactly, multi-frame + weapon
  draw path clean, Lyra single-frame unchanged, 6-chapter sim sweep passes.
Player chose to draw side-profile attack sheets + separate weapons; `assets/README.md` documents the
exact format. Hand anchors get one calibration pass against the real art when it lands.

## [v2.4.3] Lyra winds up & swings from her single image
Feedback: the battle art was "just an image," wanted a real arm raise + swing. Tried auto-rigging
(cut the sword into a layer + pivot at the grip) — it fails on this two-handed FRONT pose: the blade
only half-separates and there's no image data behind the arms, so the rotated sword looks broken.
Verified and rejected. Instead, single-frame standees now do a **big wind-up/chop of the whole body
around the planted feet** (swing ×0.34, pivot low): the body coils back so the blade visibly raises,
then drives forward on the chop with the lunge + impact flash. It's the most convincing swing a flat
image can do. True independent arm articulation still needs frames — even 2–3 (or a separate arm
layer), which plug straight into the attack-sheet playback already built in v2.4.2.
Verified: real combat plays the wind-up/swing clean, 6-chapter sim sweep passes.

## [M20 / v2.5] Lyra: real AI-generated frame-by-frame sword swing
The breakthrough on "make her arm actually move." Drove **PixelLab.ai** live in the user's browser
(via the Claude-in-Chrome extension): registered Lyra from her text description (Sidescroller / 64px /
8 directions, a strong likeness — auburn braid, circlet, red scarf, leather-over-green, longsword),
then generated a **Custom Animation V3 sword slash** for the East facing (9 frames: ready → raise →
high wind-up → slash → downstroke-with-impact-spark → recover). Exported, then processed locally:
stitched the 9 frames into `battle/lyra.png` (711×67) with a **fixed crop** so the body stays planted
and only the arm/sword move. Wired via `BATTLE_META.lyra = {cols:9, frames:{idle:0,windup:3,swing:4,
hit:6}, flip:true}` — the attack-sheet playback (built in v2.4.2) picks the frame from the live strike
phase, so she genuinely raises the sword and swings it, mirrored to face the enemy, with crisp
nearest-neighbor upscale. Verified: real combat cycles frames 0→3→4→6 in sync with the strike, draws
clean, 6-chapter sim sweep passes. This is the repeatable pipeline for the whole cast: generate in
PixelLab → export → the assistant stitches + wires. (Trial: 40 generations/mo; this used ~4.)

## [M20.1 / v2.5.1] Garrett: AI-generated frame-by-frame spear thrust
Second hero through the same PixelLab pipeline, proving it repeats. Drove PixelLab live: registered
**Garrett** from his text description (Sidescroller / 64px / 8 directions — grizzled gray-bearded
veteran, weathered face, dark green-tinted steel plate over chainmail, long steel spear), then a
**Custom Animation V3 spear thrust** for the East facing (9 frames: idle → raise → deep coil-back →
thrust → extended → deep lunge → guard). Exported, stitched into `battle/garrett.png` (774×65) with
the same fixed union-bbox crop so the body stays planted and only the arms/spear move. Wired via
`BATTLE_META.garrett = {cols:9, frames:{idle:0,windup:2,swing:3,hit:7}, flip:true}`. Verified:
`standeeFrame` returns 0/2/3/7 for idle/windup/swing/impact exactly, the 4 phases render crisp and
face the enemy (right), and the thrust reads clearly (coil → drive → deep-lunge impact). `ASSET_VER`
bumped to 6. (Trial: this used ~2 more generations.)

## [M20.2 / v2.5.2] Kael: AI-generated frame-by-frame overhead sword slash
Third hero, pipeline holding steady. Registered **Kael** from his in-game design (mercenary — tanned
skin, dark reddish-brown tousled hair, maroon tunic + worn leather with gold trim, steel sword;
Sidescroller / 64px / 8 dir) and generated a **Custom Animation V3 overhead slash** for East (9
frames: idle → sword raised high overhead → swing down → lunging down-slash impact → recover to
guard) — matching his own dialogue boast about a telegraphed "overhead cut." Stitched into
`battle/kael.png` (702×67) with the fixed union-bbox crop, wired via
`BATTLE_META.kael = {cols:9, frames:{idle:0,windup:3,swing:5,hit:6}, flip:true}`. Verified in the
running game (localhost preview): `standeeFrame` returns 0/3/5/6 for idle/windup/swing/impact, and
the 4 phases render crisp facing the enemy — a clean overhead cut (raise → drop → impact). `ASSET_VER`
bumped to 7. Reusable stitcher extracted to `scratchpad/stitch.py` for the rest of the cast.

## [M20.3 / v2.5.3] Senna: AI-generated frame-by-frame bow shot
Fourth hero — first ranged one, confirming the pipeline handles bows too. Registered **Senna** (archer
— fair skin, auburn-red hair, forest-green tunic/hood, gold trim, quiver, wooden longbow; Sidescroller
/ 64px / 8 dir) and generated a **Custom Animation V3 bow shot** for East (9 frames: idle → nock →
draw → full draw at cheek → aim → loose (arm forward, arrow flying) → lower to ready). Stitched into
`battle/senna.png` (639×69) with the fixed union-bbox crop, wired via
`BATTLE_META.senna = {cols:9, frames:{idle:0,windup:4,swing:6,hit:6}, flip:true}` — windup = full
draw, swing/impact = the loose. Verified in the running game: `standeeFrame` returns 0/4/6/6, the 4
phases render crisp facing the enemy (draw → loose reads clearly). Since archers use the `bow` sprite
type, the melee blade-trail is auto-disabled. `ASSET_VER` bumped to 8.

## [M20.4 / v2.5.4] Elwyn: AI-generated frame-by-frame staff heal-cast
Fifth hero — first support caster. Registered **Elwyn** (cleric — fair skin, pale cream-blonde hair,
soft hood, flowing white/cream robes with light-blue trim and gold sash, tall healing staff with a
pale blue gem; Sidescroller / 64px / 8 dir) and generated a **Custom Animation V3 heal-cast** for East
(9 frames: idle → raise staff → gem lights → staff overhead with a bright blue sparkle → sweep forward
with a glowing blue healing arc → full healing wave → recover). The V3 model baked a lovely blue
light-arc effect straight into the frames. Stitched into `battle/elwyn.png` (711×67), wired via
`BATTLE_META.elwyn = {cols:9, frames:{idle:0,windup:4,swing:5,hit:6}, flip:true}`. Verified in the
running game: `standeeFrame` returns 0/4/5/6, the 4 phases render crisp facing right — a clean
raise → sweep → healing-wave read. Clerics use the `staff` sprite type (no melee blade-trail).
`ASSET_VER` bumped to 9.

## [M20.5 / v2.5.5] Tobin: AI-generated frame-by-frame fire spell-cast
Sixth hero — first offensive caster. Registered **Tobin** (mage — tan skin, navy-blue hair, pointed
deep-purple wizard hat, purple robes with violet-glowing trim, open glowing tome; Sidescroller / 64px
/ 8 dir) and generated a **Custom Animation V3 fire spell-cast** for East (9 frames: idle → flame
gathers on the tome → huge magic bloom → fire cast with hand thrust forward → fire bolt streams
forward → recover). The V3 model produced a genuinely dramatic fire-magic effect. Stitched into
`battle/tobin.png` (702×76), wired via `BATTLE_META.tobin = {cols:9, frames:{idle:0,windup:2,swing:4,
hit:5}, flip:true}`. Verified in the running game: `standeeFrame` returns 0/2/4/5, the 4 phases render
crisp facing right — gather → cast → bolt reads clearly. Mages use the `mage` sprite type (no melee
blade-trail). `ASSET_VER` bumped to 10. Budget checkpoint: 24/40 trial generations used (6 heroes).
Remaining queued: Roland, Mira, Aria, Finn (fit in remaining budget), then Bryce, Dorian (need reset).

## [M20.6 / v2.5.6] Roland: AI-generated frame-by-frame lance thrust
Seventh hero — first mounted class (rendered dismounted; the horse isn't part of the single-figure
pipeline, and the game still draws mounts on the map). Registered **Roland** (cavalier — tan skin,
golden-blonde hair, open steel helm, crimson-red plate with gold trim and a flowing red cape, long
steel lance; Sidescroller / 64px / 8 dir) and generated a **Custom Animation V3 lance thrust** for
East (9 frames: idle → lance raised as blue energy charges → thrust forward with an energy trail →
recover → big lunging thrust with a long blue streak). Stitched into `battle/roland.png` (783×69),
wired via `BATTLE_META.roland = {cols:9, frames:{idle:0,windup:3,swing:4,hit:7}, flip:true}`. Verified
in the running game: `standeeFrame` returns 0/3/4/7, the 4 phases render crisp facing right — a clean
charge → thrust → lunge read with a nice energy trail. Cavaliers are melee (blade-trail enabled).
`ASSET_VER` bumped to 11.

## [M20.7 / v2.5.7] Mira: AI-generated frame-by-frame katana slash
Eighth hero. Registered **Mira** (myrmidon — tan skin, long dark-red/violet hair tied back, dark
blue-gray sleeveless garb with gold trim, arm wraps, red sash, slender curved katana; Sidescroller /
64px / 8 dir) and generated a **Custom Animation V3 katana slash** for East (9 frames: idle → raise
katana → katana high behind the head → downswing → blade swept forward in an extended cut → recover).
Stitched into `battle/mira.png` (810×71), wired via
`BATTLE_META.mira = {cols:9, frames:{idle:0,windup:4,swing:6,hit:7}, flip:true}`. Verified in the
running game: `standeeFrame` returns 0/4/6/7, the 4 phases render crisp facing right — raise →
downswing → cut reads clearly. Myrmidons are melee (blade-trail enabled). `ASSET_VER` bumped to 12.
Budget: 32/40 trial generations used (8 heroes).

## [M20.8 / v2.5.8] Aria: AI-generated frame-by-frame pegasus-knight lance thrust
Ninth hero. Registered **Aria** (pegasus knight — fair skin, lilac-lavender hair, pale silver-white
winged armor with light-blue trim, small white feathered wings, slender steel lance; Sidescroller /
64px / 8 dir; rendered as a dismounted winged foot-knight — pegasus stays a map-only element) and
generated a **Custom Animation V3 lance thrust** for East (9 frames: idle with lance vertical → draw
back → thrust forward → extended lunge → follow-through). Stitched into `battle/aria.png` (738×65),
wired via `BATTLE_META.aria = {cols:9, frames:{idle:0,windup:2,swing:4,hit:7}, flip:true}`. Verified
in the running game: `standeeFrame` returns 0/2/4/7, the 4 phases render crisp facing right — draw →
thrust → lunge reads clearly. Pegasus knights are melee (blade-trail enabled). **Note:** Aria's first
character generation hit a Sidescroller-beta glitch and hung at 4% without consuming any generations;
a retry succeeded cleanly (the UI even warns this can happen and to retry). `ASSET_VER` bumped to 13.
Budget: 36/40 used (9 heroes). Remaining: Finn (fits budget), then Bryce, Dorian (need trial reset).

## [M20.9 / v2.5.9] Finn: AI-generated frame-by-frame thief sword slash — 10/12 cast complete
Tenth hero, and the last one the trial budget could cover. Registered **Finn** (thief — tan skin,
messy dark hair, green hooded leather rogue attire with bright-green trim, slim short sword;
Sidescroller / 64px / 8 dir) and generated a **Custom Animation V3 quick sword slash** for East (9
frames: idle → draw the blade back → coil → mid-swing → blade extended at the target → follow-through).
Stitched into `battle/finn.png` (594x66), wired via
`BATTLE_META.finn = {cols:9, frames:{idle:0,windup:4,swing:5,hit:6}, flip:true}`. Verified in the
running game: `standeeFrame` returns 0/4/5/6, the 4 phases render crisp facing right. Thieves are
melee (blade-trail enabled). `ASSET_VER` bumped to 14.

### AI-animated cast — status
All **10 of 12** heroes now have genuine AI-generated frame-by-frame battle standees, each a 9-frame
East-facing Custom Animation V3 sheet, stitched with the fixed union-bbox crop and wired into
`BATTLE_META` with per-character strike-phase → frame maps (all `flip:false`, all 9 cols):
`lyra` (sword swing) · `garrett` (spear thrust) · `kael` (overhead slash) · `senna` (bow shot) ·
`elwyn` (staff heal-cast w/ glowing arc) · `tobin` (fire spell-cast) · `roland` (lance thrust w/
energy trail) · `mira` (katana slash) · `aria` (pegasus-knight lance thrust) · `finn` (thief slash).
Reusable stitcher lives at `scratchpad/stitch.py`; `ASSET_VER` is 14.

**Not yet done: Bryce and Dorian.** The 40/40 monthly PixelLab trial generations are now exhausted
(each hero costs ~4: character + one East animation). They can be finished for free after the trial
resets next month, or immediately by buying PixelLab credits. The pipeline is fully proven and
documented, so each remaining hero is ~10 min of driving PixelLab + a one-line `BATTLE_META` entry.

## [v2.9.0] Class-icon badges (promoted set in; UI-only)
Replaced the programmatic roster/info-card class glyphs with proper illustrated **class-emblem
badges** (steel-framed base tier, ornate gold-framed promoted tier with rank stars — Gemini-generated
from the prompts in-session). Added a **UI-only** `assets/classicons/` folder so the badges do NOT
become map tokens (`icons/<cls>.png` is still the map-token source via `charTokenImg`). `classIconHTML`
now resolves **classicons → icons → glyph char**, so a badge wins in the menus while the map keeps its
sprite. Preloaded alongside the other class art. **Promoted sheet processed & wired**: the 2816×1536
6×3 Gemini sheet was sliced, magenta flood-keyed from the edges (protects the sorcerer's purple flame),
autocropped, and box-downscaled to 96px → 18 badges: great_lord, hero, swordmaster, warrior, sentinel,
general, paladin, sniper, valkyrie, falcon, bishop, duelist, bow_knight, sage, storm_knight, assassin,
berserker, sorcerer. Verified in-browser: all 18 render crisp with clean transparency at chip (17px),
info-card (26px) and 40px sizes; `classIconHTML` confirmed serving them while base classes still glyph.
`ASSET_VER`→29. *(Base tier-1 sheet still to come — it was pasted in chat but not saved to disk.)*

**v2.9.1:** swapped the promoted sheet for a refined higher-detail regen (lion-crest general, pentagram
sorcerer tome, richer assassin) — same 6×3 layout and cell→class mapping, re-sliced and re-keyed over the
same 18 `classicons/` files. `ASSET_VER`→30.

## [v2.20.1] New title track · Garrett crit scale matched
- **Player replaced `music/title.mp3`** (7.4MB full track) — `ASSET_VER`→41 so caches re-fetch it;
  verified streaming (200) on the title screen.
- **"Garrett shrinks during crits"**: his crit sheets drew the body at a bigger fraction of the cell
  than his regular sheets (promoted 64/67 vs 56/67 = ~14% pop at crit start/end; base ~4%). Both
  crit strips rescaled in place (0.875 / 0.966, feet re-anchored) — verified side-by-side in the
  battle scene: identical height on both sheets now.
- **Flashing green/black idle backgrounds**: player screenshot was from the mid-rebuild window —
  four cells briefly shipped as raw sheet panels (corner-sampled background flood failing on border
  lines); the ring-seeded rebuild (9:52 PM) fixed all cells; files verified clean since.
- Lyra's crit: player confirmed fine — regen request dropped.

## [v2.20.0] Real soundtrack installed · idle animations with hover poses · fixes
- **Player's produced tracks installed** (Suno): `music/title.mp3` = Rise of the High King,
  `music/battle.mp3` = Thunder at the Gates, `music/map.mp3` = Gates of Aethelgard — streamed via the
  v2.19 hot-swap system (enemy-phase/boss still synth until tracks exist). Music pref key versioned
  (`tf_music2`) so stale off-by-default-era saves don't mute the new soundtrack. probeFile race fixed
  (stop()/off landing mid-swap no longer leaks a looping mp3).
- **Idle animations** from the player's pose sheets (`assets/idle/<id>.png`, extracted via per-cell
  flood keying + label/divider drops, normalized to each walk sprite's body scale, feet-anchored):
  Lyra (6 variants), Garrett base, Garrett General (3×3 with side row), brigand + archer enemy
  classes. At rest units cycle their subtle stand shifts (desynced per unit); **when the cursor
  hovers a unit it snaps to its action pose** (raise sword / spear upright / rest axe / raise bow).
  Idles always face the camera (per player). New `IDLES` registry + `idleFor` + drawUnit branch
  (1:1 draw, `baked` scale sync).
- **Kael's original model restored** (the v2.17 walk sheet was Lyra's design — reverted from git,
  SHEETS entry back to 3×4; the shieldmaiden idle set assigned to Lyra instead).
- **Garrett walk realignment** (both tiers): frames re-centered by feet-median instead of content
  bbox — the lance was skewing cells up to 9px ("his walking sprite is misaligned").
- **Height variety** (per player "all the similar height"): per-sheet scales — Garrett 1.06,
  brigand 1.05, Garrok 1.10, Senna 0.95, Tobin/Elwyn 0.96, Mira 0.98 (idle draw stays in sync via
  `baked`). One number per character to tune.
- **Lyra crit audit**: `lyra_crit.png` f6 is baked-cut at the strip top (source cropped into the
  art) — regeneration requested from the player (black bg + margins + per-frame containment).
- `ASSET_VER`→40.

## [v2.19.0] Epic title theme · music on by default · mp3 track streaming
- **New title theme** (per player: "modern fantasy... gets someone very hyped as soon as they open the
  game"): replaced the noble 92 BPM C-major tune with a 128 BPM D-minor trailer-style piece
  (i–VI–III–VII): four-on-the-floor kick, backbeat snare, driving eighth-note bass, 16th-note arp
  ostinato, detuned-saw pad chords (new `padChord` voice — 6 oscillators through a lowpass), and a
  soaring sawtooth lead. Engine upgraded from a fixed 3-voice trio to per-track voice maps
  (lead/arp/bass/pad/kick/hat + `leadWave`); older tracks are untouched and still play as before.
  All voice loops beat-sum-verified (lead 32 / arp-bass-pad 16) so the layers stay phase-locked.
- **Music ON by default** for new players (supersedes the v2.9.6 all-off default for music only; SFX
  unchanged; a saved Options choice still wins). Starts on the first click/keypress — the browser
  autoplay rule; the game already remembers the wanted track and unlocks on first gesture.
- **Streamed real tracks**: drop `assets/music/<name>.mp3` (title/map/battle/enemy/boss) and that
  track hot-swaps from synth to the mp3 (probe on first play, 404 → synth fallback, cached; loops,
  honors volume/off, crossfades). Path for Suno/Udio-produced music with zero further code changes.
- Verified live: fresh profile defaults ON, first trusted click unlocks audio and schedules the theme
  with zero console errors, title.mp3 probe 404s → clean synth fallback.

## [v2.18.0] Unit Report portraits & combat block · skills cleared (switchable)
- **Unit Report upgrades** (the existing full character sheet — right-click a unit, press C on it,
  turn menu → Inspect Unit, or the Info buttons in roster/manage): the header now shows the real
  character **portrait** (64px, promoted art wins, class-icon fallback for units without art), and a
  new **Combat block** above Inventory shows ATK / HIT / CRIT / AVO / AS / RNG with the equipped
  weapon, using the engine's own formulas minus situational terms (triangle/support/terrain/wrath).
  Staff-only or disarmed units show "no weapon equipped".
- **Skills removed from all units** (per design — to be reintroduced deliberately later): new
  `SKILLS_ENABLED=false` master switch. All skill DATA stays authored (Lyra's Charm, boss skills,
  Assassin's innate Lethality, hard-mode boss grants) but is dormant: gated at makeUnit, promotion
  innate push, hard-mode boss grant, and both save-load revival paths (old saves carrying skills are
  stripped on load); the class guide hides "Innate:" rows. The Unit Report keeps its Skills section
  ("none") so future skills appear there automatically. **Flip the one flag to restore everything.**
  Verified live on Hard (grant path active): zero units with skills across roster + all 8 Ch.1
  enemies incl. the boss; old-save strip confirmed; report renders for player/staff-only/enemy/boss.

## [v2.17.0] Animated title screen · Kael & Senna sprites · sea backdrop
- **Animated title background**: the player's 5s night-castle loop (1280×720) installed as
  `assets/title_bg.mp4`, drawn full-bleed behind the title via a muted/looping/playsinline `<video>`
  (z-index 0; H1/menu/foot raised above it, plus a readability scrim). The matching still is
  `assets/title_bg.png`, layered under the video as the CSS background (with the original radial
  gradient as scrim), so mp4-blocked/failed loads degrade to the painted still, and a missing still
  degrades to the old gradient. `initTitleBg()` (called from `boot()`) wires src with `?v=ASSET_VER`
  and a 400ms watcher pauses the video off the title scene (no decode cost in battle) and resumes it
  on return. Verified live: video plays and loops on title, menu stays clickable above it (hit-test),
  video auto-pauses when a chapter starts.
- **Kael & Senna walk sprites** installed from the player's 3×3 sheets (same pipeline as Tobin:
  black-key, per-cell recenter, 48px cells, despeckle — 2 stray dots removed from Senna's). Kael's
  `SHEETS` entry updated 3×4→3×3 with `mirror:{right:1}` (art faces left) to match the new layout.
  Verified on the Ch.1 deploy row: both render centered and crisp.
- **Sea backdrop spare**: the player's open-ocean painting installed as `battle/bg_sea.png`
  (1080×720) but not yet mapped — both water maps in the campaign are river crossings, so Water
  fights keep the river panorama; wire `bg_sea` in `BA.bgFor` when a coastal/sea chapter exists.
  (The bridge-deck and river-panorama combat backdrops requested alongside were already live in
  v2.16.0.)
- **Review-pass fixes** (multi-agent adversarial review): the blanket z-index rule was also flipping
  the title footer to `position:relative` (same specificity, later in source), un-pinning the build
  stamp and overlapping the Options button — split so `.foot` keeps `absolute` + gains only
  `z-index`; the video error handler now hides the scrim too (no orphaned darkening over the PNG
  fallback); the pause/play watcher gates on actual #title visibility, not just `G.scene`, so the
  video doesn't decode invisibly during end-of-campaign credits. All re-verified live (foot pinned,
  Options bottom-edge clickable, video playing on title / paused in battle).
- `ASSET_VER`→39.

## [v2.16.0] Painted battle backdrops · General strips regenerated · Tobin sprite
- **Painted battle backdrops** (4 new ChatGPT scenes → `battle/bg_*.png`, downscaled to the exact
  1080×720 overscan draw size): the FE-style battle scene now draws a full painted backdrop chosen by
  the **defender's terrain** (`BA.bgFor`): Bridge → `bg_bridge` (standing on the stone bridge deck, river
  under the arch — per player: "image one for them fighting on the bridge"), Water/Riverbank →
  `bg_water` (fighting in the river shallows), Fort/Gate/Throne → `bg_castle` (gate + Valden banners),
  everything else → `bg_field` (forest clearing). Procedural sky/hills/platforms remain as fallback
  until images load; painted scenes replace platform art with soft contact shadows. Fighters' ground
  line (y=418) lands on each painting's ground plane — verified on all four.
- **Garrett General battle strips regenerated** (the standing "under the floor"/javelin-cut debt):
  new full-body sources with real margins — regular attack on a checkerboard bg, crit on black. New
  cut-line extractor (`strips2.py`): thresholded column occupancy (drop-shadows/motion streaks are
  thin) → 11 runs each → cuts at the emptiest gap column (a bridging spear tapers to its tip at the
  true boundary) → every opaque pixel assigned to an interval (lance tips can't be dropped), dominant
  row-band trim (a baked 1px border line at the image bottom was hijacking the scale), body-median
  anchored cells, 67px tall. `garrett_promoted.png` 671×67 (11×61), `garrett_promoted_crit.png`
  1144×67 (11×104). Frame maps verified against bordered contact sheets AND live renders — the impact
  star had glued to the recover pose's cell, so hit is the full-extension cell: regular
  {idle:0,windup:4,swing:5,hit:6}, crit {idle:0,windup:3,swing:5,hit:6} (coil → streak-dash →
  starburst-on-tip). Verified in live battle scene: idle/windup/swing/hit and crit dash + starburst all
  full-body, feet on the deck, nothing clipped.
- **Tobin walk sprite** replaced with the player's purple-mage 3×3 sheet (black-keyed, per-cell
  bbox recentering, 48px cells → 144×144). Same SHEETS layout as before — drop-in. Verified on map.
- `ASSET_VER`→38. Note: two more painted scenes from the same batch (riverside pool, distant-bridge
  meadow) and walk sheets for Kael + Senna sit unused in Downloads if wanted later.

## [v2.15.1] Centered/scaled General sprite · Riverbank terrain
- **Walk-sprite centering**: measured per-frame content offsets — base Garrett was fine (−0.5px) but
  `garrett_promoted` wobbled −3..+4.5px (the "slightly left") and `lyra_promoted` drifted −5..0.
  Recentered every frame's content to its cell (all frames now within ±0.5px).
- **"Smooshed" General**: added per-sheet `scale` support in `SHEETS` (drawUnit renders at
  `SPRITE_H*scale`); `garrett_promoted` now draws 12% larger on the map.
- **Riverbank terrain** (Ch.1, per player request): new impassable `k` "Riverbank" type for the river's
  top edge (the painted bank hedge), row 7 converted to Water — river is now two tiles deep matching
  the art, bridges span rows 5–8 so crossings are unchanged; `hardExtra` brigand moved (7,7)→(7,8) off
  the new water. Verified: names/passability per row, all units valid, bridge path continuous.
  `ASSET_VER`→37.

## [v2.15.0] Chapter 1 painted map overlay
Installed the player's painted Brookhollow map as `maps/ch1.png`. Grid-overlay audit: top half aligned
with existing data (twin forts (6,2)/(7,2), dirt patch = road tiles, mounds (3,4)/(12,4)/(14,3), all
tree clusters) but the bottom half sat one row lower — bridges reach row 8 in the art, and the
mound/tower pairs + lower tree clumps are each a row down. Shifted rows 8–11 accordingly (bridge row
8 added at cols 5/10; hills → row 9; forts → row 10; trees → row 11; one empty deploy-buffer row
dropped). Verified in-game: overlay renders, bridge brigands stand on painted bridges, all units on
passable art-matched tiles, deploy intact. (Art aspect 1.33 vs grid 1.14 — the horizontal squeeze
reads fine in practice.)

## [v2.14.4] New Great Lord crit strip
Player regenerated Lyra's promoted crit in the new black-bg style (edges clean on all four sides).
10 poses via component re-strip → 950×67; meta cols:10, idle:0/windup:2 overhead/swing:5 golden
arc/hit:6 starburst-on-body. `ASSET_VER`→36. Ops fix: restrip.py's module-level batch (which had
silently re-clobbered garrett_promoted and this very sheet on import — three times) is now guarded
under `__main__`.

## [v2.14.3] Top-left forest alignment fix
Player caught a painted pine cluster at (3,1) reading as Plain. Cropped the painting's top-left with
grid lines drawn at tile boundaries: upper pine cluster spans (2,1)-(3,1) — now Forest; lower cluster
was offset in my data — moved from (2,2)-(3,2) to (1,2)-(2,2); (3,2) back to Plain. Verified in-game.
Workflow note: future painted-map installs get a full grid-overlay audit before shipping tile data.

## [v2.14.2] Prologue terrain matched to the painted map
The painted overlay is now the source of truth for the prologue's tile data. Auto-classified the art
per grid cell (canopy/road color detection was clean; the warm-olive mossy ruins defeated color
classification — over-fired on dirt/trunks — so ruins were hand-placed from the painting). New
**Ruins terrain type `r`** (def +1, avo +15, passable; distinct from indoor Pillars). Rewrote
`PROLOGUE.map.tiles`: road drifts x6→x7 like the art, tree clusters and six ruin structures match.
Verified in-game: the brigand the player flagged now stands in **Forest**, brigands/archers occupy
ruins/forest cover, all units and deploy tiles passable, pathing intact. (Vurst's tile is now Plain —
the old hill didn't exist in the art.) Same match-the-art pass will be needed per future painted map.

## [v2.14.1] New Great Lord attack strip
Player regenerated Lyra's promoted battle strip properly — black background, generous margins on all
four sides, complete feet (edge audit: 0px touched). 9 poses, component re-strip → 765×67, meta
cols:9 idle:0/windup:2 overhead/swing:4 strike/hit:6 starburst. (An import side-effect re-ran the
restrip batch and clobbered garrett_promoted with the bad component variant — re-restored to uniform.
Lesson: restrip.py's batch should be guarded under __main__.)

## [v2.14.0] Painted map overlay (prologue)
The player generated a hand-painted full-map render (ChatGPT) of the prologue from the TF_map export —
one seamless sheet (winding road, tree clumps, mossy ruins, dark stone border). New overlay system:
`assets/maps/<chapterId>.png`, when present, is drawn stretched to the exact grid (w·TS × h·TS) instead
of per-tile art; tile data still drives all gameplay; chests/dynamic motifs draw on top; chapters
without an overlay keep tile rendering (terrain PNGs retained as fallback). Preloaded per chapter.
Verified in-game: prologue battle renders on the painted map, units/cursor/overlays on top, alignment
matches the grid. To convert more chapters: generate from the TF_map_<id> exports → save as maps/<id>.png.

## [v2.13.2] Universal component re-strip — full weapons in every frame
Per player request ("whatever you did for Lyra's crit, do it for everyone"), built `restrip.py`: a
universal battle-strip extractor — whole-strip connected-component analysis assigns each pose (body +
attached weapon, even reaching across cell boundaries) to its frame by centroid; fused multi-pose blobs
fall back to uniform cuts; frames are body-median-anchored in symmetric wide cells with a 2-3px bottom
pad (lifts hems above the arena ground-line visual) + unsharp. Re-processed all six custom sheets:
- **lyra_promoted** (fixes her cut regular attacks — extended swords now complete), lyra_crit,
  lyra_promoted_crit, garrett_crit (thrust frame now has the FULL extended lance — was a floating
  fragment), garrett_promoted_crit (starburst now overlaps the body) — all clean, verified via thumbs.
- **garrett_promoted normal**: component method fails on its fused/drifting source — kept the uniform
  slice + pad 3 + unsharp (regen still pending for feet/lance).
Crit metas remapped to the new indices (garrett_crit swing→6, garrett_promoted_crit swing→5/hit→7).
Verified live: Great Lord Lyra stands complete at the arena ground line beside the boss.

## [v2.13.1] General battle-sheet forensics — source art is the culprit
Player reported promo Garrett "under the floor" in fights and his model "cut" when throwing a javelin.
Frozen-frame debugging (R.freeze mid-cine) + per-frame pixel forensics found BOTH are source-art flaws
in the olive-checker Gemini strip (`5ccud6`):
1. **No feet exist** — the source is bottom-cropped; figures run off the image edge mid-shin (bottom
   rows are a solid 40px-wide cape/greave slab in every frame, n≈w, no leg taper). Anchored at the
   engine baseline, the flat cut reads as "buried to the knees". Not recoverable by slicing.
2. **Poses overflow their cells** — the extended-lance thrust/throw frames cross into neighboring
   cells, so any straight cut truncates the lance (visible when throwShot holds those frames).
   Attempted valley-cut and overlap-window component repacks — both fail because the strip's pose
   spacing drifts AND poses touch; restored the clean uniform 12-slice (single figure per frame) with
   the new unsharp pass. Legacy-sheet margin audit (all 21 battle sheets) ruled out baseline issues.
Fix requires regenerating the strip; gave the player a prompt with explicit full-body + per-frame
containment constraints. His crit strip shares the cropped-feet flaw (regen prompt provided too).

## [v2.13.0] 48px tiles + sharpened General walk sprite
Player feedback: Garrett's promoted walk model read blurry, and sprites felt too big for their tiles.
- **TS 40 → 48**: map blocks are 20% bigger; sprites stay at `SPRITE_H`=48 (1:1 crisp) so characters
  now sit *inside* a tile instead of overflowing it. Audited the codebase first — all map math, mouse
  mapping (`eventTile`), overlays, cursor and camera are TS-relative (only unrelated FX used literal
  40s). Terrain PNGs (40px) upscale 1.2× nearest-neighbor (smoothing already off), reads fine.
  Verified live: mouse click maps exactly to tile (5,5), Ch.1 (now 768×672 > 566px viewport)
  **scrolls vertically** and clamps correctly (cam.y 0 ↔ 106 = map−viewport), smaller maps still center.
- **Garrett `walk/garrett_promoted.png` + token re-processed with a new `pngkit.unsharp` pass**
  (3×3 unsharp mask on opaque RGB after the box downscale, amount 0.8): the ~7× downscale of his
  ornate screenshot-source art was low-pass mushing the gold trim/plume/lion pauldron; details now pop.
- Battle standees unaffected (fixed 120px height). The `TF_map_*.png` Gemini exports remain valid
  (aspect unchanged; future map overlays get stretched to w·TS × h·TS regardless of TS).

## [v2.12.2] Crit strips re-cut — no more sliced/vanishing models
The reported "model is cut / Garrett looks funny" had three compounding causes, all fixed:
1. **Uniform slicing cut through bodies** — the strips' poses drift off a perfect grid (Garrett-promoted's
   worst cut crossed 59 ink rows). Replaced with **valley-seeking cuts**: each boundary slides (±42% of a
   cell) to the local ink minimum, with pose counts pinned per sheet (13/10/11/11).
2. **Bodies drifted sideways between frames** — cells were centered on the whole pose span (body+FX), so
   wide-FX frames pushed the body off-center. Now each frame is **anchored on its body centroid (largest
   connected component), dead-center in symmetric cells**, so the crit standee aligns exactly with the
   normal strip and holds steady frame to frame.
3. **Mapped frames without bodies** — some impact cells are artist-drawn burst-only or detached-lance
   flourishes, so at the hit moment the character vanished. Remapped all four sheets to body-containing
   frames via a 4-up (idle/windup/swing/hit) contact-sheet review: lyra 0/2/3/7 · lyra_promoted 0/5/6/11 ·
   garrett 0/3/5/7 · garrett_promoted 0/2/4/9. Also killed screenshot bezel strips via a 14px source crop
   + dark-tone key (they showed as a black line beside idle Lyra).
Verified: all four maps within bounds + sheets load; live rigged crit with General Garrett flips
`garrett_promoted` → `garrett_promoted_crit` mid-strike and back.

## [v2.12.1] Crit animations complete — Lyra & Garrett, base + promoted
Processed the remaining three crit strips in one pass (each with a different background type —
plain white ChatGPT, black-band-in-white-letterbox ChatGPT, cream screenshot with bezel-crop —
handled by per-source `is_bg` + letterbox trim + min-cut-ink uniform split + intruder cleanup):
- `battle/lyra_crit.png` (9 fr) — Lord quickdraw dash-through slash (idle:0/windup:2/swing:3/hit:6)
- `battle/garrett_crit.png` (11 fr) — Knight braced double thrust, dust & starburst (0/3/5/6)
- `battle/garrett_promoted_crit.png` (11 fr) — General gold-spiral lance, starburst (0/3/5/6)
All four crit sheets verified resolvable in-game; rigged a crit with base-Knight Garrett in a live
battle — resolver samples show `garrett` → `garrett_crit` during the crit strike and back.
*(Also: the user asked about AI music — recommended Suno/Udio/AIVA with prompts; no audio files have
landed yet. A screenshot-of-the-render workflow is now the proven way to capture clean strips when
Gemini downloads come out fog-ghosted.)*

## [v2.12.0] Critical-hit battle animations (Lyra Great Lord)
New **crit-sheet system**: `battle/<id>_crit.png` + a `BATTLE_META['<id>_crit']` entry now play
instead of the normal strip when a strike crits. Implementation: a shared `BA.standeeIdFor(f)`
resolver (promoted → character → class, `+_crit` while `f._critAnim` is set) now drives BOTH the
image pick in `drawFighter` and the meta pick in `drawStandee` (previously duplicated logic);
`strike(ev)` sets/clears `_critAnim` around the choreography, stacking with the existing crit
cut-in/flash/shake. Crit variants preloaded for all roster ids (base + promoted).
First sheet: **Lyra Great Lord crit** — the user's clean 1537×127 screenshot strip (the Gemini
download was fog-ghosted; screenshots of clean renders work great), white-keyed, sliced by
minimal-cut-ink uniform split (N=13 scored 289 vs 561+ for 11/12/14 — FX arcs bridge zero-gap
detection), intruder-cleaned, repacked at 67px → `battle/lyra_promoted_crit.png` (819×67, 13 frames;
idle:0/windup:5/swing:7/hit:9 starburst). Verified live: rigged RNG.d100→0 in a real battle,
sampled the scene mid-strike — resolver returns `lyra_promoted_crit` exactly while the crit strike
runs, normal strip otherwise. *Garrett's crit strip still needs to be saved to Downloads (pasted
only). GBA-skin experiment (fonts/windows/dither) was built, rejected by the player, and fully
reverted via git before this work.*

## [v2.11.1] Story-lean loadouts in normal mode
Non-build campaigns now start units with story-appropriate kits (`LEAN_KIT` + `applyStoryKit` in
`recruitUnit`/`convertToPlayer`): signature weapon, one backup, a vulnerary — e.g. Lyra
Valden Blade/Iron Sword/Vulnerary, Garrett Iron Lance/Javelin/Vulnerary, Senna Iron Bow/Vulnerary.
No more carried crests or six-slot arsenals; promotion items and spares stay in the convoy as earned
rewards. Wieldability re-guaranteed + re-equip after the swap. **Build mode keeps the full ROSTER kit
+ seals** (sandbox). Applies to initial roster, chapter joins, and talk-recruits alike. Verified both
modes in-browser.

## [v2.11.0] Crisp Lyra standee · AI commits attacks · treasure chests · end-turn confirm
- **Lyra's promoted standee re-done from the crisp strip** the player dropped raw into
  `battle/lyra_promoted.png` (1021×97, opaque white bg). Keyed white → transparent, de-fringed,
  repacked as 10 uniform 67px frames (700×67). `BATTLE_META.lyra_promoted` retimed
  (idle:0/windup:4/swing:7 slash-arc/hit:8 spark). Verified in-game: loads with 26k transparent px.
- **AI fix — axe units now attack tanks**: enemies refused to swing when expected damage was 0
  (`best.eDmg>=1` gate), so brigands walked up to a promoted General and stood there while archers
  (who had soft targets) kept firing. Aggressive/provoked units and bosses now commit to their best
  attack even at 0 damage — classic FE tank-baiting. Verified: brigand vs DEF-30 Garrett (0 dmg
  forecast) chooses `attack`.
- **Treasure chests**: new `c` terrain (programmatic chest art with open/looted state), `chests:[{x,y,item}]`
  per chapter, `Open` action when standing on one — thieves open free, others spend a **Chest Key**
  (new item; 2 added to the starting convoy). Item goes to inventory or overflows to convoy. Chest
  state persists in mid-battle saves. **Ch.2 Aldermill now has two chests** (Elixir @3,6 · Speedwing
  @12,6) flanking the courtyard. Verified end-to-end: no key → "Open (needs key)" disabled; with key →
  opened, Elixir granted, key consumed, turn used, chest renders looted.
- **QoL — End Turn confirmation**: manually ending the turn (button, E key, or turn menu) with idle
  units asks "N units have not acted yet" first; the auto-end path stays silent. Verified.

## [v2.10.2] Garrett promoted battle standee (General)
Processed Garrett's General battle strip (Gemini, 2928×246 on an olive-gray checker background —
keyed with a low-saturation olive `is_bg` flood). Gap-detection failed (extended lances touch across
cells: 878px merged segments), so sliced as 12 uniform 244px cells with a **connected-component
cleanup** that drops small edge-hugging intruders (neighbor lance tips crossing cell borders).
Repacked at 67px tall → `battle/garrett_promoted.png` (792×67, 12 frames). Registered
`BATTLE_META.garrett_promoted` (idle:0/windup:4/swing:6/hit:7 — impact spark on 7). Verified: promoted
Garrett to General in a live battle, `promoBase`→`garrett_promoted` resolves both meta and image, and
two real `performAttack` combats ran clean. `ASSET_VER`→34. *Still pending: Garrett walk sheet (both
downloaded copies are motion-ghosted; the clean pasted one needs to be saved to Downloads), Garrett
portrait, and Lyra's crisper battle strip (pasted in chat but never saved to disk).*

## [v2.10.1] Auto-advance between chapters + build-mode promotion seals
- **Chapter transition**: after "Onward" on the results screen the game now **auto-opens the next
  chapter's prep** (Back still returns to the world map) instead of parking on the world map and
  waiting for a node click + March — this was reported as "not transitioning to the next chapter".
  Also hardened `winChapter` to mark completion via `CHAPTERS.indexOf(B.chapter)` (identity, not a
  possibly-stale `idx` field). Could not reproduce an actual unlock failure — end-to-end runs
  (prologue→Ch.1→Ch.2) unlocked correctly — so the symptom was likely a stale cached build + the
  manual-March UX; both addressed (hard-refresh clears the former).
- **Build mode seals**: build-mode units now carry their **promotion item** — the antitoxin slot is
  swapped for the right seal (Lyra → Master Seal, Garrett → Knight Crest; others already carry theirs;
  no duplicates added). Verified: fresh build campaign → Lyra/Garrett Lv10 with matching seals,
  `canPromote`+`promoMatches` both true (and a stray UI test actually promoted Garrett via the manage
  screen — the full promotion path works).
- Verified with a controlled headless driver (advance dialogue only when visible, poll for buttons):
  title → build campaign → prologue win → Onward → **auto-advanced into Ch.1 prep** with all six units
  Lv10. Note for testing: the game auto-resumes mid-battle autosaves on boot (`tf_autosave`).

## [v2.10.0] Prologue chapter + Build mode
- **Prologue — "The Night Road"** (new chapter before Ch.1): Lyra and Garrett alone, fleeing the fallen
  capital down a winding forest road, ambushed by brigands (4 + mini-boss Vurst; +1 on Hard). Small
  12×10 map, 2 deploy slots, rout objective. Winning it unlocks Chapter 1 — the world map shows it as
  a "P" node, and chapters keep their 1–6 numbering. New campaigns start with **only Lyra & Garrett**;
  Kael/Senna/Elwyn/Tobin now join via `CH1.joins` when Chapter 1's prep opens (the prologue's post-battle
  narration introduces them). Opening narration retuned to lead into the escape.
- **Build mode** (New Campaign checkbox, combines with Normal/Hard/Casual): every character joins at
  **level 10** — initial roster, chapter joins, and talk-recruits (via `applyBuildMode` in `recruitUnit`
  + `convertToPlayer`, silent level-ups through their real growths) — so anyone can promote immediately.
  Shown as "· BUILD" on the world map and in the status table; persisted in saves.
- **Save format v2** with migration: v1 saves (pre-prologue) auto-shift `chapterIdx`/`completed` by one
  and mark the prologue done, including mid-battle saves.
- Verified in-browser end-to-end: build-mode campaign starts Lyra+Garrett at Lv10 with a 2-slot prologue
  prep; force-won the prologue → Ch.1 unlocked and all four joins arrive at Lv10 ("NORMAL · BUILD" label);
  normal mode keeps authored levels (Lyra 1, Garrett 6); v1-save migration verified (idx 1→2, prologue ✓).

**v2.9.7:** Lyra's promoted (Great Lord) art. Processed 3 Gemini images via a 3-agent workflow (one per
image, each keying its own background + verifying its own output with a thumbnail): the 6×4 green-screen
walk sheet → `walk/lyra_promoted.png` (+ `tokens/lyra_promoted.png`), the 10-frame white-bg battle strip
→ `battle/lyra_promoted.png` (white keyed + halo de-fringed), and the framed portrait →
`portraits/lyra_promoted.png`. Added a **promoted-art swap**: `promoBase(u)` returns `<templateId>_promoted`
for any tier-2 unit, and every character-art lookup (walk `sheetFor`, battle standee image + `BATTLE_META`,
token `charTokenImg`, dialogue portrait) prefers it, falling back to base art if absent. Registered
`SHEETS.lyra_promoted` (6×4) and `BATTLE_META.lyra_promoted` (10 frames, idle:0/windup:4/swing:6/hit:7);
preloads the `_promoted` set for all roster chars. Verified: force-promoting Lyra resolves all four
promoted assets, `sheetFor` returns the promoted sheet, info card shows Great Lord + MOV 6. `ASSET_VER`→33.

**v2.9.6:** audio (SFX + music) now **off by default** for a fresh player — flipped the `SFX` and `MUSIC`
`on` defaults to false and made `loadOpts` apply the saved `sound` value explicitly, so a returning
player who had enabled audio still gets it back. Verified: fresh load starts silent; saved-on restores.

**v2.9.5:** enlarged the class badges to nearly fill their box everywhere (they were floating small with
big padding). Bumped the `classIconHTML(cls,px)` size at all 7 call sites to ~95% of each container:
info card 26→38 (40px box), roster chip 17→25 (27px), compendium list 18→22, compendium/unit-report
"logo" 34→42 (44px), world roster 18→22, promotion screen 28→34. Verified in a live battle (info-card
img renders 38px in the 40px box). Code-only, no `ASSET_VER` change.

**v2.9.4:** added the final 4 promoted badges — vanguard, marshal, dragoon, rogue — from a 2×2 Gemini
sheet (this one on a real transparent/checkerboard background, so the slicer keys `alpha<40 OR
light-checker` from the edges instead of magenta). **All 36 classes now have a badge; zero glyph
fallbacks remain** (verified: every `classIconHTML(cls)` returns an `<img>`). `ASSET_VER`→32.

**v2.9.3:** added the **14 base tier-1 class badges** (steel-framed Gemini sheet, sliced/keyed like the
promoted one) → `classicons/`: lord, mercenary, myrmidon, fighter, soldier, knight, cavalier, archer,
cleric, pegasus, mage, thief, brigand, dark_mage. Every tier-1 unit (Garrett = Knight, Lyra = Lord, …)
now shows its badge in the roster, info card, class guide and unit report. Verified via the compendium
BASE section. `ASSET_VER`→31. Still glyph-only: the 4 un-arted promotes (vanguard/marshal/dragoon/rogue).

**v2.9.2:** routed the remaining raw-glyph class-icon slots through `classIconHTML` so badges show
everywhere: the **Class Compendium** list rows (next to each name) and its detail-header "logo", the
**Unit Report** header, the **world-map roster** mini-list, and the **promotion "Choose a destiny"**
screen (the info card & battle roster chip already used it). Badges appear for every class that has one
(the 18 promoted); base tier-1 and the four un-arted promotes (vanguard/marshal/dragoon/rogue) still
fall back to the glyph char. Verified in-browser via the compendium. Code-only (no `ASSET_VER` change).

## [v2.8.7] Grass borders — mirror-pad instead of clamp
The v2.8.6 edge-**clamp** removed the black grid but left a subtler **dark-green border**: clamping
copies a *single* interior row/column across the whole border ring, so the plains tile ended up with
5 identical left columns (a textureless smooth strip ≈4 luminance below the noisy interior). When two
tiles met, those smooth strips lined up into a faint green band. Luminance-matching wasn't enough —
the strip's lack of texture is what the eye caught. Replaced the clamp with a **mirror-pad**: the dim
border ring is filled by reflecting the adjacent interior texture outward (col x → col 2L−x), so the
edge carries real grass noise, not a repeated line — no smooth strip, no dark edge. Re-verified by
reading canvas pixels along **both** axes: per-boundary dip is 2.4 avg / 7.9 max vertical and
0.9 / 3.5 horizontal — pure texture noise, no seam in either direction. `ASSET_VER`→28.

## [v2.8.6] Seamless grass — killed the black tile grid
The grass field showed a **black grid around every tile**. Two compounding causes, both fixed:
1. **Dark frame baked into every tile's edges.** Each terrain tile was sliced from a source sheet
   *with* its cell-border line, so all 16 tiles carried a ~1–4px dark ring (plains: interior
   luminance 91 but corners ≈(21,8,20)). When tiled — and spread to all sides by the per-tile
   random flip — those rings lined up into a grid. Verified analytically by reading the canvas
   pixels: the boundary column luminance clustered at a fixed ~69 vs an interior of ~91 — a
   textbook periodic seam. Fixed by **edge-clamping** every tile: the dim border ring is
   overwritten with the first interior-brightness row/col (crisp, no rescale). Plains/grass got a
   stronger clamp (until within ~9 of the interior, up to 5px, all four sides) since they cover the
   open field; the other tiles got a 1–2px near-black clamp. Originals backed up in scratchpad.
2. **The render-time grid stroke.** `drawTerrain` stroked a `rgba(0,0,0,.16)` border on every tile.
   Removed entirely — tile boundaries are still perfectly legible from the move/attack-range
   overlays and the cursor highlight (verified: selecting a unit shows crisp blue-move / orange-attack
   tiling over the seamless field).
Re-verified analytically after the fix: the per-boundary luminance dip fell from ~21 to **3.0**
(pure texture noise) and boundary luminance now varies naturally (82–92) instead of a fixed dark
line. `ASSET_VER`→27. *(Intermediate builds v2.8.5 de-bordered only the near-black edges and left a
faint seam; v2.8.6 is the complete fix.)*

## [v2.8.4] Bridge tile blends into grass & water
The bridge tile had blue river water **baked into its left/right edges**, so on the grass approach
tiles (rows 5 & 7, either side of the river) it showed hard blue strips sitting on the grass. Fixed by
**chroma-keying the blue out of `terrain/bridge.png` → transparent** (`b>r && b>g-10`, which clears the
water + bluish side-rail while keeping the warm-brown planks), leaving just the wooden walkway on a
transparent field. `drawTerrain` now **layer-renders `b` tiles**: it first draws a base tile — **water
if the bridge is orthogonally adjacent to `~`** (the river span), otherwise the **plains/grass** tile —
then the plank overlay on top. So the same bridge art now overlaps grass on the approaches and water
across the river, continuously. Verified in a live Chapter 1 battle (cropped the left bridge column from
the canvas): planks sit on grass at the approaches and on blue water across the span, no stray blue
edges. `ASSET_VER`→25.

## [v2.8] New fort tile
- **Fort tile replaced**: the flat battlement floor → a proper **stone castle keep** (crenellations,
  window, gate), sliced from the new terrain sheet → `terrain/fort.png`. The `F` tiles now read as
  real strongholds (Garrok "holds the northern fort"). `ASSET_VER`→23.
- *(Two map-look experiments were tried and reverted per feedback: breaking the field up with dirt/sand
  + a `sand` terrain type, then scattered procedural grass tufts.)*
- **Grass plains tile**: the flat plains tile → a **grass-tufts-on-green** tile. The exact tile the
  player wanted was pasted in chat (not saved to disk), so it was recreated by keying the grass tufts
  out of the tile sheet (`new_terrain_A`, which has a baked checkerboard) and compositing them over the
  plains green → `terrain/plain.png`. `drawTerrain` now also **flips open-ground (`.`/`g`) tiles in one
  of 4 orientations per position** so the grass reads natural instead of a repeating grid. `ASSET_VER`→24.

## [v2.7.8] Archer enemy map sprite
Processed the archer walk sheet (4×3, `scratchpad/archer_walk.py`) → `walk/archer.png` + `icons/archer.png`
token, registered `SHEETS.archer` (down/up/left, mirror right — both side rows faced left). The sheet had
a stray floating-face artifact from the generator; the largest-connected-component pass dropped it
automatically (it was a separate blob in empty green). Verified: generic enemy archers resolve to the new
sprite while hero **Senna** (also `cls:'archer'`) keeps her own via the templateId-wins lookup. The archer
class now has both a map walk sprite and a battle animation. `ASSET_VER`→22.

## [v2.7.7] Garrok boss portrait
Resized the framed HD-bust portrait to 264×394 (matching the hero portraits) → `portraits/garrok.png`.
His Ch.1 defeat line (`sp:'garrok'`) already exists, so his portrait now shows on death. Garrok is now
fully bespoke: unique map walk sprite, battle attack animation, and dialogue portrait. `ASSET_VER`→21.

## [v2.7.6] Housekeeping — asset & code cleanup
Swept the project for junk and dead weight:
- **Removed stray assets**: `battle/24ea3a0c-…png` (orphan PixelLab export), `battle/lyra.jpg` (stale
  dup of `lyra.png`), `tokens/garret.png` (misspelled 44 KB duplicate of `garrett.png`), and the
  shipped **`icons/knight.png` placeholder** — deleting it makes knights fall back to the clean
  generated glyph and **removes the teal-striped box that was showing in the unit info card**.
- **Archived the 67 MB `assets/sheets/` source folder** to `art-sources.zip` (12 raw generation sheets,
  never loaded at runtime). `assets/` dropped from ~69 MB to **2.1 MB** — only the folders the game
  actually reads (battle/icons/portraits/terrain/tokens/walk). Sources are recoverable from the zip.
- **Code health**: no `console.log`/debug leftovers (the 3 `console.error` are legit recovery
  handlers), no TODO/FIXME, no commented-out code. Verified a fresh load: all real assets resolve, the
  deleted ones 404→fallback cleanly, the game builds and renders with no JS errors. `ASSET_VER`→20 so
  cached sessions re-fetch and pick up the deletions.

## [v2.7.5] Range-overlay cleanup over the new terrain tiles
Audited the move/attack/danger range system after the v2.7 tile art. **Logic verified correct**: move
respects terrain cost + water/bridges + hostile blocking, `standableTiles` excludes occupied tiles, the
attack fringe = weapon-ring around standable tiles minus the move set, the enemy danger zone = union of
every foe's move+attack, and `attackWeapons` already filters by class/rank/uses (no phantom ranges).
Fixed two **display** regressions the opaque tiles introduced:
- **Walls no longer get tinted** — impassable `#` tiles were being painted red in the danger zone
  (attack rings include in-bounds walls); `drawOverlays` now skips any wall tile.
- **Tints read over tan terrain** — the semi-transparent fills were tuned for the old flat-green map and
  turned muddy over hill/road/village tiles. `tileFill` now lays a subtle darken under the red zones
  (atk/pin/threat) before the color, so move (blue), attack (red), and danger all stay legible on any
  tile. Verified via canvas capture: danger zone contrasts cleanly with the safe green tiles, walls are
  clean, selected-unit move+attack fringes are distinct.

## [v2.7.4] Mage battle animation (re-gen, purple) + Garrok map sprite
**Mage** re-gen landed: a 7-frame ChatGPT strip with **purple** magic (idle → raise tome → purple
portal → purple beam) — purple survives the green key where the old green-on-green version didn't.
Processed via `battle_strip.py` (feet-anchored, `flip:false`), wired `battle/mage.png` +
`BATTLE_META.mage {cols:7, idle:0,windup:1,swing:2,hit:5}`, so every generic enemy mage now casts in
combat (Tobin, a hero mage, still uses his own `battle/tobin.png`).
**Garrok map sprite:** a 4×3 walk sheet (`scratchpad/garrok_walk.py`) — both side rows were drawn
facing left, so output down/up/left and mirror right. Registered `SHEETS.garrok` + `walk/garrok.png`
+ `tokens/garrok.png`. Verified the live Ch.1 boss now resolves to his own walk sprite (not the generic
brigand) on the map, with the boss star on top. `ASSET_VER`→19.

## [v2.7.3] Auto-end turn when all units have acted (QoL)
`refreshFree` previously just toasted "All units have acted — End Turn (E)" once every player unit was
done; it now **auto-ends the player phase** after a short 650ms beat (guarded so it only fires on a live
player turn in the free state with everyone still acted; `clearTimeout`-deduped). Added a persisted
**Options toggle** ("Auto-end turn when all units have acted", default On, saved/loaded via `tf_opts` as
`autoEndTurn`) so players who want manual control can turn it off — then it falls back to the old prompt.
Verified both paths: on → turn flips player→enemy automatically; off → stays on player.

## [v2.7.2] Garrok — Chapter 1 boss battle art
The Ch.1 boss (a named `brigand` with `isBoss`, previously indistinct from his men) now has a personal
battle animation: a fur-cloaked, eye-patched axe chieftain. Gave his chapter def `templateId:'garrok'`
(note: `instantiateEnemy` reads `e.templateId`, not `e.id` — makeUnit's `tpl.id` is bypassed for
enemies), so `drawFighter` picks `battle/garrok.png` over the generic `battle/brigand.png` and
`drawStandee` finds `BATTLE_META.garrok`. Source was an **irregular 2-row (4+3) grid**, so
`scratchpad/garrok_extract.py` auto-detects frames (green-key whole image → row-bands → column-runs)
instead of assuming a strip; feet-anchored, 6 usable frames, `{idle:3,windup:1,swing:2,hit:4}`,
`flip:false`. Verified: the live Ch.1 boss unit resolves to `garrok` and its standee/meta both hit the
new art; phase frames read idle→overhead→chop→drive. On the map he still uses the brigand walk sprite
+ boss star (a unique boss walk sheet would be a separate drop). `ASSET_VER`→18.

## [v2.7.1] Enemy battle animations (brigand, general, archer)
Wired **per-class battle standees** so generic enemies animate their attacks in combat, not just on the
map. `drawStandee` now resolves `BATTLE_META[templateId] || BATTLE_META[cls]` (mirroring the walk-sheet
class fallback; `drawFighter` already fell back to `battle/<cls>.png`). Processed three Gemini 6-frame
attack strips (`scratchpad/battle_strip.py`) with a **feet-anchored** stitch — each frame is aligned by
its foot position so the body stays planted while the weapon swings (these strips step/lunge between
frames, unlike the planted PixelLab hero frames). Green-keyed, downscaled to 130px, facing right
(`flip:false`). Wired: `brigand` (axe overhead chop, 0/2/3/4), `general` (greatsword slash, 0/1/3/4),
`archer` (bow draw — loose frame skipped, 0/2/3/3). Verified: all three load, map to sensible strike
phases, and face the enemy. `ASSET_VER`→17.
- **Mage strip dropped:** its tome and magic are **green** — the same as the chroma key — so extraction
  destroyed them (frame 1 lost its whole upper body). Deleted `battle/mage.png` so enemy mages keep
  their working programmatic art; needs a regen with **blue/purple** magic (or a magenta background).
- The `general` art reads as a crimson-armored boss; assigned to the `general` class for reuse but
  trivially re-pointable to a named boss (`draven`) via one `BATTLE_META` key.

## [v2.7] Pixel-art terrain tiles + first enemy walk sprite (brigand)
**Terrain.** The map was drawn programmatically (flat color + canvas motifs). Added a tile-art layer:
a Gemini-generated 4×4 tileset (magenta-bordered) is sliced by `scratchpad/terrain_slice.py` into
`assets/terrain/<name>.png` (plain, grass, forest, hill, mountain, water, bridge, road, fort, gate,
throne, village, wall, pillar — 40px, box-downscaled from ~480px cells). `drawTerrain` now draws the
tile image when present and **falls back to the programmatic art** per-tile, so partial tilesets work.
`TERRAIN_TILE` maps each terrain char → tile name; `terrainImg()` resolves it; tiles preload at boot.
**Enemy sprites.** Generic enemies can now use **per-class** walk sheets, not just per-character:
`sheetFor` resolves `SHEETS[templateId] || SHEETS[cls]`. First one wired: `brigand` (Gemini 6×3 sheet
→ `scratchpad/brigand_extract.py`, clean green-key, front=down / back=up / side-mirrored=left, 3×3).
So every generic brigand (and Garrok) now walks the map as real pixel art. Verified in Chapter 1:
tiles render (grass/forest/water/bridge/fort/hill/village/wall) and all six brigands use the sprite,
while a non-brigand enemy correctly stays on generated art. `ASSET_VER`→16.

## [v2.6.1] Senna & Mira — animated map walk sprites
Processed two user-supplied Gemini walk sheets (`sheets/senna.png`, `sheets/Gemini_...png` = Mira)
into animated 3×3 map sprites (down/up/left, right mirrored), registered in `SHEETS` and `walk/` +
`tokens/`. These sheets were the *hard* case the README warns about — burned-in labels and **mixed
backgrounds** (bright-green chroma on some rows, textured stone floor/wall on others), unlike the
earlier clean solid-green sheets. New `scratchpad/walk2.py` handles them: a **background-agnostic
border flood-fill** (seed from each cell edge, grow through the connected background, stop at the
character's near-black pixel-art outline) with a per-character key — a low-saturation "muted" test for
Mira's warm green+tan-tile cells, and a **cool blue-gray test** (`b≥r`) for Senna's dark dungeon,
since Senna is warm-toned (brown/tan/green) and separates cleanly from cool stone. Largest-connected-
component drops the label text; feet are bottom-aligned and box-downscaled to `SPRITE_H` (48). Mira's
LEFT row is the mirror of her RIGHT column (her authored LEFT was on un-keyable stone). Verified in
the running game: both sheets load, register, and render crisp on terrain. `ASSET_VER`→15.

## [v2.6] Facing fix — all 10 AI standees now face the enemy
The standees were mirrored the wrong way: PixelLab **"East" art already faces right**, but every
entry (including Lyra's, from the original work) was set `flip:true`, which mirrored them to face
**away** from the opponent. Root cause of the earlier "her art is not facing the proper direction"
report — and it was masked because the offline overlay used to verify each hero applied its own
mirror, so the previews looked correct while the real in-battle transform did not. Fixed by setting
all 10 to `flip:false` and flipping the `drawStandee` default to `false` (right-facing). **Verified in
a real combat** (triggered `performAttack` in the running battle): the left/attacker standee now
faces right toward the defender, both fighters face each other. The `flip` field is kept per-character
so a left-facing sheet can still opt back in with `flip:true`. Portraits were also confirmed working
(dialogue portraits for Lyra & Garrett render fine — the earlier "portraits gone" was a stale browser
cache showing an old build). The teal box in the unit info card is the shipped `icons/knight.png`
placeholder (a class icon, not a portrait) — delete it to fall back to the generated glyph.

### Fixes found via QA
- **Weapon-rank bug:** generic enemies/recruits given Steel/Killer/Silver weapons were never
  granted the rank to wield them, leaving many effectively unarmed. `makeUnit` now guarantees a
  unit can use every weapon it starts with. (Made enemies fight with intended kits → real difficulty.)
- AI "guard" units aggroed from too far; tightened their leash so chokepoints hold.
- Lord target-value lowered so enemies don't laser-focus Lyra unrealistically.
- Chapter 1 map redesigned for a guaranteed safe setup turn (no enemy reaches the deploy zone T1).
- Fixed authored unit placements that landed on walls / overlapped deploy tiles (CH4/5/6).
- Added an Armorslayer to the starting convoy so melee teams always have an anti-armor option.
