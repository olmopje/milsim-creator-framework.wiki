# AI

`MCF_AI`. Taking somebody alive, and talking to them afterwards.

Two things live in this module and they are meant to meet: a surrender model
that decides whether a man gives in, and a conversation system that decides
what he will tell you once he has. A prisoner is the handover between them.

It reaches **every character in the game**, vanilla or modded. There is no MCF
character prefab to place — the module overrides `Character_Base`, so the
villager somebody else's mod spawned is as subduable as one of ours.

## In the Workbench

### Nothing to place

Load MCF and the module attaches itself to whatever game mode your mission
uses. There is no AI node in the entity browser. You will see this in the log:

```
[MCF] Dialogue attaching to game mode 'SCR_GameModeEditor'
```

The parts you *can* place are optional and few: a safe fallback point, and the
waypoints and work points the village layer uses (see
[The alpha layer](#the-alpha-layer)). They are in the module's `Prefabs`
folder.

### Giving people something to say

A conversation is authored in Game Master rather than in the Workbench — see
below — but it is stored in the module's library and travels with the mission.
Nine worked examples ship with it, so the fastest way in is to open one and
take it apart rather than start from an empty screen.

## In Game Master

### Shouting, and what it costs

Point at somebody and press **H**. Your character shouts, raises a fist, and
everyone in earshot weighs it.

What it is worth to any one man depends on the distance, on whether your rifle
is up, and on how tightly you are facing *him* rather than the room. The man
you singled out takes the most, a bystander beside him takes less, and a shout
to nobody in particular is shared out among everyone close enough.

Shouting is not the only pressure. Seeing somebody near him killed, being hit
himself, losing the man leading his group, being left alone, being shot at —
each takes nerve on its own terms, and they stack.

### What he does about it

Below one threshold his hands go up. Below a lower one he goes to his knees.
Above a third he will not be talked down at all, whatever you shout.

All three are rows in the panel; so is everything above. The full list is on
the [Settings Reference](Settings-Reference) page.

### What you do with him

Walk up behind a man with his hands up and the prompts appear:

| Prompt | What happens |
|---|---|
| **Restrain** | His wrists go back one at a time and a tie appears |
| **Come with me** | He walks behind you |
| **Walk in front of me** | He walks ahead, which is what you do with somebody whose back you would rather not turn on |
| **Wait here** | Lifts whatever order he was under |
| **Put him in the back** | Into the cargo seat of the vehicle he is standing at |
| **Get him out** | Back onto his feet |
| **Let them go** | Releases him |

Somebody whose hands are tied keeps them tied while he walks, and keeps them
tied sitting in the back of a car. That is the point of the vehicle prompt: a
prisoner can be driven back to base instead of only as far as he can walk.

**Restrain is offered from behind.** Walking round to somebody's front and
tying them there is not a thing the module offers, because the animation is
drawn from behind and it would read as a bug.

### Talking to them

Right-click a character and give them a conversation. Give them a second one
for after they have been subdued, and questioning a prisoner is a different
conversation from stopping him in the street.

Two numbers on each person decide what they will say:

- **Trust** — how far they are prepared to help you
- **Fear** — how frightened they are, before the area's own hostility is added

A reply can require a minimum trust or a maximum fear. So a terrified man tells
you nothing useful and a man with no reason to like you keeps the good answers
to himself, without anybody writing a special case for either.

Replies can also set flags and read them back, which is how a conversation
remembers what was already said.

### Writing one

The editor is one screen, read left to right.

Down the **left** is the person himself: who he is, where he belongs, and who he
knows. Those are the facts a line can ask for, and they stay in front of you
while you write the line that uses them.

In the **middle** is the conversation: the steps he can be at, and under them
the replies to the step you have picked. Each step says how many replies it has
and where they lead, so you can see the shape without opening every one. A step
that no reply leads to says so, because otherwise it reads correctly, saves, and
is simply never shown to anybody.

On the **right** is whatever you have selected: what he says at that step, then
the reply -- what you say, where it leads, and two groups under it. *Only if*
decides whether the reply is offered at all; *and then* is what picking it does.
Nothing is folded away behind a button, because a reply that quietly needs trust
40 is the thing you want to notice.

Every list in the screen shows three rows and a **MORE** row that says what is
waiting. The buildings near somebody carry the village they are in and a bearing
from him -- `House in Montignac 3 NE` -- so twelve houses are twelve places you
can tell apart rather than twelve rows saying "House".

A sentence longer than its box is repeated underneath it, wrapped, so you can
read the whole of what the player will hear.

A line can name things the person actually **is** rather than things you typed:

| Tag | Becomes |
|---|---|
| `{name}` | His name |
| `{doing}` | His trade |
| `{home}` | Where he lives |
| `{where}` | Where he is now |
| `{age}` | His age |
| `{tie:brother}` | The name of his brother |

A tie that does not exist falls back to whatever you wrote after it, so a line
about somebody's brother still reads when he has not got one.

### Faces

People pull a face that matches the state they are in — on their knees, hands
up, losing their nerve, unmoved, or reacting to something good or bad. Which
face goes with which state is six rows in the panel, and the whole thing can be
switched off.

## Settings

Every row this module adds, with ranges and defaults, is on the
[Settings Reference](Settings-Reference) page. The short version:

- **`[Switch]`** turns shouting, surrendering and conversations on or off
  independently. A mission can keep the surrender model and drop the shout.
- **`[Preset]`** sets every number at once as a place to start.
- **`[Giving up]`, `[Aiming]`, `[Shouting]`, `[Wearing down]`** are the model.
- **`[Person]`** is the same questions asked about one man.
- **`[Overall]`** scales the lot with four multipliers.

## The alpha layer

There is a layer that gives villagers a house, a workplace and a day, and walks
them through it. **It ships switched off and it is labelled ALPHA in the
panel.** It is off because it does not look right yet — people reach for things
they then do nothing with, and the pauses between one task and the next are not
smooth. Nothing in it breaks a mission.

Turn it on if you want to see where it is going. Do not build a mission on it.

## Known gaps

- **Coming out of the restrained pose is a cut.** The arms snap forward rather
  than coming down.
- **There is no captor-side animation.** You tie somebody up and your own hands
  do nothing. Both engine questions behind this were asked and answered no, so
  it has to be drawn rather than borrowed.
- **There is no kneeling-with-hands-behind-the-head pose.** Kneeling and hands
  up are separate states.
- **A commander cannot hand a prisoner to somebody else.** Orders are given by
  whoever is standing there.
- **The village layer is alpha.** See above.

## Requirements

[Core](Module-Core). Load both.
