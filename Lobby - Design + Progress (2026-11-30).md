# Eat the Cake: the LOBBY, parties, settings + music (2026-11-30)

The user (2026-11-30 night): "every person to the second they join the game they gotta eat the big cake, so make it so it doesnt take too long, I'd say around 4-5 minutes to clear the whole cake, then they go into a lobby to which they can then pick which level they wish to do, and invite friends. Please make it high quality. I trust you." Then: "add a settings button so people can do stuff like turn off music, turn off every noise ... I want there to be music playing in the background ... I like the music simulator games use."

## Decisions (the user's answers)
- **Friends = PARTY TELEPORT** (picked over "same server, together" and "solo, invite only"): lobby servers hold several players; you make a party in the lobby, the leader picks a level, the party teleports to its OWN reserved server of that level; when the food is eaten everyone comes back to the lobby. Strangers are never pulled along.
- **Levels unlock IN ORDER**: finishing a level unlocks the next (Burger first, Gingerbread last).

## Design (my calls, the user handed over the how)
- **Servers**: public servers = the big-cake tutorial (the arena at the origin) + the LOBBY (its own plaza far away, `C.LOBBY`). Reserved servers = one level each (TeleportData `{ level, party }`). The user must set **Server size ~10** in Game Settings (was 1).
- **The big cake = the tutorial, ~4-5 min**: the cake shrinks to tiers r 26 / 18 / 11, every row 4 studs (44 tall, ~850 voxels; was r 46/32/20, 60 tall, ~3,800). Model `tools/cake_time_sim.py`: ~3.3 min for a good player, ~5.3 min for a new kid (the tutorial's free Candy Vacuum try eats most of it). Plate, candy ring, collider scaled to match, carpet runs in to the new ring.
- **Graduation**: when the cake is eaten, every player in the arena whose tutorial is done and who ate from this cake gets `cakeDone` (saved) -> a short "TO THE LOBBY!" transition -> the lobby. Burger unlocks. Returning players (cakeDone) spawn in the lobby.
- **Lobby** (third person, no hands, no tummy / hotbar / crosshair): a candy plaza with a fountain + trophy, 9 GATES in an arc (0 = the Birthday Cake replay, 1-8 = the levels), each gate an arch in its level's colours with a mini model of its food on top, its name, LEVEL n, and a lock + "EAT THE <previous> TO UNLOCK" while locked. Walking onto a gate's pad (or the LEVELS button) opens the level card: the food, where it is, x cash, PLAY (solo or with your party).
- **Party**: PARTY button -> window: your party (avatars, leader crown), INVITE FRIENDS (Roblox's invite prompt), players in this lobby with INVITE, LEAVE. An invite pops a card "<name> wants you in their party!" JOIN / NO. Max 6. Only the leader starts a level; members must have eaten the cake.
- **Teleport**: the server saves every member first, reserves a server, teleports the party with a custom loading screen (the level's name). In the level server the first arrival's level loads; at the end: LEVEL COMPLETE! -> unlock the next level for everyone there -> back to a lobby server together (the party re-forms). A LOBBY button leaves a level early. **In Studio** (no teleports there) the same calls run locally: the level loads on this server's stage, "back to the lobby" walks you to the lobby. The real hop needs one test on the published game.
- **Settings** (gear button): MUSIC on/off, SOUNDS on/off (every sound: SoundGroups "Music" + "Sfx"), saved with the profile.
- **Music**: the six APM tracks from Fight for Animals (Happy Adventure, Happy-Go-Lively, Playful Promenade, Sunny Day (a), Fun Adventure A, Happy Song; measured there), shuffled, volume ~0.22.
- **Icons**: new buttons (settings, party, levels, lock ...) get Icon Maker icons (ChatGPT, the existing chat) once the build works; drawn / text stand-ins until then.

## Progress
- [x] 1. Settings + music
- [x] 2. Cake 4-5 min (cake, plate, carpet; the stations were left where they were)
- [x] 3. Lobby map (`build/Lobby.luau`)
- [x] 4. Server flow: cakeDone, lobby spawn, unlocks, party, teleport, level complete, Studio stand-ins
- [x] 5. Client: lobby mode (3rd person, HUD), level card, party window, invites, loading screen, graduation
- [x] 6. Test in Play (everything below the "untested" line excepted)
- [x] 7. Docs

## What was built (2026-11-30 night)
- **Settings + music** (`Client/Sfx`, `Client/Hud`, server): SoundGroups `SfxGroup` + `MusicGroup` in SoundService (every Sfx sound + every Sound that appears in the workspace, e.g. footsteps, joins SfxGroup); `Sfx.setMusic / setSounds` set a group's volume to 1 / 0; the playlist = Fight for Animals' six APM tracks shuffled (`Sfx.MUSIC`, volume 0.22; all six load here). SETTINGS tile (grey, text only for now) under STORE -> window MUSIC / SOUNDS ON-OFF; Act `{k="settings", music, sfx}` -> profile `set` (saved) -> attributes `S_Music`, `S_Sfx`. `Sfx.ambience(on)`: the crowd loop only plays at the arena cake (+ the HotDog stadium).
- **The cake = ~4-5 min**: `C.TIERS` r 26 / 18 / 11, every row 4 studs (44 tall); measured in Play **702 voxels** (was ~3,800). `C.TREAT_COUNT` 24. Plate parts + Collide scaled x0.584 across (heights kept), carpet z 38..126 (`build/World.luau` does the same on a rebuild), the old cake's terrain cleared from the saved place, the intro's walk-in stops at z 62 (`Client/Intro`). Model: `tools/cake_time_sim.py` (~3.3 min a good player, ~5.3 a new kid). **Fix found in testing:** CakeBuild decorated a cake with 0 decorations: fresh terrain can't be raycast in the same frame (the old saved cake used to catch the rays): `task.wait(0.2)` after `fill()` -> 78 decorations.
- **The lobby map** (`build/Lobby.luau`, run in Edit; 676 parts): workspace.Lobby at `C.LOBBY` (-6000, 0, 0): grass skirt, pastel ring floor, the arena's Arch over the Spawn part (z 100), a red carpet to the Fountain (x1.6), 6 benches, 6 lamps, 9 GATES on an arc r 84 (from the spawn: Cake replay left ... Gingerbread right): candy pillars + gold knobs, a beam with a dark sign (`Sub` = LEVEL n / REPLAY / LOCKED, `Title` = the food), a Neon `Portal`, a `Lock` model (padlock on the step), a Neon `Pad` (r 6) in front, the food's mini model on top; bunting between gates; a "PICK YOUR FOOD!" board on candy-cane posts behind; candy trees, lollipops, gumdrops round the edge; cupcakes, donuts, ice creams; a hedge + invisible walls at r 118-121. The 9 mini foods (`ReplicatedStorage.Cake.Models.Mini_<id>`, part-built, pivot at the base, front = -Z): cake, burger, pizza on an easel, pancake stack, hot dog on a tray, melon with a cut face, cheese wedge with holes, 3 sushi rolls on a board, gingerbread house.
- **Server** (`Server/Main.server`): `RESERVED` (a reserved server = one level) / `STUDIO`; profile `cakeDone`, `unlocked` (saved), `where` (Arena / Lobby / Level; attributes `CakeDone`, `Unlocked`, `Where`); the cake's pop-ups / gifts / buddy bites only go to players not in the lobby (`eaters()`); `graduate()` (the cake eaten: Arena players with the tutorial done + a bite of THIS cake (`p.ateCake == cakeRound`) -> cakeDone, Burger open, Fx `graduate`, to the lobby after `C.GRADUATE_AFTER` 6 s); `levelDone()` (Level players: the next level opens, Fx `levelDone`, back after `C.BACK_AFTER` 12 s); parties (`partyOf`, attribute `Party` = the leader's UserId, max `C.PARTY_MAX` 6, invites last 60 s, the leader alone starts, a leader leaving hands it on, PlayerRemoving leaves); `startLevel` = save the party, `TeleportAsync` with `ShouldReserveServer` + TeleportData `{ level, party }`; the reserved server's first arrival runs `goLevel({}, level)`; `backToLobby` = save + TeleportAsync to a public server with `{ party }` (the party re-forms there: `backParty` / `reformParties`); Studio: the same moves in this server (the stage). Acts: `play`, `leave`, `invite`, `join`, `decline`, `leaveParty`, `settings`. Test hooks: `("lobby", plr[, n])`, `("party", leader, member)`.
- **Client** (`Client/Lobby.luau`, new): `Where` -> mode (lobby: Classic camera, zoom 8-45, `Hands.lobby` hides the hands + stops bites, `Hud.setLobby` hides Tummy / Hotbar / Crosshair / CakeEaten / CursorHint); the gates per player (portal colour or grey, padlock, sign text, a NEW! billboard on the newest); pads open the LEVEL CARD (the food turning on rays, LEVEL n OF 8, the place, the setting, xm CASH PER BITE, party size, PLAY! / PLAY WITH n! / LOCKED / LEADER STARTS); tiles LEVELS (pink, a mini burger) + PARTY (blue, the buddy icon) in the lobby, LOBBY (yellow, the fountain) in a level; LEVELS grid; PARTY window (avatars, LEADER chip, INVITE FRIENDS = `SocialService:PromptGameInvite`, LEAVE PARTY, players here with INVITE / IN A PARTY); the invite pop-up (JOIN / NO, 20 s); party news toasts; the TRAVEL screen (the food's colour, rays, the food, OFF TO <place>!, LOADING..., `TeleportService:SetTeleportGui`); LEVEL COMPLETE banner + a BACK TO THE LOBBY IN n chip; the graduation (banner, MC MUNCH, the travel screen, then a letterboxed flight over the plaza + "Walk into the MEGA BURGER gate"); ground arrows to the newest gate until the first PLAY. Offers nobody asked for wait while any window is open (`Hud.busy()`), and opening a lobby window closes an offer card.

## Tested in Play (Studio, 2026-11-30 night)
- The new cake: 702 voxels, 24 treats, 78 decorations (after the fix).
- Graduation: one bite + the test hook eating the rest -> CakeDone, Unlocked 1, to the lobby at 6 s, the flight, MC MUNCH's line; the HUD in lobby mode (PARTY + LEVELS tiles, no tummy / hotbar).
- The gates: Cake REPLAY open, Burger open + NEW!, Pizza grey + padlock + LOCKED.
- Pads: the Burger pad opens its card (all lines right); PLAY! -> the travel screen ("OFF TO BIG BOB'S DINER!") -> Level/Burger on the stage (4,964 voxels), LOBBY tile shown, first person.
- Level done (hook) -> Unlocked 2, LEVEL COMPLETE, back to the lobby at 12 s, the arena cake rebuilt.
- PLAY Pizza -> LOBBY button -> back with Level = Cake; a PLAY of a locked level is refused.
- A returning player (saved cakeDone) spawns in the lobby.
- LEVELS + PARTY windows (pictures in the capture); SETTINGS on / off moves both SoundGroups (and 9 footstep sounds were in SfxGroup); music plays (an APM track, loaded).
- Console clean. Studio = repo (checksums) for every script.

## NOT tested / for the user
- **The real teleports** (Studio can't teleport): PLAY in a live server -> a reserved server, LEVEL COMPLETE -> back to a public lobby, the party re-forming. Test once on the PUBLISHED game with a friend (or two accounts).
- **Two players**: invites, JOIN, the leader starting for the party, leaving (code reviewed, never run with 2 players).
- **The look of the lobby in 3D**: Studio stopped drawing 3D during this session (window minimized / screen locked?): the UI captured fine, the world + every model picture was blank. The lobby, the mini foods on the gates and in the cards, the new small cake and the intro's new stopping point were NOT seen. First thing next session.
- **The user must**: SAVE the place; set **Server size ~10** (Game Settings > Places; it was 1); publish to test the teleports.
- ~~Icons~~ DONE 2026-11-30 night: party / levels / lobby made with the Icon Maker, gear / lock / music_note / speaker / invite_friends reused from the set.
- Balance: a graduate has the cake's tools + ~$100-400; Burger's own tools start at $480 (only the Hand + Robux tools there). Worth a look.


## USER REVIEW 2026-12-01: REDO THE LOOK + THE HUD (not started)
**THE MODEL TO FOLLOW (the user, same day): Clean All The Popcorn's lobby + its GAME SETTINGS panel: [[Eat the Cake/Reference - Clean All The Popcorn lobby (2026-12-01)]].** A themed building with a row of "Create a game!" doors, a row of service stalls, a carpet to the doors, proper lighting, and the GAME SETTINGS / SELECT LEVEL panel. It likely replaces the 9-gate arc + the PARTY window (ask).
**USER ANSWERS (same day): no difficulty; the lobby is a UNIVERSAL hub (not a themed building); NO doors: a straight row of a dusty trip style PADS (glowing outline + arrow, floating screen "No Map Selected" / 0/4 / 15s, "GAME LOBBIES / QUEUE HERE" on the ground, a bulb-lit "JOIN UP HERE!" sign); walk in and the settings + world-select UI pops up. Details in the reference note's last section.**
The user looked at the lobby (pictures: the plaza from above, the arch side, the gates close up, the spawn view with the NEW! label, the HUD column, a phone with their red drawing). The systems are not in question; the LOOK and the HUD buttons are. Rules behind each point: [[Building Rules/Art, Atmosphere + HUD Symbols (USER LESSON 2026-12-01)]].
**World**
- [ ] **No baseplate in view**: the plaza sits on a flat green plane to the horizon. Close the horizon (candy-land hills / terrain, giant desserts in the distance, a backdrop, fog, sky).
- [ ] **Atmosphere**: "disgusting" as a whole although the props were fine. The white floor + bloom wash everything out; the props stand alone on empty floor. Redo the ground (patterned candy tiles, paths, borders, flower / candy beds), cluster the decorations, fill the empty areas, set a colour mood (light, colour correction), one style.
- [ ] **Gate food models (Mini_<id>, 9) are part stacks**: replace with real 3D models (Claude Design or a proper Blender model): cake, burger, pizza, pancakes, hot dog, watermelon, cheese, sushi, gingerbread house. The gates themselves (white candy pillars, flat Neon portals, dark signs) also read as basic parts: give them real modelled / textured designs.
- [ ] **The fountain**: a lively, well-made, ANIMATED fountain (a real decorated model, water jets / arcs, splashes, ripples on the pool, mist, a water sound).
- [ ] The flat pink "THE GREAT FOOD TOUR / PICK YOUR FOOD!" board and the plain white arch sign: proper designed signage.
**HUD**
- [ ] Buttons = bare SYMBOLS with the name under them (no square tiles) like Monkey Merge HUD v3 / Fight for Animals.
- [ ] One straight vertical column (PARTY currently sits to the LEFT of LEVELS; the user's drawing puts the buttons stacked in the line).
- [ ] All buttons the same size; SETTINGS (the gear) moves to the TOP LEFT, out of the column.
- [ ] Ask about the TAB / B key caps on the new symbol buttons.
- [ ] Check on a phone size (the user's phone picture) + the overlap check.

## REDONE 2026-12-01 (the user: "Ok, now fix our game up")
Every point of the review list above, as built:
- [x] **No baseplate in view:** the square is ringed by the arena town's buildings (Apartment, House1/2, ClockTower, ItalianHouse x2, Hotel, Shop, Diner, Tower x2, Chalet), pine woods past them, 12 Mountains + 4 FarTowers on the horizon. Checked from the spawn, the fountain and the pads.
- [x] **Atmosphere / decoration:** Pavement square + Brick paths and ring (real materials, not flat SmoothPlastic), raised grass tree beds with kerbs, benches round the fountain + along the path, street lamps, food statues on pedestals (cupcake, donut, ice cream, lollipop), cafe tables, two market stalls. The spawn moved in (z 60) so the square isn't a sea of paving.
- [x] **Gate foods built from parts:** gone from the world (no gates). The Mini_<id> part models only remain inside the SELECT MAP cards + the travel screen: replace those with real models / icons later.
- [x] **The fountain:** the Fountain model x1.9 now SPRAYS (a jet from the spout, a fan of spray, a curtain falling off the middle bowl, mist on the pool, all ParticleEmitters) + a looping water sound. It is still the same model underneath: a better MODEL (Claude Design) is the next step if the user wants it.
- [x] **The pads (a dusty trip):** 5 in one row at the north: dark slab, glowing white outline + soft light walls, an arrow in, a dark screen on two posts ("No Map Selected / Walk in to play! / 0/4 / 15", then "Creating a lobby... / X is picking a map", then the map + "Host: X" + n/max + the countdown), "GAME LOBBIES / QUEUE HERE" on the ground, a tilted JOIN UP HERE! board ringed with chasing bulbs.
- [x] **The window (Clean All The Popcorn's, no difficulty):** GAME SETTINGS (MAX PLAYERS - n +, MAP: name, FRIENDS ONLY ON/OFF, INVITE FRIENDS!, Auto confirming in Ns..., CONFIRM) + SELECT MAP (9 cards: picture, LEVEL n, name, EATEN! / NEW! / "Eat the X to unlock" with a padlock; the picked one ringed yellow; scrolls to it) + CLICK TO LEAVE. The X = leave too.
- [x] **HUD:** symbol buttons, one column, one size; SETTINGS gear top left. (TAB / B key caps kept: still to ask the user.)
- [x] The PARTY window is GONE (a pad's group = your party; friends via FRIENDS ONLY + INVITE FRIENDS!). The user's words pointed that way; worth confirming once.

**Not done / to check with the user:**
- Two players on one pad, FRIENDS ONLY, and the real teleport (Studio can't): test on the published game with a friend.
- The SELECT MAP card pictures are the old part-built Mini models (small, in UI only): real pictures or icons later.
- A better fountain MODEL (Claude Design) and real food models if wanted.
- Key caps TAB / B on the symbol buttons: keep or drop?
- The place is NOT saved: the user must SAVE.

### SMALLER + ENCLOSED (2026-12-01, same day)
The user: "The lobby is overall too big ... users are going to ... be confused on where to go ... make it smaller like I shown you in those other games. And also enclose it." Rebuilt as a ~120 x 110 courtyard inside a brick-and-stone wall (pillars with glowing globes), everything a short walk from the spawn: spawn -> fountain -> the row of pads, the sign over them. Details in the START HERE log. **Rule for lobbies from now on: SMALL (everything within ~80 studs of the spawn) and ENCLOSED (a wall / buildings all round), like a dusty trip + Clean All The Popcorn.**

### NO FOUNTAIN + NO GLARE (2026-12-01, same day)
"The lighting on those buildings is almost blinding ... get rid of the water fountain and find a replacement because when the user spawns in they cant even see the places to go play". The fountain is gone: a low marble medallion with the cake inlaid replaces it (benches + lamps round it), so the pads are in view from the spawn. The buildings got textured, darker surfaces and the lobby a softer light (see the START HERE log). **Rule: nothing tall between a spawn and the thing players must find.**
