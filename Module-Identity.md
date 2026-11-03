# Identity

`MCF_Identity`. Requires Core. Nothing to place to switch it on — it attaches
itself to whatever game mode the mission uses, the same way the other modules
do.

Identity gives every player a character that stays theirs: a name, a face, a
voice and papers, kept by the server from one session to the next. It also lets
the Game Master set up squads and roles, decide which items people may carry,
and save that whole setup to use again in another scenario.

> **Identity is new.** It works and it is being played, but it has had less
> testing than the other modules. Expect rough edges, and tell us what you find.

## Identity and the website

Identity works on its own. Add the optional **MCF website** and you also get:

- **Player profiles.** Every player can look up their characters and their
  service record (time played, deployments, kills, deaths, shots and more) in a
  browser.
- **Squads, roles and item rules from a browser.** A Game Master can set up the
  squads, roles, item rules and setup of a server on the site, per scenario,
  and save them as presets. The game server picks the changes up by itself
  (about every two minutes, or at once with **SYNC NOW** in MCF Setup).
- **Both ways.** What a Game Master changes in game goes back to the site too.

The game server talks to the website on its own, so it also works on a rented
game server. How to install the site and connect a server:
**[Website](Website)**.

---

# For players

## Joining a server

When you join, the **character screen** opens first. After that comes **squad
and kit**, and then the game's own deploy map, where you pick your spawn point.

1. **Your character** (step 1 of 2). Choose or make your character and press
   **CONTINUE TO DEPLOY**.
2. **Squad and kit** (step 2 of 2). Pick your side if there is a choice, your
   squad and your role, check your kit, and press **CHOOSE SPAWN POINT**.
3. **The deploy map.** Pick where you spawn, as in the base game.

You go through squad and kit once per scenario. The next time you spawn in that
scenario you go straight to the map, with your last kit.

Want to leave instead? The first button in the footer of the character screen
is **Exit to menu**. It asks first, then takes you back to the main menu.

## Your character

The server recognises you by your Reforger account, so your character is there
again next time — on this server, in every scenario it runs.

| What | What you can do |
|---|---|
| **Name** | First name, surname and a callsign. |
| **Face** | Pick one from a strip of pictures; the arrows or the mouse wheel move it. |
| **Voice** | Six voices and a pitch. **PLAY VOICE SAMPLE** lets you hear it first. |
| **Papers** | Age, blood type, birthplace and a short information line. They show on your character's identity papers in the game. |

The preview of your character turns when you drag it and zooms with the mouse
wheel.

The server decides how much you may change. On a milsim server you get **one**
character and some things — by default the name — are set once and then fixed.
On a roleplay server you can have more than one character. A server can also
set a waiting time between changes.

**DELETE CHARACTER** (click twice) empties the slot so you can make a new
character. The new one starts fresh: its own kits, its own squad and kit step.

Every character also has a **service number** and a **service record**: time
played, time deployed, kills, deaths, distance travelled, wounded treated, time
in each squad and as a leader. Kills and deaths are also broken down by kind,
faction and side. The record is kept by the server. If your unit runs the
[website](Website), you can read it there.

## Squad and kit

The left side is your **squad**: your side, the squads the Game Master made, and
the roles inside the squad you are in. Pick a free role. A role the Game Master
locked, or one that is full, cannot be taken. If the server allows it, **NEW
SQUAD** makes one of your own.

The middle is your **kit**, slot by slot: weapons, helmet, jacket, trousers,
boots, gloves, vest, armour, backpack, binoculars, watch.

- Pick a slot to see what may go in it. **The list only shows items you are
  allowed to carry**, so if something is missing, the item rules leave it out.
- **SEARCH** finds an item by name. For loose items, the buttons under it filter
  by kind (medical, ammo, grenades...). When the item rules let in other sides'
  gear, **FROM** buttons appear next to the search: **All**, your own side, or
  another side such as **CIV**. Items of another side show its name after the
  weight.
- **EDIT** on a weapon opens the weapon on its own. Its attachment points are
  marked on the weapon — sight, muzzle, underbarrel, bayonet, magazine — and
  the list only shows parts that actually fit.
- **EDIT** on a jacket, trousers, vest or backpack shows what is inside, as a
  grid like the inventory. Add or remove items there.
- The **hotbar** row (keys 5 to 0) decides what sits on your quick keys when you
  spawn — a shovel, a bandage, binoculars.
- **Save kit** keeps the kit. **Previous kit** and **Next kit** switch between
  your saved kits.

The **VALID** stamp and the load bar tell you if the kit is allowed and how heavy
it is. **CHOOSE SPAWN POINT** says what is still missing — a side, a squad or a
valid kit.

The server checks the kit again when you spawn. Anything you are not allowed
to carry is taken out, and a message tells you what was removed.

**A weapon's fixed magazine stays with the weapon** — a shotgun's tube, for
example. It is never counted against a kit and never taken out.

**Your radio is tuned to your squad's channel** when you spawn, also when the
radio came with your kit.

## Coming back

What happens when you rejoin depends on the server (see `rejoin` under
[Settings](#settings-for-server-owners)): you may get your body back where you
left it with its gear, only while the server keeps running, or you start from
the spawn map each time.

**The squad and kit screen is for a character's first spawn in a scenario.**
After that, while he still has his side and squad, he goes straight to the
spawn map with his last kit; **SQUAD & KIT** on the map opens it again. If
another module brings a character back after his death with the gear he died
in, he skips the screen, and no kit is handed out over that gear. Without such a
module, death and respawn are the game's own.

## With a controller

The Identity screens work with a gamepad:

- The **right stick** moves a pointer, like a mouse.
- **A** clicks, **B** goes back.
- **Y held** opens Game Master, as in the base game.

**Typing needs a keyboard.** Point at a name box with the stick, press A, then
type on a keyboard.

---

# For Game Masters

## The Game Master button

The character screen and the squad and kit screen both have a **Game Master**
button (or hold **Y**).

- If you already have Game Master, the editor opens.
- If not, a small window asks for the **server's admin password**. It is the
  same as typing `#login` and the password in chat. Once the server accepts
  it, the editor opens.

The button only shows on scenarios that have a Game Master editor at all.

## MCF Setup

In Game Master, **right-click anywhere** — on empty ground is fine — and choose
**MCF Setup**. Only someone with Game Master rights sees it.

This is the one screen where you decide how the scenario runs. What you set is
kept for **this scenario on this server**.

| Tab | What you do there |
|---|---|
| **Parts** | Turn the four parts on or off: character screen, squad choice, role choice, kit editor. |
| **Item rules** | Decide which items people may use. |
| **Squads & roles** | Make squads per side, and the roles in them. |
| **Presets** | Save this whole setup under a name, or load one. |
| **Sync** | Only matters with the [website](Website): when it last talked to the site, and **SYNC NOW**. |

### Parts

| Part | When it is off |
|---|---|
| Character screen | A character is made for each player. |
| Squad choice | Players do not pick a squad. The roster and you place them; the others wait in their side's Reserves. |
| Role choice | Players get the first free role in their squad. |
| Kit editor | Players spawn with their role kit or the side's loadout and cannot change it. |

With squad choice, role choice and kit editor all off, the squad and kit step is
skipped.

### Item rules

Item rules are lists of what may be carried. You can make several, give each a
name, and hand them to squads and roles.

- A rule list starts as **allow all** or not.
- Search for an item, then **allow** it, **deny** it, or clear it.
- You can set a **limit**: how many of one item a player may carry.
- **Where items come from.** Normally a player only gets his own side's gear.
  On the website you can add other sides: for example **CIV, only jacket and
  trousers**, so US players can dress as civilians in a survivor mode, or
  **all sides** for a sandbox. The other rules still count: a denied item stays
  denied, whichever side it comes from.

A role's rules win over its squad's, and a squad's rules win over the server's.
Players only see allowed items in the kit editor, and the server checks again
at spawn.

### Squads and roles

Per side, make squads: a name, a size, and which item rules they use. Then give
the picked squad its roles.

- **ADD A ROLE** offers ten common ones: Squad Leader, Team Leader, Rifleman,
  Automatic Rifleman, Grenadier, Medic, Machine Gunner, Anti-Tank, Marksman,
  Radio Operator. You can rename them.
- **+ STANDARD SQUAD** fills in a whole squad at once: a squad leader, two team
  leaders, two automatic riflemen, two grenadiers, a medic and a rifleman.
- Each role has a number of **places**, its own **item rules** if you want, and
  can be set so **only the Game Master gives this role**.

Each role also has a **kit**:

| Kit | What the player gets |
|---|---|
| **Fixed kit** | Exactly the role kit. Nothing to change. |
| **Starts from the role kit** | The role kit as a start; he may change it within the item rules. |
| **Own kit** | No role kit; he builds his own within the item rules. |

**BUILD ROLE KIT** opens the kit editor so you can put the role kit together
yourself, with the same checks a player gets.

Changes to squads go into a **draft** that only you can see. **MAKE LIVE**
gives them to the players — every side at once.

### The squad board

From Squads & roles, the **squad board** is one click away. It has the rest:
the callsign shown under the squad's name, **Command rights for the leader**,
**Closed (invite only)**, who is in the squad right now, taking over a group
that already exists (**Adopt into the roster**), and **templates** — a set of
squads you can save and load into the draft. Its **ROLES** button opens the
roles of one squad, where you can also give a player in that squad a role.

### Presets

A preset is the whole setup — parts, item rules, squads with their roles, role
kits — saved under a name. Load it in another scenario and everything is there
at once. Loaded squads land in the draft, so nothing changes for players until
you press **MAKE LIVE**.

Load and delete ask for a second click before they do anything.

---

# In the Workbench

## Nothing to place

Load Identity and it starts by itself. Every part is on by default, and the
Game Master can set the rest up in play.

## Setting it up for one scenario

If you want a scenario to start with a fixed setup, add
**`MCF_Identity_SetupComponent`** to the game mode entity (category
*MCF/Identity*). It is optional.

| Setting | What it does |
|---|---|
| Character Screen, Squad Select, Role Select, Kit Editor | The four parts, on or off. |
| Preset File | A preset carried inside an addon. Copy a saved preset folder into your addon and pick its `identity.json` here. Then the scenario brings its setup to every server. |
| Preset Name | Or the name of a preset saved on this server. Used when no preset file is picked. |
| Preset Every Start | Apply the preset on every start, throwing away what the Game Master changed. Off: only when the scenario has no setup of its own yet. |

The order is: Identity's own defaults, then this component, then whatever the
Game Master changed in play. Once a Game Master has changed something, that
wins — unless **Preset Every Start** is ticked.

---

# For server owners

## Settings for server owners

The server's own settings are in one file:
`$profile:MCF/identity/settings.json`. It is written with the defaults the
first time the server starts with Identity, so there is always a file to edit.
Restart the server after changing it.

All of them, with their defaults, are on the
[Settings Reference](Settings-Reference#identity) page.

A value that makes no sense is not a crash: the server uses the nearest sensible
value and says so in its log, on a line starting with `[MCF-ID] settings:`.

## Connecting the website

Two lines in Core's `$profile:MCF/core/website.json` connect the server to an
[MCF website](Website) (servers that put them in Identity's `settings.json`
before keep working: the first start copies them over):

- `backendUrl` — the address of your site, for example `https://mcf.example.org`
- `backendKey` — the key the site shows when you add the server on its
  **Admin** page

Restart the server. In its log you should see a line starting with
`[MCF] website: on`. The full steps are on the [Website](Website#connecting-the-game-server) page.

## Where it is saved

Everything is plain JSON in the server's profile folder, outside the game's own
saves, so a mod update or a world reload does not wipe it.

| Where | What |
|---|---|
| `$profile:MCF/identity/settings.json` | The server's settings. |
| `$profile:MCF/identity/players/` | One file per player: characters and service record. |
| `$profile:MCF/identity/<scenario>/` | Per scenario: `setup.json` (parts), `kits.json` (item rules), `roster.json` (squads and roles), `rolekits/` (role kits), `kits/` (players' saved kits, per character). |
| `$profile:MCF/setup/presets/<name>/` | Saved presets, one folder each. |

`<scenario>` is a folder name made from the scenario file, so two scenarios on
the same map keep their own setup.

## The log

Identity's lines start with `[MCF-ID]`, so one filter finds them. When the
server starts it writes one line with its settings:

```
[MCF-ID] settings: profile milsim, 1 character slot(s), change at deploy, deploy flow identity, rejoin persistent, website off
```

---

## Known gaps

- **Changing your character at a personnel office** is a setting
  (`changeWhere`), but there is no office to place yet. Use `deploy` or `gm`.
- **The service number is not on the dogtag.** The game's dogtag has no line
  for it.
- **Rank** has no source yet, so nothing is limited by rank.

## Requirements

[Core](Module-Core). Load both, on the same release.
