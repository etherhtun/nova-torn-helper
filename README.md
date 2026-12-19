# Nova Torn Helper

One all-in-one userscript for [Torn City](https://www.torn.com). Works in **Torn PDA** (phone) and **Tampermonkey** (computer).

It only shows information and fills in boxes — **you press every game action yourself** (attack, order, list), so it stays within Torn's scripting rules.

## Install

**Link:**

```
https://raw.githubusercontent.com/etherhtun/nova-torn-helper/main/scripts/nova-torn-helper.user.js
```

**Torn PDA (phone)**
1. Settings → Userscripts → **+** → remote URL → paste the link → save.
2. Reload Torn. PDA gives the script your API key automatically.

**Computer (Chrome + Tampermonkey)**
1. Install the Tampermonkey extension.
2. `chrome://extensions` → Tampermonkey → Details → turn on **Allow User Scripts**.
3. Open the link above → **Install**.
4. Open Torn → click the yellow bar at the top → paste your API key.

**Before you start**
- Use a **Limited** API key (Torn → Settings → API Keys). A Public key won't work for the chain, energy, drug and gym features.
- Register that same key once at [ffscouter.com](https://ffscouter.com), or the FF badges show a red `!`.
- Updates: PDA → **Check for Update**; Tampermonkey updates by itself about once a day.

## Features

### ⚔️ Wars and fighting
- **FF badges** next to player names on any page: they show the **estimated stats** (like `1.35b`), coloured by Fair Fight — 🔵 easy · 🟢 good · 🟠 hard · 🔴 very hard. Hover for the exact FF.
- **Profile pages:** a Fair Fight line at the top with FF and estimated stats.
- **Status column** on faction and war pages: hospital countdowns instead of "Hospital", and the country instead of "Abroad"/"Traveling" (`🇯🇵 JPN`, `✈ 🇲🇽 MEX` flying there, `🇦🇪 ✈ Torn` flying home).
- **🏥 panel** (🧰 → 🏥):
  - **🏥 Hosp:** enemies in hospital, soonest out first, with a "≤5 min" filter and a 🔔 beep 20s before one gets out.
  - **✅ Okay:** every enemy you can hit right now, highest FF first, with 🟢 online / 🟡 idle / ⚫ offline.
  - ⚔️ attack link on every row.
- **🎯 Target finder** (🧰 → 🎯): a player in your FF range who's ready to fight, for outside hits. **Next ▶** for another.

### 🧟 NPC loot
- **🧰 → 🧟**: every NPC's loot level (I–V), a countdown to **level IV** (the usual time to attack), and an ⚔️ attack link. Green = level IV or higher, yellow = less than 5 minutes to IV.
- Beeps 5 minutes before an NPC reaches level IV. Loot times from [YATA](https://yata.yt/loot/), refreshed about every 10 minutes.

### ⛓️ Alarms (while Torn is open)
- **Chain timer + alarm:** while your faction chain (10+) runs, a ⛓️ timer shows on screen. Below the warning time it turns yellow and beeps every 10s; under 30s it flashes red and beeps every 3s — until someone hits. Tap the timer to choose when it starts: 1:00 / 1:30 / 2:00 / 3:00.
- **💊 Drug cooldown over** · **⚡ Energy full** · **✈️ Landed** — one beep each.
- Turn all alarms on/off with the 🔔 button in the 🏥 panel. Tap Torn once after opening it so the browser allows sound.

### 🏋️ Gym page — training guide
Works for any build. It follows the community "special gyms" ratio: one **top** stat, its opposite **left behind** (Defense ↔ Dexterity, Strength ↔ Speed), and the other two **in the middle**, between top÷1.5 and top÷1.25.
- **Build button:** **Auto** tries all four builds and picks the closest fit for your stats — the one needing the least extra training and wasting the least — and says why (balanced advice if no stat leads yet). You can also pick the top stat yourself, or **Balanced**; if another build fits better, it tells you.
- Folded by default: just **🎯 Train next** and **⚡ your energy split into trains** — tap **Details ▾** for the build, gym progress and why. Your choice is remembered.
- **🎯 Train next** and **⚡ your energy split into trains**, e.g. "25 trains (10 each): Strength 16× · Speed 9×". Follows your energy on the gym page as you train.
- **Progress to the specialty gyms:** Frontline Fitness / Balboa's Gym for the middle pair, and Elites / Gym 3000 / Mr. Isoyama's / Total Rebound for the top stat.
- Based on the Torn forum guide [Gym & stats training like a pro](https://www.torn.com/forums.php?p=threads&f=61&t=16142480&b=0&a=0).

### 🏅 Merits — closest awards
- **🧰 → 🏅** lists the awards you're closest to finishing, with progress bar, % done and how much is left — the cheapest merits first.
- The numbers come from Torn's own **Awards page**: open it and click through its tabs once; the script remembers every progress bar it sees and updates them each time you visit.

### 🎄 Christmas Town
- Pulsing rings on the map: **gold** = chests, **pink** = combination chests, **blue** = keys, **green** = items / gifts.
- A **Nearby** box lists what's around you with a **direction arrow and distance** (e.g. ↗ 3 N, 2 E), and a big **👉 Go ↗** line for the best target. It learns which way the map's numbers run from the first item on screen.
- Beeps once when something new appears. You still walk yourself — nothing moves for you.

### ✈️ Travel
- While flying: a ✈️ landing countdown on every page.
- On the Travel Agency page (folded to the 🥇🥈🥉 top 3 — tap **All countries ▾** for the full table and the carry / sell fee settings): the best item to bring back from each country, ranked by profit per hour for how many items you can carry, after the sell fee you set (default 5%; use 0 for bazaar sales). Stock from [YATA](https://yata.yt).

### 💰 Money
- **Item Market / Bazaar:** a **−$1** button next to each price box fills in $1 below the cheapest listing.
- **Company Stock page:** a **Fill stock** button fills each order box by daily sales.

## Good to know
- **🧰 → ⚙️ Settings:** a switch for every feature (FF badges, war list, each alarm, gym guide, travel card, market and stock buttons, Christmas Town, NPC timers, awards). Switched-off features stop completely, including their API calls, and their buttons leave the 🧰 menu.
- **One 🧰 button** opens the tools (🏥 🎯 🧟); tap it again to close. It flashes when an alarm fires. In the way? **Press and drag it** anywhere — the position is remembered and the panels follow.
- Forgot your key? Torn → Settings → API Keys, or (computer) Tampermonkey menu → 🔑 Set API key shows the saved one.
- Alarms only work while Torn is open on screen (the phone can't beep for a closed app).
- Your API key stays on your own device. It's only sent to Torn's API and FFScouter (for FF), never anywhere else.
- The code is all in one file in this repository — anyone can read it.
