# Getting Started

> **Early release.** MCF is on the Workshop and under active development.
> Things change between versions, and a mission built on one version is worth
> re-checking after an update.

## What you need

- **Arma Reforger.**
- **Arma Reforger Tools**, free on Steam, if you want to build missions in the
  Workbench rather than only in Game Master. Most of MCF can be set up live in
  Game Master without it.

## Loading the mod

This release is five addons:

| Addon | What it is |
|---|---|
| **Milsim Creator Framework - Core** | The shared layer. Every other module needs it. Item wear and the options panel live here. |
| **Milsim Creator Framework - AI** | Shouting, surrender, prisoners and conversations. |
| **Milsim Creator Framework - Identity** | Characters that stay, squads and roles, the kit editor. |
| **Milsim Creator Framework - Intelligence** | Intel objects, the operations board, the map board. |
| **Milsim Creator Framework - Stealth** | AI awareness instead of instant contact. New. |

Subscribe to Core and the modules you want, then enable them for your scenario
the same way as any other mod. On a dedicated server, list them in your server
config. Core always comes first; the modules after it. Each module needs Core
and nothing else.

**Keep all MCF addons on their newest version together.** They are released as
a set, and a module can need something that only the newest Core has. Since
Core 0.0.41 and AI 0.0.17 this is a hard rule for those two: the new Core and
an older AI do not load side by side. A dedicated server only fetches a pinned
version when it starts, so change every MCF version in your config at once and
restart once.

A few extra MCF modules are on the Workshop too. They exist to test the MCF
modules together on one server, are not meant for milsim use and are not
documented here. Use them at your own risk.

One further module, Objectives, is built but held back until it has had the
same testing. See [Home](Home).

## Nothing to place

Once the mod is loaded, MCF starts by itself — on the vanilla Game Master game
mode, on Conflict, on Combat Ops, or on somebody else's modded game mode. There
is no MCF game mode to pick and nothing to drag into your world to switch it on.

That leaves you free to add only the things your mission actually uses: an
operations board where players will walk past it, and intel objects where you
want them found.

With Identity loaded, players meet its character screen when they join, before
they spawn. A Game Master sets up squads, roles and item rules live, from
**MCF Setup** in the right-click menu. See [Identity](Module-Identity).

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

Identity writes its own lines, starting with `[MCF-ID]`, and Stealth its own,
starting with `[MCF-ST]`.

Anything that decides who may see what runs on the server only. If you are
reading a client's log and seeing nothing, that is correct rather than broken.

Those lines are also the most useful thing you can attach to a bug report.

## Next

[Your First Mission](Your-First-Mission), or straight to a module:
[Core](Module-Core), [Intelligence](Module-Intelligence), [AI](Module-AI),
[Identity](Module-Identity), [Stealth](Module-Stealth).
