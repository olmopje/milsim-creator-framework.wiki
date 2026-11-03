# Troubleshooting

Ordered roughly by how often each one actually happens.

## The server will not start after an update

Read the server log from the top for the first `SCRIPT (E)` line. Two causes
this release:

- **Core and AI were not updated together.** Since Core 0.0.41 and AI 0.0.17
  the conversation actions live in Core. The new Core with the old AI 0.0.16
  defines the same classes twice and does not compile. Update both, then
  restart.
- **A mix of old and new MCF modules.** A module can need something only the
  newest Core has. Keep every MCF addon on its newest version.

**A server only fetches a pinned version when it starts.** A running server
keeps the builds it loaded. If your server config pins versions, change every
MCF pin in one go and restart once, rather than one module at a time.

## Items do not wear, weapons never jam

Item wear is **off by default**. Switch it on in Game Master, in the mission's
attributes under **Milsim Framework**: **[Items] Item wear**, and **Wear look**
if items should also look worn. Or set `enabled` to `true` in
`$profile:MCF/core/items/wear.json` and `wear_look.json`. Jams only happen
while wear is on. The log says at start: `[MCF] weapon jams: on (...)`.

## A website setting does nothing in game

Only the [Stealth](Module-Stealth) settings page is read by the game so far;
the other settings pages say *Not read by the game yet*. Stealth's arrive at
the next sync round — up to two minutes, or at once with **SYNC NOW** in MCF
Setup — and the server log says `[MCF-ST] settings: changed by website`.

## Stealth: the AI still sees me at once

Check the log for `[MCF-ST]` lines at start, and that **[Stealth] On** is
ticked in the mission's attributes. AI from mods that bring their own
behaviour, such as zombie mods, is only slowed down, not held back; the log
says `fallback: ... own brain` for those. Being shot at, or shooting near a
group, raises awareness at once — that is meant.

## My modded class's fields are ignored

For modders. A `modded class` of a vanilla class that carries attributes
(`[BaseContainerProps(...)]`, `[EntityEditorProps(...)]`, title attributes)
must repeat every one of them, character for character, above its own
`class` line. Without them the class is no longer a config class, and every
field of that type is silently dropped when the game loads — the log says
`Unknown keyword/data` and nothing else happens. Read the vanilla declaration
first and copy the attribute lines.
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

## I cannot get out of the laptop or the map board

Both have a way out that does not depend on a key binding.

- **The laptop**: open the launcher and take **Shut down**, beside Lock screen.
- **The map board**: **CLOSE BOARD** on the strip of paper over the map.

Escape works as well on both, wherever your bindings reach the screen. The map
board is the one place it often does not: that screen runs in MapContext, which
is what makes the map pan and zoom at all, and MapContext defines no escape
action. That is why the button is there.

## Freehand drawing on the map is not saved

The drawing is held by the server, on an entity MCF spawns for it. If it is not
there, strokes are collected, sent, and dropped. Look for this near the start of
the log:

```
[MCF] Operations systems spawned, map drawing is held by the server
```

No line means the Operations half of Intelligence did not start on that game
mode, and nothing about the map will save. A warning naming the prefab appears
in its place.

## The map board shows no roads or buildings

The map picks its detail layer from the zoom, and the default map props hide
buildings and minor roads on the coarse layers — that is vanilla's behaviour,
not the board's. Zoom in. If detail never appears at any zoom, the board is
stuck on one layer; the `map board grid` line in the log reports which one.

## A board looks different on two machines

Compare the `map board grid` line from both logs. The same `widthM` with a
different `ppu` is correct — the boards show the same ground and their windows
have different numbers of pixels. A different `widthM` means the view has not
replicated yet; `set=false` on both means nobody has ever moved that board, and
each machine is showing the middle of the world on its own.

## Identity: no Game Master button on the character screen

The button only shows on a scenario that has a Game Master editor. On a first
join it can take a moment to appear, because the editor arrives just after the
screen opens.

## Identity: the Game Master button asks for a password

You are not logged in as an admin on this server yet. Type the server's admin
password — the same one you would type after `#login` in chat. The server
checks it, not MCF, and opens the editor once it accepts. If nothing opens,
the password was not accepted; try `#login <password>` in chat to see the
server's own answer.

## Identity: MCF Setup is not in the right-click menu

It is only shown to someone with Game Master rights. If you have them and it
is still missing, check that Core and Identity are both on their newest
version — the menu entry is listed in Core, so an old Core does not have it.

## Identity: an item is missing in the kit editor

The kit editor only offers items the item rules allow. Look at the rules in
**MCF Setup > Item rules**: a role's rules come first, then its squad's, then
the server's.

## Identity: I cannot type with a controller

Typing needs a keyboard. Point at the box with the right stick, press A, and
type on the keyboard.

## Identity: a change in settings.json does nothing

Restart the server — the file is read when it starts. Then look for
`[MCF-ID] settings:` lines in the log: a value that is not allowed is replaced
and named there. A file that cannot be read at all, for example after a typo
in the JSON, is replaced by the defaults, so keep a copy before you edit it.

## The website does not get anything

1. **Both lines filled in?** `backendUrl` and `backendKey` in
   `$profile:MCF/core/website.json` must both be set, and the address must
   start with `http://` or `https://`. Restart the game server after changing
   them.
2. **Read the log.** At start the server writes
   `[MCF] website: on (...) -- settings from ...`. `off` means one of the two
   lines is empty; "settings from" says which file they came from. Warnings with `website:` in them name the problem: an
   address that is not http(s), a refused key, a site that cannot be reached.
3. **The key.** The site shows a server's key only once. If it is lost, an
   admin can make a **New key** for that server on the Admin page — the old one
   stops working at once — and you put the new one in `backendKey`.
4. **The game server must reach the site.** The site never calls the game
   server; the game server calls the site. A firewall on the game server's side
   that blocks outgoing connections stops everything.

## The website shows changes late, or not at all

The game server asks the site for changes when it starts and every two minutes.
**SYNC NOW** on the **Sync** tab of MCF Setup asks at once.

Squads changed on the site go into the **draft**. Players only get them after
**MAKE LIVE** in game, or when *make live now* was ticked on the site.

If the same thing was changed on both sides, the site keeps the game's version
aside as a **conflict**. Decide on the site's Sync page: take the game's, or
keep the site's.

## The website shows odd item names

A dedicated server cannot always translate item names. Open **MCF Setup** in
game once as Game Master: your game sends the proper names to the site.

## Turning the trace off

It is on by default because the framework is young enough that you want it. For a
production server that would rather not have the chatter:

```
MCF_Core_Log.SetEnabled(false);
```

Warnings and errors ignore that switch, so validation problems still surface.
