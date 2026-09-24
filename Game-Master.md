# Game Master Basics

Everything in MCF is set up live, in Game Master, without scripting. There are
three different places you do it, and knowing which is which saves a lot of
hunting.

| Where | What it is for | Examples |
|---|---|---|
| **The world attributes** | Settings for the whole mission | How hard everything presses, how far a shout carries, whether people give up at all |
| **The properties panel** | Settings on one placed object | How far a trigger reaches, how frightened this man starts out, how close you have to stand to a board |
| **The operations board** | The mission's live state | Writing an order, entering a report, turning a report into an order |

The first two are the same vanilla attribute system. The difference is what is
selected: with nothing selected you are editing the mission, with something
selected you are editing that thing.

## Why there are two kinds of editing

The properties panel is vanilla's attribute system, and it has a hard limit:
every attribute value is packed into a single `vector` and replicated as twelve
bytes. There are factories for int, float, bool and vector, and nothing else. A
custom attribute class does not escape it — the value still has to fit.

So numbers and toggles go through the properties panel, which is where they
belong. Anything textual — the body of a letter, a conversation, a phone's
messages — travels over MCF's own RPC through a custom screen, where that limit
does not exist.

That is why "Edit intel" is a screen and not a row in the panel. It is not a
stylistic choice.

## Finding MCF's screens

Right-click a selected object in Game Master. MCF's screens appear alongside the
vanilla context actions:

| Screen | On what | What it does |
|---|---|---|
| **Edit intel** | Any intel object | Writes the pages a document or device carries |
| **Edit device** | Phones and laptops | The apps and the messages inside them |
| **Edit person** | Any character | His name, where he lives and works, and what he says — the conversation editor |
| **Mission data** | The operations board | Inspects, edits and deletes everything the server has stored, and manages save games |

## The rows MCF adds

Eighty of them: forty-three for the mission, thirty-seven that belong to one
object. Every one is listed with what it does, what it accepts and what it
starts at on the **[Settings Reference](Settings-Reference)** page, which is
generated from the same file the panel is built from — including the tasking
rows this section used to list by hand.

To find your way around them, the name of each row starts with the group it
belongs to:

| Tag | Where it is | What it covers |
|---|---|---|
| `[Preset]` `[Switch]` | Mission | Turning systems on and off, and setting everything at once |
| `[Giving up]` `[Aiming]` `[Shouting]` `[Wearing down]` | Mission | The surrender model |
| `[Differences]` `[Overall]` | Mission | How much people vary, and four multipliers over the lot |
| `[Faces]` | Mission | Which expression goes with which state |
| `[Testing]` | Mission | One diagnostic switch that logs what the rifle sees |
| `[Village - ALPHA]` | Mission | The unfinished living-village layer, off by default |
| `[Person]` | A character | Trust, fear, conversations, captive state, and this man's own tuning |
| `[Screen]` | Anything with a screen | Read range, fade, refresh rate, sharpness, object size |
| `[Device]` `[Laptop]` | Devices | Locked, break-in difficulty, lid open |
| `[Map board]` `[Orders]` | The boards | Markers, grid, who may write, who accepts, what carries over |
| `[Trigger]` `[Intel source]` `[Place marker]` | Placed nodes | Radius, fires once, mode, what stands here |

The tag names the group, not the module it came from — a change made because
the old tags said where we keep our source files, which tells you nothing about
what a setting does.

If a row is missing from an object you expect it on, see
[Troubleshooting](Troubleshooting) — usually the attribute is registered but the
object does not carry the component.

## Where to go from here

Each module page has its own Game Master half with the detail:

- [Intelligence](Module-Intelligence) — intel authoring, the board, mission data,
  saves
- [AI](Module-AI) — shouting, surrender, escorting prisoners, and writing
  conversations
- [Core](Module-Core) — screen tuning and the self test
