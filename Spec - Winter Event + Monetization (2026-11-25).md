# Spec: Winter Event + Monetization Update (2026-11-25)

**Status: APPROVED by the user 2026-11-25 ("I approve of everything"), with: events never end by themselves ("Don't auto end events i'll let yk when to end them").**

## Why
The user: "our shop doesn't have a really cool featured item like other games where they sell animals for robux. Brainstorm ways to get monitization and get sales, once we do this we begin making plans for the first Event monkey purchased by robux thru the shop." Event monkeys are the user's own system: monkeys outside the regular 64, earned in events "from time to time". Winter was chosen because "winter is coming right after thanksgiving everyone is going to be in winter mode".

## Goals
- The **Frost Titan Gorilla** is the first thing in the Shop, on a page that looks "wonderful with beautiful animation": glowing rays, laser eyes.
- A **Winter event** of 6 Event monkeys: the Titan (Robux only, strongest) + 5 others bought with Robux or **Snowflakes**.
- Snowflakes come from **quests, playtime rewards and snowflakes the monkeys throw into the pit**, with a **counter**.
- A **reusable, organized event system**, documented in the vault so every future event is a settings table + models (user: "make a system that makes this organized, make sure to document everything in the vault").
- More sales: **2x Offline Cash for Robux**, a **server shout-out** for Event monkeys, **gifting** Event monkeys, **packs at the moments the player needs them**.

## Non-goals (this update)
- No Cauldron / stall to walk to (user: "users might not visit"); everything is in the Shop.
- No Robux-for-Snowflakes packs (not asked; can come later).
- No winter decorations on the islands yet (can come later).
- No trading changes (trading stays off).

## Anti-goals
- **Paid random items, ever** (user: "we never do paid random items ... even if they chose the free route we never make them gamble"). Every item is a direct buy: you see exactly what you get.
- Made-up old prices or fake timers. The countdown is the real event end.
- Offers parked on the HUD, or popups at bad moments.
- Robux monkeys that break the game's balance.

## Decided by the user
- Theme Winter; top monkey **Frost Titan Gorilla**, Robux only, featured at the very top of the Shop.
- The other 5 (approved as pitched): Snowball x2, Gingerbread x3, Elf x5, Reindeer x8, Santa x12 (bonus = times the player's current best buyable monkey, like Halloween).
- Snowflakes from quests, playtime rewards, monkeys dropping them in the pit; a counter.
- Shop layout: "right under the big monkey that's at the very top, there's the event tab, and in there you have the decorated section and panel that shows all the monkeys from the event, their price with event tokens and with robux".
- The reusable event system (approach 1), documented in the vault.
- Ideas 3-7 from the brainstorm: 2x Offline Robux button, shout-out, free path, gifting, packs at convenient times.

## Approaches considered
1. **Reusable event system (chosen by the user):** the Halloween code becomes one general system driven by a settings table per event. More work now; every later event is cheap; one place to fix bugs.
2. Quick Winter copy of the Halloween code: fastest now, but every event copies it again and bugs live in several places.
3. Build Winter from scratch: rejected, the system exists.

## 1. The event system
- **Config `C.EVENTS`** = one table per event: `key`, `name`, `coin = {key, name, icon}`, `ON` (the switch; the user decides when it ends), optional `ends` (UTC, only if the user sets an end), `monkeys` (tier numbers), `sources` (quest +n, quest bonus +n, each playtime tile +n, pit drop every min-max seconds, n per drop), `shop` (featured tier, section title, colours, decor).
- **`C.EVENT_TIERS`** stays the single list of Event monkeys: 65-69 Halloween, **70-75 Winter**. Each row gets `event = "halloween" | "winter"`, `bonus`, `coins` (price in that event's coin; nil = Robux only), `robux`, `color`, `body`, `product`, `gift` (product ids). `C.ALL` becomes 75.
- **`C.activeEvent()`** returns the live event (its `ON` switch; events never end by themselves; an optional real `ends` time only if the user sets one) or nil. It replaces `C.halloween()` in all coin / drop / reward code. Halloween-only things (Haunted mutation, night sky, Cauldron) stay keyed to the Halloween entry.
- **Coins**: one save table `d.coins = {candy = n, snowflakes = n}` (old `d.candy` moved into it on load); attribute `Coin_<key>`. Coins are kept after the event but only spend while their event is on (*my call*: never take away what a player earned).
- **Event monkey rules (unchanged from Halloween)**: own plot slot, never merged / promoted / sold by Sell Normal, survive rebirth, can go in the bag, earn `bonus x` the current buy-tier monkey, kept forever, off sale once the event ends (LIMITED). Plot rule becomes **one of each kind on the plot** (Halloween's "max 5" was one of each of 5 kinds; *my call*).
- Index: the Event page lists every Event monkey grouped by event (Halloween, Winter).
- Owner panel: give coins, spawn any Event monkey (as for Halloween).
- **Vault**: a new note `Game Design/Event System.md` = how events work and the checklist to run one (config entry, portraits, models, products, test hooks, end-of-event steps).

## 2. The Winter event
- **No automatic end (user: "Don't auto end events i'll let yk when to end them")**: the event is on from the update's release until the user says to end it (then its switch goes off). So there is **no countdown** while no end is set (no fake timers); if the user later gives an end date, a real countdown can show.
- **Monkeys**: see the price table (section 9). The Titan is Robux only.
- **Snowflake sources**: finished quests, the all-quests bonus, playtime rewards, and a monkey throws a **snowflake** into the pit every so often while the player is on their island (picked up like bananas).
- **The pace (user, 2026-11-25): "I want players to get the first event monkey from their first session, of like 10ish minutes"; "you get the second monkey after 1 hour, then 3 hours, then 6 hours, and so on".** Counted in play time. Target for an average player (tuned with a small simulator, `RobloxTools/econ_sim.py` style):
  | Monkey | Owned after about | Snowflake price |
  |---|---|---|
  | Snowball | 10 min (first session) | 100 |
  | Gingerbread | 1 h | 150 |
  | Elf | 3 h | 400 |
  | Reindeer | 6 h | 600 |
  | Santa | 10 h (*my call* for "and so on") | 800 |
  - Base income about 200 Snowflakes per hour of play (mostly pit drops; quests and playtime add to it). Exact numbers in config, tuned by the simulation.
- **The first monkey is rigged (user: "rig it a little bit ... so they get enough snowflakes to buy the first monkey")**: until a player owns their first Winter monkey, snowflakes drop into their pit much faster, and if they are still short at about 10 minutes of play, the next drop is a big glowing snowflake worth the rest. It is always earned in the pit (never a silent number change), and it never feels like a gamble.
- **Guided first buy (user: "when the player has enough snowflakes to get the first monkey guide them, open the shop, and tell them to buy it using snowflakes")**: the first time a player can afford the Snowball Monkey (after the tutorial, not during a cutscene), the GUIDE opens the Shop at the Winter section, the spotlight lights the Snowball's Snowflake button, and the card says "You have enough Snowflakes! Buy the Snowball Monkey!". After the buy: the NEW! moment and the shout-out. Once per player.
- **Counter**: a Snowflake counter (the ChatGPT `snowflake` icon + the number) just above the bottom counters; tapping it opens the Shop at the Winter section. On small screens it steps aside with the other HUD while a menu is open.

## 3. The Shop page (top to bottom)
1. **Frost Titan Gorilla, featured** (replaces today's featured card while the event runs; the Starter Pack moves to its own card under the Winter section):
   - a big icy card (deep blue to ice-blue gradient, studs, a frosted gold edge), turning ice-blue rays behind him, snow falling inside the card, sweeping shine bars;
   - the Titan's 3D model turning slowly in the middle with a glow, **laser eyes**: two ice-blue beams that flare out from his eyes every few seconds, with a flash;
   - a red **LIMITED** tag, the title in icy ink, "Earns **x20** your best monkey!", "WINTER EVENT" (a real countdown only if the user sets an end date);
   - a big green Robux button + a pink gift button.
2. **Winter section** right under it: a "-- WINTER EVENT --" heading, then a decorated panel (snowy header with icicles, the Snowflake count, snowflakes drifting), and the 5 monkey cards: each monkey's 3D model turning on rays, its name, "x5 your best", **two buttons**: the Snowflake price (lit when affordable) and the Robux price, plus a small gift button and an "OWNED" mark.
3. The usual sections (Starter Pack while not bought, Passes, Boosts, Cash, Weather).
- A "Winter" side tab first; a red "NEW" dot on the Shop button the first time the event is seen.

## 4. Frost Titan Gorilla (the look)
- **Portraits first**: all 6 monkeys get a portrait with the user's ChatGPT Icon Maker; the user approves them before any 3D work. They are also the Shop / Index icons.
- **Models**: Blender, the same pipeline as the Halloween Event monkeys (`RobloxTools/models/halloween/EventMonkeys.blend`: the real monkey / gorilla body meshes + accessories), a new scene for Winter. Each monkey gets its own throw animation.
- Titan: the gorilla body, about 1.4x bigger, ice armour plates, crystal spikes on the shoulders and back, glowing ice-blue eyes; in the world a frost aura and light snow around him; in his throw he fires an ice beam from his eyes into the pit (*my call*, the in-world version of the laser eyes).

## 5. 2x Offline Cash (Robux)
- The Offline Cash card gets a second button beside Collect: **"2x" + the Robux price** (like the user's reference). Buying it doubles that welcome-back amount (the server pays the same amount again, once, only for that card, within 10 minutes).

## 6. Server shout-out
- When anyone gets an Event monkey (Robux, gift or Snowflakes), every player sees big white text: "**BOESmall** got the **Frost Titan Gorilla**!" (the monkey's name in its colour; gold sparkle for the Titan), at most one at a time.

## 7. Gifting
- Every Event monkey card has a gift button, using the existing gift picker (players in the server) and the existing gift delivery (works even if they leave). One gift product per Event monkey, same price.

## 8. Packs at the right moments
- **Starter Pack**: offered right after the tutorial's "Tutorial complete!" (about 20 s later), not 4 minutes in; once per player.
- **Rebirth Pack**: offered the first time the player can afford a rebirth (the existing 1-hour offer).
- **Cash packs**: when a Buy pad needs more cash than the player has (already in the game).
- Never during the tutorial, a cutscene or an open menu; at most one offer card per session per kind (as today).

## 9. Prices
**Robux prices SET BY THE USER (2026-11-25): "tone it down to 29 Snowball, 59 Ginger, 99 Elf, 199 Reindeer, 299 Santa, 399 Frost Titan".** (I had suggested 49 / 99 / 199 / 399 / 799 / 1,299.)
| Item | Bonus | Snowflakes | Robux |
|---|---|---|---|
| Snowball Monkey | x2 | 100 | **29** |
| Gingerbread Monkey | x3 | 150 | **59** |
| Elf Monkey | x5 | 400 | **99** |
| Reindeer Monkey | x8 | 600 | **199** |
| Santa Monkey | x12 | 800 | **299** |
| **Frost Titan Gorilla** | **x20** | Robux only | **399** |
| 2x Offline Cash | | | 29 (approved) |
- Snowflake prices follow the user's play-time pace (section 2): 10 min / 1 h / 3 h / 6 h / 10 h. Gift versions cost the same as the monkey. Never discounted by a sale.
- Products are created with `RobloxTools/create_monetization.py` (Open Cloud; the key stays in the environment).

## 10. Measuring it
- Custom event `EventMonkey` (CustomField01 = monkey, CustomField02 = robux / snowflakes / gift) and the economy events (Snowflakes as a currency: earned by source, spent by monkey). The existing funnels keep running.

## Left to the builder
Sizes, colours, animation timings, the snowflake throw look, how the laser beams are drawn, the Winter panel's decor details, the model details within the portraits the user approves.
