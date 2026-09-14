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

This release is two addons:

| Addon | What it is |
|---|---|
| **Milsim Creator Framework - Core** | The shared layer. Intelligence needs it. No gameplay of its own. |
| **Milsim Creator Framework - Intelligence** | Intel objects, the operations board, the map board. |

Subscribe to both, then enable them for your scenario the same way as any other
mod. On a dedicated server, list them in your server config.

Three further modules — Objectives, AI and Dialogue — are built but held back
until they have had the same testing. See [Home](Home).

## Nothing to place

Once the mod is loaded, MCF starts by itself — on the vanilla Game Master game
mode, on Conflict, on Combat Ops, or on somebody else's modded game mode. There
is no MCF game mode to pick and nothing to drag into your world to switch it on.

That leaves you free to add only the things your mission actually uses: an
operations board where players will walk past it, and intel objects where you
want them found.

## Your first look

Load any world, press Play, and you are in Game Master with MCF running. From
there, [Your First Mission](Your-First-Mission) builds something playable in
about half an hour.

## Read the log while you work

Every part of MCF writes a line when it starts and another when it does
something:

```
[MCF] Core starting on game mode 'SCR_GameModeEditor'
[MCF] TaskStore loaded 5 task(s) from previous sessions
[MCF] sent 4 task(s) to player 1 (US): t1, t2, t9, t10
```

Reading those top to bottom is how you find where something stops.

Anything that decides who may see what runs on the server only. If you are
reading a client's log and seeing nothing, that is correct rather than broken.

Those lines are also the most useful thing you can attach to a bug report.

## Next

[Your First Mission](Your-First-Mission), or straight to a module:
[Core](Module-Core), [Intelligence](Module-Intelligence).
