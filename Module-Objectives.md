# Objectives

`MCF_Objectives`. Requires Core.

The placeable logic: things that notice something happened, things that combine
several of those, and things that tell the player about it. This is the layer
that turns a world into a mission.

Every field of every node is in the [Node Reference](Node-Reference). This page
is how they fit together and what to reach for.

---

# In the Workbench

## Nodes have no mesh

Every node here is an invisible logic marker. You place it, you name the events
it listens for and publishes, and that is the whole setup. They never point at
each other — two nodes are connected because you typed the same event name into
both. [Wiring Events](Wiring-Events) is the page on why.

## What is there

### Noticing something

| Node | Fires when |
|---|---|
| **Proximity Trigger** | Anything registered comes within its radius |
| **Cone Detection Trigger** | Something enters a cone in front of it |
| **Spotted By Player** | A player actually looks at the thing it is on |
| **Trigger Zone** | Something activates it |

Cone detection is not true line of sight. There is no confirmed occlusion API,
so it approximates it with a cone and a range. Put it where a wall is not going
to embarrass you.

Spotted By Player is the one to use before a reveal matters. Do not spring an
ambush on somebody who never looked at the thing that is supposed to have given
it away.

### Combining

| Node | What it does |
|---|---|
| **Logic Node** | AND, OR or a counter over a set of input events |
| **Alarm Trigger** | A relay: hears one event, republishes another |

The Logic Node is how you say "both the desk and the radio" or "any three of
these five". The Alarm Trigger is how you rename an event mid-chain, which
sounds pointless until you have two detection nodes that should feed the same
thing under a name that describes the situation rather than the sensor.

### Sequences

| Node | What it does |
|---|---|
| **Recipe** | One event, then a fixed list of steps |
| **Sequence Recorder** | Records where an entity went, and timestamped cues |
| **Sequence Playback** | Replays that |

A recipe step reuses the building blocks you already have — a waypoint request,
a text line, an animation. It is a small scripted moment without scripting.

The recorder is not motion capture. It records where something went and what
happened along the way, well enough to replay a patrol or a vehicle move.

### Telling the player

| Node | What it does |
|---|---|
| **Objective** | Publishes complete or fail, and shows as a task |
| **Observation Node** | Reports activity at a point of interest |

The Objective node publishes `Objective_Complete` or `Objective_Fail` rather
than holding a reference to whatever comes next, so several things can listen.

Text lines live in Core, not here, but they are what most chains end in. See
[Node Reference](Node-Reference).

### Infrastructure

The **Infra Node** models dependency between things in the world. A node is
active only if it is not sabotaged and everything it depends on is active — cut
the power and the comms tower that depends on it goes down with it. Dependencies
are by tag, so you do not have to wire them one at a time.

---

# In Game Master

## The properties panel

Nodes are configured live. Select one and open **Edit properties**.

Only a few settings are exposed as attribute rows, because the vanilla attribute
system packs every value into a single vector and can carry numbers and toggles
but not text. What you get in the panel:

| Setting | On what |
|---|---|
| Radius | Proximity Trigger |
| Fire once | Proximity Trigger |

Event names and everything textual are set in the prefab or in the world editor,
not in the Game Master panel. That is an engine limit rather than a choice — see
an engine limit rather than a choice.

## Watching a chain

Every node writes a line when it starts and another when it fires:

```
[MCF] ProximityTrigger init, radius=15 event=PointA
[MCF] Logic init, mode=AND inputs=PointA,PointB output=PhaseTwo
[MCF] ProximityTrigger FIRED, publishing PointA
```

Reading those top to bottom finds the break. The registry also reports, at
startup, any event that has a listener and no publisher — a chain that could
never have fired.

Detection and logic run server-side only. A client's log showing nothing is
correct.

## Known gaps

- Cone detection approximates line of sight rather than testing it.
- Nothing here is persisted across a restart. A node that already fired fires
  again on the next run unless you author around it.
