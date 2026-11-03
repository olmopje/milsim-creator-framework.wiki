# Intelligence

`MCF_Intelligence`. Requires Core, and only Core. Nothing to place to switch it on — it attaches itself to whatever game mode the mission uses, the same way Core does.

Two things that turn out to be the same thing: intel as objects players carry
around, and an operations board where a commander turns what they brought back
into orders.

---

# In the Workbench

## Objects you place

### The operations board

The centre of the module. Place one where players will walk past it — a command
tent, a room in a building. Everything below reaches the board eventually.

It is two screens in one object. Walk up and use it to open the full board; the
sheet hanging on it is readable from a few metres away without touching
anything.

### Intel objects

Letters, notepads, phones, laptops and maps. Any prefab carrying an
`MCF_Intel_CarrierComponent` is an intel object: players can pick it up, read
it, and carry it.

The component's **view** decides how it draws:

| View | How it reads |
|---|---|
| DOCUMENT | One body of text, full width. A letter, an order, a page from a logbook. |
| DEVICE | A list of entries with the selected one beside it. A radio log. |
| PAPER | A single sheet held in the hands, one entry per page, turned rather than listed. |
| NOTEPAD | A bound pad, leafed through the same way. |
| PHONE | A home screen of apps, a list inside each, one message at a time. |
| LAPTOP | The same, framed as a laptop. The lid opens. |

MAP is in the list and does nothing yet. It cannot be removed without corrupting
saved documents, so it stays as a reserved slot.

You can write the text in the prefab, but you almost never want to — see
**Edit intel** below, which does it live.

### The map board

A live map on a table or a wall, using the game's own map rendering. Markers, a
grid, and freehand drawing on top of it.

**Everyone sees the same map, one person moves it.** Walk up and take **Control
map**: the map opens full screen with the game's own panning, zooming, markers
and right-click menu, and the board in the room follows you while you work.
Close it with **CLOSE BOARD** on the paper, or with Escape where your bindings
reach it. There is a grid readout under the cross so you can call a square out
loud while you move.

Detail follows the zoom the way it does on your own map: zoomed out you get the
island and the coastline, zoomed in you get roads, buildings and place names.

**What travels between machines is the centre and how much world to show, in
metres** — never a zoom in pixels. Two people looking at one board from windows
of different sizes therefore see the same ground, not the same number of
pixels.

Freehand drawing belongs to the mission rather than to the board: it shows on
every board in every room, on the commander's own map, and on the map of
somebody who joins an hour later. The server holds it.

### Intel Source

A logic node with no mesh. It listens for an event and produces intel.

| Setting | What it does |
|---|---|
| Triggered Event | The event name that sets it off |
| Mode | DROP or SIGNAL |
| Spawn offset | Where the dropped object lands relative to the node |
| Fire once | Whether it can produce intel more than once |

**DROP** spawns a physical object somebody has to find, pick up and carry back.
Nothing reaches the force until they do. Use the spawn offset to put the drop on
a table rather than inside it.

**SIGNAL** files the report on a faction's board directly. It needs a faction
key — intel with no side goes to everyone, which is almost never what somebody
configuring a radio intercept meant.

DROP is the default and it is the one that keeps the design honest. The carrying
is the interesting part.

## Locking a device

An intel object can also carry a lock component, so it has to be broken into
before it can be read. Two settings: whether it starts secured, and how hard it
is.

The lock lives in its own component beside the carrier rather than inside it. If
you do not want any of it, leave the component off and the object reads
normally.

## Making your own

Everything above is components bolted to a mesh, and they will bolt to yours.
If you want to turn a model into a device of your own — a desktop PC, a radio
set, a wall terminal — see [Adding an intel object](Adding-an-Intel-Object).

---

# In Game Master

## Authoring content

### Edit intel

Right-click any intel object, choose **Edit intel**.

This is where the words are written. The vanilla attribute panel cannot carry
text — every attribute value is packed into a single vector and replicated as
twelve bytes — so MCF carries text over its own RPC instead, where that limit
does not exist. Numbers and toggles still go through the normal panel and
should.

The screen is one page at a time. A letter has one page; a notebook has several.
The list on the left is the pages, the fields on the right are the page you
picked. Typing is held locally until you press **APPLY**, so you can rewrite
three pages and commit them as one change, and backing out costs nothing.

The button at the bottom flips the object between document and device shape, and
takes the interaction verb with it — a device is searched, a page is read.

### Edit device

The same idea for phone and laptop profiles: the apps, the messages inside each,
and which are marked new.

A profile is per object. Editing one phone does not change another phone with
the same prefab.

**You write on the screen the player reads.** A conversation is authored as a
conversation, not as a title, a date and one grey box. Open the device in Game
Master and every app is editable where it stands:

| App | What you get |
|---|---|
| Messages | The thread itself, with a compose row along the bottom. A button flips between **THEM** and **ME**, type the line, **SEND**. |
| Mail | The letter, with the from, date, subject and body each in their own box on the card. One **SAVE**. |
| Contacts | The card, with name, number and note in their own boxes. |
| Notes, files, and the rest | The plain fields, as before. |

**Correcting one message.** Hover a message in the thread and it lights up;
click it and that line drops into the compose box with its own side already
chosen, so fixing a typo cannot silently move a message to the other person.
SEND becomes SAVE, and a **DROP** button appears next to it to delete just that
line. Players never see any of this — the controls exist only for a Game Master.

**The laptop works exactly the same way**, in each window rather than on one
screen. Anything learned on one device applies to the other.

**The toolbar** at the bottom is **NEW**, **EXTRAS** and **DELETE**, and it
changes with the screen: on a list, NEW adds an item and the middle button
renames the device; on an open item, EXTRAS reaches the item's other settings
and DELETE removes it.

### Photographs on a device

Any message, mail or note can carry a photograph. It draws in the item itself,
and a player can click it to open it full screen over everything else.

Every picture on a device also turns up in its **Photos** app, whichever app it
actually lives in — a photo attached to a mail is in Photos too. Nothing is
copied; Photos is a view. Deleting the mail takes the photograph with it, which
is the honest behaviour.

Attaching one is a single field. Open the item, press **EXTRAS**, and the row
called **Picture** takes a link that each player fetches when they open the
device. **[Pictures on a device](Device-Pictures)** is the step-by-step — five
minutes with a free converter and a GitHub repository.

A picture shipped inside an addon works too, and a device profile in a config
can set one, but there is no row for it: two fields both called Picture is a
choice nobody can make without already knowing which kind their address is.

### Attribute rows

Intel objects pick up these rows in the properties panel:

| Setting | On what |
|---|---|
| Read range, fade, redraw rate, sharpness | Anything with a screen |
| Object size | Anything with a screen |
| Lid open | Laptops |
| Locked, break-in difficulty | Anything with a lock |
| Markers, only markers placed at a board, marker size, grid | The map board |
| Board use range | The operations board |
| Who may write orders: everyone, or the lowest rank | The operations board |
| Accepted orders reach the task list | The operations board |
| Keep closed orders on the sheet | The operations board |
| A group leader accepts for his group | The operations board |
| Orders carry over to the next mission | The operations board |
| Source mode, fire once | Intel Source nodes |

## The board in play

### Intel reports

A player who found something carries it back and logs it as an INTREP. A record
holds a source, a heading, a timestamp, a body, the faction, and the player who
filed it.

Records are held by the server and sent to each player individually, filtered by
faction. A rifleman does not hold the commander's whole picture. That is wrong
in the fiction before it is wasteful on the wire.

Photographs can be attached to a record and opened full screen from the board.

**DRAFT FROM INTEL** starts an order from the record you are looking at, with
the heading carried across.

### Orders

Orders are written in five-paragraph format: situation, mission, execution,
admin and logistics, command and signal. Each one gets a reference — OPORD-001 —
and a state:

| State | What it means |
|---|---|
| DRAFT | Being written. Visible only to its author. |
| PUBLISHED | On the board for the force. Nobody has taken it. |
| ASSIGNED | Somebody accepted it. |
| ACKNOWLEDGED | They have written a back brief. |
| COMPLETE / CANCELLED / FAILED | Closed. |

**SET LOCATION** opens the game's own map. The map moves under a fixed cross in
the middle of the screen; line the cross up and press **FIX HERE**. The order
picks up a grid reference, shown in its detail panel.

There is no click-a-point-on-the-map callback in the engine, which is why it
works this way round.

**ACCEPT** assigns the order to you. **BACK BRIEF** is where you write, in your
own words, what you intend to do, and it goes back to the commander before you
move. **AMEND** reopens the text. **COMPLETE**, **CANCEL** and **DELETE** do
what they say.

### Who an order is handed to

**ACCEPT** hands the order to the man who pressed it. If he is leading a group,
and **a group leader accepts for his group** is on — it is, by default — it
goes to everybody in that group instead. One commander posts one order, a group
leader picks it up, and his men have it on their map without anybody relaying
anything.

Turn it off and every order is personal. That is what a unit tasking
individuals rather than groups wants, and it is how MCF behaved before the
setting existed. Anybody who is not leading a group accepts for himself either
way.

**An order remembers men, not groups.** It is written down against each man's
own account rather than against the group he was standing in, and that is
deliberate: groups get rebuilt constantly, and an order tied to Bravo would
follow whoever happens to be in Bravo an hour later. Tied to the men, it
follows the men — they keep it through a reshuffle, a disconnect and a restart.

"Group" here is the game's own group — the one the Groups menu shows. MCF does
not keep a second idea of who is with whom.

That is right for most units and wrong for some, which is the other setting.
**Orders carry over to the next mission** is on by default: the board comes
back after a restart and so does the job each man was on. Turn it off and every
mission starts with all orders back on the wall, unassigned, for the new
groups to pick up. Use that if your groups are not the same people every
week, because otherwise last week's orders arrive with the men rather than with
the job.

This one is about missions, not about reconnects. Somebody who drops out and
comes back during a running mission always gets his orders back, whichever way
it is set.

### In Arma's own task list

If **[Orders] Accepted orders reach the task list** is on, an accepted order
also appears in Arma Reforger's own task list, with its marker on the map, and
goes green when the commander completes it. Since Intelligence 0.0.50 that goes
through [Core](Module-Core)'s task mirror, the same one other modules use, so
every MCF task looks and behaves the same in the list. Only the player who
accepted the order sees it there.

The board is the paperwork — five paragraphs, a state, an author, a back brief,
a record that outlives the session. The task system is the HUD entry and the
marker. Nothing writes back from the task system into the board; if the two ever
disagree the board is right and the mirror gets rebuilt from it.

An Arma task is an entity, and entities do not survive a restart, so the HUD
half is always rebuilt from the board when a player connects. The board half is
what is actually stored. That rebuild is what makes the list behave sensibly
when somebody was not there to watch it change:

| What happened while you were away | What you find when you get back |
|---|---|
| The order was deleted | Nothing. It is off the board and out of your list. |
| The order was completed, cancelled or failed | It is in your list, marked closed — the same as if you had watched it happen. |
| The server restarted while you were carrying it | You have it back. |
| The server restarted, and it had been closed before that | It stays on the board as a record and does not come back into your list. |

The last two are one rule seen from two sides. A closed order comes back to
your list only if it was closed during the mission you are rejoining. The board
remembers every order forever, and a task list that fills up with last week's
finished jobs on every login is its own kind of broken.

Deleting is the hard way out, and it is meant to be: an order that was deleted
was deleted for a reason, so it leaves no trace on anybody. Completing it
leaves the record.

### The wall board

The sheet hanging on the board object shows references, subjects and states to
anyone walking past, without opening anything. It is filtered per reader, so two
people standing at the same board see their own taskings.

Closed orders come off it unless you turn that setting on. A board carrying
every order a mission ever had stops being a board.

### Who may do what

The **who may write orders** setting is a rank threshold: everyone, group leader
and up, or commander only. **Open permissions** overrides it and lets everyone
do everything.

Open permissions defaults to **off**, so the rank check is live from the start.
That check resolves correctly and has never actually refused anybody, because it
was bypassed for most of development. Treat your first session with real ranks
as a test of it, and turn open permissions on if it gets in the way.

## Mission data

Right-click the board, choose **Mission data**.

This is the only screen in MCF that deletes, which shapes it. Nothing is
destroyed on one click: the clear button arms first and says what will go, and a
second click does it. Every count comes from the server, because a screen that
guessed would show you four taskings while deleting seven. And it tells you what
a set is before offering to delete it — "Conversations" does not tell a person
that a week of authored dialogue is inside.

Three sets are registered:

| Set | What is in it |
|---|---|
| Taskings | Every order on the board, published and draft, and who accepted what. |
| Intel reports | Every INTREP entered on the board, including the photographs filed with them. |
| Device profiles | What Game Masters wrote onto phones and laptops. Prefab contents are untouched. |

Pick a set and the right-hand side lists its entries individually, each with an
edit and a remove button.

### Save management

The same screen manages Arma Reforger's own save games, read from the host
rather than from your client:

- List the saves that exist
- Load one
- Delete one
- Take a manual save under a name you choose

If saving reports as disabled, check that your world has a mission header. A
raw `.ent` world without one has the whole persistence system switched off, and
that is the engine's behaviour rather than a bug in MCF.

---

## Persistence

Taskings and intel survive a server restart. The store writes to `$profile:`
through `FileIO` rather than the engine's world or session saves, so a mod
update cannot wipe a running campaign.

Who accepted what survives with them, unless **orders carry over to the next
mission** is switched off on the board — see **Who an order is handed to**
above.

Board settings survive too. What a Game Master set on an operations board, a
map board, a laptop lid or an intel source is written down against that object
and put back when the server comes up, so a mission does not have to be
re-configured every night.

Dropped intel objects do not respawn after a restart. The board record survives;
the physical document in the world does not.

### Intel in conversations

With [AI](Module-AI) loaded as well, a person can hand intel over in a
conversation. Intelligence registers three conversation actions with Core, and
a conversation's reply can use them:

| Name | Kind | What it does |
|---|---|---|
| `intel.give` | action | Logs a record on the player's side's board: `heading=`, and optionally `body=`, `source=` (default *Told in confidence*), `time=`. If the side already holds it, the person says so. |
| `intel.take` | action | Takes a record back from the side's board, by `heading=` or `id=`. |
| `intel.carries` | gate | Shows the reply only if the player's side holds that record, by `heading=` or `id=`. |

Headings are matched without regard to capitals. AI then also offers the
**Informant** preset, a person who gives a record once he trusts you enough
(trust 40). Without Intelligence the preset is not offered.

Intelligence does not need AI for anything else: without it, nothing calls
these actions and the rest works as before.

## Known gaps

- **A commander still cannot push an order at somebody.** ACCEPT is the only
  route from published to assigned. A group leader accepting for his
  group is as close as it gets.
- **Late join** has not been watched.
- **Dropped intel does not respawn.**
- **MAP view** is a reserved slot and draws nothing.
