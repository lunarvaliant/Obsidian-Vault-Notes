# Spec: 🌌 Galaxy monkeys + Tiers 45-64 (design agreed 2026-10-06)

Status: approved by the user 2026-10-06. **Part A (Galaxy) BUILT + tested 2026-10-07** (plan [[Game Design/Plan - Galaxy Monkeys]], Changelog 2026-10-06). Next: Part B plan (tiers 45-64).

## Why
- Late-game players (at/after Primal God, T44) run out of goals: the user wants **more monkeys for the late game** and **more kinds of shiny**.
- Long-term vision (user): a **shiny inventory** with counts of each shiny, and **trading** later. Not in this update, but the data must be ready for it (see "Later: inventory + trading").

## Decisions (user, 2026-10-06)
| Question | Answer |
|---|---|
| How do you get a Galaxy? | **Fuse shinies** at a machine (not luck) |
| Name clash (tier 22 was "Galaxy Monkey") | **Rename tier 22 → "Nebula Monkey"**; "Galaxy" is the variant |
| Pacing of T45-64 | **About 1 more week**: T64 ≈ 130 h perfect play (≈ 2 weeks for a dedicated player) |
| Where to fuse | **Big Galaxy Machine in the plaza** (golden fountain) |
| Fuse count | **3** Shinies → 1 Galaxy (Claude proposed 3 instead of 5: matches "3 of the same", shinies already merge in 3s; user OK'd the section) |
| Roster, pacing, build order | Approved as below |

---

## Part A: 🌌 Galaxy monkeys

### Rules (player view)
- **Galaxy Machine**: 3 Shinies of the same monkey → 1 Galaxy of that monkey (same tier).
- **×15 bananas** (Shiny ×3). Alternative for the same 3 shinies: Merge pad → 1 Shiny of the next tier (= ×12). Fusing is a bit better + rarer.
- Same as shinies: takes a plot slot (40 cap), merges 3 → 1 only with Galaxies, moves up with the buy tier (`C.promote`), auto-merges when the plot is full (after normals and shinies), **lost on rebirth**, discovery kept forever.
- Never from luck. (Lucky pass / Shiny Luck / x2 Shiny event help indirectly: more shinies.)

### Numbers (Config)
- `C.GALAXY_MULT = 15`, `C.FUSE_COUNT = 3`.
- Index rewards: `C.INDEX_REWARDS.galaxy = {3, 6, 10, 15, 20}` (+5% money each, max +25%, like shinies). `C.indexBonus(disc, shinyDisc, galaxyDisc)`.
- Economy: luck/dedication bonus on top (like shinies), not in the rebirth calibration.

### Look
- Dark navy-purple tint + twinkling star particles + purple glow (`galaxyLook`, server, like `shinyLook`).
- Nameplate "🌌 Galaxy <name>" in purple, second line "GALAXY • Tier N".
- Model attributes: `Shiny = true` **and** `Galaxy = true`, so every shiny move works for free (glide, twinkle, pet float); looks check `Galaxy` first.
- Roaming ring: purple + star twinkles. Pet: galaxy tint + purple trail.

### The Galaxy Machine (plaza, by the golden fountain)
- Big swirling portal (lean: few parts, Beam/ParticleEmitter swirl, client-side spin).
- ProximityPrompt / walk-up → panel listing every tier with ≥ 3 shinies, each with **FUSE**. Nothing to fuse → "Get 3 Shinies of the same monkey ✨".
- Fuse: 3 small shiny clones spiral into the portal → Galaxy bursts out (client-side, **all players see it**) → server-wide shout "🌌 <name> fused a Galaxy <monkey>!" → Galaxy appears on the plot.

### Code changes
**Config**: constants above; rename tier 22; `indexBonus` 3rd arg.

**GameServer**
- Data: `d.galaxy` (NT array of counts) + `d.galaxyDisc` (NT bools), next to `d.shiny`/`d.shinyDisc` → **no save migration** (load code pads missing arrays/tiers like it does for shiny).
- Everywhere shiny is handled, add galaxy: `slots`, `fit` (merge order: counts → shiny → galaxy; still returns false if it can't fit), `slotOrder` (galaxy > shiny > normal within a tier), production (`slotOrder` value + throw value: `Galaxy and GALAXY_MULT or Shiny and SHINY_MULT or 1`), Golden Slot gain calc, Merge pad + UpgradeTier promote, rebirth (wipe `galaxy`, keep `galaxyDisc`), `discover` ("🌌 NEW GALAXY: …"), sync attrs `Galaxy` / `GalaxyDisc`, `renderMonkeys`, best-monkey checks, pet (`d.pet = {t, s, g}`; old saves without `g` still work), indexBonus call.
- New remote `Fuse(tier)`: validate integer 1..NT, player near the machine, `d.shiny[t] >= 3` → `shiny[t] -= 3; galaxy[t] += 1`; discover, render, sync, broadcast the fuse to all clients (animation + shout), analytics track. Always fits (3 slots → 1).
- Owner/Friend Panel: spawn galaxies (`spawn` action gets a variant), `DevSet(plr, "galaxy", …)`.

**Client**
- Index toggle → 3 tabs: 🐒 Normal / ✨ Shiny / 🌌 Galaxy (value shows ×15), pet picking per tab.
- Machine panel + fuse animation; roaming ring + pet galaxy look.
- `NEWS` line (What's New): 🌌 Galaxy monkeys + 20 new monkeys.

---

## Part B: Tiers 45-64

### Unlocking
- `C.MAX_BUY_TIER` 40 → **60**; 61-64 merge-only (same pattern as 41-44 today). **Changed 2026-10-21: 64, every tier buyable** (tester request).
- `C.INDEX_REWARDS.normal` = {10, 20, 30, 40, 44, **54, 64**}.

### Roster
| # | Name | Body | Look |
|---|---|---|---|
| 45 | Pharaoh Monkey | monkey | gold-and-blue headdress, gold collar |
| 46 | Knight Monkey | monkey | steel helmet, red plume |
| 47 | Superhero Monkey | monkey | red cape, eye mask, chest emblem |
| 48 | DJ Monkey | monkey | headphones, neon shades, music-note particles |
| 49 | Alien Monkey | monkey | green, antennae, glowing eyes |
| 50 | Candy Monkey | monkey | pink/white swirl, candy crown, sprinkles |
| 51 | Neon Monkey | monkey | black with glowing cyan stripes (fx) |
| 52 | Glitch Monkey | monkey | flickering pixel cubes (fx) |
| 53 | Phoenix Monkey | monkey | fire wings, flames |
| 54 | Time Monkey | monkey | clock halo, floating gears |
| 55 | Gladiator Gorilla | gorilla | Roman helmet + crest |
| 56 | Steampunk Gorilla | gorilla | goggles, top hat, brass gears |
| 57 | Golem Gorilla | gorilla | stone body, moss, glowing runes (fx/material) |
| 58 | Thunder Gorilla | gorilla | winged helmet, lightning |
| 59 | Spirit Gorilla | gorilla | see-through teal, ghost flames (fx) |
| 60 | Titan Gorilla | gorilla | heavy armor, 1.25× (last buyable) |
| 61 | Eclipse Gorilla | gorilla | black, golden corona (fx; merge only) |
| 62 | Supernova Gorilla | gorilla | white-hot glow, exploding stars (fx) |
| 63 | Eternal Gorilla | gorilla | white & gold, wings, double halo |
| 64 | Banana Emperor | gorilla | 1.5×, crown + cape + banana scepter, rainbow banana bunch |

Build per Playbook #5 (Blender → `AccessoriesRaw` / `GorillaAccessories` → `Assets.Tiers.T45..T64` + `Assets.Bananas.B45..B64`, `C.TIERS` + `C.TIER_COLORS` rows). ~14 accessory sets; fx-only tiers reuse bodies. **Screenshots of all 20 to the user before the economy step.**

### Economy (EconomySim, Playbook #4)
- Targets: T1-T44 pacing **unchanged** (Primal God ≈ 65 h perfect, ~rebirth #21); **T64 ≈ 130 h perfect**; late runs ~6 h, ~2 new tiers per run; soft wall (×3 price tail) moves to after T64.
- Extend `C.REBIRTH_COSTS` and recalibrate from #22 on; check `tierUpgradeNeed` (T60 = 2,910 monkeys) and `SUFFIX` (goes to Vg = 1e63; extend if the sim's max money goes past it). T64 banana = 4^63 ≈ 8.5e37 per throw.
- Show the user a **before/after table** (run times, rebirth prices for #22+) before applying. **Live impact**: players past rebirth #21 get new rebirth prices.

---

## Testing (Studio, save isolated: `u<id>_studio`, `DevGive(plr, 0)` = noSave)
- Galaxy: `DevSet` shiny with 3+ of a tier → fuse at the machine (counts, Index tab, milestone bonus, pet, roaming ring, nameplate, shout + animation); Merge pad merges galaxies; tier upgrade promotes them; full plot auto-merge; rebirth wipes galaxies, keeps discovery; fuse refused when < 3 or far from machine.
- Tiers: `DevSet(plr, "counts", …)` with 45-64: all throw bananas, nameplates/Index/rings OK; sim journey table; fresh-player playtest (pads sane).
- No console errors. Vault: Changelog, Code Map, Tier Roster (64), Economy Design, NEWS.

## Out of scope / later: shiny inventory + trading (Update B)
- Galaxy counts are stored like shinies (`variant × tier` counts), so trades can move counts without a save migration.
- **Big open question for Update B**: shinies/galaxies must survive rebirth to be worth trading, but a kept high-tier shiny producing bananas on a fresh run breaks rebirth pacing. Options to design then: inventory items give a % bonus instead of producing, or equip limits by tier, etc.
- Trading safety to design then: same server only, both confirm + countdown, atomic swap + save both, trade log, no Robux.
