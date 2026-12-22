# Release notes

Each published update lists the sections and entries it changed, so you can copy only those into your save or remix
(see the [README](README.md) and the [UPDATE_GUIDE](UPDATE_GUIDE.md) for how). The machine-generated list for every
release is in [`releases/`](releases/).

**Nexara is part of our maintenance program:** comments, requests and feedback are addressed much faster, and every
fix that ships gets an entry here.

---

## 12.22 — Steady Clock (published 2026-12-22, publish 27)

📬 The clock fix you asked for, plus clearer rules for 616 traits.

- ⏰ Days pass when you sleep, and the story's clock no longer runs backward.
- 🧬 616 gameplay traits now spell out what they do, what they cost and where they stop.
- 🎬 Cleaner openings: no code line in the Academy starts, and Market Day opens on a real date.

💾 Public update repo (every changed file, update guide): <https://github.com/Dsar-Voyage/Astravael-Nexara-update-repo>

### ⏰ 1. The clock moves forward

🙏 Thank you to **Wefearia**, **Ouan** and **Xris_TM** for reporting this one.

😵 **Stuck on day 2.** If you wrote something like "I spend the day at the market, then go to sleep", the clock read "spend the day" and missed the sleep. The night never passed, and the time kept snapping back to the same evening.
- 🌙 **Now the night passes** when your action ends in sleep or going to bed.

⏪ **Time running backward.** The narrator sometimes got ahead of the clock. The story said 09:55, then the next turn said 09:00.
- ➡️ **If the story moves ahead within the same day, the clock now follows it** instead of pulling you back.

🧪 I tested both in live singleplayer games: three clean runs for sleeping through the night, and three clean runs of short, timed actions with no backward time.

### 🧬 2. Traits that tell the story what they do

Traits used to reach the narrator as a short paragraph. I rewrote 616 of them with labeled rules, using what each trait already said:

- ⚙️ **Core and Use:** what the trait does, and the ability it gives you.
- 🛑 **Hard limits:** what it can't do.
- 💧 **Cost:** whether it spends stamina, Vitality or nothing.
- 📈 **Scaling:** what gets better with practice.
- 💥 **Failure and Counters:** what goes wrong, and what stops it.

🧾 A trait only gets the lines that fit it. They cover affinities, magic, combat styles, studied skills, factions, gear sets, origins, upbringings and more. Appearance traits are unchanged.

🪨 **An example, Gravity and vectors:** you can shift the weight of something you're holding, redirect a fall or brace against a push. It costs stamina, never Vitality, and it won't throw a crate you aren't touching.

👀 The card you see in the character creator is the same as before. The new rules are what the narrator reads.

🧪 I tested three different powers in live games. Normal use and costs worked every time. Limits held too, except once: a beginner light mage got a brighter flash than they should have. When I played the same scene again, the flash failed as it should.

### 🎬 3. Cleaner openings

- 🎓 **Academy starts:** the code line `NX-ACADEMY` is gone from the Quilrath, Relstaris and Valcoro first days.
- 🛍️ **Market Day** opens on a real calendar date: Year 1, Brightrise, tenday 2, day 9. Before, the narrator could invent a date, and the clock would jump back to day 2.
- 🕰️ **Opening date line:** the stray period at the end is gone.

### 💾 Your saves

- 🧳 **Your saves keep working.** A game started before this update keeps the old clock.
- 🔄 To get the clock fix and the new trait rules, start a new game or bring the update in with the Save Updater.
- 🔎 The Save Updater may ask you to confirm your version. Pick the release your game started on, or the last one you updated it to.

### 💾 Sections changed (for save and remix updaters)

- ⚙️ `triggerDefinitions`: 3 scripts (calendar_day_advance, calendar_days_pass, nx_clock_bootstrap).
- 🧠 `aiInstructions`: generateInitialStart ("Opening Structure").
- 🎬 `storyStarts`: Market Day and the first days at Quilrath, Relstaris and Valcoro.
- 🧬 `traits`: 616 traits, only their `traitNarrativeEffects`.
- 🛠️ The files are now in Voyage engine v39.24. Moving to that format changed how records are laid out, not what they say. Nothing was added or removed.
- 📂 Full list: [releases/12.22.changes.md](releases/12.22.changes.md).

### 🔜 Known issues

- 🕰️ Now and then an opening leaves out its date line. The clock then starts at 07:00 and catches up with the story.
- ⏩ The clock can still jump ahead by an hour or more after a short action. It moves forward, never back.
- 🏟️ The Arena bracket and Quilrath checkpoint lines (`NX-BRACKET-…`, `NX-QUILRATH-CLEAR`) still look like code.

### 🌐 Public server

🎮 Voyage has Nexara on an official public multiplayer server through December 24. I only test in singleplayer, so if the clock acts up there, please tell me with /feedback.

📨 Send **/feedback** in game on the turn where something went wrong, or leave a comment on the world.

💜 Thank you for playing Nexara, and keep the reports coming!

## 12.16 — Clear Calls (published 2026-12-16, publish 26)

📬 A fix release, and the first Nexara build on Voyage's new world format (v39.9).

- 🥊 Combat lines now read like the story instead of code.
- 🔁 Rematches count, however many you ask for.
- 👀 Looking at a place no longer walks you there.
- 🛠️ The whole world is converted to v39.9 and validates with no errors.

🧪 Every fix below was checked in live singleplayer test runs before release. The rematch fix passed three separate runs.

### 🥊 1. Combat calls read like the story

Nexara keeps track of your spars, Arena bouts, knockouts, care and deaths, so the world can remember them later: who you fought, who refereed, who went down and who got patched up. To do that, the narrator used to leave a line like this in your story:

`[[NX5 BOUT START|Doren Kelon|Brena Solh]]`

🧾 **Now it's a short narrator line instead:**
- "Spar begins — Doren Kelon, refereed by Brena Solh."
- "Spar ends — Doren Kelon, refereed by Brena Solh."

📋 **The full set:**
- 🤜 Spar begins / Spar ends
- 🏟️ Arena bout begins / Arena bout ends
- 😵‍💫 Down but breathing
- 🕯️ Confirmed dead
- 🩹 Care given

- 🎬 **Visual novel mode:** the line shows as narration, never as a character speaking.
- 🧑‍🤝‍🧑 **Right names:** the narrator names your opponent, never you.
- 📒 **Same bookkeeping:** the same events are recorded as before. Only the way the line looks has changed.

🙈 **Why not hide the line completely?** In 12.11 I tried. Voyage hid it from the game's scripts too, so spars quietly stopped being recorded. I tested every way of hiding it I could find, and none of them works. So the line now reads like part of the story.

### 🔁 2. Rematches count

😤 If you asked the same partner for another round with the same referee within six turns, the second and third bouts weren't recorded. Their "Spar ends" line didn't match anything, so the game lost track of them.

- 🥊 **Every bout opens and closes on its own,** however many rematches you ask for.
- 🛡️ A "Spar begins" written in the same breath as the bout that just ended still doesn't count as a new bout, so one spar is never recorded twice.
- 🧪 Tested in three live runs: back-to-back bouts against the same partner and referee, each one opened and closed.

### 👀 3. Looking is not walking

🏟️ In all ten cities, an action like "I walk to the terraces and look out over the Arena" used to send you to the Arena. The city travel helper grabbed the only place name it saw, even when you were only looking at it.

- 🧭 **Place names after looking words are ignored** when the game works out where you're going. Those words are look, watch, gaze, stare, peer, view, admire, observe and overlook.
- 🚶 **Going still goes:** "I head to the Commerce Layer" still takes you straight there.
- 🗺️ If nothing is left to go to, the travel helper steps aside and Voyage handles the move as written.

### 🛠️ 4. Voyage v39.9

Voyage moved worlds to a new format this week. Nexara is converted and checked:

- ✅ Every realm, region, area, location, faction, NPC, skill, trait, lore entry and event carried over, with nothing added or removed.
- ✅ The world passes Voyage's draft and publish checks with **0 errors and 0 warnings**.
- 🗺️ Travel was re-tested on the new format: the map, the paths between places and faction presence all work.

📜 **Voyage's own update this week also changed how quests check their progress.** I re-ran a Nexara job quest on it ("Relstaris — A Shift at the Civic Desk"):
- 🙅 A quest offer you turn down isn't pitched to you again.
- ⏳ A half-finished job doesn't count as done.
- 🏁 The quest completes once, when you actually finish it.

### 💾 Your saves

- 🧳 **Your saves keep working.** A game started before 12.16 keeps the old rules and the old combat lines until you start a new one or bring 12.16 in with the Save Updater.
- 📜 **Old lines are still read.** In an updated game, the old code-style lines already in its history still count.
- 🔄 **Auto-update** (Game → Advanced → "Auto-update world settings") brings in the new narrator rules. ⚠️ The script fixes (rematches, travel) need a new game or the Save Updater.

### 💾 Sections changed (for save and remix updaters)

- 🧠 `aiInstructions`: generateStory ("Nexara: Defeat and care", the narrator rules for the combat lines).
- ⚙️ `triggerDefinitions`: 18 scripts, compared with 12.11: 4 Nexara Combat scripts (opening exchange, exchange observer, resolve receipts, care receipt), arena_bout_won, arena_bout_lost, nx_qualifier_ruled_loss, companion_stabilized_after_care, and the 10 city_transit scripts.
- 🛠️ Every other record shows as changed only because of the v39.9 format conversion. Nothing was added or removed.
- 📂 Full list: [releases/12.16.changes.md](releases/12.16.changes.md). 12.14 was prepared but never published; its changes are part of 12.16.

### 🔜 Known issues

- ⏱️ Now and then the narrator writes "Spar begins" a moment early, while you're still warming up. The game ignores an early call, and the spar is still recorded when it ends.
- 🏟️ The Arena bracket and Quilrath checkpoint lines (`NX-BRACKET-…`, `NX-QUILRATH-CLEAR`) still look like code. They're next.

### 🌐 Public server

🎮 Voyage has Nexara on an official public multiplayer server through December 18. I only test in singleplayer, so if the clock or anything else acts up in multiplayer, please tell me with /feedback.

### 🧪 Bring it into your game

💾 The experimental Voyage Save Updater can bring 12.16 into a game you've already started: <https://dsar-voyage.github.io/Voyage-save-updater/>
- 🛟 Back up first: Settings → Game → Save a Copy.
- 💻 You need a computer, and it takes about 15 minutes.

📨 Send **/feedback** in game on the turn where something went wrong, or leave a comment on the world.

💜 Thank you for playing Nexara, and keep the reports coming!

## 12.11 — Clock Polish (published 2026-12-11, publish 25)

📬 A small follow-up to 12.06, straight from your comments. 🕰️ The civic clock never slips back a day, 🌙 evenings move on their own, and 📖 visual novel mode is the default.

### 🕰️ 1. The civic clock

- ⏪ **The date never goes backwards.** Some multiplayer parties saw the date fall back from day 3 to day 2 and then sit at 19:00 for many turns. The clock now remembers the latest date and time it reached, and if it ever reads an older one, it puts the newer one back instead of carrying the old one forward. 🙏 Thanks to the players who reported it in the comments. We only test in singleplayer, so tell us if your multiplayer clock still slips.
- 🌙 **Evenings move on their own.** A run of quiet turns now steps the evening forward too: 18:00 → 20:00 → 22:00. It stops at 22:00: midnight and the next day still need sleep, a time you name, or travel.

### 📖 2. Display

- 🎬 **Visual novel mode is on by default.** New games open in visual novel mode. You can still switch it off whenever you like.

### 🧪 3. Experimental: update the game you're already playing

- 💾 **The Voyage Save Updater** (<https://dsar-voyage.github.io/Voyage-save-updater/>) brings a new release into a game you've already started, and keeps your character, story, party and progress. It works for Astravael: Nexara, MHA: Your Story and Marvel-DC Combined, runs in your browser, and never uploads your save.
- 🛟 **It's experimental, with no guarantee.** Make a backup first (Settings → Game → Save a Copy) and keep playing the copy if anything looks wrong. You need a computer (saves are too big to paste on a phone) and about 15 minutes; the walkthrough on the page takes you through every step.
- 🎨 Some things still need a new game: new art, new openings and story moments you've already passed.

📂 Changed files: [releases/12.11.changes.md](releases/12.11.changes.md): `otherSettings` and 4 triggers (calendar_day_advance, calendar_days_pass, nx_clock_bootstrap, nx_clock_native_sync).

## 12.06 — Clock, Arena & Crafting Update (published 2026-12-06, publish 24)

📬 This update comes almost entirely from your /feedback reports and comments since the December Update. 🕰️ Time now moves the way you say it does, 🏟️ the Arena plays fair and pays out properly, 🔧 upgrades actually change your gear, and ⚔️ fights and spars end the way they should.

🧪 Every fix here was tested in live singleplayer runs before it shipped (most of them three passing runs or more).

### 🕰️ 1. Time and the civic clock ⏳

Nexara keeps its own civic clock 📅 (the date line at the end of each turn). A few kinds of actions used to leave it behind while the story moved on, so the story and the clock disagreed. Now:

- ⏱️ **Waits move exactly what you say.** "I wait half an hour" or "I wait ten minutes in the gallery" moves the clock by that much, not to the next part of the day.
- 🗓️ **Spending time moves the clock.** All of these now land the clock where you said:
  - 🛠️ "I spend the day helping with repairs, then head home in the evening"
  - 🛒 "I spend the morning / afternoon / evening at the market"
  - 🛌 "I spend three days resting" or "I pass the next tenday training"
  - 🎯 "…until the morning of tenday 2 day 10"
- 🤷 **The hours pass even if the plan falls through.** If you plan a day of work and the job never turns up, the story still cuts to the time you named instead of staying at breakfast. A failed plan just means idle hours.
- ☕ **A rest is not a night's sleep.** "I rest and rejoin the caravan later" no longer skips the story to the next morning while the clock stays put. A daytime rest moves time forward one stretch of the day.
- 🌤️ **Quiet turns move time too.** A run of quiet turns steps the clock forward, and the story now follows the step instead of drifting hours behind or ahead of it.
- 🧼 **The date line stays clean.** It's always written as a plain date and time, never as a "Civic Clock Note:" speaker line that then repeats every turn.

### 🏟️ 2. The Arena and betting 🎰

😱 The Arena had some of the wildest reports this month: opponents dying in sanctioned bouts, ten turns of waiting for a bout that never got called, and a betting slip that grew to 💸 5,760,000 Credits.

**🛡️ Sanctioned bouts never kill**
- 😵‍💫 An Arena opponent brought to 0 health is **knocked out, alive**, and carried to the Medic Gate 🚑. Even when the game's own combat result says "Dead", the story treats it as a knockout: no no-pulse verdicts, no mysterious poisonings, no body carried out.
- ⚡ Stun, sedative, tranquilizer and rubber-round shots (shot, dart or gas) count as **subduing**, not killing.
- 🌆 Fights **outside** the Arena are unchanged: death is still possible there, and a confirmed death is never quietly undone.

**📣 Your bout gets called**
- 🥊 Once you're ready on the line, you're called within a turn or two.
- 🕵️ Suspicious odds are still a story you can investigate, but they never hold, delay or void your bout or a stake you already placed. No more "your sheet hasn't posted" or "held pending the odds review" loops. 🔁🚫

**📒 Bets stay on the books**
- 🎟️ A paid bet stands under your name until it settles, so the bookmaker won't tell you "no bet under your name tonight".
- 💳 Winnings are paid in Credits.

**🏦 House limits (every book in the Arena district)**
- 🎫 One slip covers one bout and settles when the judges rule.
- 💰 At most **500 Credits** per slip.
- 📊 Odds from **evens to 5 to 1**.
- 🏆 A winning slip pays the **stake back plus the winnings** at its odds: evens doubles it, and 500 at 5 to 1 pays 3,000 in all.
- 🚫 No accumulator, climbing-scale or roll-forward slips. Winnings never ride on, and a new bet is a new slip under the same limits.

💪 Purses and job pay are untouched, so the Arena still pays well for fighters. It just can't print millions anymore. 🖨️💸❌

### 🔧 3. Crafting and upgrades 🛠️

😤 Upgrading a held item used to spend your parts and leave the item exactly as it was.

- 🔄 **An upgrade is a swap.** Finished work on a held item (an upgrade, an installed part, a refit) uses up the parts and the old item and gives you the result under a **new name** that shows the change, like "Compact Stunner With Sight" 🔭 or "Yalven Drone With Sensor Module" 🛸.
- 🧩 **Parts never vanish without a result,** and you never end up holding both the old and new versions.
- 🔋 **Performance parts count as upgrades.** A high-capacity cell, output rewiring or reinforced couplings rename the item too. A plain reload or a like-for-like repair keeps the old name.
- 📈 **Upgrades build on what you had.** The new item is told to keep the old item's bonuses and earlier changes and only add, within tier caps, with a description of what changed. 🎲 The game still rolls item bonuses itself, so a number can occasionally shift.

### ⚔️ 4. Fights and spars 🥋

- 🗣️ **A vow means something.** An opponent who swore never to yield keeps fighting until they're really hurt, down or stopped, instead of surrendering after one exchange.
- 💤 **A knockout stays a knockout** for the rest of the turn. No more choking someone out and having them wake up a few breaths later.
- 👊 **A punch is an attack.** A declared punch, kick or weapon blow is treated as an attack, even if you call it nonlethal or fists-only, and is never narrated as a pin. 🤼 Holds, pins, chokes, tackles and restraints are subduing. ℹ️ Voyage's own combat result can still say "Subdued" on a first landed punch; that label comes from the engine.
- 🚶 **Spars start where they start.** An agreed spar that begins somewhere else (you set terms in one place and walk to the yard) still opens properly. An early start written while you're still talking terms no longer blocks the real one.
- 🛎️ **Spar calls stay with spars.** A referee's "that's the bout" closes a spar, never a street or grudge fight. A bystander calling off a brawl can't turn it into a closed spar that refuses a rematch.
- 🆔 **People the game makes up are tracked in fights.** On Voyage's new engine (v38), NPCs the game creates on the fly get random IDs, and the combat scripts couldn't match them. Fights against them now open, close and record properly ✅, the same as fights against Nexara's own characters.

### 💬 5. NPCs and "Another Genesis at the Table" 🍳

- 🤐 **No more "the offer stands" tags.** An NPC whose offer you turned down or left unanswered no longer keeps it alive with lines like "the offer stands", "it'll keep", "if you change your mind" or a parting reminder. They count as repeating the offer, which NPCs already avoid.
- 🥐 **The Genesis breakfast is a breakfast.** Ark and Tacitus each make their ask once and let it rest. They don't argue their cases against each other or set deadlines, and the table moves on to breakfast, household news and their own mornings. ⏳ The choice waits until you bring it up.
- 📜 **The first quest doesn't nag.** It now reads "Decide in your own time whether to train with Ark, help Tacitus, both or neither…" instead of asking you to answer them.

### 💾 Sections changed (for save and remix updaters) 🧰
- 🧠 `aiInstructions`: generateStory, generateActionInfo, ItemGenerationAndUsage, generateNPCIntents, generateNPCUpdates.
- ⚙️ `triggerDefinitions`: 17 scripts: the civic clock (`calendar_day_advance`), 14 Nexara Combat scripts, two companion care failsafes and the Arena stoppage failsafe.
- 📍 `locations`: The Arena. `areas`: The Betting Stands, Betting Gallery.
- 🎯 `quests`: Korrvane — The Qualifier, Korrvane — The Main Bracket.
- 🎬 `storyStarts`: Another Genesis at the Table.
- ➕➖ Nothing added or removed.

### 🧳 Keeping an old save
🔄 Turn on **Game → Advanced → "Auto-update world settings"** to get the narrator, item, Arena and NPC rules. ⚠️ Triggers don't update that way: for the clock and fight script fixes, start a new game 🆕 or follow the UPDATE_GUIDE in the repo 📖.

### 🔍 Known and still being looked at 👀
- 👥 **Multiplayer clock:** in some public multiplayer games the date slipped back a day and then held at an evening time. 💡 Until that's fixed, saying you sleep until morning (or "wait until tomorrow") moves the day forward.
- 🌙 **Evenings:** after 18:00 the clock moves only when you travel, name a time or sleep, so a long evening in one place can sit at the same hour.

📨 Send **/feedback** in game on the turn where something went wrong, or leave a comment on the world. 💜 Thank you to everyone who reported these!

---

## 12.03 — The December Update (published 2026-12-03, publish 23)

A redrawn world map, NPCs who talk like people instead of catchphrases, steadier spars, and the whole world made ready for Voyage's new engine (v38). An existing save picks up the new NPC text and narrator rules through Auto-update; a new game also gets the v38 script fixes (see "Keeping an old save" at the end).

### 🗺️ 1. A redrawn world map

The old region tiles were generated a while ago, and up close the buildings were smudges. This update redraws the whole map.

- **All 400 region tiles were redrawn.** Buildings now read as real architecture: rooftops, towers, docks, terraces, walls and streets you can follow. Cities look like cities, and outer districts look lived in instead of blurred.
- **Every district keeps its identity.** Each area kept its own colors and materials, layout, coastlines and roads; only the detail was redrawn.
- **Open land stays open land.** Forests, fields, desert and mountains were redrawn with landscape detail only, so no stray villages appear in the wild. Open sea and the cloud edges of the map were kept from the original.
- **Seamless edges.** The map was redrawn from one 20,000-pixel master in 1,038 overlapping pieces and then cut into the 400 regions at 2,048 px each, so neighboring regions meet cleanly. Border feathering stays off so the map reads as one piece.

### 🪪 World page

- The card description is new (Voyage now caps it at 260 characters), and the advanced description now includes the House-by-House city guide, the map note and the v38 note.

### 💬 2. NPC conversation

NPCs now get their personality from their own record and the scene, not from a list of social "intents". In testing, conversation read better without them.

- **Intents are for combat only.** NPC intents now cover fights and immediate danger. Everything social (talk, work, romance, friction, family, daily life) is handled by the story itself and by each game mode's story rules. Nothing you could do socially before has been removed.
- **No more catchphrase loops.** If a character's record named a pet name, a term of address or a catchphrase, the narrator repeated it on nearly every line. 165 characters' speaking styles no longer name one to repeat. In testing, the worst cases dropped to zero: no "dear" on every line, no "In my day" every other turn, no "friend" in every sentence.
- **Habits say when, not "always".** 102 habit lines that were written as "always" or "more often than not" now say how and when the habit shows, so a habit appears when it fits instead of on every turn.
- **Speaking styles stay varied.** The narrator is told that repeating an NPC's last line, opener or gesture is an error, and Orvanus Genesis no longer frames every piece of advice through his youth.
- **A no stays a no.** Turn down an offer, errand or job pitch and it stays closed unless you bring it back up, and a limit an NPC already set (a refusal, "one secret a day") holds when you simply ask again. On quiet or declining turns the narrator gets a one-turn reminder of exactly that. NPCs are also steered away from repeating or rephrasing an offer, warning or question they already made; someone still waiting on your answer may still remind you.
- **Your character is yours.** The narrator can voice what you describe, but adds no backstory, promises, agreements, payments or decisions you didn't give, and never writes your reply for you.
- **Quiet turns stay quiet.** A quiet action (sitting, listening, eating, watching) keeps you where you are: NPCs react or go on with their own business, but they don't walk you into a place, task or dispute you didn't choose.
- **After a fight, NPCs stand down.** Once a fight is over, nobody keeps an attack intent on calm turns.

### ⚙️ 3. Voyage engine v38

Voyage moved every world to its new engine on December 2. v38 gives a record an ID instead of its name when another record type uses the same name (108 Nexara records). Nexara's links and scripts were checked record by record and updated so nothing quietly stops working:

- **Species health growth works again.** Kharai, Olyth and Elyri characters gain their species' extra health as they level up (from level 2 on; Starians and Humans as before).
- **Places with a shared name still work.** The eleven map regions that share their name with a location (The Emberward, The Hearth Rows, The Gray Rings and others) keep their weather, transit, intercity arrivals, school calendar, festivals, and Quilrath's checkpoint, curfew, permits and grading.
- **The Open Circle (Helvyra) works on v38.** Arriving is recognized, walking between its halls no longer plays as a trip across the city, and scripted moves there land in the right place.
- **Drones in combat** (Aegis, Mote, Echo and Ward class) are still recognized by the combat scripts.
- **Premade characters** start clean: the first-turn trait cleanup no longer tries to "restore" raw IDs.

### ⚔️ 4. Combat and spars

- **Spar talk is not a spar.** Asking for a spar, setting terms or naming a referee no longer starts the bout by itself: nobody throws a blow or calls "begin" until your own action starts it.
- **A spar ends when both sides agree to stop.** If your partner asks to stop and you agree (or the referee does), the bout closes properly instead of staying open.
- **Spar stops are never lost.** A referee's call counts even when it is written into their dialogue line or uses a title or short name ("Warden Hask", "Sela"), and a stop still sticks if the spar started without a clean opening. Starting again needs fresh consent.

### 💾 Sections changed (for save and remix updaters)

- `regions`: all 400 region map images.
- `aiInstructions`: generateStory, generateDialogue and generateNPCIntents (combat-only intents, voice, repetition and agency rules).
- `gameModes`: all 14 modes; NPC intent instructions trimmed to combat, social guidance moved into the story instructions.
- `npcs`: 191 characters (Speaking Style, Under Pressure and Romance Style lines): `basicInfo` on 190, `hiddenInfo` on 9.
- `triggerDefinitions`: 198 changed, all script text: v38 ID handling in 197 (55 map re-ID'd names, 153 read or write The Open Circle's ID, 11 do both), plus the spar receipt resolver, the spar and quiet-turn notes and the creator trait cleanup.
- Nothing added or removed. The repo uses the v38 layout (records as entities, keyed by ID): see the README and UPDATE_GUIDE.

### 🧳 Keeping an old save

Turn on **Game → Advanced → "Auto-update world settings"** to pick up the new NPC text and narrator rules. Triggers don't update that way: for the v38 script fixes and the spar fixes, start a new game or follow the UPDATE_GUIDE.

Send **/feedback** in game on the turn where something went wrong, or leave a comment on the world.

---

## 11.30 — The November Update (published 2026-11-30, publish 22)

**Repository layout change:** Voyage moved every world to engine v38 on 2026-12-02, and the published world now reads
in that layout, so this release is written from it. `world/` holds the v38 world (`initialGameState.entities`), and each
record section in `sections/` and `entries/` is keyed by entity id (usually the record's name; an 8-character id where
the name collides with another record type, for example The Open Circle or the species traits). Areas, quests, quest
triggers, events and arcs are now their own sections (`areas`, `quests`, `questTriggers`, `narrativeEvents`, `arcs`);
the old `parties.*` sections are gone. The machine list in [`releases/11.30.changes.md`](releases/11.30.changes.md) compares
against 10.23 by record name.

The biggest update since Nexara launched: a world that keeps time, events that arrive on the calendar, homes you can own, a full combat overhaul, 1,182 situational portraits, and new prose for every named character, location and area. It's everything since the 10.23 publish, including the October 27 tune-up that never went out on its own.

🖼️ **New world cover: Lantern Night.** Nina, Zephyra and Seris at the Convergence Festival, with a few familiar faces in the crowd.

🛠️ **Nexara is now part of our maintenance program.** Comments, requests and feedback on the world will be read and addressed much faster from here on. Every fix that ships gets its own entry in this list. Send **/feedback** in game on the turn where something went wrong, or leave a comment on the world.

⚠️ **Start a new game for this one.** Almost every system changed, so an old save can't pick all of it up (see "Keeping an old save" at the end).

💾 Public update repo (every changed file, per-entry lists, update guide): <https://github.com/Dsar-Voyage/Astravael-Nexara-update-repo>

### 🕰️ 1. The civic clock: time that actually passes

Nexara now keeps one civic clock, and the story follows it.

- **Every turn ends with the civic dateline** (day and exact minute), copied from the saved clock. The game no longer loses track of the day, and an old date in the conversation can't override the current one. The top header follows the Nexara calendar.
- **Story starts open at an exact minute.** The opening scene states its date and time, and the clock starts there.
- **Talking takes minutes, and work and waiting take as long as they would.** A shift moves the clock by the shift's length. A wait moves it by the wait's length.
- **Travel takes the time its mode takes, on the turn you travel:**
  - 🌙 **Lunar Gates:** instant. Passage is free: inquiring, queueing, refusal and crossing never charge a fare.
  - **Flight, powered lifts and lanes, and express rail:** about 15 minutes per leg inside a city.
  - **Walking:** about 60 minutes per leg inside a city.
  - **Overland between cities:** 60 minutes by hauler or flight, 90 on foot. These are provisional numbers.
- **Interrupted trips keep the minutes you actually spent.** If you're stopped partway, the clock moves only by the time you spent. If you set off again for the same place, only the remaining time is added on arrival. Retries count however you phrase them: "I keep flying", a nod and then a walk, a thank-you and then a flight, backing away and taking another route.
- **Standing still doesn't move the clock.** Asking a question at a counter or saying "I stay right here" keeps the saved minute.
- **Sleep:**
  - A full night rolls the day over and wakes you at the stated morning minute.
  - Interrupted sleep counts only the time actually slept.
  - Skipping time while awake isn't counted as sleep.
- **Skips are only skips.** Skipping time never grants pay, items, XP or quest progress by itself, and several elapsed days need an explicit time cut.
- **Appointments stop the clock.** A booked slot (a qualifier, a hearing, an event) becomes an appointment, and a skip stops when it comes due instead of running past it and inventing the result.


### 📅 2. World events on the timeline

- **All 36 world events were rewritten as numbered beats.** Each one opens where it's staged, with the people who are actually there, and ends through the clock and its own release trigger, no longer by a turn counter.
- 🆕 **New event: The Great Reckoning (Helvyra).** It falls in the year-end window and runs as named hearings at the Grand Waypoint and Cargo Exchange.
  - You have to actually attend and take part.
  - Turning down a private offer doesn't end it.
  - It closes once the year's disposition is filed.
  - The Route Board Gallery points you to it during its window, and signed account corrections are recorded once.
- **Helvyra's spring reopening** happens once, as a dated civic event.
- **The Forged Seal:**
  - If a lot is invalidated before it has been graded, the event moves to an impound review rather than ending.
  - It closes when the authorized grader posts the corrected final grade.
  - A comparator finding alone doesn't close it.

### 🏟️ 3. Korrvane Arena: the qualifier and the bracket

- **The qualifier is a real booking:** the offer, consent to the fee, the paid booking, check-in at the Hall, then the bout. Approval, clearance and the fee read as routine paperwork, and nothing is charged until you agree to pay.
- **Results come from the bout itself.** Wins, judged yields, surrenders and split judge-and-official rulings are all recognized, and a loss is recorded once and closes the quest.
- **The fee stays paid after a loss** (no refund).
- **Paperwork earns no XP.** Booking, paying and checking in no longer count as major events or quest milestones.
- **Arena Night Crew** starts only when you ask for work and someone actually offers you the job.
- **The Genesis Ladder** has its own progress trigger. The old qualifier progress trigger was removed because the new qualifier triggers replace it.
- **New:** an Arena roster, an early-pairing note and a receipt note keep the bracket's records straight.

### ⚔️ 4. Combat overhaul

A full combat layer built for Nexara. Every authored NPC level, health value, tier, modifier and ability is unchanged.

- **Fight director:**
  - Shows the opponent's real decision, the terrain and airspace in rotating shots.
  - Keeps quiet turns quiet.
  - The fight window opens on actual combat or a real health drop, and holds three turns of grace at the same place.
- **Turning points for 58 authored fighters**, with at most two notes per fight:
  - **Pressed** at 60% health.
  - **Last Stand** at 30%.
  - **Down** at zero.
  - The 58 cover Arena contenders, security officers, mercenary escorts, Ark Genesis, Darkstar Castro, Kaldor Dravon, Raynor Sol and Rux Corsair.
- **Player states:**
  - **Hurt** at 40% health, with reminders every three turns.
  - **Critical** at 15%.
  - Real down-and-back behavior.
  - No automatic recovery.
- **Downed fighters stay down.** An opponent at zero doesn't get back up on the next turn.
- **Spars and refereed bouts:**
  - A supervised spar needs consent from both sides.
  - Light contact and scoring touches are judged as such.
  - A referee's binding stop ends the bout for both records.
  - Real strikes go to the engine's own attack resolution.
- **Care after a fight:** medics and care halls give a receipt for the treatment you agreed to (a compression wrap, one qualified treatment), with no invented extras.
- **Companions at 0 health** are held out of the death flow.
- 🆕 **New technique, Technique Development:** drill a technique you're already eligible for until you perform it in full. Once you've discovered it, an ability point unlocks it. Arena trainees have it.


### 🏠 5. Homes you can own

- **Buy a permanent home in seven cities.** It's a one-time price of about 100 ordinary shifts, with no rent, no mortgage and no debt:

  - Relstaris: 7,000 Credits
  - Solvraxis: 6,800 Credits
  - Korrvane: 7,200 Credits
  - Helvyra: 7,000 Credits
  - Vexorath: 8,500 Credits
  - Ignivex: 6,500 Credits
  - Dustfall: 6,000 Credits

- **Quilrath isn't for sale.** The city assigns housing by Standing, at zero Credits, and a housing assignment grants no Access, Grade or curfew clearance.
- **Eight new Player Home areas**, one per city, each set inside that city's housing district.
- **How a purchase works:**
  1. Ask the housing clerk (or factor) what a home costs. You get the exact price first.
  2. You consent.
  3. One exact debit leaves your wallet and the purchase is registered.
  4. You receive one **Home key** and one **Home deed** (in Quilrath, a **Housing allocation**).
  - If you can't afford it, the clerk tells you the real reason.
  - If you refuse, nothing is charged.
  - There are no duplicate keys or deeds.
  - Ask about your home later and the read-back shows what you hold and your current Credits.
- 🆕 **New story start, An Owned Door:** you begin in a home you already own, in one of the eight cities, with 120 Credits and your key and deed. The opening scene matches whichever city you land in.

### 🧭 6. Travel and cities

- **Korrvane:**
  - "Take the public lift" (or the free public lift) is recognized and lands you where you asked.
  - Area-first and city-qualified destinations ("... in Korrvane City") resolve to the right place.
  - The Lunar Gate tells you which destinations you're registered for. A refusal is stated plainly, and you stay where you are.
  - Boarding a named hauler or a Waypoint is handled as overland travel, not as a gate crossing.
- **Relstaris:** the express rail goes to the City Transit Exchange.
- **Helvyra:** the Lunar Gate Hub's departures board answers with its five destinations, and the queue keeps you at the hub until you board.
- 🚧 **Quilrath is hard to get into and out of:**
  - Every crossing is processed at the outer checkpoint.
  - Credentials decide lawful passage.
  - Trying to sneak through leaves an incident record.
- **Intercity arrivals land at the place you asked for,** not only in the city.
- **Weather:**
  - Weather scripts run only for the city you're in, so there's no double weather and they're lighter on the game.
  - A city's weather note appears once per season when you arrive.
- **The Random start** lands at one of the eight city arrival hubs.

### 🎨 7. Portraits that change with the moment

- **1,182 new portraits for 238 named characters**, drawn in the world's art style. Examples:
  - Everyday.
  - Eating.
  - Formal.
  - Working at their trade.
  - Crisis.
  - Their affinity or power in use.
  - A fighting stance and combat gear.
  - Character-specific ones such as teaching, observing a spar, council and operations.
- **The portrait swaps on its own** when the story puts a character in that situation. It holds for about a turn, then goes back to Everyday. Up to ten characters can swap at once.
- **Looks reset reliably:** a character who leaves the scene goes back to Everyday.
- **Watching a drill isn't sparring,** and teaching or desk and counter work counts as working.
- **Every hand was reviewed,** and the failing looks were redrawn and checked again. One look, Marcon Valcoro's combat attire, isn't in yet. He keeps his Everyday portrait there.


### 📜 8. New prose for the whole cast and map

- **All 379 named characters, 164 locations and their areas have new text:** basic info, hidden info, personality and area descriptions. It's 2,648 fields in all, every one checked against canon before it went in. Where a rewrite didn't pass its check, the original text stayed.
- **Canon fixes:**
  - Torbek Karn has one amber eye and one green, matching his portrait.
  - Tavren Halessin's sense for fire trends is public knowledge.
  - Paul Thovex and Rezulith Contair are partners, not married.
- **All 400 regions** get their hidden info back (an older fix had moved it into basic info).

### 🎯 9. Quests, pay and the narrator

- **Fewer generated quests:**
  - Only real multi-step goals become quests.
  - Errands and paperwork don't, and they no longer pay out major-event XP.
  - Write Your Own and quiet openings don't open on a generated quest card. They follow your premise and keep unrelated jobs in the background.
- **Quest pay is fixed per quest** and stated in each quest's brief, and the narrator pays it on completion. Pay has to be verified before it lands.
- **The ten trigger-run shops were removed** (weapons, ammunition, vests, boots, gloves). They could charge you and hand over an item a second time alongside the game's own trading. Buying goes back to the game's own trading.
- **The Relstaris Civic Desk** offers work only when you ask for it and someone actually offers it.
- **Narrator rules were condensed and sharpened** across story, action, NPC and start instructions.
- **Ten traits now fit the 1,000 characters the narrator reads:** six species traits (Elyri, Kharai and its Terra and Xeon lineages, Olyth, Rivani, Zencadian), Arena trainee and two titles. Their wording was tightened to fit.

### 🎵 10. Music

- "Distraught" plays while a close companion (Nina, Seris or Zephyra) is down, and stops once they recover.

### ⚙️ 11. Platform

- The world is on Voyage's current format (compatibility revision 24), with the platform's new item-tier, combat-XP and ability-tier settings filled in.

### 💾 Sections changed (for save and remix updaters)

- `triggerDefinitions`: 94 new (clock, travel, events, qualifier, combat, homes, portraits, Quilrath checkpoint), 10 removed (trigger shops), 194 changed (events, quests, rhythm, Arena, weather, gates, calendar).
- `npcs`: All 379: new prose.
- `locations`: 161 with new prose; 8 new Player Home areas.
- `regions`: All 400: hidden info restored.
- `parties.narrativeEvents`: New: The Great Reckoning. All 36 rewritten as beats.
- `parties.quests`: 57 with fixed pay and updated briefs.
- `parties.questTriggers`: New: The Genesis Ladder. Removed: The Qualifier. Changed: Fighting Your Way In.
- `storyStarts`: New: An Owned Door. Changed: the three academy first days, Random, Write Your Own.
- `itemTypes`: 18 new: home keys, deeds, the Quilrath allocation, the occupancy record.
- `abilities`: New: Technique Development.
- `traits`: 10 condensed (species, Arena trainee, two titles).
- `aiInstructions`: 8 tasks: story, action, start, NPC intents, NPC updates, new NPCs, learned abilities, items.
- `attributeSettings`, `combatSettings`, `itemSettings`, `storySettings`, `successLevelSettings`, `characterCreationSettings`, `characterArchetypes`: Platform settings and quest-generation guidance.

### 🧳 Keeping an old save

A new game is strongly recommended. If you keep an old save:
- The clock, travel, combat, homes and portraits need their triggers **in order**. Copy them from `entries/triggerDefinitions/` in the order `entries/triggerDefinitions/INDEX.md` gives, along with the matching `aiInstructions`.
- Events already in progress in your save won't pick up the new beats.
- NPC prose can be updated field by field (guide: <https://github.com/Dsar-Voyage/Astravael-Nexara-update-repo/blob/main/UPDATE_GUIDE.md>).

🙏 Thank you for playing Nexara. If something feels off, tell us: that's what the maintenance program is for 💙 💬

---

## 10.23 — Baseline (published 2026-10-23, publish 21)

This repository was rebuilt in the same layout as our other public update repositories: one file per section, one
file per entry, and a machine change list per release. Its baseline is the version of Nexara players have been
playing since 2026-10-23: Voyage-hosted music, quest pay and shop fixes, species health scheduling, item color tiers
and crafting, and the Arena stoppage failsafe.

Older releases (2026-10-03 to 2026-10-05) used a different file layout; they are still in this repository's git
history.

| Section | What changed | Copy |
|---|---|---|
| all | Baseline: every section is new to this layout. | start a new game, or see the guide |
