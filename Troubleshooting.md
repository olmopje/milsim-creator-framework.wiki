# Troubleshooting

Ordered roughly by how often each one actually happens.

## A node never fires

**Check the event name first.** `VillageAlerted` and `villageAlerted` are
different events and nothing warns you loudly. MCF does check half of this at
mission start:

```
(W): [MCF] event "VilageAlerted" is never published, but is expected by
     MCF_Obj_LogicComponent (output 'Alarm', AND input 1)
```

It only catches listeners with no publisher. A publisher nothing listens for is
not reported, because that is often deliberate.

**Then read the trace.** Every node logs on init and on fire:

```
[MCF] ProximityTrigger init, radius=15 event=PointA
[MCF] ProximityTrigger FIRED, publishing PointA
[MCF] Logic AND state: 1=true 2=false 3=false 4=false
```

Reading top to bottom shows where the chain stops. That `Logic AND state` line is
the most useful one in the framework — it names which inputs have arrived and
which you are still waiting on.

**If the node does not appear in the log at all**, it is not in the world, or you
are reading a client's log. Detection and logic run on the server only.

## A node is missing from the Game Master browser

MCF nodes are **System**-type entities, listed alongside Restriction Zone and
Spawn Point rather than with props or characters. They have no mesh.

If one genuinely will not appear, the cause has historically been prefab
metadata rather than script: a `.et.meta` whose GUID has drifted out of sync with
the `.et` file's own internal ID. Workbench resolves resource GUIDs from the
`.meta`, not from the prefab content.

## "No properties" when I edit an MCF node in Game Master

Script `[Attribute(...)]` fields are **prefab data**. Game Master's properties
panel reads **editor attributes**, which are a separate system. A node with rich
script attributes shows an empty panel until editor attributes are written for
it.

## A Game Master value snaps back to 0 when I reopen the panel

A slider-backed editor attribute writes a **float**. Reading it back with
`GetInt()` gives you 0 every time. This is a code fix — `CreateFloat` plus
`Math.Round(var.GetFloat())` — not something you can configure around.

## Something works in Workbench and breaks with real players

A Workbench play session is server and client at once, and hides every
replication bug. Run it in the **Peer Tool** (the dropdown beside the Play
button) with a real second client before believing it.

The usual specific cause: a Game Master edit sent as a **broadcast** rather than
an `RplProp`. A broadcast reaches whoever is connected at that moment; a player
who joins later, or who streams the object in later, permanently sees the old
value.

## Text appears for everyone when I set an Audience

**FACTION and PLAYER are plumbed but unproven.** GROUP is not implemented at all
and deliberately falls back to everyone with a warning, rather than silently
hiding messages. Recipe steps (`PLAY_TEXT_LINE:`) always go to everyone — the
step syntax has no room for an audience, so use a Text Line node when a line
needs one.

## The game crashes when a player opens the map

The Game Mode Setup wizard generates a MapEntity with empty map texture fields.
Fill both in. This is a vanilla issue, not an MCF one.

## Workbench refuses a second GameMode

A world has exactly one. Do not drag a GameMode prefab in — use **Plugins → Game
Mode Setup**, then add the MCF components to the GameMode entity it created.

## The dedicated server dies with "Unable to start replication"

Local Host is holding UDP 2001. Stop it before starting the dedicated server.

## The Workbench crashed when I restrained someone

That was mounting a large animation graph as a loiter attachment, and it is
fixed — the pose fields default to empty. If you have filled them in yourself,
that is the cause. Vanilla's own officer loiter graph is 475 bytes; the narrative
graph is 23 KB and crashes natively.

## Escape closes my play session instead of my menu

Escape is not a way out in the Workbench — it stops the session. Every MCF screen
has a visible close button for this reason.

## Turning the trace off

It is on by default because the framework is young enough that you want it. For a
production server that would rather not have the chatter:

```
MCF_Core_Log.SetEnabled(false);
```

Warnings and errors ignore that switch, so validation problems still surface.
