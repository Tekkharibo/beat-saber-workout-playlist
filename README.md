🇬🇧 English · 🇫🇷 [Français](README.fr.md)

# 🎵 Beat Saber Workout Playlist Generator — a playlist that adapts to your progress

A Beat Saber playlist **automatically regenerated after every workout session**, based on your real results on BeatLeader.

**👉 [Open the configurator](https://tekkharibo.github.io/beat-saber-workout-playlist/configurateur/)** — answer a few questions, get your ready-to-use prompt.

A Claude agent reads your attempts (cleared and failed), applies simple rules (session counter, moving a map up to a goal level once it's full-comboed, rotation, music discovery), then updates a BeatSaver playlist synced into the game. You also get a short session report on your phone.

> No server, no developer account: just Claude, a scheduled task and your browser.

![Playlist preview in game](images/apercu-jeu.png)

---

## Contents

- [Why this project](#why-this-project)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Setup](#setup)
- [Playlist rules](#playlist-rules)
- [How maps are picked](#how-maps-are-picked)
- [Reading the playlist in game](#reading-the-playlist-in-game)
- [The session report](#the-session-report)
- [Customising](#customising)
- [Known limitations](#known-limitations)
- [Ideas for later](#ideas-for-later)

---

## Why this project

Beat Saber is great cardio, but two things quickly ruin a workout:

- **Time lost in menus** looking for the next map: your heart rate drops.
- **A static playlist**: either too easy after a few sessions, or too hard, with fails piling up.

The idea: a session structured like a workout (warm-up, core, effort, cool-down) that **evolves on its own** with your results. Start the playlist, play, that's it.

Some results after three weeks, for a player working in Hard and aiming for Expert:

| | Week 1 | Week 4 |
|---|---|---|
| Average heart rate | 129 bpm | 152 bpm |
| Time in zone 3 and above | ~30% | ~80% |
| Active calories per minute | 8.5 | 10.6 |
| Mistakes per Hard map | ~8 | ~4 |

![Session recorded on Apple Watch](images/seance-watch.png)

---

## How it works

```
   You play your session (playlist synced in game)
                      │
                      ▼
        BeatLeader records your attempts
                      │
                      ▼
   Claude scheduled task (two checks a day)
     1. Was there a workout session?  ── no ──▶ stop, nothing changes
                      │ yes
     2. Session report (FCs, records, mistakes, tip)
     3. Apply the rules (counters, goals, removals…)
     4. Pick new maps matching your taste
     5. Update the playlist and its description on BeatSaver
                      │
                      ▼
   Phone notification + playlist ready for next time
```

- **BeatLeader** is the data source: it records all your attempts, including fails and quits, when you're signed in.
- **BeatSaver** hosts the playlist. The game fetches it automatically through the playlist manager mod.
- **Claude** runs everything through a **scheduled task** and the **Claude in Chrome** extension, which uses the sessions already open in your browser.
- **The playlist description is the memory**: counters, goals, warnings… It's readable in game, and you can edit it by hand.

---

## Requirements

**Game**
- Modded Beat Saber (tested on Quest 3 standalone, version 1.40).
- The **BeatLeader** mod, to record your scores and attempts.
- A playlist manager that syncs BeatSaver playlists (for example **PlaylistManager**).

**Accounts**
- A **BeatLeader** account linked to your player profile.
- A **BeatSaver** account.

**Claude**
- A Claude plan with **scheduled tasks**.
- The **Claude in Chrome** extension, on a computer that's on when the task runs.
- In that Chrome: be **signed in to BeatLeader and BeatSaver**.

**Optional**
- A smartwatch to track your cardio. The task doesn't use it, it's just for you.

---

## Setup

### 1. Create your workout playlist on BeatSaver

On [beatsaver.com](https://beatsaver.com), sign in and create **one** empty playlist: your workout playlist. Note its **ID**, the number at the end of its address (`beatsaver.com/playlists/1234567`).

Also create, by hand, the two lists you can edit yourself (see [the rules](#playlist-rules)): **Excluded** and **Favourites**, as private playlists. Note their IDs: you will enter them in the configurator (optional fields; if one is entered but can't be found, the task stops and tells you instead of ignoring it). BeatSaver requires a **cover image** and an **anti-bot check** when creating a playlist, which is why the task can't create them itself.

![Creating the playlist on BeatSaver](images/beatsaver-creation.png)

### 2. (Optional) An inspiration playlist

If you already have a playlist of maps you love, note its ID. Claude will use it to understand your taste: artists, genres, mappers.

### 3. Find your IDs

| Information | Where to find it |
|---|---|
| BeatLeader ID | Your profile address: `beatleader.com/u/<id>` |
| BeatLeader nickname | The name shown on your profile |
| BeatSaver account ID | Your BeatSaver profile page |

### 4. Sync the playlist in game

In game, subscribe to your workout playlist through your playlist manager so it updates automatically at each launch.

### 5. Generate your prompt with the configurator

Open the **[configurator](configurateur/index.html)** ([online version](https://tekkharibo.github.io/beat-saber-workout-playlist/configurateur/)). It's available in English, French, Spanish, Italian, German and Portuguese.

Answer the questions: IDs, loved and avoided styles (tick boxes or free text), artists, **work level** and **goal level**, sessions per map, number of goals, session length, check times and options. Everything stays in your browser, nothing is sent anywhere.

![The configurator](images/configurateur-en.png)

It generates the full prompt, ready to copy or download. The prompt is written in English so it works everywhere, but messages and the playlist description are written in the language you picked.

Then, in Claude, type the sentence the configurator suggests, for example *"Create a scheduled task with this prompt, every day at 14:37 and 21:37"*, and paste the prompt.

### 6. First run

Run the task once by hand from your scheduled tasks list. It builds your first playlist.

---

## Playlist rules

> **All values in this section are examples**: those of a player doing one-hour sessions, working in Hard and aiming for Expert. Session length, levels, sessions per map, number of goals, check times… everything is set in the configurator.

### Your two levels

- **Work level**: the difficulty of most maps in your sessions (for example Hard).
- **Goal level**: the difficulty a map moves to once you've full-comboed it (for example Expert).

Combine them as you like: Normal → Hard, Hard → Expert, Normal → Expert… or **no goal** at all. In that case, a full-comboed map simply leaves the playlist.

![Levels and rotation settings](images/configurateur-niveaux-en.png)

### Session structure (example for 1 hour, menus included)

| Phase | Share of the session | Tempo | Content |
|---|---|---|---|
| 🔥 Warm-up | ~1/6 | 100-130 BPM | Known maps + 1 discovery |
| 💪 Core, part 1 | 2 maps | 140-150 BPM | — |
| 🎯 Goals block | a few maps | — | Goal-level maps (2 max by default) |
| 💪 Core, part 2 | rest of the core | 140-150 BPM | Including the ranked map ⭐ |
| 🚀 Climb | ~30% max | 170+ BPM | Work level only |
| 😌 Cool-down | 1 map | slow | — |

> **Why goals in the middle?** At the end of a session, fatigue made almost every goal-level attempt fail within 40 seconds. Placed around 15-20 minutes in, when you're warm but still fresh, they go much better, and your heart rate stays high.

### A map's life cycle

```
  New map (0/5)
        │  played in a session: +1
        ▼
  ┌─ FC at work level? ── yes ──▶ moves to goal level 🎯 (if a slot is free)
  │                                    │
  │                                    ├─ FC at goal level ──────▶ removed ✅
  │                                    ├─ never cleared ─────────▶ removed for good
  │                                    └─ too many mistakes ×2 ──▶ removed for good
  │
  ├─ never cleared / too many mistakes ×2 ──▶ paused (3 weeks)
  └─ 5/5 without FC ──▶ paused (may come back after 3 weeks)
```

**In detail:**

1. **Session counter** (5 by default): it only goes up if the map was actually played in a workout session.
2. **Full combo at work level**: the map moves to goal level, within the **number of simultaneous goals** (2 by default). Otherwise it leaves.
3. **Full combo at goal level**: goal reached, the map leaves.
4. **Exit rule**, for every map (except the discovery and favourites):
   - Never cleared during a session: it leaves right away.
   - Cleared with too many mistakes: it gets a ⚠️, and leaves if it happens again next session.
   - **Mistake threshold** = 2.5% of the map's notes (minimum 15). A dense map is allowed more mistakes than a light one.
   - A work-level map removed this way is paused (it may come back after 3 weeks). A goal removed this way never comes back: it doesn't go back down to work level, since it's already full-comboed there.
5. **Lifetime**: at the end of its counter without a full combo, the map is paused, and may come back after 3 weeks without being played.
6. **Favourites ♥**: they stay in the playlist, with no counter, until full combo.
7. **Excluded 🚫**: never added, and removed if already in the playlist.
8. **Ranked ⭐** (option): one BeatLeader ranked map per session, close to your level in stars, to earn performance points (pp).
9. **Discovery 🎧** (option): a map outside your usual styles (J-pop, electro swing, latin, rock…), with a different genre each time. Replaced at every update, full combo or not.

### Detecting a workout session

To tell workouts from casual play, a **workout session** = at least **6 different playlist maps** played within 2 hours (adjustable). Everything else is ignored: maps outside the playlist, chill evening sessions…

The task also waits for **45 minutes without a new attempt** before processing a session, to be sure it's over.

---

## How maps are picked

For each slot to fill, Claude searches BeatSaver for a map that ticks all these boxes:

| Criterion | Why |
|---|---|
| **Curated** on BeatSaver | Maps checked by the curation team: clean, playable mapping |
| **Well rated** (sorted by player rating) | Fewer disappointing maps |
| **Matches your taste** | Loved styles, favourite artists and mappers, inspiration playlist |
| **Not in avoided styles** nor in your **Excluded** list | — |
| **Available at your work level** | The difficulty must exist in the map |
| **Never played** according to BeatLeader (or not for 3 weeks) | For novelty |
| **Tempo fits the phase** | Slow for the warm-up, fast for the climb |
| **Length fits** the session | Maps plus menus must add up to your target length |
| **Not too heavy** for a standalone headset (option) | Wall maps, modcharts and heavy-effect maps (Noodle Extensions, Mapping Extensions, Vivify) make the Quest lag. Simple light effects (Chroma) are fine |

Claude also varies artists between sessions, and favours maps with **smooth flow**, where patterns follow the hand's natural motion.

For the **ranked map**, the search runs on BeatLeader among ranked maps, within a star range based on your best recent ranked map.

---

## Reading the playlist in game

The playlist itself shows no information in game, but **its description does**. You'll find it in the game's BeatSaver playlists menu. Example (in English; it's written in the language you picked):

```
— Warm-up —
1. Leave Before You Love Me – Marshmello & Jonas Brothers · Hard · 0/5
2. 🎧 Lifestyles of the Rich & Famous – Good Charlotte (pop punk) · Hard
3. Your Love – David Guetta & Showtek · Hard · 0/5
— Core —
4. Superstar – Pegboard Nerds · Hard · 1/5
— Goals · 2-3 attempts max, then move on —
5. 🎯 Scared To Be Lonely – Martin Garrix & Dua Lipa · Expert · 1/5 (threshold 22)
— Core —
6. Levels – Avicii · Hard · 3/5
7. ⭐ Click Bait (ranked) – S3RL · Hard · 6.7★ · 1/5
…
— Cool-down —
15. Born To Be Yours – Kygo & Imagine Dragons · Hard · 3/5
⏱️ ~57 min
🕒 2026-12-17T13:45:00Z
```

| Symbol | Meaning |
|---|---|
| `n/5` | Sessions already played with this map |
| 🎧 | Today's discovery |
| 🎯 | Goal, with its mistake threshold |
| ⚠️ | Threshold exceeded last session |
| ⭐ | Ranked bonus map |
| ♥ | Favourite, no counter |
| 🕒 | Time of the last update (don't delete) |

> You can edit the description by hand on BeatSaver, for example to reset a counter. The task always starts from the current description.

![Playlist description in game](images/description-jeu.png)

---

## The session report

After each detected session, you get a clear, airy report like this:

```
🏁 **Thursday, December 17 session**

📊 **In numbers**
19 attempts · 13 maps cleared · 6 fails
3.3 mistakes per Hard map (3.8 last time)

🏆 **Full combos**
• Leave Before You Love Me, on the first try
• Superstar, 94.4%

🎯 **Expert**
• Scared To Be Lonely: cleared on the first try, 18 mistakes (threshold 22)

⚠️ **To work on**
• Sandstorm: 11 mistakes

💡 **Tip**
On Sandstorm, 9 of your 11 mistakes are cuts in the wrong direction.
Take the time to read the arrow's direction before cutting.

🎧 **Discovery**
Butterfly – Swingrowers (electro swing)

⏱️ **Next session**
~58 min

🔄 **Removed**
• Welcome to the Club (Expert not cleared)

🔗 https://beatsaver.com/playlists/<id>
```

When a map goes over 5 mistakes, Claude can analyse its **public replay** on BeatLeader to spot a recurring mistake pattern: same hand, same cell, same sequence.

![Session report on phone](images/bilan-en.png)

---

## Customising

The easiest way: go back to the [configurator](configurateur/index.html), which remembers your previous answers, then replace your task's prompt.

| Setting | Default |
|---|---|
| Work level / goal level | Hard / Expert |
| Sessions per map | 5 |
| Simultaneous goals | 2 |
| Session length | 60 min |
| Menu time per map | 40 s |
| Check times | 14:37 and 21:37 |
| Session detection | 6 maps within 2 h, then 45 min of quiet |
| Goal mistake threshold | 2.5% of notes, minimum 15 |
| Discovery, ranked map, report, goals in the middle | on |

**Manual run ("button")**: run the task by hand from your scheduled tasks list. Outside the scheduled times, it regenerates the playlist even without a detected session.

---

## Known limitations

- **The computer must be on**, with Chrome open and the extension connected, at check times. Otherwise the task retries at the next check.
- **BeatLeader and BeatSaver sessions must stay signed in** in that Chrome. The task tells you if BeatLeader signs you out.
- **Mappers don't name difficulties consistently**: some "Normal" maps play like Hard. The task flags it when it notices.
- **Cost**: each check is a Claude session. Checks without a session stop very quickly, but they still count.

---

## Ideas for later

- Use **BeatLeader's estimated difficulty ratings**, including for unranked maps, to pick new maps at the right level.
- Track **replay statistics** over time, for example accuracy per hand.
- **Direct API access** to BeatLeader and BeatSaver, to drop Chrome. That would require every user to register an app with both services.
- Publish the playlist as a **`.bplist` file synced by URL**, to avoid editing the playlist on BeatSaver.

---

## Credits

- [BeatLeader](https://beatleader.com) for scores, attempts and replays.
- [BeatSaver](https://beatsaver.com) for maps and playlists.
- The community mappers, without whom none of this would exist.

## License

[MIT](LICENSE)
