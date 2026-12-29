# Spec: 🎃 Halloween Update (Monkey Merge)

Agreed with the user in chat on 2026-10-25. **Status: design, not built.** Items marked *(Claude's call)* were not discussed in detail; the user can change them.

## Why
- An event that makes everyone see "it's Halloween" the moment they join, gives a reason to come back every day (Candy), and adds **limited collectibles** that stay valuable after the event (show-off, trading).
- Monetization: a Robux "fast lane" through the event (user's request).

**Goals**
- Fun for new AND veteran players.
- Limited items people keep forever.
- Robux speeds things up.

**Non-goals**
- New normal tiers.
- Changing the rebirth economy.

**Anti-goals (would make it a failure even if it works)**
- Paid items that break progression for everyone else.
- An event a free player can't meaningfully take part in.
- Losing a limited monkey to a rebirth or a bug.
- Any save corruption.
- Nagging veteran players.

## When
- **ON with the update's release; stays on until the user says stop** (user).
- Switch: `C.EVENT.halloween = true` in Config. Ending = flip it + publish, like the launch sale *(Claude's call)*.
- Everything earned is **kept forever** (user).

## 1. Halloween map (whole main map, user)
- **Darker night-time** base lighting instead of day, but still readable on phones: purple moonlight, orange accents, light fog.
- Jack-o'-lanterns on every plot and around the plaza, plus a few gravestones / candles.
- Bats overhead, Halloween music + ambience.
- Roaming monkeys wear small pumpkin hats.
- Weather still works on top (Night/Storm/Rain looks adjusted so the base night isn't too dark).
- Client-only decor where possible (performance on phones).
- **Haunted Jungle:** the Jungle Search map gets the same night look during the event.

## 2. 🍬 Candy (event currency, saved, kept)
**Sources**
- **Pumpkins:** about 1 in 20 thrown bananas lands as a pumpkin; picking it up gives Candy.
- Playtime rewards and daily quests (Candy added).
- Jungle Search catches (extra in the Haunted Jungle).
- Code `SPOOKY` (one time).

**Target pacing** *(Claude's call; checked with EconomySim / a Candy sim)*
- **Free player: the Pumpkin Monkey in about 2 hours of play** (user).
- About 1 h/day: the Vampire plus a few Haunted mutations within a week.
- **Ghost:** a few days more.
- **Mummy:** a dedicated player.
- **Reaper:** a grind, or Robux.

## 3. 🧙 Witch's Cauldron (shop building at the plaza, Candy prices)
- The 5 Event monkeys.
- 👻 Haunted mutation (pick a monkey → it becomes Haunted).
- 🎃 Halloween plot decor set: pumpkin tank, cauldron stand, gravestone fence/posts, spooky bushes (a new `C.SETS` entry, priced in Candy).
- 🎃 Spooky title.
- A pet costume (pumpkin hat on your pet).

## 4. 🐒 Event monkeys (5, limited; user: no tier, own "EVENT" label)

| Monkey | Earning bonus | Look *(Claude's pitch)* |
|---|---|---|
| 🎃 Pumpkin Monkey | ×2 | carved pumpkin head, vine tail |
| 🧛 Vampire Monkey | ×3 | cape, fangs, slicked hair |
| 👻 Ghost Monkey | ×5 | floating sheet, see-through glow |
| 🧟 Mummy Monkey | ×8 | bandages, glowing eyes |
| 💀 Reaper Gorilla | ×12 | hooded cloak, scythe (top prize) |

**Earning (user: scales with you)**
- Each banana it throws is worth the banana value of your **current buy-tier monkey × its bonus**.
- So it stays useful before and after every rebirth.

**Behaviour (user)**
- Takes a plot slot.
- **Max 5 Event monkeys on your plot at once, one of each kind** (user: max 5; mix left to Claude). Extras/duplicates wait in the bag and can be traded.
  - Why one of each: the strongest plot is then the full set (×2+3+5+8+12 = ×30 of one buy-tier monkey), not 5 Reapers (×60); keeps Robux from doubling the gap, and gives a "collect all 5" goal.
- **Never merges away**: auto-merge, auto-promote, Merge pad, Sell Normal and Equip Best all skip it.
- **Survives rebirth** (stored like bag monkeys).
- Can go into the bag and back.
- Tradeable.

**Mutations**
- Can be **Haunted** (stacks: ×bonus × Haunted mult).
- **No other mutation** (user): a raw Event monkey, or the same monkey with Haunted added.

**Look**
- Own Blender models in the existing monkey style, each with its own throw animation.

**Ways to get them**
- Cauldron (Candy).
- Robux.
- Rare Haunted wild in the Jungle.

## 5. 👻 Haunted mutation (new `C.VARIANTS` entry, limited)
- **Look:** see-through ghostly glow + floating wisps (a physical 3D look, no emoji on the monkey).
- **Mult:** ×6 (between Electric and Prismatic) *(Claude's call)*.
- **Ways to get it:**
  - **Buy it at the Witch's Cauldron** (user): walk up, pick one of your monkeys (plot or bag, normal or Event), pay Candy (or Robux) → it becomes Haunted.
  - 🩸 **Blood Moon**, a new weather that only happens during the event; merges during it can come out Haunted (like Rain → Frosted).
  - Rare Haunted wild monkeys in the Jungle.
- Only obtainable during the event, kept forever, Index tab.

## 6. Index
- New "🎃 EVENT" page: 5 slots marked LIMITED (+ Haunted versions).
- After the event: missed ones show "Event over".
- Haunted gets its own mutation tab like the others.

## 7. 💸 Robux fast lane (user: yes)
**⚠️ Every price needs the user's explicit OK before it goes on sale.**

| Item | Suggested price |
|---|---|
| Candy pack small / medium / big | R$49 / 149 / 399 |
| 🎃 Halloween Pass (×2 Candy for the event, free Pumpkin Monkey, pumpkin aura) | R$249 |
| Event monkey direct buy: Pumpkin / Vampire / Ghost / Mummy / Reaper | R$49 / 99 / 199 / 399 / 799 |
| Haunted Potion | R$99 |

- Ask the user whether these join the launch sale (default: **no**, full price).

## 8. What's New + vault
- A `NEWS` line on the title screen.
- Changelog / Code Map / START HERE updated as usual.

## Constraints
- **Studio isolation:** Monkey Merge place `102172028942276`. Check the window + place id before edits; Roboquest must never be touched.
- **Saves:**
  - New fields only (`d.candy`, `d.event`, Haunted per `C.VARIANTS`).
  - Old saves are padded on load.
  - Test with `noSave` / DevGive so the real save is never touched.
- **Performance:** lean builds, client-side decor/VFX, distance culling.
- **Style:** chunky UI per [[UI Style/Game UI Rules]]; models match the existing monkeys; no studs on trees; no pulsing big buttons.

## Build order *(Claude's call)*
1. Blender: 5 Event monkey models (slowest part; start first).
2. Event switch + Halloween map + night lighting + music.
3. Candy (pumpkin drops, sources, HUD counter, save).
4. Event monkey system (storage, plot slots, earning, skip-merge, rebirth, bag, trade, Index page).
5. Haunted mutation + Blood Moon + potion.
6. Witch's Cauldron shop + decor set + title + pet costume.
7. Haunted Jungle tweaks.
8. Robux products (after price approval), NEWS line.
9. Full playtest + screenshots → the user saves + publishes.

## When the event ends *(Claude's call, user didn't object)*
- The Cauldron closes.
- Robux event items go off sale.
- Event monkeys and Haunted monkeys are kept.
- Leftover Candy is saved for next year's event.
