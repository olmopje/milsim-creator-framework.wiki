# Stealth

`MCF_Stealth`. Being seen takes time. Without it, an enemy AI that can see you
starts shooting as soon as the game has recognised you. With it, each AI near
you builds up awareness of you first: it looks, it investigates, it gets alert,
and only then does it fight.

> **New, and early.** First published on 2026-11-02. It has been tested without
> players; the numbers are first guesses and the bars on screen have not been
> watched in play yet.

It only judges **players**. AI against AI stays exactly as the game has it.

## What counts

You give off two values, each from 0 to 100:

- **What you look like** — the game's own recognition (it already counts your
  stance and the light on you), times how you move: still, creeping, walking,
  running, sprinting.
- **What you sound like** — how you move, a little less crouched and less again
  prone.

In a vehicle you count as at least running.

Every AI within 600 m keeps its own awareness of you, from 0 to 100, updated
twice a second. It rises while the AI has you in sight — faster the closer you
are and the more you stand out — and while it can hear you, up to about 40 m.
It falls again slowly when there is nothing to see or hear.

| Awareness | What the AI does |
|---|---|
| 25 | Turns to look at you |
| 50 | Investigates |
| 75 | Alert |
| 100 | Fights, the normal way |

**Shots.** A shot heard lifts the whole group to at least 60 for the shooter. A
shot at the group, or a hit, is 100 at once.

**Night.** The game on its own makes a player almost invisible in the dark, so
at night Stealth puts a floor under that: you are harder to see than by day,
but not invisible, and a light on you still gives you away. The change blends
in over about an hour after sunset and out before sunrise. By day nothing
changes.

## On screen

Two small bars, bottom left: an **eye** for what you look like and an **ear**
for what you sound like. They show what *you* give off, not what any one enemy
knows about you.

A "noticed" eye in the middle of the screen, which brightens as the enemies
near you get closer to fighting, is there too and **off by default** — on a
milsim server you are not supposed to know.

Both hide while a menu, the map or the inventory is open, and after a death
until you are back. Whether they show at all is the server's choice
(`hudBars`, `noticeEye`); players have no option of their own for them.

## In Game Master

Four rows in the mission's attributes, under **Milsim Framework**. They take
effect at once and are saved to the server's settings file.

| Row | What it does | Range |
|---|---|---|
| **[Stealth] On** | Off is the game's own AI, as without the module | on / off |
| **[Stealth] AI sight** | Multiplies how well the AI sees players | 0 – 3 |
| **[Stealth] AI hearing** | Multiplies how well the AI hears players | 0 – 3 |
| **[Stealth] Night visibility** | How much easier a player is to see at full night than the game alone would make it | 0.5 – 5 |

## Settings for server owners

`$profile:MCF/stealth/settings.json`, on the game server. It is written with
the defaults the first time the server starts with Stealth. A missing key keeps
its default; a value out of range is corrected and named in the log.

The ones you are most likely to change:

| Setting | What it does | Default |
|---|---|---|
| `enabled` | The whole module | `true` |
| `hudBars` | The eye and ear bars | `true` |
| `noticeEye` | The "noticed" eye in the middle | `false` |
| `radius` | How far an AI judges a player, in metres | `600` |
| `sightScale` | All sight values at once | `1` |
| `hearingScale` | All sound values at once | `1` |
| `nightVisibility` | Recognition at full night, as a multiplier | `1.8` |
| `nightFloor` | The least a player can be seen at night | `0.08` |
| `nightBlendHours` | How long dusk and dawn take | `1` |
| `decay` | How fast awareness falls, per second | `3` |
| `shotAwareness` | Where a group stands after hearing a shot | `60` |
| `fallback` | The softer mode for AI with its own behaviour, below | `true` |

The rest — movement speeds, per-movement sight and sound, the stage limits,
the hearing range — are in the same file with their own names.

### From the website

With a [website](Website), a Game Master can change the same settings on the
site, per scenario. **Stealth applies them live**: the game server picks them
up at its next sync round (every two minutes, or at once with SYNC NOW in MCF
Setup), lays them over what is running and writes them into the file. The log
says `[MCF-ST] settings: changed by website`.

## Zombie mods and other AI with its own behaviour

Some mods bring AI that does not use the game's own choice of target — zombie
mods are the usual case. Stealth does not hold those back the normal way.
Instead, an AI that has not used the game's target choice for ten seconds is
treated as having its own behaviour, and Stealth only slows down how fast it
recognises a player, from the player's two values and the distance. It never
makes it faster.

No mod is recognised by name. Switch it off with `fallback: false`.

While a player is near, this overwrites any recognition value the other mod
set itself.

## Known gaps

- **The numbers are first guesses.** Only the rate at which sight builds up has
  been measured.
- **The ground does not count yet.** The surface table is empty, so grass and
  gravel sound the same.
- **The bars and a walking player's movement have not been watched in play.**
- **Another mod that overrides the same AI classes** (`SCR_AICombatComponent`,
  `SCR_AIGroupPerception`) has not been tried beside it.

## Requirements

[Core](Module-Core). It names no other MCF module.
