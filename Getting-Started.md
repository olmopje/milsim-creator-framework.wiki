# Getting Started

> **MCF is not on the Workshop yet.** Version 0.0.1 is being tested on a
> private server first. This page describes how it will work once it is
> published; until then there is nothing to subscribe to.

## What you need

- **Arma Reforger.**
- **Arma Reforger Tools**, free on Steam, if you want to build missions in the
  Workbench rather than only in Game Master. Most of MCF can be set up live in
  Game Master without it.

## Loading the mod

MCF publishes as separate addons, so you take only what your mission needs.

| Addon | Load it when |
|---|---|
| **Milsim Creator Framework - Core** | Always. Everything else depends on it. |
| **Milsim Creator Framework - Intelligence** | You want intel objects, the operations board or the map board. |
| **Milsim Creator Framework - Objectives** | You want trigger and logic nodes. |
| **Milsim Creator Framework - AI** | You want shouting, surrender, restraint and escorting. |
| **Milsim Creator Framework - Dialogue** | You want conversations. |

Subscribe to Core and whichever modules you want, then enable them for your
scenario the same way as any other mod. On a dedicated server, list them in
your server config.

## Nothing to place

Once the mod is loaded, MCF starts by itself — on the vanilla Game Master game
mode, on Conflict, on Combat Ops, or on somebody else's modded game mode. There
is no MCF game mode to pick and nothing to drag into your world to switch it on.

That leaves you free to add only the things your mission actually uses: an
operations board where players will walk past it, intel objects where you want
them found, trigger nodes where something should happen.

## Your first look

Load any world, press Play, and you are in Game Master with MCF running. From
there, [Your First Mission](Your-First-Mission) builds something playable in
about half an hour.

## Read the log while you work

Every part of MCF writes a line when it starts and another when it fires:

```
[MCF] Core starting on game mode 'SCR_GameModeEditor'
[MCF] ProximityTrigger init, radius=15 event=PointA
[MCF] ProximityTrigger FIRED, publishing PointA
```

Reading those top to bottom is how you find where a chain stops. In practice
the answer is nearly always a misspelled event name.

Detection and logic run on the server only. If you are reading a client's log
and seeing nothing, that is correct rather than broken.

Those lines are also the most useful thing you can attach to a bug report.

## Next

[Your First Mission](Your-First-Mission), or straight to a module:
[Core](Module-Core), [Intelligence](Module-Intelligence),
[Objectives](Module-Objectives), [AI](Module-AI), [Dialogue](Module-Dialogue).
