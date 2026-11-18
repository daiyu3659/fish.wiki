[中文](玩法与鱼种) | [English](Gameplay-and-Fish)

# Gameplay and Fish

One run is "cast → wait for the bite → strike → fight → result". After the result the line returns to the bank and you can cast again immediately. Every number below comes from the CONFIG object in index.html.

## Run flow

| Stage | State | What the player sees |
| --- | --- | --- |
| Charge | CHARGING | Power bar at the bottom, percentage grows while held |
| Cast | FLY | Camera follows the cast direction, float flies along a parabola |
| Wait | WAITING | Float bobs on the water; the float-cam window shows a close-up; small nibbles occur |
| Bite | BITE | Float dips, screen flashes, cue plays; this is the only moment to strike |
| Fight | FIGHT | Fight panel: vertical tension bar, landing progress, tension and distance readouts |
| Land | LANDING | Float is pulled back to the rod tip, then the result panel opens |
| Result | RESULT | Species, length, weight, elapsed time and a tip; keep or release |
| Retrieve | RETRIEVE | Float returns to the rod; back to the castable state |

Clicking during the wait (Space or R on desktop) is a voluntary retrieve and is not a failure. Only a mistimed strike loses the fish.

## Casting

- A full charge takes **1.25 s** (cast.chargeTime).
- Distance: 7 + (46 - 7) × power^0.85 metres, from 7 m to 46 m.
- Direction follows the camera, with a ±0.14 rad lateral spread. When the camera faces the bank the direction is clamped back toward the water so the hook is not thrown into the trees.
- While charging, a dashed arc and a landing ring show where and how far the cast will go.

## Bite and strike

- After the float lands, the game rolls a wait time per species: the base is in the table below; the actual wait grows with the mismatch between cast distance and the species' preferred range, up to about 2.4× the base.
- A small nibble occurs every 2.2–4.5 s during the wait.
- Once the bite starts, the strike window equals that species' window, **0.60–1.90 s**. Miss it entirely and the fish is gone.
- Even with perfect timing there is a **10%** chance of a failed hookset (bite.hookMissChance), with the message "missed the hookset, cast again".
- You can also retrieve during the bite; it is not treated as a failure.

## Fighting

Tension starts at 42% (green). Holding the reel raises it, releasing lowers it, and the fish periodically surges upward.

| Item | Value | Notes |
| --- | --- | --- |
| Yellow band | 0–15% | Line too slack; 1.5 s in this band and the fish throws the hook |
| Green band | 15–75% | Only here does landing progress grow |
| Red band | 75–100% | Tension too high; hitting 100% snaps the line immediately |
| Rise while holding | 0.26 /s × strength factor | Surges push it up further |
| Fall while released | 0.52 /s × curve × strength factor | Falls faster at higher tension |
| Holding in green | 1× progress | Progress seconds scale with species stamina, 6.5–34 s |
| Released in green | 0.45× progress | Still reels in slowly |
| Outside green | −0.05 /s | Progress slowly regresses |
| Landing distance | 1.4 m | Fish-to-bank distance when progress is full |

Fixed odds (rolled independently per fish):

- **10% last-second escape**: at full progress the fish rolls off at the bank before the result, producing no catch record.
- **10% forced snap**: 0.9–2.0 s after the hookset the fish pins the pointer into the red and shakes; hold on for 1.5–2.5 s and the line snaps. It is not instant, so the player has time to react.
- Surges use strength for frequency and duration. Even a 3.6-strength swordfish does not surge continuously and still leaves reeling windows.

## Result, catch log and merit

- The result panel shows species and Latin name, length (cm), weight (kg), elapsed time from cast to landing (s), a species tip, and a procedurally drawn fish silhouette.
- "New species" takes priority over "new record"; a new record also shows the change from the old best weight.
- **Keep**: adds a catch record, keeping only the most recent **120**.
- **Release**: removes that catch from the log and grants merit instead; merit = max(1, floor(weight in kg)). The dex unlock and best weight stay.
- **Lost fish**: only the lost-fish panel, no release button, no record.

![Fight screen with tension bar and landing progress](https://daiyu3659.github.io/fish/docs/screenshots/05_desktop_en_fight.png)

## The 15 species

Five freshwater fish and ten saltwater fish. Saltwater species generally prefer longer casts and have higher weight and strength.

| Species | Water | Weight kg | Strength | Bite wait s | Strike window s | Preferred range m | Stamina s | Rarity weight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Crucian carp (鲫鱼) | Fresh | 0.12–0.75 | 0.60 | 4.5–10 | 1.90 | 7–20 | 6.5 | 1.20 |
| Largemouth bass (鲈鱼) | Fresh | 0.45–2.6 | 0.95 | 6–13 | 1.45 | 14–30 | 8.5 | 1.00 |
| Common carp (鲤鱼) | Fresh | 1.2–7.5 | 1.25 | 9–18 | 1.60 | 18–38 | 11 | 0.85 |
| Grass carp (草鱼) | Fresh | 2.0–11 | 1.45 | 11–20 | 1.50 | 24–44 | 13 | 0.60 |
| Northern pike (狗鱼) | Fresh | 1.5–9 | 1.60 | 9–17 | 1.15 | 26–46 | 12 | 0.45 |
| Japanese horse mackerel (竹荚鱼) | Salt | 0.20–1.6 | 0.85 | 7–14 | 1.30 | 18–32 | 8 | 0.85 |
| Olive flounder (牙鲆) | Salt | 0.40–3.5 | 1.00 | 8–16 | 1.45 | 16–30 | 9 | 0.55 |
| Black sea bream (黑鲷) | Salt | 0.60–3.2 | 1.15 | 9–17 | 1.35 | 22–36 | 9.5 | 0.65 |
| Red sea bream (真鲷) | Salt | 1.0–7.0 | 1.30 | 10–19 | 1.30 | 24–38 | 10.5 | 0.50 |
| Japanese Spanish mackerel (蓝点马鲛) | Salt | 1.5–9.0 | 1.70 | 11–20 | 1.05 | 28–42 | 14 | 0.45 |
| Mahi-mahi (鲯鳅) | Salt | 2.0–18 | 2.00 | 13–23 | 0.95 | 30–44 | 17 | 0.30 |
| Cobia (军曹鱼) | Salt | 5.0–35 | 2.40 | 15–26 | 0.85 | 30–46 | 24 | 0.18 |
| Grouper (石斑鱼) | Salt | 12–75 | 2.60 | 20–33 | 0.80 | 30–46 | 30 | 0.07 |
| Yellowfin tuna (黄鳍金枪鱼) | Salt | 8.0–55 | 2.90 | 18–30 | 0.75 | 32–46 | 34 | 0.10 |
| Swordfish (剑鱼) | Salt | 30–100 | 3.60 | 26–40 | 0.60 | 34–46 | 60 | 0.04 |

Notes:

- **Rarity weight** is the base selection weight: higher is more common. It is multiplied by a distance-fit weight, with 0.12 as the floor. Casting closer to a species' preferred range makes it more likely.
- **Stamina** only sets the landing-progress duration: clamp(6.6 + (stamina - 6.5) × 0.42, 6.5, 34) seconds. Freshwater fish take roughly 6.6–9.3 s; swordfish takes 34 s.
- Weight is random within the range, biased toward smaller fish (rand²). Length is lengthK × weight^(1/3), so big fish are rare.

## Dex and records

- The catch panel has two tabs: "Catch" and "Dex".
- The dex always lists all 15 species, split into freshwater and saltwater, in three-column cards. Locked entries show a plain silhouette and a question mark; unlocked entries show name, Latin name and personal best weight.
- Landing a fish unlocks it. Keeping or releasing afterwards does not change the unlock, and releasing does not remove it.
- Saves without a dex field rebuild unlocks and best weights from the catch log.

## Saves

| Key | Contents | Notes |
| --- | --- | --- |
| lakeside.save.v1 | Merit, language, dex, catches (≤120) | Written on landing, release and language change; every field is validated on read and corrupt data falls back to empty |
| lakeside.hand | right / left | Rod hand, stored separately from the main save |

The sound toggle is not persisted and resets to on after a reload. Clearing site data resets all progress.

See also: [[Controls and UI]], [[Local Run and Deploy]]
