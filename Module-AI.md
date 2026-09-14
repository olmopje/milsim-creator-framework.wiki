# AI

`MCF_AI`. Requires Core.

Two halves. One is what you can do to a person standing in front of you: shout
at them, restrain them, walk them somewhere. The other is what people do when
nobody is doing anything to them — patrols, points of interest, ambient life.

---

# In the Workbench

## The interaction half needs nothing placed

MCF overrides vanilla `Character_Base`, so every character in the game — vanilla
or modded, any faction — already carries compliance, disposition, and the
ability to be restrained and escorted. Put down any AI and it works.

That is why this module has so little to place.

## What you can place

| Component | What it is for |
|---|---|
| **Lifestyle POI** | A point an ambient character goes to and does something at |
| **Safe Fallback Point** | Where people run to when things go wrong |
| **Ambient Actor** | A character with a role who lives around the POIs |
| **Event To Waypoint** | Turns an event into a waypoint for a tagged group |
| **Waypoint Animation** | Plays an animation when a waypoint is reached |
| **Simple Mover** | Moves an entity to a point at a speed |
| **Command Watchdog** | Notices when an issued order has not taken effect |
| **Civilian Behavior Hook** | Thresholds at which a civilian turns fearful or hostile |

Event To Waypoint is the bridge between the trigger layer and the AI: a
proximity trigger publishes an event, and a tagged group gets a waypoint.
Nothing points at anything — same event-name rule as everywhere else.

## Per-character settings

Anything on `MCF_AI_ComplianceComponent` and `MCF_AI_SubjectControlComponent` is
editable per character, in the Workbench or live in Game Master. The tables
below list them.

---

# In Game Master

## Shouting

| Key | Shout |
|---|---|
| **H** | Surrender — "halt, get down" |
| **U** | Stay back — keep your distance |

These are real keybinds, appended to vanilla's own input config rather than
grabbed by polling. This was not previously thought possible for an Arma
Reforger mod; the developers can tell you how if you want
it for your own.

A shout carries 25 metres. Everyone inside that sphere is asked individually
whether they comply. There is no group decision, so a squad can break unevenly.

Each person weighs how far away you are, whether your weapon is raised, their
own fear plus whatever the area's hostility adds, and whether they are armed.

A civilian with no weapon at eight metres from a raised rifle usually goes down.
A soldier at twenty metres usually does not.

### The dials

On `MCF_AI_ComplianceComponent`:

| Setting | Default | What it means |
|---|---|---|
| Fear Weight | 0.5 | How much of this person's fear counts toward giving up |
| Armed Resistance | 0.3 | How much less likely an armed person is to give up |
| Weapon Raised Weight | 0.25 | How much your raised weapon adds |
| Fear On Surrender | 25 | How much fear giving up puts into them |
| Punish Unjustified | on | Whether shouting without cause raises the area's hostility |
| Base Compliance Chance | 0.5 | The starting point everything else modifies |

Punish Unjustified is the one to think about. Screaming at unarmed civilians for
no reason should cost you something, and by default it does — it feeds the
Hostility value that raises everyone else's fear. Turn it off for enemy
combatants.

## After they give up

Someone who complies drops their weapon and holds position. The weapon drop is
bracketed with an inventory lock, the way the vanilla inventory component does
it — anything less and a surrendered man keeps his rifle in his hands.

Holding position deactivates their AI outright. That is heavier than it sounds
and it is deliberate: a loiter does not suppress the behaviour tree, so a
surrendered man with an active tree wanders off to do something sensible. It is
reversed the moment you escort them or let them go.

Walk up to them and you get, in the words the prompts actually use:

| Prompt | What it does |
|---|---|
| **Restrain** | Hands behind the back. A restrained subject cannot escape. |
| **Interrogate** | The second conversation slot, offered only once restrained. |
| **Let them go** | Release. |
| **Come with me** | They follow behind you. |
| **Walk in front of me** | They walk ahead and you steer. |
| **Wait here** | Cancels whatever standing order they have. |

Telling somebody to keep their distance is not one of these. That is the **U**
shout, aimed at an unarmed bystander who has not given up — a different
mechanic, and it is why the two keys exist.

## Escorting

Two mechanisms, because they are different problems.

**Follow** trails you at a set distance. If you only want a prisoner to come
along, this is the honest answer.

**Lead** is the one for a real escort: they walk in front and you push them where
you want them to go. Getting this to stop stuttering took several attempts.
Pathfinding to a point four metres ahead produces arrive-stop-repeat forever, so
`MCF_AI_MarchBehavior` re-issues combat-move requests without tearing the
behaviour down, and matches their pace to yours. If you walk they walk; if you
run they run.

| Setting | Default | What it means |
|---|---|---|
| Follow Distance | 6 m | How far back a follower trails |
| Lead Distance | 4 m | How far ahead a led prisoner is marched |
| Stand Off Distance | 8 m | How far back somebody told to keep their distance is pushed |
| Repoint Distance | 3 m | How far you must move before the subject is re-pointed. Smaller is smoother and costs more |

## Escape

An unrestrained escortee rolls every second against their nerve and defiance for
a chance to break away. The default is 4% per second at maximum nerve, so a long
walk with an unrestrained prisoner is a real risk and a short one usually is not.

A restrained subject never rolls. That is the trade: restrain them and they are
safe but you have committed, or leave them free and keep watching.

When somebody breaks away MCF publishes an event — `MCF_AI_SubjectEscaped` by
default, and you can rename it. Hang a Recipe or an alarm on it.

## Known gaps

**The restrained pose is empty.** Restraining works, the state is real, escape is
disabled, but there is no visible hands-behind-back animation. Arma Reforger
ships no surrender or restrained animation at all — seven gestures, six loiter
poses, none of them this. Mounting the 23 KB narrative animation graph as a
loiter attachment crashes the Workbench natively; vanilla's own officer graph
is 475 bytes for comparison. The fix is a purpose-built one-clip graph. The pose
fields are exposed and default to empty so nobody crashes their editor
rediscovering this.

**A shout is a query, not a sound.** No script API can raise a noise the AI's
`EarsSensor` picks up; danger events are engine-raised only. So MCF asks each
nearby AI directly instead of making a noise and letting them notice it. An AI
facing away still hears you, and a wall between you muffles nothing.

**Characters cannot be physically coupled.** There is no hand-on-shoulder —
`Character_Base` lists itself under "Forbidden linking". Carry mods work only
because their subject is unconscious, which is a different case. The escort
steers by movement requests, not by holding on.
