# Game Master Basics

Everything in MCF is set up live, in Game Master, without scripting. There are
four different places you do it, and knowing which is which saves a lot of
hunting.

| Where | What it is for | Examples |
|---|---|---|
| **The properties panel** | Settings on one placed object | How frightened a civilian starts out, whether a laptop is locked, how close you have to stand to a board |
| **The mission's attributes** | Settings for the whole mission | How easily people give up, item wear, how well the AI sees and hears players |
| **Right-click → an MCF screen** | Content: words, messages, conversations | Edit intel, Edit device, Edit person, Mission data |
| **MCF Setup** | How the scenario runs for players (Identity) | Which parts of the deploy players go through, which items they may carry, squads and roles, saved presets |
| **The operations board** | The mission's live state | Writing an order, entering a report, turning a report into an order |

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
| **Edit device** | Phones and laptops | The apps and the messages inside them, written on the screen the player reads -- a conversation as a conversation, a letter as a letter |
| **Edit person** | Any character | Gives a person a conversation, from a preset or your own, and lets you try it -- see [AI](Module-AI) |
| **MCF Setup** | Anywhere, also empty ground | Identity's setup: parts on and off, item rules, squads and roles, presets, website sync. The squad board is one click from it -- see [Identity](Module-Identity) |
| **Mission data** | The operations board | Inspects, edits and deletes everything the server has stored, and manages save games |

A screen only appears when its module is loaded.

## Becoming Game Master from the Identity screens

With [Identity](Module-Identity) loaded, the character screen and the squad and
kit screen have a **Game Master** button (or hold **Y**). If you are not
logged in as an admin yet, it asks for the server's admin password first —
the same as typing `#login` and the password in chat.

## The attribute rows MCF adds

These appear on the objects that carry the matching component:

| Row | On what |
|---|---|
| Read range, fade distance, redraw rate, sharpness | Anything with a screen |
| Object size | Anything with a screen |
| Lid open | Laptops |
| Locked, break-in difficulty | Anything with a lock |
| Markers, only markers placed at a board, marker size, grid | The map board |
| Board use range | The operations board |
| Who may write orders | The operations board |
| Accepted orders reach the task list | The operations board |
| Keep closed orders on the sheet | The operations board |
| A group leader accepts for his group | The operations board |
| Orders carry over to the next mission | The operations board |
| Source mode, fire once | Intel Source |
| Talks like, talks like when subdued, captive state, restraint pose | Any character |
| Trust, fear | Any character |
| A preset and six numbers for how easily he gives up | Any character |

And in the mission's attributes, under **Milsim Framework**:

| Rows | From |
|---|---|
| `[Preset]`, `[Switch]`, `[Giving up]`, `[Aiming]`, `[Shouting]`, `[Wearing down]`, `[Differences]`, `[Faces]`, `[Overall]`, `[Testing]`, `[Village - ALPHA]` | [AI](Module-AI) |
| `[Items]` Item wear, Wear look, Weapon jams | [Core](Module-Core) |
| `[Stealth]` On, AI sight, AI hearing, Night visibility | [Stealth](Module-Stealth) |

Every row, with its range and default, is on the
[Settings Reference](Settings-Reference).

If a row is missing from an object you expect it on, see
[Troubleshooting](Troubleshooting) — usually the attribute is registered but the
object does not carry the component.

## Where to go from here

Each module page has its own Game Master half with the detail:

- [Intelligence](Module-Intelligence) — intel authoring, the board, mission data,
  saves
- [AI](Module-AI) — shouting, surrender, prisoners and conversations
- [Identity](Module-Identity) — MCF Setup, the squad board, squads, roles and
  role kits
- [Stealth](Module-Stealth) — the four stealth rows
- [Core](Module-Core) — item wear, screen tuning and the self test
