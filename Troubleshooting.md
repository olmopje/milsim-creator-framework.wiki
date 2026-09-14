# Troubleshooting

Ordered roughly by how often each one actually happens.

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
