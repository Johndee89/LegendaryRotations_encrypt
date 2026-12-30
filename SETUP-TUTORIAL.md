# Legendary Rotations HMI — Setup Tutorial

## What is the HMI?

The **HMI** (Human–Machine Interface) is a configuration window that opens alongside your rotation — think of it like **Hekili**, but with full control over every spell, condition, and priority. Where Hekili shows you *what* to press next, the Legendary HMI lets you define *how* the rotation decides what to press, with a familiar grid-based editor for spell priorities, conditions, cooldown management, timing delays, and profiles.

Legendary Rotations run in **two Inferno loaders**: the old one and the new one (loader 2.0, November 2026). The HMI is the same in both: same tabs, same grid, same conditions, same profiles. Only the window looks different, and a few loader steps differ; this tutorial says where.

> **Auto-Close Behavior:** In the new loader the HMI closes when you stop the bot and opens again at the next start. In the old loader it closes itself if no rotation tick has fired for **60 seconds** (e.g., you stopped the bot, logged out, or disconnected). Both save your config before closing. You can switch the 60 second close off with the **"Close HMI after 1 minute out of game"** checkbox on the General tab.

---

## Table of Contents

1. [First Launch & Initial Setup](#1-first-launch--initial-setup)
2. [HMI Window Overview](#2-hmi-window-overview)
3. [General Tab](#3-general-tab)
4. [Timing Tab](#4-timing-tab)
5. [Rotation Tab — Categories & Sub-Tabs](#5-rotation-tab--categories--sub-tabs)
6. [Understanding the Spell Grid](#6-understanding-the-spell-grid)
7. [The Condition System](#7-the-condition-system)
8. [Major Cooldowns & SaveCDs Toggle](#8-major-cooldowns--savecds-toggle)
9. [Profiles — Save, Load, Export & Import](#9-profiles--save-load-export--import)
10. [Spell Lists — Correcting the Built-in ID Lists](#10-spell-lists--correcting-the-built-in-id-lists)
11. [In-Game Slash Commands](#11-in-game-slash-commands)
12. [Assisted Highlight Mode vs Full Auto](#12-assisted-highlight-mode-vs-full-auto)
13. [Tips & Best Practices](#13-tips--best-practices)
14. [Condition Reference Sheet](#14-condition-reference-sheet)
15. [Logs for a Ticket](#15-logs-for-a-ticket)

---

## 1. First Launch & Initial Setup

### Which Loader?

| Game version | Loader | Rotation to pick |
|---|---|---|
| Retail | old or new | old: `Legendary_Retail_<YourClass>_HMI` (or `Legendary_Retail_OneButton`) · new: `Legendary <YourClass> Retail` |
| Classic Era, TBC, MoP | old only | `Legendary_ClassicEra_Vanilla_HMI`, `Legendary_ClassicEra_TBC_HMI`, or the `Legendary_ClassicMoP` rotation for your class |
| Forever | new only | `Legendary <YourClass> Forever` |

The old loader is still supported for some months.

### Prerequisites

- **The Inferno loader** installed (old, new, or both).
- **The Legendary Updater**, which downloads the rotations and puts them into the right loader folder: https://github.com/xkaneto/LegendaryUpdater/releases/latest. Version 1.2.0 or newer has two folder rows at the top (old loader, new loader; each is the folder of that loader with `InfernoWow.exe` in it) and a button per loader and game version. Run it from a folder that is not inside OneDrive.
- **Windows HDR off** (Windows Settings → System → Display). With HDR on, the new loader only reports `No addon signal`.
- **WoW in fullscreen.** In window mode the bot can misread what the game shows and the rotation behaves strangely.

### Start-Up Sequence — New Loader

1. Start the new Inferno loader.
2. Click the **gear icon** (Options) → **Game** → **Game Version** and pick **Retail** or **Forever (Classic+)**. The rotation list only shows the rotations of the game version set here. The same dialog has the loader language (Interface → Language), the WoW directory and the addon name (Paths), the spell queue option "Sync with game" (Game) and the Input Driver.
3. Open the **ROTATION** list and click your class. A window **Choose a developer** opens: pick **Legendary**. Closing it or **Cancel** keeps **InfernoCore**, Inferno's own rotation, not ours. The row must then say "by Legendary" with the game version, for example "by Legendary · Retail (Midnight)". Just updated? Click **Refresh List** first.
4. Our loader settings (race, game client language, class options) are in the **Rotation Settings** tab of the loader. Set **Game Client Language** to the language of your WoW client and **Races** to your character's race before the first START: with the wrong language the rotation finds no spells, with the wrong race your racial is never cast. A change needs Stop and Start; after a race change also press Reset to Defaults, or the Racials tab keeps the old racial.

   ![The Rotation Settings tab of the new loader: Game Client Language and Races](loader-v2-rotation-settings.png)

5. Click **START**. A pop-up asks for your **specialization**: pick it there.
6. Log into WoW. If the loader says the addon in game is from another rotation, type `/reload`.
7. The **HMI window** opens once the rotation initializes.

### Start-Up Sequence — Old Loader

1. **Start the Inferno loader before b.net and WoW.**
2. Log into World of Warcraft.
3. Select your rotation and click **LOAD**, set your specialization under **CONFIGURE**, then click **START ROTATION**.
4. Type `/reload` in the game chat. This loads the bot's internal macros and keybinds automatically.
5. The **HMI window** opens automatically once the rotation initializes.

> **Important:** The bot reserves `Numpad 0-9`, `F1-F12`, `[`, and `]` keys internally. Do **not** bind those to anything in WoW.

### Your HWID and the License

Licenses are bound to the HWID. **The new loader has its own HWID**, different from the old loader's.

- **New loader:** click the **person icon** at the top right. In the Account window the HWID is the line **Rotation HWID** (a click copies it). Do not use the Key or the Inferno ID lines, and never post your key. Our rotation also prints the HWID as `Your HWID is: ...` in the loader's Console when it loads.
- **Old loader:** the log on the right shows `Your HWID is:` followed by 32 characters. The `Your Inferno ID` line below it is something else.

In `#talk-to-the-bot-here` on our Discord: `!trial` for a trial, `!activate` with the order ID from the shop, `!reset` with the new HWID when you change PC or loader. Playing on both loaders? Send `!reset` with the HWID of the loader you use whenever you switch. When the license is active the rotation says so when it loads (new loader: `You have a valid License`); without it, it does not cast.

### Spellbook Limit

The Inferno API has a **50-slot spellbook limit**. The rotation automatically registers your spec's spells, shared spells, and racial spells at startup. If your combined spell count exceeds 50, lower-priority spells may be excluded.

### Macro Limit and Raid Focus Macros

Macros are capped at **87 per spec**, in both loaders (the new loader puts the macros past the first 47 on the numpad keys and switches NumLock on by itself). Every `@focus`, `@cursor`, `@player` and `@mouseover` spell the rotation can dispatch costs one slot, and so does every custom line you add with such a directive. The **raid focus macros** (`focusraid1` .. `focusraid30`, the ones that let heals and dispels reach raid members) are registered last and take whatever is left, up to 30. There is no checkbox for them any more; the loader prints `[HMI] Raid focus macros: 30/30` at start, and a lower number tells you the slots ran out (remove custom lines you do not use). Healer specs ship with 3 to 12 slots to spare after the full 30.

---

## 2. HMI Window Overview

The window has two looks, one per loader:

- **New loader:** a dark window with a rail on the left instead of tabs: **General**, **Timing**, **Support** (OOC, Kicks, Defensives, Items, Dispels, Racials, Healing, Utility, PvP), **Rotation** (Opener, Single Target, AoE, and Leveling in Forever), **Spell Lists**, **Profiles**. Every category shows its line count and a dot: filled = it runs, ring = switched on but empty, grey ring = switched off. Below the line grid, a strip shows the whole condition of the selected line.
- **Old loader:** a resizable window (default 900×700 pixels, minimum 600×400) with the tabs below; the categories are sub-tabs of **Rotation**.

The colours follow the game version: Retail in Midnight colours (night blue with gold), Classic Era and Forever in brown with legendary orange, TBC in fel green, MoP in petrol and jade.

### Main Tabs

| Tab | Purpose |
|-----|---------|
| **General** | Global rotation settings (mode, targeting, cooldown threshold) |
| **Timing** | Cast and kick delay configuration with randomization |
| **Rotation** | The main tab — contains all spell categories as sub-tabs |
| **Spell Lists** | View and correct the built-in spell ID lists (dispels, purges, boss casts) |
| **Profiles** | Save, load, delete, export, and import rotation profiles |

### Footer Bar

At the bottom of the **General tab** (in the new loader's window: at the bottom of every page, together with a status line and the active profile) you'll find:

- **Pause Button** — Shows `▶ ROTATION ACTIVE` (green) or `⏸ ROTATION PAUSED` (red). Click to pause/resume.
- **Cooldown Status** — Shows `Cooldowns: ON` (green) or `Cooldowns: OFF` (red), reflecting the in-game SaveCDs toggle state.

---

## 3. General Tab

The General tab controls how the rotation behaves at a high level.

| Setting | Description | Default |
|---------|-------------|---------|
| **Single Button Assistant: Spell Suggestion for Rotation** | When enabled, the rotation handles kicks, defensives, dispels, items, healing, utility and major CDs itself and casts the damage spell WoW's Single Button Assistant suggests. Put the Single Button Assistant spell from your spellbook on an action bar, or there is no suggestion to read (see [section 12](#12-assisted-highlight-mode-vs-full-auto)). When disabled, the rotation runs everything in full-auto mode. | Off |
| **Enable Auto Target** | Automatically switches to a nearby enemy target if your current target dies or is invalid. | On |
| **Start Combat from Out of Combat** | Allows the rotation to fire abilities and start combat when you are out of combat (e.g., pulling). | Off |
| **HMI Top Most** | Keeps the HMI window on top of all other windows. | Off |
| **Close HMI after 1 minute out of game** | Automatically closes the HMI window if no rotation tick has fired for 60 seconds (e.g., you stopped the bot). Config is saved before closing. | On |
| **Major CD – Target Time To Die (s)** | If the target is estimated to die within this many seconds, major cooldowns are skipped to avoid waste. Set to `0` to disable. Range: 0–60. | 10 |
| **Major CD – ignore time to die on raid bosses** | Raid bosses skip the time-to-die check, so cooldowns are used until the kill. Adds keep the check. | On |
| **Major CD – in M+ wait until the pack is gathered** | In a dungeon, major cooldowns of the damage tabs wait until no more enemies have joined your target's pack for 2 seconds (at most 12 seconds into combat). | On |
| **Reset to Defaults** | Resets ALL settings (general, timing, and rotation lines) back to factory defaults and refills every tab with the default lines right away, no restart needed. Requires confirmation. | — |

---

## 4. Timing Tab

The Timing tab controls how quickly the bot reacts. Adjusting these values adds humanization to your gameplay.

### Cast Delay

| Setting | Description | Range | Default |
|---------|-------------|-------|---------|
| **Enable Cast Delay** | Master toggle for the cast delay system. When **unchecked**, spells fire immediately with no artificial delay. Off by default, and Reset-to-Defaults leaves it off — the delay sleeps before each cast, which reads as the rotation stalling. Turn it on only if you want the humanization. | — | Off |
| **Cast Delay Min (ms)** | Minimum delay before casting the next spell. | 0–5000 | 10 |
| **Cast Delay Max (ms)** | Maximum delay before casting the next spell. | 0–5000 | 50 |
| **Randomize Cast Delay** | When checked, the delay is randomized between Min and Max each cast. When unchecked, Min is always used. | — | On |

### Kick Delay

Kick Delay does **not** pause the rotation. It shifts the *interrupt threshold* your Kicks lines
are gated on (`CastingRemaining` / `ChannelElapsed`), so the interrupt lands at a different point
inside each enemy cast instead of always at the exact same millisecond.

| Setting | Description | Range | Default |
|---------|-------------|-------|---------|
| **Kick Delay Min (ms)** | Lower bound of the random offset magnitude. | 0–5000 | 0 |
| **Kick Delay Max (ms)** | Upper bound of the random offset magnitude. `0` turns Kick Delay off. | 0–5000 | 200 |
| **Randomize Kick Delay** | When checked, the offset is `± RANDOM(Min…Max)` — the kick can land **earlier or later** than your configured threshold. When unchecked, the offset is a fixed `+Max`, i.e. always that much later. | — | Off |

The offset is rolled **once per enemy cast** and held for that cast, so it cannot flicker between
rotation ticks. Because it only moves a threshold, it never costs reaction time.

Worked example — a Kicks line gated on `CastingRemaining(target) <= 800`, with Min 0 / Max 200 and
Randomize on: each enemy cast gets an offset somewhere in −200…+200, so the interrupt actually
fires anywhere between `<= 600` (200ms later into the cast) and `<= 1000` (200ms earlier).

> **Tip:** Keep Max comfortably below your threshold. With `CastingRemaining <= 800`, a Max above
> ~700 can push the effective threshold near zero and let short casts finish. 100–300ms is a safe
> range. For **Cast Delay** (which does sleep), 100–400ms is a good starting point.

---

## 5. Rotation Tab — Categories & Sub-Tabs

The **Rotation** tab is where the real customization happens. It contains multiple sub-tabs, each representing a category of spells. Categories are evaluated in a specific priority order during combat.

### Sub-Tab Categories

| Category | Purpose |
|----------|---------|
| **OOC** | Out-of-Combat actions (buffs, food, mount-up macros) |
| **Kicks** | Interrupt spells (e.g., Counterspell, Pummel, Spell Lock) |
| **Defensives** | Defensive cooldowns (e.g., Unending Resolve, Dark Pact) |
| **Items** | Trinkets, weapon, and consumables (TopTrinket, BottomTrinket, UseWeapon, Item1–Item5) |
| **Dispels** | Dispel/cleanse abilities |
| **Racials** | Racial abilities (Blood Fury, Berserking, etc.) |
| **Healing** | Healing spells (primarily for healer specs) |
| **Utility** | Utility spells (movement, crowd control) |
| **PvP** | PvP-specific abilities (class-specific — only present for some classes) |
| **Damage_Leveling** | Forever only: the leveling rotation. Runs before Opener, Single Target and AoE while your level is at most the **Up to level** value; above it the endgame tabs take over by themselves |
| **Damage_Opener** | Opener/burst sequence (executed first in combat) |
| **Damage_SingleTarget** | Single-target damage rotation |
| **Damage_AoE** | AoE damage rotation (activated when enemy count ≥ AoE threshold) |

### Category-Specific Controls

Some categories have extra controls at the top of their tab:

- **Leveling Tab (Forever):**
  - `Up to level` (1–60, default 60) — the tab runs while your character's level is at or below this value. Set it lower if you want the endgame rotation earlier. Every spec has its own single target and AoE leveling lines; a healer whose group needs healing skips them like the damage tabs.
  - Profiles from before this tab get it filled at the next start of the rotation.

- **Damage_AoE Tab:**
  - `AoE Threshold` (1–10) — Minimum number of enemies required to switch to AoE rotation.
  - `Use EnemiesInRange` checkbox — When checked, counts enemies at 40 yards instead of melee (8 yards).

- **Items Tab:**
  - Trinket macros (`TopTrinket`, `BottomTrinket`) and weapon macro (`UseWeapon`) target equipment slots 13, 14, and 16 respectively.
  - A trinket line targets through its **condition**, exactly like a spell. The seeded line (`InCombat(player) AND CanUseItem(13)`) fires on your enemy target; add `AND Placement(@Cursor)` for a ground-targeted trinket, `AND CastOn(player)` for a self-target one, `AND GroupLowestHealth(80)` (or `AND CastOn(tank)`) for a healer trinket that needs a friendly target. The `TopTrinketFocus` / `BottomTrinketFocus` entries are still selectable for old profiles; new lines should use `TopTrinket` plus the condition.
  - Certain trinkets are engine-blacklisted (e.g., Radiant Plume, Umbral Plume) and will never be used on-use, even if conditions are met.

- **Kicks Tab:**
  - `Kick Cast Remaining (ms)` (100–5000) — Only interrupt when the enemy cast has this much time left.
  - `Kick Channel Elapsed (ms)` (0–5000) — Only interrupt a channel after this much time has elapsed.
  - The kick lines read these two fields through the variables `KickCastMs` and `KickChannelMs` (`CastingRemaining(target) <= KickCastMs`, `ChannelElapsed(target) >= KickChannelMs`), so changing a field takes effect at once in every line that uses them. In the condition editor they are the entries `CastingRemaining(UNIT) OP KickCastMs` and `ChannelElapsed(UNIT) OP KickChannelMs`. An offset works too: the Warlock's Mortal Coil line uses `KickCastMs-300`. Profiles built before November 2026 still carry fixed numbers in these lines; Reset to Defaults switches them to the variables.
  - The `SmartKick` / `SmartStun` lines interrupt casters that are **not** your target — see [Off-Target Kicks](#off-target-kicks-smartkick--smartstun) below.

- **Dispels Tab:**
  - Six type checkboxes: `Magic`, `Poison`, `Disease`, `Curse`, `Bleed`, `Snare` — Toggle which debuff types to auto-dispel.
  - Two dispel paths are seeded by default for healers/dispel-capable specs:
    1. **Mouseover dispel** (highest priority) — hover any friendly unit and the dispel fires on them. **Bypasses the auto-dispel blacklist**, so you can still manually remove mechanic-critical debuffs (e.g. AA Vexamus *Mana Bomb* `386181`, AA Echo of Doragosa *Energy Bomb* `374350`).
    2. **Auto group dispel** — scans party/raid for dispellable debuffs and casts on the affected member. **Skips blacklisted spell IDs** to avoid wipe loops (e.g. dispelling Mana Bomb spawns a Corrupted Mana puddle).

### Enable Checkbox

Every category tab has an **"Enable [Category]"** checkbox at the top left. When **unchecked**, the entire category is skipped during execution — no spells from that category will fire.

### Off-Target Kicks (SmartKick / SmartStun)

Since September 2026 the Kicks tab also interrupts casters that are **not** your target. The normal kick lines only ever see your current target, so a caster standing next to it was never kicked.

**How it works**

1. A small Lua helper registered by the rotation scans the enemy nameplates every tick and reports whether a nameplate other than your target is casting something interruptible, and whether that caster stands within range of your kick. In Midnight the cast itself is a secret value for addons, but "is there a cast" and "is it in range" are readable.
2. When the answer is yes and your kick is ready, the rotation presses the `SmartKick` macro:

   ```
   #showtooltip <Kick>
   /cast [@focus,exists,nodead,harm] <Kick>
   /stopmacro [@focus,exists,nodead,harm]
   /focus target
   /cleartarget
   /targetenemy
   /cast <Kick>
   /target focus
   /clearfocus
   /startattack
   ```

   Your target is parked in focus, WoW's own tab targeting picks the caster, the kick goes out, your target comes back and the focus is cleared. Measured on a Havoc Demon Hunter: the kick went out on 14 of 20 presses and the target came back 15 times out of 16. That counts kicks sent, not interrupts: tab targeting does not know who is casting, so in a pack the kick can land on a mob that is not casting, and then its cooldown is spent. Only a press that finds no enemy in range costs nothing but the target swap. A Demonology log (Oct 2026) showed the other side of this: SmartKick had used the pet's Spell Lock right before most casts of the player's own target. If kicking your own target matters more to you than kicking the others, delete the `SmartKick` line from your Kicks tab.
3. `SmartStun` does the same with the class stun and sits below `SmartKick`, so it only fires while the kick is on cooldown. Around-the-character stuns get an extra off-target line where the kick range matches the stun radius.

**What you need**

- **Enemy nameplates shown** (Interface → Nameplates → *Show Enemy Nameplates*, default key `V`). Without nameplates the helper sees nothing and the lines never fire.
- **An attackable target.** The Kicks tab does not run while you target a friendly unit.
- **Existing profiles need one reset.** The lines are seed defaults, so after the update use *General → Reset to Defaults* once (or delete the profile folder) — see [Getting the Default Seeds Back](#getting-the-default-seeds-back).
- **Healers opt in.** The macro clears the focus that the rotation uses for its heals and dispels, so on healer specs the lines stay off until you enable the loader checkbox **Off-target kick for healers (macro clears the focus)** (Load Rotation → Configure). Expect one extra focus switch after every off-target kick.

**Per class**

| Class | `SmartKick` wraps | `SmartStun` wraps | Off-target AoE stun line |
|---|---|---|---|
| Death Knight | Mind Freeze | Asphyxiate | — |
| Demon Hunter | Disrupt | — | Chaos Nova, Void Nova (`EnemiesInMelee >= 3`) |
| Druid | Solar Beam (Balance), Skull Bash (Feral, Guardian); Restoration has no kick | Mighty Bash | — |
| Evoker | Quell | — | — |
| Hunter | Counter Shot | Intimidation | — |
| Mage | Counterspell | — | — |
| Monk | Spear Hand Strike | — | Leg Sweep (`EnemiesInMelee >= 3`) |
| Paladin | Rebuke | Hammer of Justice | Blinding Light (`EnemiesInMelee >= 3`) |
| Priest | Silence (Shadow only) | — | — |
| Rogue | Kick | Kidney Shot (needs 5 combo points) | — |
| Shaman | Wind Shear | — | — |
| Warlock | Command Demon (your pet's interrupt) | — | — |
| Warrior | Pummel | Storm Bolt | — |

**Conditions and the picker**

- `OffTargetCasterNear` — a caster other than your target, within range of your kick. Every seeded line uses this one.
- `OffTargetCaster` — the same at any distance, for your own lines.
- `SmartKick` and `SmartStun` show up in the Kicks tab spell picker like any other spell, but they are macros: the rotation checks the wrapped spell's cooldown and usability before pressing, waits 1.5 s between presses, and never presses a macro your class or spec did not register.
- In the DEBUG log a press shows as `[INFO] Firing off-target macro SmartKick [Kicks]`.

**What it deliberately does not do**

- Cursor stuns (Shadowfury, Capacitor Totem, the Sigils, Ursol's Vortex) keep their mouseover lines: reticle spells accept only `@cursor` and `@player`, the macro cannot aim them.
- Cone stuns (Shockwave, Blinding Sleet, Dragon's Breath, Typhoon) stay bound to your target: the macro changes the target, not your facing.
- Ranged classes: "in range" means your kick's range (30–40 yards), so their around-the-character stuns got no off-target line.

---

## 6. Understanding the Spell Grid

Each category tab displays a **DataGridView** (spreadsheet-like table) with the following columns:

| Column | Type | Description |
|--------|------|-------------|
| **✓ (Enabled)** | Checkbox | Per-spell toggle. Uncheck to disable a single spell without deleting it. |
| **Spell Name** | Text (read-only) | The spell or macro name (e.g., "Shadow Bolt", "TopTrinket"). |
| **Item Name** | Text (Items tab only) | The in-game item name for consumable macros (e.g., "Concentrated Silvermoon Health Potion"). The game macro is written when the rotation starts, so a change takes effect at the next start; the loader says so once. |
| **Spell Order** | Number (read-only) | Execution priority. **Lower number = fires first.** Lines are evaluated top-to-bottom in priority order. |
| **Condition** | Text (read-only) | The condition expression that must evaluate to `true` for this spell to fire. |
| **CD** | Checkbox | Marks this spell as a **Major Cooldown**. Major CDs are subject to the SaveCDs toggle and Target Time-To-Die threshold. |

### How the Grid Works

1. Every combat tick (about every 30 ms in the old loader, 50 ms in the new one), the engine iterates through enabled categories.
2. Within each category, spell lines are sorted by **Spell Order** (ascending).
3. For each line: if **Enabled** is checked, the **Condition** evaluates to true, and the spell can be cast (off cooldown, in range, etc.), the spell fires.
4. After a spell fires, the engine moves to the next category (cascade behavior).

### Editing Spells

- **Add Line** adds a spell to the tab (pick it from the list; it goes to the bottom), **Remove** deletes the selected line, **▲ Move Up** / **▼ Move Down** change its priority. Both windows have these buttons.
- **New loader's window only:** after **Remove**, the status line offers **Undo** for 10 seconds (the line comes back at its old priority). Keys in the grid: `Enter` or `F2` edit, `Del` removes, `Alt+Up` / `Alt+Down` move, `Ctrl+N` or `Insert` adds. A double click on a line opens the condition editor.
- **You can edit conditions** in the condition editor (click the Condition cell or **Edit**).
- **Target dropdown** (condition editor, bottom row, since September 2026): pick where the line casts — Target (default), Focus, Mouseover, Cursor (ground), Player or Player (ground). It writes the matching `CastOn(focus)`, `CastOn(mouseover)`, `Placement(@Cursor)`, `CastOn(player)` or `Placement(@Player)` fragment into the condition and removes the previous one. Unit arguments in the other rows stay as they are: a kick line switched to Mouseover still checks `IsInterruptable(target)` until you change that row's unit to `mouseover` as well. `CastOn(mouseover)` works in every class; the older `CastOnMouseover()` spelling is gone, reset the profile or change the line if you still have one.
- **You can toggle Enabled/CD** checkboxes by clicking them.
- **Changes auto-save** — every edit immediately writes to the config file.

### Default Seeds

When a category has no saved configuration, the rotation auto-populates it with **seed defaults** — a recommended spell order and condition set for your spec. These seeds are curated per class and specialization. You can freely modify them afterward.

Once you change a profile, those edits are now the saved version of that profile. The rotation does **not** automatically re-seed that category every time you open the HMI.

### Getting the Default Seeds Back

If you want the shipped defaults again after editing something, use one of these options:

1. **Load a clean profile** if you still have one that was never edited (for example an untouched `Default` profile).
2. **Use General → Reset to Defaults** if you want to wipe the current setup and rebuild it from the current default seeds.
3. **Save or export your current setup first** if you may want to go back to it later, then reset/load the defaults.

> **Important:** Seed defaults only auto-populate empty configuration. If you want the newest default lines back, you must load a clean profile or reset the current one.

---

## 7. The Condition System

Conditions are the heart of the rotation. They control **when** each spell fires.

### Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `OR` or `\|\|` | Logical OR — either side can be true | `Player.Health < 50 OR HasBuff(Enrage)` |
| `AND` or `&&` | Logical AND — both sides must be true | `InCombat(player) AND EnemiesInMelee >= 3` |
| `NOT` | Negation — inverts the result | `NOT HasBuff(Stealth,player)` |
| `(` `)` | Grouping — control evaluation order | `(A OR B) AND C` |

**Precedence** (highest to lowest): `NOT` → `AND` → `OR`

### Comparison Operators

Used inside condition functions:

| Operator | Meaning |
|----------|---------|
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `>` | Greater than |
| `<` | Less than |
| `==` | Equal to |
| `!=` | Not equal to |

### Common Condition Examples

```
# Always cast (no condition needed — leave the field empty)

# Cast when player health is below 50%
Player.Health < 50

# Cast when target has a specific debuff
HasDebuff(Agony,target)

# Cast when buff stacks reach a threshold
BuffStacks(Maelstrom Weapon,player) >= 5

# Cast only if buff is missing (refresh)
NOT HasBuff(Flame Shock,target)

# Complex: Cast when moving OR when an instant-cast proc is active
IsPlayerMoving OR HasBuff(Predator's Swiftness,player)

# AoE: Cast when 3+ enemies in melee range
EnemiesInMelee >= 3

# Opener: Cast in first 8 seconds of combat
CombatTime < 8000

# Boss only: Cast only on bosses
IsBoss(target)

# Forever leveling: only from character level 20 on
PlayerLevel >= 20

# Group healing: cast once 3 or more members are at or below 85% health
# (GroupHealthCount is the same condition under a name that says so)
GroupHealthCount(85, 3, HealingSpell)

# Target lowest HP party member and then heal
GroupLowestHealth(80)

# Major cooldown gate (handled automatically by the CD checkbox, but can also be written)
MajorCooldowns

# Cooldown-based: Cast when another spell is on cooldown
SpellCooldown(Metamorphosis) > 10000

# Talent check: Only cast if talent is learned
IsSpellKnown(12345)

# Cast on a specific unit
CastOn(focus)
CastOn(tank)
CastOn(mouseover)

# Ground-targeted spells
Placement(@Player)
Placement(@Cursor)

# Spell upgrade (cast base spell instead of the line's spell)
Upgrade(Lightning Bolt)
```

---

## 8. Major Cooldowns & SaveCDs Toggle

### What is a Major Cooldown?

Any spell line with the **CD** checkbox checked is treated as a Major Cooldown. These are typically high-impact, long-cooldown abilities (e.g., Metamorphosis, Dark Soul, Bloodlust).

The holds described below apply to Major CD lines in the damage tabs (`Damage_Leveling`, `Damage_Opener`, `Damage_SingleTarget`, `Damage_AoE`), the `Items` tab and the `PvP` tab. **SaveCDs** (the **CDs** button) also holds the Major CD lines of the `Healing` tab, and for healer specs those of the `Utility` tab, so a healer can keep the big cooldowns for later. The automatic holds (Target Time-To-Die, waiting for the pack) never touch Healing or Utility, and nothing ever holds the `Defensives` tab, so an emergency button like Divine Shield or Guardian Spirit is never held back.

### SaveCDs Toggle

In game, you can toggle cooldowns on/off using a slash command:

```
/xxxxx SaveCDs
```

(Replace `xxxxx` with the first 5 lowercase letters of your addon name.)

When **SaveCDs is ON** (cooldowns disabled):
- All Major CD lines in the damage and PvP tabs are **skipped**.
- The footer shows `Cooldowns: OFF` in red.
- Useful for saving CDs for an upcoming boss phase or mechanic.

When **SaveCDs is OFF** (cooldowns enabled, the default):
- Major CD lines fire normally if their conditions are met.
- The footer shows `Cooldowns: ON` in green.

### Target Time-To-Die

In addition to the manual toggle, the rotation automatically **saves cooldowns near the end of a fight**. If the estimated target time-to-die is less than the threshold (default: 10 seconds), Major CDs are skipped to avoid waste.

The estimator works by:
1. Sampling target HP every ~1 second.
2. Computing a smoothed HP-per-second damage rate.
3. Dividing current HP by that rate to estimate seconds remaining.

You can adjust or disable this in **General Tab → Major CD – Target Time To Die (s)**. Set to `0` to disable.

Two exceptions, both based on how top players use their cooldowns in Warcraft Logs, and both switchable on the General tab:

- **Raid bosses** ignore the time-to-die check (**Major CD – ignore time to die on raid bosses**, on by default). Top raiders press their cooldowns from the pull and on cooldown until the kill; holding one at the end of a boss only saves it for a pull that is minutes away. Adds in a raid still use the check.
- **In Mythic+ the rotation waits until the pack is gathered** (**Major CD – in M+ wait until the pack is gathered**, on by default). At the start of a pull in a dungeon, the major cooldowns of the damage tabs wait while more enemies are still arriving around your target: they go out once the count has not grown for 2 seconds, and at the latest 12 seconds into combat. With a single enemy there is no wait. Top players open a big pack with their cooldowns about 10 seconds after they start attacking, once the tank has everything together.

### The "MajorCooldowns" Condition Keyword

You can also use `MajorCooldowns` as a condition string on any line. It evaluates to `true` when SaveCDs is OFF (i.e., cooldowns should fire). This is an alternative to using the CD checkbox — both achieve the same goal.

---

## 9. Profiles — Save, Load, Export & Import

Profiles let you store multiple rotation configurations and switch between them.

### Profile Storage

Profiles are stored in the folder of the loader you play with (the one with `InfernoWow.exe`), in:
```
Legendary_HMI_Profiles/Retail_{Class}_{Spec}_{ProfileName}/
Legendary_HMI_Profiles/Forever_{Class}_{Spec}_{ProfileName}/
```

The old and the new loader each keep their own profiles. To take a profile across, **Export** it in one loader's HMI and **Import** it in the other.

Each profile folder contains:
- `config.json` — All rotation settings, spell lines, conditions, and toggles.
- `metadata.txt` — Profile name, description, creation date, last modified date.

### Profile Tab Controls

| Button | Action |
|--------|--------|
| **Load** | Loads the selected profile, replacing all current settings and rotation lines. |
| **Save Current** | Overwrites the currently active profile with the current in-memory settings. |
| **Save As New** | Creates a brand-new profile from the current settings. Prompts for a name and description. |
| **Edit** | Rename a profile or update its description. |
| **Delete** | Permanently deletes a profile. The "Default" profile cannot be deleted. |
| **Refresh** | Reloads the profile list from disk. |
| **Export** | Saves the current profile's `config.json` to any location (e.g., to share with others). |
| **Import** | Loads a `config.json` file from disk and creates a new profile from it. |

### Profile Grid Columns

| Column | Description |
|--------|-------------|
| **Profile Name** | The display name of the profile. |
| **Description** | Optional user description. |
| **Last Modified** | Timestamp of the last save. |
| **Default** | Indicates if this is the default profile. |

### Workflow Example

1. Start with the default seed configuration.
2. Customize spells and conditions for your playstyle.
3. Click **Save As New** → name it "Mythic+ Build".
4. Switch specs or change talents, modify the rotation.
5. Click **Save As New** → name it "Raid Build".
6. Now you can **Load** either profile at any time to switch configurations instantly.

### How to Return to Defaults Later

If you already changed a profile and want the original seeded setup again:

1. Click **Save As New** first if you want to keep your current edited version.
2. Load a clean defaults-based profile if you still have one.
3. If every profile has already been edited, use **Reset to Defaults** on the General tab to rebuild the current setup from the shipped defaults.

---

## 10. Spell Lists — Correcting the Built-in ID Lists

Some of what the rotation does is not driven by the spell grid at all, but by lists of
spell IDs baked into the file. `HasPurgeableBuff(target)` is true because the target's
buff is in the **PurgeableBuffs** list. `BossCastTankbuster` is true because the boss is
casting something in the **BossCastTankbuster** list. When one of those lists has a wrong
entry the symptom is quiet and confusing: a Purge that strips nothing, a cleanse that
never lands, a raid cooldown fired at the wrong moment.

The **Spell Lists** tab shows those lists and lets you correct them yourself.

### Using the tab

1. Pick a list from the dropdown. The description under it tells you what the list drives and what the entries have to satisfy.
2. The table shows every ID currently in effect, marked **built-in** (shipped by us) or **added by you**.
3. **Add ID** — type a spell ID and add it.
4. **Remove Selected** — select a row and remove it.
5. **Reset This List** — discards your changes to that one list. Other lists keep theirs.

Changes take effect immediately. There is no Save button and no reload.

### What actually gets saved

Only your **additions and removals** — never a copy of the whole list. That matters: if a
full copy were saved, your list would be frozen at whatever shipped the day you first
opened this tab, and every later correction from us would silently stop reaching you. With
a delta, our updates keep landing and your own changes ride on top.

Two consequences worth knowing:

- **Your edits are shared across every class, spec and profile.** They live in a single file, `Legendary_HMI_Profiles/spell-lists.json`, next to the profile folders rather than inside one (Forever keeps its own `spell-lists-forever.json`, because its spell IDs can differ from Retail's). The lists are the same in all rotations, so a correction is made once and applies everywhere.
- **Reset to Defaults does not clear them.** That button rebuilds the spell grid. To undo spell-list edits use **Reset This List**, or delete `spell-lists.json`.

### Before you add an ID

An ID that does not belong simply never matches — it costs nothing but does nothing either.
The lists that can actually misbehave have a requirement worth checking on Wowhead first:

| List | Requirement |
|------|-------------|
| **PurgeableBuffs** | The aura's **Dispel type must be Magic**. Purge, Spellsteal and Dispel Magic cannot remove anything else, so a non-Magic entry makes the rotation spend a global on nothing. |
| **BossCast…** (all four) | The spell must have a **cast bar or be channelled** — these are read from the boss's cast, so anything listed as *Instant* can never match. Never add a spell shown as **"Channeled (7 days cast)"**: it stays active for the whole fight and pins the condition to true permanently. |
| **OffGcdSpellIds** | Wowhead must show **GCD category: n/a**. An entry that is not genuinely off the global cooldown will be attempted during the GCD and simply fail. |
| **BlacklistedTrinkets** | **Item IDs**, not spell IDs. |

A dispel type from a tooltip is necessary but not always sufficient — a debuff can be
tagged `Disease` and still refuse to come off in practice. If a cleanse seems to loop on
one specific debuff, removing that ID here is the right fix.

---

## 11. In-Game Slash Commands

All slash commands start with the **first 5 lowercase letters of your addon name**. For example, if your addon is `LegendaryWarlock`, the prefix is `/legen`.

| Command | Description |
|---------|-------------|
| `/legen toggle` | Pause/unpause the rotation. |
| `/legen wait #` | Pause the rotation for `#` seconds, then auto-resume. Example: `/legen wait 3` |
| `/legen SaveCDs` | Toggle major cooldowns on/off. |
| `/legen SaveCDs #` | Toggle SaveCDs on, auto-disable after `#` seconds. |
| `/legen SaveAOE` | Toggle AoE routing on/off. When **on**, the rotation forces single-target even when AoE threshold is met. |

### The In-Game LEGENDARY Window

The rotation draws a small window in-game with **Rotation**, **AoE**, **CDs** and **OOC** buttons, so you can flip those without alt-tabbing to the HMI. **OOC** holds the out of combat rotation (buffs, pre-pull lines) while it reads OFF. Drag the window by its body to move it; the position is remembered between sessions. It is there in Retail, Classic Era, TBC (the all-in-one rotation) and Forever.

Unlike the commands above, these use the literal prefix `/legendary` — they belong to the window, not to a specific rotation.

| Command | Description |
|---------|-------------|
| `/legendary hide` | Hide the window. |
| `/legendary show` | Show it again. |
| `/legendary toggle` | Hide if shown, show if hidden. |
| `/legendary reset` | Move it back to the top of the screen and unhide it. |
| `/legendary cds` | Same as clicking the **CDs** button: toggles SaveCDs (also accepts `savecds`). Handy as a keybind macro. **Use `/legendary cds` and `/legendary aoe` instead of the bot's own `/<addon> SaveCDs` / `SaveAOE`:** they toggle the same command and keep the window in step. The HMI footer (`Cooldowns: ON/OFF`) always shows the real state. The window's position is stored in a character macro named `LegendaryUI`; leave it alone. |
| `/legendary aoe` | Same as clicking the **AoE** button: toggles SaveAOE (also accepts `saveaoe`). |
| `/legendary ooc` | Same as clicking the **OOC** button (also accepts `saveooc`). |
| `/legendary funnel` | Rogue, Subtlety: focus one target inside a pack. The rotation plays its single target finishers on your target and builds combo points with Shuriken Storm only, whatever the enemy count. Type it again to switch back. The loader says `[Funnel] ON` / `OFF`. Handy as a keybind macro. |

**If you lose the window** — dragged under your bags, or off the edge of the screen — use `/legendary reset`. Its position is stored in a macro named `LegendaryUI`, so before this command existed the only way back was deleting that macro by hand.

### The In-Game Settings Window

Most of the HMI is also available inside WoW: click the orange **L** on your minimap or type `/legpanel`. It is there in Retail, Classic Era, TBC (the all-in-one rotation) and Forever.

- **Left tabs:** General, Support (OOC, Kicks, Defensives, Items, Dispels, Racials, Utility, PvP; Healing as its own tab for healer classes), Rotation (Opener, Single Target, AoE, and Leveling in Forever), and in Retail a **Potions** tab where you pick your combat, health and mana potion and when to drink them.
- **Every line** has a switch, its CD box and the numbers of its condition, which you can type into. The **...** menu of a line moves it up or down, adds a line below it, opens the condition editor, or deletes it (second click to confirm). **+ Add line** at the bottom adds a spell to the page.
- **General → Window size** scales this window and the LEGENDARY window from 100 to 300 %, for big screens and TVs.
- Changes apply at once and are saved about 2 seconds later; an open HMI window follows. The in-game window keeps its own changes after a `/reload` or relog (they are stored in a character macro named `LegendaryVals`; leave it in place). A change made in the HMI reaches the in-game window after you stop and start the rotation and type `/reload`.

### Healers: ramp key (Restoration Druid, Discipline, Preservation, Mistweaver)

**Hold to ramp.** In the loader, under Class Setup, `<Spec> ramp: hold this key` picks a key (`-` by default, also `+` (the `=` key on US keyboards), mouse button 4 or 5, or `Off`). While you hold it, the rotation builds the spec's ramp on everyone in range, in combat and before the pull alike. Let go and the normal healing priority takes over again. The loader prints a line when the hold is recognized and when you release it.

| Spec | While the key is held |
|------|-----------------------|
| Restoration Druid | Rejuvenation, then the Germination second stack, on everyone who lacks them. |
| Discipline Priest | Atonement on everyone: Power Word: Shield and Flash Heal on players without it, Power Word: Radiance while many lack it, and in combat Evangelism (in a raid once 5 Atonements are out). |
| Preservation Evoker | Temporal Anomaly, then Echo on everyone without one. Dream Breath, Reversion and Verdant Embrace wait while you hold, so letting go cashes the Echoes in. |
| Mistweaver Monk | Thunder Focus Tea in combat, Renewing Mist on everyone without it, then Enveloping Mist (in a raid on 5 players at most). |

- The bot reads the key itself, so it works without any macro. It only counts while WoW is the window in front and after about a quarter of a second of holding, so typing a `-` in chat or in Discord does not start a ramp.
- The key still reaches WoW as well. `-` is action button 11 in WoW's default key bindings: unbind it there (Key Bindings, Action Bar), or pick another key, otherwise holding it also presses whatever sits in that slot.
- Emergency heals and big cooldowns above the ramp lines still fire while you hold the key.
- A changed key takes effect after restarting the rotation. Reset to Defaults (or delete your profile folder / `profile.json`) once, so the Healing and OOC tabs get the ramp key lines.

**Restoration Druid ramp toggle.** `/<addon> ramp` (the first 5 letters of your addon name) switches the full ramp on: Innervate below 75% mana, Tree of Life, the Rejuvenation blanket, Swiftmend, a Soul of the Forest Regrowth and Wild Growth, after which it switches itself off. In a raid it also starts on its own about 10 seconds before a healer boss timer.

### Spell Queue — `/lq`

The rotation includes a built-in spell queue system for on-demand spell casting.

```
/lq <target> <SpellName>
```

| Target | Description |
|--------|-------------|
| `focus` | Cast on your focus target |
| `mouseover` | Cast on your mouseover target |
| `cursor` | Place ground-targeted ability at your cursor |
| `player` | Cast on yourself |
| `target` | Cast on your current target |

**Example:** `/lq focus Misdirection` queues Misdirection to be cast on your focus target as soon as it can be cast.

A queued spell waits at the front of the queue until the game reports the cast, for at most 10 seconds; if it could not be cast by then, the chat says `Queue expired`. Several `/lq` lines queue up and go out one after another.

Available queue spells are class-specific — each rotation registers its own set of queueable abilities (e.g., interrupts on focus, ground-targeted traps at cursor, utility on mouseover).

---

## 12. Assisted Highlight Mode vs Full Auto

The rotation supports two fundamental modes:

### Full Auto Mode (default)

When **"Single Button Assistant: Spell Suggestion for Rotation"** is **unchecked**:

- The rotation handles **everything**: kicks, defensives, dispels, items, healing, utility, and all damage spells.
- Spells fire in category priority order every tick.
- Best for: players who want a fully hands-off rotation.

### Assisted Highlight Mode

When **"Single Button Assistant: Spell Suggestion for Rotation"** is **checked**, the damage filler comes from the game
itself. WoW's built-in **Assisted Combat** (the Single Button Assistant) highlights the spell it
would press next; the rotation reads that highlight and **casts it for you** at the end of its own
priority. You do not press anything.

- The rotation still handles its own categories first: defensives, items, kicks, dispels,
  racials, healing, utility — exactly like Full Auto.
- Then it fires **Major Cooldowns** from `Damage_Opener` and the current damage tab (Ascendance,
  Stormkeeper and the like), because Assisted Combat does not plan cooldowns.
- Then it casts whatever Assisted Combat is highlighting. Ground-targeted spells go through the
  `@cursor` macro automatically.
- Your own lines in the damage tabs are **not** used in this mode (except the ones marked as
  Major CD). The game's suggestion replaces them.
- Requirement: the **Assisted Combat** button must be on one of your action bars — the rotation
  finds the highlight by scanning them. No button, no filler.
- Healers: below the group-health threshold the filler is skipped, same as in Full Auto.
- Best for: playing a class whose damage priority you have not tuned yet, or when a patch changes
  the rotation faster than the defaults are updated — the game's own priority is always current.

### Execution Priority (Full Auto)

Each tick runs two passes. The **supportive pass** goes first and deliberately runs even when you
have no enemy target, so a healer can keep healing while targeting a friendly unit:

```
Defensives → Items → Kicks → Dispels → Racials → Utility → Healing
```

If nothing fired there, the **main pass** runs:

```
Defensives → Items → Kicks → Dispels → Racials → Utility → Healing →
Damage_Opener → Damage_SingleTarget OR Damage_AoE
```

Two things change this order:

- **In an arena or battleground, and in the open world with War Mode while your target is an enemy
  player**, the `PvP` tab replaces the Dispels slot and becomes the **last** category — there is no
  fall-through into the damage tabs:
  ```
  Defensives → Items → Kicks → Racials → Utility → PvP → Healing
  ```
  The PvE damage tabs are skipped on purpose: they contain no Arena-safe targeting, so letting them
  run was causing erratic target behaviour. War Mode alone does not count: against NPCs you get the
  normal tabs, AoE included. The pass that runs before the target check (healing while you target a
  friend) uses the same order, so a healer's PvP tab comes before the PvE Healing tab, and automatic
  dispels stay off in PvP.
- **Healers with the group below 65% health** skip `Damage_Opener` and the damage tabs entirely, so
  a GCD is never spent on damage while someone is in danger.

Within a category, lines run by ascending **Spell Order**; the first castable line whose condition is
true fires, and the engine then stops for that tick.

### Execution Priority (Assisted Highlight)

```
Defensives → Items → Kicks → Dispels → Racials → Utility → Healing →
Major CDs from Damage_Opener → Major CDs from Damage_ST/AoE →
Cast the spell Assisted Combat is highlighting
```

---

## 13. Tips & Best Practices

### Getting Started

1. **Start with defaults.** The seed configuration is a solid baseline for your spec. Try it before changing anything.
2. **Learn one category at a time.** Start by tweaking Damage conditions, then move to Kicks, then Defensives.
3. **Test in a training dummy area.** Open the HMI, make changes, and observe real-time behavior.

### Conditions

- **Leave the condition empty** for spells that should always be cast when ready (no gating).
- **Use `OR` liberally** for instant-cast buffs: `IsPlayerMoving OR HasBuff(Proc,player)`.
- **Time values are in milliseconds** — `CombatTime < 8000` means 8 seconds, `BuffRemaining(Hot,player) <= 5000` means ≤ 5 seconds remaining.
- **Use `NOT`** to invert: `NOT HasDebuff(FlameShock,target)` → cast only if debuff is missing.

### Performance

- **Disable unused categories.** If you never use Healing on a DPS spec, uncheck "Enable Healing" to save cycles.
- **Uncheck individual spells** you don't want instead of deleting them — you might want them back later.
- **Don't set kick delays too low** — sub-100ms kicks look non-human.

### Profiles

- **Create profiles for different content:** one for Mythic+, one for Raid, one for PvP.
- **Export before making big changes** — you can always import the backup.
- **The "Default" profile cannot be deleted** — it serves as your fallback.
- **If you want to test changes safely, use Save As New first** so you always have a clean defaults-based profile to load later.

### Major Cooldowns

- Mark **all big CDs** with the CD checkbox (Metamorphosis, Dark Soul, Ascendance, etc.).
- Keep Target Time-To-Die at **10s** for raids, consider lowering to **5s** or **0** for Mythic+ where trash dies fast but you still want CDs.
- Use `/legen SaveCDs` during intermissions or before a burst window to hold CDs.

---

## 14. Condition Reference Sheet

### Health & Resources

| Condition | Description |
|-----------|-------------|
| `Player.Health < 50` | Player health percent below 50% |
| `Health(target) < 30` | Target health percent below 30% |
| `Mana < 40` | Player mana percent below 40% |
| `Power(player,INDEX) >= 60` | Player power by type index (see below) |
| `Resource >= 85` | Primary resource (Soul Shards, Maelstrom, etc.) |
| `PowerDeficit(player,11) <= 15` | Maximum minus current power: "within 15 of the cap", follows talents that raise the cap |

**Power Type Indices:** 0=Mana, 1=Rage, 2=Focus, 3=Energy, 4=ComboPoints, 5=Runes, 6=RunicPower, 7=SoulShards, 8=LunarPower, 9=HolyPower, 11=Maelstrom, 12=Chi, 13=Insanity, 16=ArcaneCharges, 17=Fury, 18=Pain, 19=Essence

Rage, Runic Power, Astral Power and Insanity use the 0 to 100 scale you see in game: `Power(player,6) >= 80` means 80 Runic Power.

### Buffs & Debuffs

| Condition | Description |
|-----------|-------------|
| `HasBuff(Name,unit)` | Unit has the named buff. Default unit: `player` |
| `HasBuff(Name,unit,false)` | Check buff regardless of who applied it |
| `BuffStacks(Name,unit) >= N` | Buff stack count on unit |
| `BuffRemaining(Name,unit) <= 5000` | Buff time remaining in ms |
| `HasDebuff(Name,unit)` | Unit has the named debuff. Default unit: `target` |
| `DebuffStacks(Name,unit) >= N` | Debuff stack count on unit |
| `DebuffRemaining(Name,unit) <= 5000` | Debuff time remaining in ms |

### Cooldowns & Casts

| Condition | Description |
|-----------|-------------|
| `SpellCooldown(Name) > 10000` | Spell cooldown remaining in ms |
| `SpellCharges(Name) >= 2` | Current charges for charge-based spells |
| `ChargesFractional(Name,VALUE) >= 1.5` | Fractional charges (e.g. 1.7). VALUE = recharge duration in ms from Wowhead |
| `CanCast(Name,unit,ignoreGCD)` | Full cast check (range, resources, GCD) |
| `IsSpellKnown(SpellID)` | Talent/spell is learned |
| `SpellInRange(Name,unit)` | True if the spell is in range of the unit |
| `CastingID(unit) == 12345` | Specific spell being cast by unit |
| `CastingRemaining(unit) <= 800` | Cast time remaining in ms |
| `CastingRemaining(unit) <= KickCastMs` | Same, against the Kicks tab field "Kick Cast when Remaining"; `ChannelElapsed(unit) >= KickChannelMs` reads "Kick Channel when Elapsed". `+N` / `-N` adds an offset |
| `IsChanneling(unit)` | Unit is channeling |
| `IsInterruptable(unit)` | Unit's cast can be interrupted |
| `OffTargetCaster` | An enemy nameplate other than your target is casting something interruptible (enemy nameplates must be shown). Drives the `SmartKick` / `SmartStun` lines in the Kicks tab: a macro that parks your target in focus, tab-targets, kicks, and takes your target back. Healers get it only with the loader checkbox "Off-target kick for healers", because the macro clears the focus |
| `OffTargetCasterNear` | Same as `OffTargetCaster`, and the caster stands in range of your kick. The seeded `SmartKick`, `SmartStun` and the off-target AoE stun lines use this one, so a caster 40 yards away does not trigger them |

### Combat & Encounter

| Condition | Description |
|-----------|-------------|
| `InCombat(player)` | Player is in combat |
| `CombatTime < 8000` | Time since combat started (ms) |
| `IsBoss(target)` | Target is a boss |
| `PlayerLevel >= 20` | Your character's level (Forever). False while the level cannot be read |
| `IsLusted()` | Bloodlust/Heroism is active or sated |
| `RecentMajorCooldown(3000)` | A burst cooldown (CD box, damage or Healing tab) went out within the last N ms |
| `TargetIsEnemy` | Target can be attacked |
| `IsPlayerMoving` | Player is currently moving |
| `IsMovingFor(VALUE)` | True when player has been moving for at least VALUE ms |
| `HealthDropRate(unit) >= 10` | HP% lost per second for the unit (requires a few seconds of tracking). Works on any group member, not just you and your target |
| `PredictedHealth(unit,1500) <= 50` | Where the unit is *heading*: its health in 1500 ms, from its current health and how fast it is dropping. A unit that is not losing health projects to where it already is |
| `GroupHealthDropRate >= 8` | Mean HP% per second the whole group is losing. Accepts a negative number, so `<= -5` means "the group is recovering" |

### Enemy & Ally Counts

| Condition | Description |
|-----------|-------------|
| `EnemiesInMelee >= 3` | Enemies within 8 yards |
| `EnemiesInRange >= 3` | Enemies within 40 yards |
| `EnemiesNearUnit(10,mouseover) >= 3` | Enemies within custom distance of unit |
| `FriendsNearUnit(10,tank) >= 2` | Allies within custom distance of unit |

### Group & Healing

| Condition | Description |
|-----------|-------------|
| `InParty()` | In a party (not raid) |
| `InRaid()` | In a raid |
| `GroupSize() >= 5` | Number of group members |
| `GroupLowestHealth(80)` | Finds & focuses lowest HP member below threshold |
| `GroupHealthCount(85,3,Spell)` | True when 3+ members within 40 yards are at or below 85% health. `GroupMeanHealthCheck` is the same condition under its original name |
| `GroupPredictedHealthCount(75,3)` | True when 3+ members are *projected* to be at or below 75% shortly (1.5 s). Add a third argument to change that window: `GroupPredictedHealthCount(75,3,2500)`. Focuses the one heading lowest — append `ClearFocus()` if the line should not move your focus |
| `GroupBuffCount(BuffID) >= 5` | Count members with specific buff |
| `GroupBuffMissing(Buff,40)` | Find a member within 40 yards missing a buff. The second argument is a yard range |
| `FocusLowestMana(80)` | Focus lowest mana member |

### Targeting Directives

These always return `true` but set up targeting for the spell:

| Directive | Description |
|-----------|-------------|
| `CastOn(unit)` | Cast on specific unit (focus, tank, mouseover, etc.) |
| `Placement(@Player)` | Ground-target at player position |
| `Placement(@Cursor)` | Ground-target at cursor position |
| `Upgrade(SpellName)` | Cast a different base spell instead |
| `UnitByName(PlayerName)` | Target a specific player by name |
| `FocusMissingBuff(Buff)` | Find group member missing buff, set as focus |

### Special Checks

| Condition | Description |
|-----------|-------------|
| `MajorCooldowns` | Returns `true` when SaveCDs is OFF |
| `HasDispellableDebuff(unit)` | Unit has a dispellable debuff |
| `HasDispellableDebuff(unit,Magic,Curse)` | Restrict to specific dispel types (any of: `Magic`, `Poison`, `Disease`, `Curse`, `Bleed`, `Snare`) |
| `GroupUnitHasDispellableDebuff` | Any group member has a dispellable debuff. Auto-skips blacklisted IDs (Mana Bomb 386181, Energy Bomb 374350). Sets PendingFocusUnit to the affected ally. |
| `GroupUnitHasDispellableDebuff(Magic,Curse)` | Same as above, restricted to specific types. |
| `GroupDispellableCount(Poison) >= 2` | How MANY group members carry a debuff your class can remove. The type is a dropdown in the condition builder: `Magic`, `Poison`, `Disease`, `Curse`, `Bleed`, `Snare`. Use this for area cleanses that land at your own feet (e.g. Poison Cleansing Totem), where one affected player is not worth the cooldown. Sets no focus. |
| `MouseoverHasDispellableDebuff` | Mouseover unit has a dispellable debuff. **Includes blacklisted IDs** — use to manually hover-dispel mechanic-critical debuffs. Sets PendingFocusUnit to mouseover. |
| `MouseoverHasDispellableDebuff(Magic,Curse)` | Same as above, restricted to specific types. |
| `HasPurgeableBuff(unit)` | Unit has a purgeable buff |
| `EnemyHealerInRange(yards)` | Arena: the enemy healer is that close, not your target and not in crowd control. The line is cast on the healer. Put it last. |
| `HasEnrageBuff(unit)` | Unit has an enrage effect |
| `HasSnareDebuff(unit)` | Unit has a snare effect |
| `HasPet` | Player has a living pet |
| `HasDeadPet` | Player has a dead pet |
| `BossCastTankbuster` | Boss is casting a tankbuster |
| `BossCastTankSwap` | Boss is casting a tank-swap mechanic |
| `BossCastDanger` | Any dangerous boss cast active |
| `BossCastDefensive` | Boss is casting a raid-damage spell — use a personal defensive |
| `BossCastHealerCD` | Boss is casting a raid-damage spell — healer cooldown window |
| `BossCastInterruptPriority` | Boss is casting a high-priority must-interrupt spell (kick these first) |
| `BossCastSpell(SPELLID)` | Boss is casting one specific spell ID |
| `BossTimerRemaining <= 3500` | Milliseconds until the next boss timer fires |

> The `BossCast…` conditions read the boss's **cast bar** directly — they are true only
> while something is visibly being cast or channelled, and need no addon.
> `BossTimerRemaining` is the opposite: it reads the **timers from BigWigs or DBM**, so it
> can see a mechanic *before* it starts. Without one of those addons installed it is never
> true, whatever operator you use — the rotation then behaves exactly as it does today.
| `ItemCooldown(SLOT) == 0` | Trinket/item ready (13=Trinket1, 14=Trinket2, 16=Weapon) |
| `CanUseItem(SLOT)` | True if an inventory item slot is usable (has an active on-use ability and is off cooldown) |

---

## 15. Logs for a Ticket

When something does not work as expected, a log of the situation lets us see what the rotation decided and why. Send it in your ticket together with class, spec and what happened.

**New loader**

1. Click **Developer Mode** in the loader and set the debug level to **Simple**. There is no DEBUG checkbox in the rotation's settings any more; this debug level switches the rotation's log on and off.
2. Play the situation (a few pulls are enough).
3. Click **Open the Logs folder** and send `runtime.log`. A session you already closed is the file `runtime-<date>-<time>.log`.

**Old loader**

1. In the rotation's loader settings (**CONFIGURE**), tick **DEBUG Mode: ON**, then start the rotation again.
2. Play the situation.
3. In the folder of your loader (the one with `InfernoWow.exe`), open `Rotations\Legendary_Logs\` and send the file of that session: Retail writes one file per rotation start (`<date>_<time>_<rotation>.txt`), Classic one per hour (`<rotation>_<date>_<hour>h_log.txt`).

---

## Quick-Start Checklist

**New loader (Retail, Forever)**

- [ ] Windows HDR off, WoW in fullscreen
- [ ] Legendary Updater: **New loader** folder set, **Update** clicked next to **Retail** or **Forever**
- [ ] Loader: gear icon → Game → **Game Version** set to Retail or Forever (Classic+)
- [ ] Loader: click your class, pick **Legendary** in **Choose a developer**, the row says "by Legendary" (Refresh List after an update), check the **Rotation Settings** tab
- [ ] **START**, pick your spec in the pop-up, log into WoW (`/reload` if the loader asks)
- [ ] HWID from the Account window (person icon, **Rotation HWID**) → `!trial`, `!activate` or `!reset` in `#talk-to-the-bot-here`

**Old loader (Retail, Classic Era, TBC, MoP)**

- [ ] Start the Inferno loader **before** logging in
- [ ] Log into the game
- [ ] Start the Rotation with the HMI ending -> HMI window opens
- [ ] You will get "Addon Mismatch" from the loader
- [ ] Type `/reload` in chat
- [ ] The rotation should work now

**Then, in either loader**

- [ ] Review the **General** tab settings
- [ ] Go to the **Rotation** tab and browse each category's spells
- [ ] Adjust **Timing** tab delays to taste
- [ ] Test on a training dummy
- [ ] Customize conditions as needed
- [ ] Save your configuration as a new **Profile**
- [ ] Learn `/legendary cds`, `/legendary aoe` and `/legpanel` (the in-game settings window)

---

*Last updated: November 2026*
