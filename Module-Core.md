# Core

`MCF_Core`. The shared layer every other module runs on. It adds no gameplay by
itself, and you never load it alone on purpose — you load it because something
else needs it.

If you are building a mission you will barely touch this page. It matters when
something is not saving, a screen is not drawing, or you want to know what the
self test is telling you.

## In the Workbench

### Nothing to place

Load MCF and Core starts, on whatever game mode your mission uses — the vanilla
Game Master one, Conflict, Combat Ops, or somebody else's modded game mode.
There is no Core node in the entity browser and nothing to drag into a world.

It works through a modded `SCR_BaseGameMode` rather than a prefab override, so
it does not fight with other mods that touch the same game mode. Intelligence,
AI, Identity and Stealth attach the same way.

**Every other MCF module needs Core, and only Core.** Since Core 0.0.41 nothing
else is required underneath: Intelligence, AI, Identity and Stealth each run on
Core alone. Load Core first and the modules after it; the release lists them
as Core, AI, Identity, Intelligence, Stealth.

**Update Core together with the others.** Core 0.0.41 and AI 0.0.17 must be
updated together: the conversation actions moved from AI into Core, so the new
Core and the old AI 0.0.16 do not load side by side.

One piece cannot work like that: the tick source has to be driven by frames,
and frames need an entity. Core spawns a small systems entity for it — unless
your game mode already carries a tick manager, in which case it leaves yours
alone. You will see one of these two lines in the log:

```
[MCF] MCF systems entity spawned -- tick source and game loop are up
[MCF] tick source already on the game mode -- not spawning MCF's own
```

followed, once it is actually ticking, by:

```
[MCF] tick running -- critical every 0.5s, cosmetic every 5s
```

### Settings, if you want them

`MCF_Core_GameModeComponent` is optional and exists only to change Core's three
start-up settings for one mission: the AAR manager, hostility decay and its
rate. Add it to your game mode entity if you need those; otherwise leave it
off. The same goes for `MCF_Ops_GameModeComponent`, which only turns the sample
taskings on.

### What it provides

**Persistent storage.** A key-value store written to `$profile:` through
`FileIO`, deliberately outside the engine's world and session saves. A mod
update or a world reload cannot wipe it. Every module keeps its own namespace
inside it.

This is why taskings and intel survive a server restart.

**Screens on world objects.** A surface-and-view split that puts a real,
interactive UI layout onto a prop — a board, a monitor, a sheet of paper. The
widget tree is built when a player comes close and torn down when the last one
walks away.

The same view code runs on a prop and in a menu. That is how the laptop desktop
appears both on the object in the world and full screen when you open it.

**The event layer.** Publish and subscribe by name. Every publisher and
subscriber registers itself at init, so a chain that can never fire gets
reported at startup instead of being discovered in a session. See
event wiring, once Objectives ships.

**Tick and budget management.** Critical and cosmetic work run on separate
intervals, so a mission with a lot of scripted props does not spend its frame on
things nobody is looking at.

**Roles.** The rank and role resolution that the tasking permissions use.

**Logging.** One switch, one prefix. Warnings and errors ignore the switch, so
turning the trace off still leaves you the things that are actually wrong.

```
MCF_Core_Log.SetEnabled(false);
```

## What players see

Core is shared by the modules, so most of what it shows only appears once a
module uses it.

**One options panel.** A gear button at the end of the inventory's tab strip
opens **Options** on the right: every MCF module's choices for this player in
one place — for example AI's *Conversation text*, letter by letter or all at
once. Each player's choices are kept on the server. A choice the server has
decided for everyone shows greyed out with *Turned off by this server*.

**Tasks in the game's own task list.** A module's task — an accepted
[Intelligence](Module-Intelligence) order, for example — shows in Arma's task
list with a marker on the map where it has a place, and with the game's own
notifications. Only the player who took it sees it.

**The HUD gets out of the way.** MCF's bars on screen, such as
[Stealth](Module-Stealth)'s eye and ear, hide while any menu is open: the
inventory, the map, the pause menu, a conversation.

**Item condition, off by default.** Core can wear items down: shooting, hours
worn (more in rain), hits on the body and on armour, and explosions. A broken
weapon empties its chamber, broken armour lets more damage through, a worn
jacket, vest or pack holds less. Weapons can jam from 50 % condition, often
below 25 %; reload to clear it. Worn items can also *look* worn — dust and rust
on the metal parts, in six steps, the same for everybody near the player.

**Wear and the worn look are off until somebody switches them on**, in Game
Master (below) or in the settings files: `$profile:MCF/core/items/wear.json`
(`enabled`) and `$profile:MCF/core/items/wear_look.json` (`enabled`). Jams
(`jamWeapons`) are on by default but only happen while wear is on. The
inventory shows an item's condition in its info row.

**Death and respawn stay vanilla.** Core can bring a character back with the
gear he died in, worn by the death, but only when a module asks for it or
`$profile:MCF/core/items/death.json` says so. None of the modules on this wiki
asks.

## In Game Master

### Items

Three rows in the mission's attributes, under **Milsim Framework**. They take
effect at once and are saved to the files above.

| Row | What it does |
|---|---|
| **[Items] Item wear** | Items wear down, and broken ones stop working as well |
| **[Items] Wear look** | Worn items look worn |
| **[Items] Weapon jams** | Worn weapons can jam (only while Item wear is on) |

### Screen tuning

Every MCF object that draws a screen picks up five rows in the properties panel:

| Setting | What it does |
|---|---|
| [Screen] How close you must stand | How close before the screen becomes readable |
| [Screen] Fade distance | Where it starts fading out |
| [Screen] Redraw rate | How often it redraws |
| [Screen] Sharpness | Render resolution of the surface |
| [Screen] Object size | How big the object itself is, 25 % to 600 % |

Turn the redraw rate down on anything that is not changing. A board full of
static text does not need to redraw every frame.

**Object size** is the odd one out: it changes the object rather than the
picture on it. A board on a table and a board covering a briefing wall are the
same prop at two settings, and 100 % is the model's own size. The collision is
rescaled with it, so a large one is still something you walk around rather than
through — worth checking when you make one very big, because a board you can
stand inside is a board somebody will stand inside.

### Mission data

Right-click the operations board and choose **Mission data**. That screen is
Core's data set registry made visible: each module registers what it stores,
and the screen lists it with real counts from the server.

Full description on the [Intelligence](Module-Intelligence) page, since that is
where you reach it from.

## The self test

MCF carries a test suite that runs inside a live session with real
connected players. That is deliberate — the faults worth catching in Enfusion
are replication faults, and those do not reproduce in a single-player editor.

It arms itself when the mission starts and waits for two players on two
factions:

```
[MCF] SELFTEST armed -- waiting for 2 player(s)
[MCF] SELFTEST start -- 2 player(s): 1 (US), 2 (USSR), 11 check(s)
[MCF] SELFTEST faction-intel: PASS -- player 2 (US) was sent only its own
      faction's records, and is shown them
[MCF] SELFTEST done -- 16 passed, 1 failed
```

Each check says what it measured and, on failure, what it would have cost a
player. A check that cannot apply — because a needed system is not in the world
— skips rather than failing.

Core holds the runner; the checks themselves live in a development addon that
is not part of the Workshop release. On a normal server nothing arms and none
of these lines appear.

## Known gaps

- Role resolution is correct and has never refused anything, because the
  everyone-may-do-everything switch was on for most of development. It is off
  now and wants a session with real ranks.
