# Dialogue

`MCF_Dialogue`. Requires Core.

Every character in the game can be talked to — not a special MCF prefab, every
character, vanilla or modded, in any faction. They each carry two numbers about
you, trust and fear, and what they are willing to say depends on those numbers.

---

# In the Workbench

## Nothing to place

The module attaches itself to whatever game mode the mission uses, so there is nothing to switch on. And MCF overrides vanilla `Character_Base`, the prefab every character in Arma
Reforger ultimately inherits from, modded factions included. Place any AI, walk
up, look at its chest. The prompt is there.

An MCF NPC prefab was tried first and fails the moment a mission uses a modded
faction, because those characters inherit from the mod's own tree. The override
was generated mechanically from vanilla rather than hand-written, because a GUID
override replaces the original file rather than merging with it, and a
hand-written 41 KB prefab that drops one field is a bug you find weeks later.

## Per-character settings

On `MCF_Dialogue_Component`:

| Setting | Default | What it means |
|---|---|---|
| Speaker Name | `Civilian` | Shown at the top of the conversation — "Farmer", "Wounded soldier", "Ahmed" |
| Action Verb | `Talk` | The word on the prompt: Talk, Question, Interrogate |
| Start Node Id | `start` | Which node the conversation opens on |
| Talk Range | 10 m | How close a player must be. Checked on the server, so a client cannot claim to be standing here |

On `MCF_AI_DispositionComponent`:

| Setting | Default | What it means |
|---|---|---|
| Trust | 50 | How far they trust the players to begin with. 50 is a stranger with no reason to think either way |
| Fear | 0 | How frightened they are before anything the area adds |
| Area Key | *(empty)* | The Hostility area they live in. Empty ignores the area |
| Area Fear Share | 0.5 | How much of that area's hostility becomes their fear. At 0.5 a village at 80 hostility adds 40 fear |

Fear is not a stored number something has to remember to update. It is the
personal component plus the live hostile share of the area, read at the moment
it is asked for. A firefight in the village frightens everyone in it without any
node pushing values around.

A character has two conversation slots: a normal one and an interrogation one.
The interrogation conversation is only offered once someone is restrained — see
[AI](Module-AI).

---

# In Game Master

## Writing a conversation

Conversations live in a library, not on each person. Write one once and put it on
twenty villagers.

1. Select a character in Game Master.
2. Use the MCF context action to assign a conversation from the library, or to
   create a new library entry from this character, so you can write a
   conversation without leaving the person you are writing it for.
3. The library editor edits any entry, shipped or added at runtime.

Edits apply immediately and are pushed to the running session. Entries added at
runtime persist; shipped entries are marked so you can tell what came with the
mod.

Conversation editing is its own screen rather than fields in the properties
panel because a Game Master editor attribute carries twelve bytes and cannot
hold text at all. A pick travels as a number; every piece of text travels by RPC
through the custom menu.

## The shape of a conversation

Nodes and choices. A node is something the other person says; a choice is
something you may say back, and what saying it costs and buys.

| Field | What it does |
|---|---|
| Text | What the player says |
| Min Trust | They must trust you at least this much before this can be said |
| Max Fear | The most fear they may be under. A terrified person will not tell you anything useful |
| Requires Flag | A flag already set in this conversation — "only after he has admitted it" |
| Trust Change / Fear Change | What saying it does to them, −100 to +100 |
| Set Flag | A flag set when this is said, remembered for the rest of the mission |
| Publish Event | An MCF event fired when this is said |
| Next Node Id | Where it leads. Empty ends the conversation |
| Hide When Locked | Hide an unavailable reply instead of greying it out |
| Locked Reason | Why it is greyed out, shown to the player |

That last pair matters more than it looks. A greyed-out reply saying "He does not
trust you enough for this" tells the player there is something here to earn.
Hiding it tells them nothing. Choose deliberately.

## Making a conversation do something

**Publish Event** is the hook. An informant who finally gives up the cache
location fires `CacheLocationKnown`, and from there it is an ordinary MCF event —
hang an Intel Source, a Recipe, or a Logic node on it.

That is the join between the narrative layer and the trigger layer. They are the
same layer.

A worked chain:

| Producer | Event | What listens |
|---|---|---|
| A conversation choice ("he finally admits it") | `InformantTalked` | An Intel Source in SIGNAL mode, source "Informant, Bela Kun" |
| A Spotted By Player node on a radio mast | `MastSeen` | The same, source "Visual observation" |
| A proximity trigger on an officer's desk | `DeskReached` | An Intel Source in DROP mode — a letter someone must carry back |

All three feed the same board. The players never need to know which mechanism
produced which entry.

## What the client knows

The server owns every state transition. The client is given the conversation id,
not its text — enough to raise the prompt, not enough to read ahead. Text arrives
per node, as the conversation reaches it.

The AI turns to face you when the conversation opens and holds its head toward
you while it runs. That was one of the harder things in this system;
it is harder than it sounds.

## Known gaps

- **Conversation flags do not survive a server restart.** Trust, fear and set
  flags are session state.
- The conversation screen deliberately does not match the styling of the other
  MCF menus. It is a running chat, newest line at the top.
