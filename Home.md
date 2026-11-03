# Milsim Creator Framework

A mission framework for Arma Reforger, for co-op groups who want to author a
story live in Game Master instead of scripting one beforehand. It does not
depend on Scenario Framework, Ci5 or GME.

> **It is on the Workshop, and it is early.** Search for *Milsim Creator
> Framework*; you want Core plus whichever of the modules below you are using.
> Expect rough edges and expect things to change between versions.
> [Getting Started](Getting-Started) has the loading instructions.

## What it does

Intel is a thing you carry, not a notification. Letters, notepads, phones and
laptops lie in the world; a player picks one up, reads it, walks it back to the
operations board and logs it. From there a commander writes an order in
five-paragraph format, gives it a place on the map, and hands it to the force.
Someone accepts it, writes back what they intend to do, and the commander
closes it when it is done.

That is what MCF is for: making what a unit knows, and what it has been told to
do, into things that exist in the world and can be lost.

## The modules

| Module | What it gives you |
|---|---|
| [Core](Module-Core) | Storage that survives a restart, screens on world objects, the event layer. One options panel for every module, MCF tasks in the game's own task list, and item wear and weapon jams (off by default). Every other module needs it. |
| [Intelligence](Module-Intelligence) | Intel you can pick up and carry, the operations board, a map board, and the Game Master tools to author and manage it all. |
| [AI](Module-AI) | Shout at people and watch them decide. Restrain, escort and drive prisoners somewhere. Conversations with any character, gated on trust and fear, from ready presets. |
| [Identity](Module-Identity) | A character that stays yours: name, face, voice, papers and a service record. Squads, roles and role kits set up by the Game Master, a kit editor that only offers allowed items, and setups you can save and reuse. |
| [Stealth](Module-Stealth) | Being seen takes time: the AI looks, investigates and gets alert before it fights. Stance, movement, light, noise and night count. New. |

Each module needs Core and nothing else. Core is a dependency; load it with any
of the others. Nothing has to be placed in the world to switch them on — each
attaches itself to whatever game mode your mission uses.

An optional [website](Website) for your unit works with all of them: players
see their characters and stats, Game Masters edit squads, item rules,
conversations and settings.

> **A few extra MCF modules exist** to test the MCF modules together on one
> server. They are not meant for milsim use and are not documented here. Use
> them at your own risk.

## Coming later

One more module is built and running and is not part of this release:

- **Objectives** — placeable trigger and logic nodes: proximity, cone, line of
  sight, AND/OR/counter, recipes, objectives.

It is held back until it has had the same testing as the others. This wiki will
grow a page for it when it ships.

## Where to start

Building a mission for the first time: [Getting Started](Getting-Started), then
[Your First Mission](Your-First-Mission). That second page walks you from an
empty world to something playable — a letter hidden in the world, carried back,
logged, turned into an order, accepted and completed.

Looking for one specific thing: go to the module page. Each has the same two
halves — what you place and configure in the Workbench, and what you do with it
in Game Master once the mission is running.

## About the state of things

Everything this wiki describes as working has been watched running in a live
session with connected players, not just compiled. That is a real distinction
in Enfusion: a replication fault compiles perfectly and only fails when a
second player is there.

There is an automated test suite that runs inside a live session. The half that
needs nobody connected runs as the world comes up; on 2026-11-03, with every
module loaded, 246 of its 256 checks passed, 9 were skipped because something
they need was not there, and one failed -- an AI movement check of the
unreleased Objectives module. The other half waits for two players on two factions and is run
by hand; the last time it went round, one check failed — a device profile not
reaching the second client within 16 seconds, which is a streaming problem
rather than a logic one.

What is still open, said plainly:

- **A commander cannot push an order at somebody.** Accepting a job is still
  the only route from published to assigned. A group leader accepting for his
  whole group is as close as it gets, and that much works.
- **Late join has not been tested.** A client arriving into a mission that
  already has authored intel should work and has never been watched.
- **Role restrictions resolve correctly but have never refused anything.**
- **The AI module's village layer is alpha and ships switched off.** See the
  [AI](Module-AI) page.
- **Identity and the website are new.** They work and are being played, but
  have had less testing than the rest. See [Identity](Module-Identity).
- **Stealth is newer still.** It has been tested without players; its numbers
  are first guesses. See [Stealth](Module-Stealth).
- **Item wear, the new conversation window and the Edit person panel** were
  tried by the author and have not yet been used by players on a public
  server.
- **Dropped intel objects do not respawn after a restart.** The board record
  survives; the physical document does not.

## Reporting something

Bug reports and requests go in the
[issue tracker](https://github.com/olmopje/milsim-creator-framework/issues).
Tell us what you did, what happened, and what you expected — and if you can,
the `[MCF]` lines from your log. Every part of the framework writes one when it
starts and another when it fires, and those lines are usually the whole answer.

License: Arma Public License (APL).
