# Funnels - Eat the Cake (2026-12-02)

The user: "Install many funnels to keep track of EVERYTHING". Built in `src/Server/Analytics.luau` (`ServerStorage.Analytics`), off Clear Dungeon for Egg's module ([[Funnels - 2026-11-29]]). **Shows on the Creator Dashboard only after the user publishes** (AnalyticsService sends nothing from Studio; there every event is mirrored into the ServerStorage attribute `CakeAnalytics`). Budget: funnels 9 of 10, currency Cash, custom event names 14 of 100.

## Funnels (Creator Dashboard > Analytics > Funnels)
| Funnel | One session = | Steps | Split by (fields) |
|---|---|---|---|
| **Onboarding** (Roblox's own) | the player, once (saved `ob`) | 1 Player Joined, 2 Watched The Intro, 3 Filled Tummy, 4 Reached The Milk Bar, 5 Emptied Tummy, 6 Bought A Tool, 7 Bought An Upgrade, 8 Took The Free Vacuum, 9 Vacuumed The Cake, 10 Read The Cake Gifts, 11 Finished Tutorial, 12 Ate The Big Cake, 13 Entered The Lobby, 14 Stepped On A Pad, 15 Started A Level, 16 Ate A Level | - |
| **Levels** | the player (user id), across visits | step i = ate level i the first time: Cake, Burger, Pizza, Pancakes, HotDog, Watermelon, Cheese, Sushi, Gingerbread | - |
| **Level Run** | one visit to a level | Arrived, First Bite, 10 / 25 / 50 / 75 Pct Eaten, Ate It All | Level, Party size, First Time / Replay |
| **Party** | one time on a lobby pad | On A Pad, Left For The Level, Arrived | Role (Host / Joiner), Level |
| **Shop** (Robux) | each STORE window / offer card seen | Saw Offer, Pressed Buy, Bought | From (Store Window, Offer full / try / expired / poor / starter / cake / hard / ask, Button), Item |
| **Spending** (cash) | each TOOL SHOP / UPGRADES window | Opened, Bought | Window, Level |
| **Playtime** | one visit (carried over teleports) | Joined, 1, 2, 5, 10, 15, 20, 30, 45, 60 Min | Visit (First / Returning), Levels Eaten |
| **Ads** | each WATCH AD press | Pressed Watch Ad, Watched To End, Got Reward | Item |
| **Free Try** | each free try offered | Try Ready, Took The Try, Try Ended, Bought It | Tool |

Only players who joined AFTER this update are in Onboarding (old profiles have no `ob`).

## Economy (Analytics > Economy, currency Cash; field 01 = Level)
- In: **Bite**, **Buddy Bite** (summed, sent once a minute), **Cake Gift 1-5** (the CAKE EATEN milestones), **IAP <product>** (Robux cash), **Lobby Pack** (Robux cash bought in the lobby, paid at the next level's start).
- Out: **Tool <id>**, **Upgrade <id> <level>**, **Run Reset** (cash left behind when the next level's fresh run starts).

## Custom events (Analytics > Custom Events)
TummyFull (Level, Auto Gulp yes/no), TummyEmptied (Level, How: Milk Bar / Auto Gulp, Last Pour), TooHard (value = hardness; Level, Tool; max 1 per 10 s), NotEnoughCash (value = the shortfall; Level, What: Tool / Upgrade, Item), LevelDone (value = minutes; Level, Party, First Time / Replay), LevelLeft (value = % eaten; Level, How: Lobby Button / Quit, Minutes), SessionEnded (value = minutes; Where, Levels Eaten, Tutorial step), PerkGranted (value = minutes, 0 = pass; Perk, How: try / rent / gift / ad / pass, Level), FeatureOpened (Window: Store / Tool Shop / Upgrades / Settings / Pad Settings, Level), SettingChanged (Setting, On/Off), TravelFailed (To, Result), AdNotShown (Item, Result), ToolEquipped (Tool, Level), PartyStarted (value = party size; Level, Max, Friends Only / Open).

## Questions they answer
- Where do new players quit? Onboarding (each step's drop).
- How far do players get? Levels; and inside a level, Level Run (which % they stop at, solo vs party, first time vs replay).
- Do parties start? Party (pads stepped on vs levels left for; Arrived = teleports that worked) + TravelFailed.
- Do the offers sell? Shop split by From (which offer headline sells); Free Try (does a try turn into a sale).
- Is the cash economy fair? NotEnoughCash by Level / Item, Spending, Economy in vs out per level.
- How long do visits last? Playtime + SessionEnded (where they were when they left).

## Tested (Studio, 2026-12-02)
All 9 funnels, the economy and the custom events fired with no AnalyticsService warning: onboarding 1-16, the Store / Upgrades / Tool Shop / pad windows, a pad for 1 to the Burger (Party 1-3, Run Reset, Level Run 1), the CAKE EATEN gifts to Ate It All + LevelDone, IAP Cash50, a free Vacuum try (ready, taken, ended, the "try" offer, bought), the ad (Studio played it: Watched To End + Got Reward), bites + buddy bites summed, settings, equip, LevelLeft by the LOBBY button. Not testable in Studio: real teleports (Party Arrived on a level server, TravelFailed), SessionEnded (on leaving).

## First read (2026-12-03, live, 7 days)
Onboarding (63 new players): 63 > 60 intro > **48 filled tummy** > 41 Milk Bar > 39 emptied > 33 tool > **24 upgrade** > 24 > 24 > 24 > (11 ?) > 20 ate the big cake > 20 lobby > 15 pad > 14 started a level (16 not seen). Playtime (70 users): 70 > 52 (1 min) > 41 (2) > 22 (5) > **8 (10)** > 2 (15) > 2 (20).
- Lost on the first bites (2 > 3, 20 %): the intro left you 36 studs from the cake, the Hand reaches 12, and an out-of-reach click did nothing. Fixed 2026-12-03 (arrows + "Walk up to the cake" message).
- Lost after reaching a level (14 started, 2 at 15 min): every level is a fresh run but its cheapest tool cost 120 x m (~88 Hand tummies in the Burger). Fixed 2026-12-03 (level tools 2 / 25 / 120 x m).
- Lost at "buy an upgrade" (33 > 24, 27 %): after the Spoon you had ~$0.25-0.45 and the cheapest upgrade cost $0.50, so nothing could be bought. Fixed 2026-12-03 (round 2): buying the tutorial tool tops you up to the cheapest upgrade (Cash economy: Onboarding / "Tutorial Gift").
- Lobby > pad (20 > 15): no bug found; read as a natural stop after finishing the cake. Look at Party next time.
- The user reads the dashboard on their phone and sends screenshots (the browser pane can't sign in: Quick Sign In did not work for them).
