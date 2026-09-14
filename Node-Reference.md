# Node Reference

Every placeable MCF node, what it does, and what its settings mean. No scripting
needed. The connective concept is [Wiring Events](Wiring-Events) — read that
first if you have not.

Everything here has been **observed firing in a live session**. Where something
is a stub or a stand-in it is called out in its own entry rather than glossed
over.

---

## Detection

These watch the world and publish an event. Every newly spawned player and AI is
registered with them automatically; you do not wire that up. **Detection runs on
the server only** — clients evaluate nothing.

### Proximity Trigger — `MCF_Obj_ProximityTrigger`

Fires when a watched entity comes within the radius. Radially symmetric, so it
does not care which way anything is facing and a fixed position fully describes
it. This is the workhorse — use it for "players get close".

**Trigger Once** fires the first time and never again. Turned off, it fires each
time something enters after having left, not every frame.

### Cone Detection Trigger — `MCF_Obj_ConeDetectionTrigger`

Like Proximity, but the target must also be inside a forward-facing cone of
**this node's own facing**, so rotation matters when you place it.

**It is not line of sight.** It checks distance and angle only, and cannot tell
whether a wall is in the way. Good for "the sentry is facing roughly your way";
unreliable for "the sentry can actually see you".

Because it reads its own rotation, dropped loose in the world it gives you a
cone frozen in the direction you placed it — fine for a fixed sentry post or
camera, less so for anything that should turn.

### Spotted By Player — `MCF_Obj_SpottedByPlayer`

The inverse. Put it on the thing that must be *seen*, and it fires once any
player has it within range and within their view cone. Use it to gate a scripted
moment on someone having actually looked: don't spring the ambush reveal, don't
count the intel as found, until it has been seen.

Set the view angle wider than a weapon-aim cone — this approximates "did you
glance that way", not "are you aiming at it". Same wall-blindness caveat as the
cone trigger.

---

## Logic and flow

### Logic Node — `MCF_Obj_Logic`

Combines several events into one outcome. Set **Mode** to:

- **OR** — fires as soon as any listed input event happens.
- **COUNTER** — fires once the listed inputs have happened a set number of times
  in total.
- **AND** — fires once each filled input slot has happened at least once.

OR and COUNTER read the **Input Events** list. **AND ignores that list** and uses
four fixed slots, `And Input 1` through `And Input 4`; leave unused ones empty.
Four is a hard cap, not a chosen number: Enforce Script has no closures, so the
slots cannot be generated from a list.

Once a Logic node fires it stays fired. It does not reset.

### Alarm Trigger — `MCF_Obj_AlarmTrigger`

A relay. Listens for one event, republishes it under another name. Use it to give
a chain a meaningful name in the middle, so five downstream nodes can listen for
`VillageAlerted` instead of each needing to know which trigger originally fired.

### Recipe — `MCF_React_Recipe`

The easiest way to chain several actions without scripting. Set a **Trigger
Event**, then list steps in order, each written `TYPE:value`:

| Step | Effect |
|---|---|
| `PUBLISH_EVENT:SomeName` | Fires another event, so recipes chain |
| `PLAY_TEXT_LINE:Some text` | Puts a line on players' screens |
| `REQUEST_ANIMATION:` | Publishes an animation-request event — **nothing plays an animation from this yet**, it only announces the request |

Steps run immediately, one after another, with no delay between them.

### Trigger Zone — `MCF_Obj_TriggerZone`

Publishes an event when activated, and is activated by an event — a pass-through
you can name.

**It has no shape and detects nothing by itself.** For "player walks into an
area", use a Proximity Trigger, which actually detects. Collision-volume
detection is not built.

### Observation Node — `MCF_Obj_Observation`

A point of interest that reports when triggered and counts how often. Feed
several into one Logic node in OR mode for "watch these locations, react to
whichever gets used first".

---

## Telling the player something

### Text Line — `MCF_Voice_TextLine`

Shows a line of text on screen when its trigger event fires. A stand-in for voice
lines, which are parked.

**Priority** orders lines that arrive together. Use a Text Line when several
different things should be able to say the same line, or when you want a line as
its own placeable object; for a line that belongs to one chain, a Recipe step is
simpler.

Lines are shown through the game's own popup notification at the top of the
screen. The server decides and broadcasts to every machine; each client then
decides whether the line is for it.

### Choosing who sees a line

Text Line and Objective both have an **Audience** setting:

- **EVERYONE** (default) — everyone in the mission.
- **FACTION** — only players of the faction whose key you type into *Audience
  Faction Key*. An empty key falls back to everyone.
- **PLAYER** — a single player. Nothing sets this from the editor yet; it exists
  for script, and for the "tell the player who triggered this" case.
- **GROUP** — **not implemented.** It needs the squad hierarchy that arrives with
  the task system. Selecting it shows the line to everyone and logs a warning,
  rather than silently hiding messages.

Recipe steps (`PLAY_TEXT_LINE:`) always go to everyone; the step syntax has no
room for an audience. Use a Text Line node when a line needs one.

⚠️ The filtering is wired end to end and compiles, but **has not been observed
working with two differing clients**. Proving it needs two players on different
factions. Until then treat FACTION and PLAYER as plumbed rather than confirmed.

### Objective — `MCF_Obj_Objective`

A narrative task with a title and description.

- **Intel Gate Event** — leave empty and the objective starts available; set it
  and the objective stays locked until that event fires. A locked objective
  cannot be completed, which is the point of a gate.
- **Complete Event** / **Fail Event** — the events that resolve it.
- **Announce** — on by default; puts unlock, completion and failure on screen.

Completing or failing also publishes `Objective_Complete` / `Objective_Fail`, so
other nodes can react.

⚠️ **"Visible on Map" does nothing yet.** There is no map integration. An
objective is announced on screen, not tracked in the player's task list.

---

## Markers, not triggers

These two appear in the placement browser but have no events. They are support
objects other systems query, and they work as intended — they are simply not
triggers.

### Lifestyle POI — `MCF_AI_LifestylePOI`

A location with a role ("Shop", "Well") and a number of occupancy slots. It is
the parking spot, not the person parked in it. The ambient-actor system that
would use it is not wired up.

### Safe Fallback Point — `MCF_AI_SafeFallbackPoint`

Place near a spot where AI reliably gets stuck, such as beside a vehicle door.
The AI Command Watchdog picks the nearest one when it force-corrects a stuck
entity. It registers itself; there is nothing to configure. With none placed, the
Watchdog simply has nowhere to send anything.

---

## Setting up a scenario

Place **one** Tick Manager and **one** Game Loop on the same entity, plus the
Game Mode Starter. Together they are MCF's heartbeat; without them nothing that
ticks will run.

**Do not drag a separate GameMode prefab into your world.** A world has exactly
one GameMode entity and Workbench will refuse a second. Use Workbench's own
**Plugins → Game Mode Setup** wizard, which generates everything a working
GameMode needs (Faction Manager, Loadout Manager, AI World and the rest), then
find the GameMode entity it created and add these components to it directly:

- `MCF_Core_GameModeComponent` — starts MCF at mission start
- `MCF_Core_TickManagerComponent` — the heartbeat
- `MCF_Core_GameLoopComponent` — drives the heartbeat every frame
- `MCF_UI_LineDisplayComponent` — puts MCF's text on players' screens

The wizard's generated MapEntity ships with empty map texture fields. Fill both
in, or the game crashes the moment a player opens the map. That is a vanilla
issue, not an MCF one.

---

## Background systems

Not placeable nodes, and largely unexercised — assume rough edges.

**Hostility** tracks a 0-100 tension value per area, read by Civilian Behavior
and by the fear model behind [AI](Module-AI). No placeable
node; other systems raise and lower it. Decay toward zero can be enabled on the
Game Mode Starter.

**Civilian Behavior Hook** reports "neutral", "fearful" or "hostile" for its
area, but does not change the civilian's behaviour on its own.

**AI Command Watchdog** detects AI that has not moved for a while and
force-corrects it to the nearest Safe Fallback Point.

**Simple Mover** walks an entity toward a position in a straight line — a
stand-in for pathfinding, so it walks through obstacles. For anything in a real
AI group, use the native waypoint system instead.

**Waypoint Animation** publishes an animation request and plays nothing. For a
real AI group use Arma Reforger's own `SCR_AIAnimationWaypoint`, which is built
for exactly this.

**Native AI Waypoint Bridge** adds a tagged native waypoint to a tagged AI group
when an event fires — the proper route for moving real AI groups.

**Sequence Recorder / Playback** records a path plus timed cues and replays them.
Recording still has to be driven manually; playback runs itself.

**Squad Cohesion** offers position sharing within a squad, a muster gate
("everyone within X metres of a point"), and a radio-respawn hint. All off by
default.

**Budget Config** sets caps like `AIGroup:20`. It stores the limit; it does not
enforce it.
