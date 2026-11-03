# Settings reference

Every row MCF adds to the Game Master properties panel, what it does, what it
will accept and what it starts at. After them, the settings files a server
owner edits: [Core's](#core-settings-files), [Stealth's](#stealth-settings-file) and
[Identity's](#identity).

Generated from the attribute files the panel is actually built from
(`MCF_EditorAttributes.conf` in Core, `MCF_StealthAttributes.conf` in Stealth) — so if a row here disagrees with
your game, the game is right and this page is stale. Tell us.


## How to read it

**Every row is live.** These are not startup options. Drag a slider mid-session
and the next shout, the next man who gives up and the next conversation use the
new number. Nothing needs restarting and nothing needs re-placing.

**Two kinds of row, in two places.**

*World settings* apply to the whole mission. Open the Game Master menu, choose
the world attributes, and find the **Milsim Framework** section.

*Object settings* belong to one thing and appear only while that thing is
selected. Click a person, a laptop, a board, a trigger, and its rows are in the
properties panel with everything else.

**The tag in front of the name is the group, not the module.** `[Shouting]`,
`[Person]`, `[Map board]`. It used to name the addon the code lived in, which
told you where we keep our files and nothing about what the setting does.

**Nerve** is the number the surrender model runs on. Everyone has some;
everything unpleasant takes it away; at the thresholds under **Giving up** the
man puts his hands up or kneels. It is not health and it is not morale in the
vanilla sense — it is this module's own scale, 0 to 100.

---

# World settings

Under **Milsim Framework** in the world attributes. Start
with **Preset**, then argue with the individual numbers.

### Preset

| Setting | What it does | Range | Default |
|---|---|---|---|
| **A starting point for the whole mission** | Puts every number below it in place at once. Everything it touches is still a row you can drag afterwards -- this is a place to start arguing from, not a mode. | • -- leave it as it is --<br>• As authored -- back to what the mod ships with<br>• Close quarters -- short, loud and decisive<br>• Hard men -- they do not give up easily<br>• Green troops -- frightened and a long way from home<br>• Crowd control -- a street full of civilians<br>• Nobody breaks -- the surrender model out of the way | — |

### Switch

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Shouting at people** | The shout key, its voice line and its raised fist. Off leaves the keys unclaimed and the game's own commanding menu exactly where it was. It does not stop people giving up -- that is the next row -- so a mission may keep the surrender model and drop the shout. | on / off | on |
| **People giving up** | The whole surrender chain: pressure, hands up, kneeling, restraining, escorting and releasing. Off, nobody enters a captive state, so every one of those prompts stops being offered and the game's own AI reacts to being shot at the way it always did. Everything in this tab that tunes pressure stops mattering. | on / off | on |
| **Talking to people** | The talk prompt and everything behind it, including interrogation. Off, nobody is offered a conversation whatever has been assigned to them, and nothing else about the person changes. For a mission running its own dialogue mod, or none. | on / off | on |
| **Remembering what happens** | Whether anything a player does is written down at all -- harm, searches, people taken, wounded treated. Off, nothing is filed, so no village ever changes its mind about anybody and the debrief stays empty. This one covers the whole mission and not only the people: objective triggers file into the same record. | on / off | on |

### Giving up

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Hands go up below this much nerve** | Nerve at or under which the man being shouted at puts his hands up. Everything above it he holds. | 0 – 100 | 45 |
| **Kneels below this much nerve** | Nerve at or under which he goes to his knees. Keep it well under the hands-up number or the two bands are one. | 0 – 100 | 20 |
| **Cannot be talked down above this much nerve** | Nerve above which nothing anybody shouts will move him. This is also where everybody starts who has never been leaned on. | 0 – 100 | 65 |

### Aiming

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How far a levelled rifle is felt** | How far a rifle in the sights still presses. Past this it does nothing at all. | 0 – 80 m | 12 |
| **How closely the muzzle must line up** | How tightly the muzzle has to line up. 1.00 is dead on, 0.96 is about sixteen degrees either side, 0.87 is thirty. | 0.5 – 1 | 0.96 |
| **Nerve lost each second up close** | Nerve a rifle takes per second at arm's length. | 0 – 40 | 2 |
| **Nerve lost each second at the far edge** | Nerve a rifle takes per second at the far edge of its reach. Everything between the two is a straight line. | 0 – 40 | 0 |

### Shouting

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How far a shout is heard** | How far the shout is heard at all. Only the man being aimed at is reached this far out; everyone else has to be inside the area radius. | 0 – 80 m | 10 |
| **How close a bystander has to be** | How close somebody who is NOT being aimed at has to be to be part of it. Small on purpose: shouting into a courtyard should not empty the street. | 0 – 30 m | 3 |
| **How closely you must face one man** | How tightly you have to be facing a man for the shout to be AT him rather than at the room. Loose costs nothing: it picks the best line, never two people. | 0.5 – 1 | 0.96 |
| **Nerve one shout takes off** | Nerve a single shout takes off the man it is aimed at, before the shares below. | 0 – 60 | 10 |
| **Share for the man aimed at** | What fraction of the shout lands on him. 1 is all of it. | 0 – 1 | 1 |
| **Share for a bystander** | What a man standing next to the subject takes. He heard something that was plainly not for him. | 0 – 1 | 0.34 |
| **Share for a shout to the room** | What everybody takes when nobody in particular was singled out. | 0 – 1 | 0.66 |

### Wearing down

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Somebody near him is killed** | One-off nerve cost of seeing a man near him killed. | 0 – 100 | 12 |
| **He is wounded himself** | One-off nerve cost of being hit. | 0 – 100 | 18 |
| **His leader is killed** | One-off nerve cost, to the whole group, of losing the man leading it. | 0 – 100 | 15 |
| **Left alone, each second** | Nerve lost each second by a man with nobody left from his group near him. | 0 – 20 | 2 |
| **Under fire, each second** | Nerve lost each second while rounds are landing near him. This also stops him recovering. | 0 – 40 | 6 |

### Differences

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How much the village decides** | How far what this village thinks of your side moves where somebody starts. 0 means everybody starts the same wherever they live. | 0 – 60 | 12 |
| **How much is just the man himself** | How far one person's starting nerve can sit either side of everybody else's in the same village. | 0 – 60 | 8 |

### Faces

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How strongly they show** | 1 is a twitch, 6 is as far as the game's own facial blend will go. | 1 – 6 | 6 |
| **How long a reaction lasts** | Seconds a witness keeps the face they pulled at something happening, before the face for their nerve comes back. | 0 – 60 s | 8 |
| **Which face: on his knees** | Which expression a man wears once he is kneeling. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Scared |
| **Which face: hands up** | Which expression a man wears with his hands up. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Scared |
| **Which face: losing his nerve** | Which expression a man wears while his nerve is going but he has not given up. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Sad |
| **Which face: unmoved** | Which expression a man wears who has not been leaned on, or who is refusing to be. That is everybody in the mission most of the time, so no expression is usually right. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Neutral |
| **Which face: saw something good** | Which expression a witness pulls at a release, a wound treated, a promise kept. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Cheer |
| **Which face: saw something bad** | Which expression a witness pulls at a civilian hurt, a home searched, a body left. | • Neutral -- no expression<br>• Cheerful<br>• Bored<br>• Sad<br>• Disgusted<br>• Angry<br>• Frightened | Scared |
| **Show faces at all** | Off leaves every face to the game's own idle expressions and changes nothing else about the model. | on / off | on |

### Overall

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How hard everything presses** | One number over the top of every pressure in this tab -- aim, shouts, seeing somebody go down, being alone, being shot at. 1 is what the dials say. 2 breaks people twice as fast. 0 means nothing breaks anybody. | 0 – 5 | 1 |
| **How fast nerve comes back** | How quickly people get their nerve back once nobody is on them. 1 is what each person was authored with. 0 means nerve never returns and everything you take off stays off. | 0 – 5 | 1 |
| **How frightening everything is** | What every change in fear is worth. 0 means nothing in the mission can frighten anybody. | 0 – 5 | 1 |
| **How much trust moves** | What every change in trust is worth, earned or lost. 0 means nobody's mind changes about you all mission. | 0 – 5 | 1 |

### Testing

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Log what the rifle sees** | Writes one line a second, while a weapon is up, saying how many people were in front of the muzzle and how many the aim actually reached. For working out why a rifle is pressing nobody. Leave it off. | on / off | off |

### Village - ALPHA

> **This layer is not finished and ships switched off.** People with a house
> and a routine walk their day whether or not anybody is watching. It is turned
> off because it does not look right yet — people reach for things they then do
> nothing with, and the pauses between one task and the next are not smooth —
> not because it is dangerous. Nothing in it breaks a mission. Turn it on if
> you want to see where it is going.

| Setting | What it does | Range | Default |
|---|---|---|---|
| **People walk their day** | ALPHA -- this layer is not finished and ships switched off. People with a house and a routine go where the hour says, whether or not anybody is there to see it. Out of sight this is a position on a record moving at walking pace, not a simulated character; close enough to be watched, the engine takes over and walks the body. What is still wrong: people reach for things they then do nothing with, and the pauses between one task and the next are not smooth. Nothing here breaks a mission -- it is turned off because it does not look right yet, not because it is dangerous. Off, everybody stands where the terrain put them. | on / off | — |
| **How far a player reaches** | Inside this, a person's body is the truth and the record follows it. Outside it, the record is the truth and there may be no body at all. Too small and a man jumps as somebody walks up to him; too large and the engine is asked to walk people nobody can see, which is the cost this whole layer exists to avoid. | 50 – 2000 m | — |
| **People do something where they arrive** | A man who has reached his stop settles into a pose that fits what he came to do, and at his work he uses his hands: taking something off the ground, swinging a tool at it, putting it up. He moves to another spot at the same building every twenty seconds to a minute and a half -- his own rhythm, the same every day -- so a workplace is somewhere he works rather than a mark he stands on. Off, everybody who arrives stands to attention. Standing at a spot holds him still, but anything happening near him breaks it at once, so a village like this still reacts to being shot at. | on / off | — |
### Items

Item condition belongs to [Core](Module-Core). All three rows are saved to the
server's settings files and take effect at once.

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Item wear** | Shooting, hours worn, hits and explosions wear a player's items down. A broken weapon empties its chamber, broken armour lets more through, a worn jacket, vest or pack holds less. | on / off | off |
| **Wear look** | Worn items look worn: dust and rust on the metal parts, the same for everybody nearby. | on / off | off |
| **Weapon jams** | Worn weapons can jam, from 50 % condition and often below 25 %. Reload to clear. Only while Item wear is on. | on / off | on |

### Stealth

From [Stealth](Module-Stealth), when it is loaded. Saved to its settings file,
and taken into account at once.

| Setting | What it does | Range | Default |
|---|---|---|---|
| **On** | Off is the game's own AI, as without the module. | on / off | on |
| **AI sight** | Multiplies how well the AI sees players. | 0 – 3 | 1 |
| **AI hearing** | Multiplies how well the AI hears players. | 0 – 3 | 1 |
| **Night visibility** | How much easier a player is to see at full night than the game alone would make it. | 0.5 – 5 | 1.8 |

---

# Object settings

Rows that appear when the thing they belong to is selected. There
is nothing to switch on: put an MCF prop or any character in the world and its
rows are there.

### Person

Every character in the game carries these, vanilla or modded — MCF reaches them
through an override of `Character_Base` rather than through prefabs of its own.
The six tuning rows at the bottom sit on top of the mission-wide numbers rather
than replacing them.

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Preset: what kind of man this is** | Fills in this person's six subdue numbers at once. Drag any of them afterwards; nothing here locks anything. | • -- leave it as it is --<br>• As authored -- their own numbers, the mission's multipliers<br>• Villager -- lives here, wants no part of it<br>• Conscript -- issued a rifle six weeks ago<br>• Brave -- will not be the first to put his hands up<br>• Hardened -- has done this before and it shows<br>• Fanatic -- will not be talked down, and will not change his mind<br>• Jumpy -- breaks quickly and stays broken<br>• Loyal -- steady, and his mind is already made up about you | — |
| **Talks like** | Which conversation this person runs. Each entry shows how it opens and what it does. Silent: they say nothing. | a list of the conversations | — |
| **Talks like when subdued** | Which conversation this person runs once they have been subdued. Silent: they say nothing when questioned. | a list of the conversations | — |
| **Captive state** | 0 free, 1 complying at gunpoint, 2 restrained. Set it to stage a scene as already captured, or to undo a subdue. | 0 – 2 | — |
| **Restraint pose** | How a restrained person stands. 1 is hands clasped behind the back, 2 is arms crossed in front, 3 is hands up -- MCF's own clip. | 1 – 3 | — |
| **Trust** | How far this person trusts the players. Low trust closes off the replies that matter. | 0 – 100 | — |
| **Fear** | How frightened this person is, before the area's hostility is added on top. A terrified person tells you nothing. | 0 – 100 | — |
| **How much fight in him** | How much nerve this person starts with, before anything happens. A civilian low, a soldier high. | 0 – 100 | — |
| **How fast his nerve returns** | Nerve this person gets back each second once nobody is pointing anything at them. | 0 – 20 | — |
| **How hard things press him** | Against what the mission says. Below zero leaves it to the mission. 0 is a man nothing wears down, 2 is a man who breaks twice as fast as everybody else. | -1 – 5 | — |
| **How fast he recovers** | Against what the mission says. Below zero leaves it to the mission. 0 is a man who never gets his nerve back once it is gone. | -1 – 5 | — |
| **How frightening things are to him** | Against what the mission says. Below zero leaves it to the mission. 0 is a man nothing frightens. | -1 – 5 | — |
| **How much his trust moves** | Against what the mission says. Below zero leaves it to the mission. 0 is a man whose mind will not change about you. | -1 – 5 | — |

### Device

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Locked** | Whether this device has to be broken into before its contents can be read. | on / off | — |
| **Break-in difficulty** | How hard it is to get in. 0 is three symbols and twelve seconds, 4 is seven symbols and five. | 0 – 4 | — |

### Screen

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How close you must stand** | Metres at which this object's screen lights up. Past it the screen is dark and costs nothing. 0 keeps it on always. | 0 – 200 m | — |
| **Fade distance** | Metres before the range over which the screen fades out, so it does not snap on and off as somebody walks past. | 0 – 50 m | — |
| **Redraw rate** | Frames per second the screen is redrawn at. A still screen needs very few; turn it down on a heavy scene. | 1 – 60 fps | — |
| **Sharpness** | Render resolution as a percentage. Below 100 also turns FSR on, which is where most of a screen's cost goes. | 10 – 100 % | — |
| **Object size** | How big the object itself is. 100 % is the model's own size; a board on a table and a board covering a briefing wall are the same prop at two settings. The collision is rescaled with it, so check that you can still walk around a large one. | 25 – 600 % | — |

### Laptop

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Lid open** | Whether the laptop stands open. The same state a player sets by hand, so a closed one has to be opened before anything can be read on it. | on / off | — |

### Map board

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Draw markers** | Whether the planning board draws markers on the map at all. | on / off | — |
| **Only markers placed at a board** | Leaves out markers people placed on their own maps, so the board shows what was put up at a board or by the Game Master. A military symbol counts as personal wherever it was placed. | on / off | — |
| **Marker size** | How big markers are drawn close up. They shrink towards the prefab's far size as the viewer walks away. | 1 – 60 | — |
| **Draw the grid** | Whether the planning board draws its map grid and the letters and numbers down its edges. | on / off | — |
| **How close you must stand** | How close a player has to stand to file intel at this operations board. | 1 – 50 m | — |

### Orders

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Everyone may write** | Ignores the rank table for the whole tasking system: anybody may write, issue, accept and amend orders. Clearing mission data stays command-only whatever this says. | on / off | — |
| **Lowest rank that may write** | Who may write and issue orders on this board. Editing somebody else's order stays command work whichever you pick. | • Soldier -- anybody may write orders<br>• Squad leader and up<br>• Commander only | — |
| **Accepted orders reach the task list** | On, accepting an order gives that player an entry in the game's own task list and a marker on their map. Off, the board is the only place the plan lives. | on / off | — |
| **Carry over to the next mission** | On, an order somebody accepted is still theirs after a restart -- the board comes back and so does the job they were on. Off, every mission starts with all orders back on the wall and nobody carrying anything, so the groups pick them up again. Turn it off if your groups are not the same people every mission, because an order remembers the players it was given to rather than the group they were in. Either way, somebody who disconnects and comes back during a running mission always gets their orders back. | on / off | — |
| **A group leader accepts for his group** | On, a group leader who takes an order takes it for everybody in his group at that moment -- they all get the order, the map marker and the task list entry, and he does not have to relay it. Off, every order is personal and only the player who accepted it has it. Anybody who is not leading a group always accepts for himself. Group means the game's own group, the one the Groups menu shows. | on / off | — |
| **Keep closed orders on the sheet** | On, the sheet hanging on the wall keeps orders that were completed or cancelled. Off, it shows only what is still running. | on / off | — |

### Intel source

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Mode** | What this source does when its event fires. 0 drops an object somebody has to find and carry; 1 signals the intel straight onto a faction's board. | 0 – 1 | — |
| **Fires once** | Whether this source produces the first time its event fires and never again. Turn it off to let an event that has already fired produce another piece. | on / off | — |

### Place marker

| Setting | What it does | Range | Default |
|---|---|---|---|
| **How far it reaches** | Big enough to cover the building, small enough to leave its neighbours alone. A building counts as covered when its origin is inside the dome, and an origin is a pivot rather than the middle of the roof. | 2 – 80 m | — |
| **What stands here** | Every building under the dome is taken to be this. Where the dome covers nothing the terrain gave us, the marker becomes a place of its own. | • House -- somebody lives here<br>• Shop<br>• Church<br>• Clinic<br>• Pub<br>• Workplace -- people come here to work<br>• Stand -- a market stall or a stopping place, not a building<br>• Other -- it matters, and it is nobody's business what it is | — |
---

## Two things worth knowing

**Overall against Person.** `[Overall] How hard everything presses` scales the
whole mission; `[Person] How hard things press him` scales one man on top of
that. They multiply. A mission at 2 with a man at 2 is a man breaking four
times as fast as the numbers elsewhere on this page suggest.

**Presets are a starting point, not a mode.** `[Preset]` and
`[Person] Preset` both write every number they touch and then get out of the
way. Nothing stays locked, nothing is re-applied later, and dragging a slider
afterwards does not fight anything. Set a preset, then tune.

## When a setting does nothing

Work down this list before reporting it:

1. **Is the system switched on?** `[Switch] People giving up` off means every
   row under Giving up, Aiming, Shouting and Wearing down stops mattering.
   Same for `[Switch] Talking to people` and conversations.
2. **Is it the object you think it is?** Object rows apply to the selected
   thing only. Two people side by side can hold different numbers.
3. **Is the mission-wide multiplier at zero?** `[Overall] How hard everything
   presses` at 0 means nothing breaks anybody, whatever the individual
   pressures say.
4. **Is it the alpha layer?** Everything tagged `[Village - ALPHA]` ships off
   and is not finished. See the note on that group.

If none of those explain it, the log usually does — every part of the framework
writes an `[MCF]` line when it does something.

---

# Core settings files

All on the game server, under `$profile:MCF/core/`. Each is written with its
defaults the first time the server starts with this version of Core. The
website connection is read when a mission starts; restart after changing it.

| File | What it holds |
|---|---|
| `website.json` | The [website](Website) connection, `backendUrl` and `backendKey`. See [The website connection](#the-website-connection) below. |
| `items/wear.json` | Item wear: `enabled` (default `false`), `jamWeapons` (`true`), and how fast each kind of item wears. The **[Items] Item wear** and **Weapon jams** rows write it. |
| `items/wear_look.json` | The worn look: `enabled` (default `false`), how far it is drawn, where dust and rust start. The **[Items] Wear look** row writes it. |
| `items/death.json` | Death and respawn. `mode` `auto` (the default) keeps vanilla respawn unless a module asks for its own. |
| `items/ledger.txt`, `items/respawn.json` | Kept by the server: each item's condition, and gear waiting for a respawn. Do not edit. |
| `options/` | Each player's choices from the options panel. |

# Stealth settings file

`$profile:MCF/stealth/settings.json`, with every key on the
[Stealth](Module-Stealth#settings-for-server-owners) page. The four rows above
write the same file, and so does the website's Stealth settings page.

---

# Identity

[Identity](Module-Identity) is set up in three places, none of them the
properties panel:

- **`settings.json`** on the server — for the server owner, below.
- **MCF Setup** in Game Master — parts, item rules, squads and roles, presets.
  See [Identity](Module-Identity#mcf-setup).
- **`MCF_Identity_SetupComponent`** on the game mode in the Workbench — the
  same four parts and a preset to start from. See
  [Identity](Module-Identity#in-the-workbench).

## The server's settings file

`$profile:MCF/identity/settings.json`, on the game server. It is written with
these defaults the first time the server starts with Identity. Restart the
server after changing it. A value that is not allowed is replaced by the
nearest sensible one, with a `[MCF-ID] settings:` warning in the log.

| Setting | What it does | Values | Default |
|---|---|---|---|
| **`profile`** | `milsim`: one character per player. `rp`: several characters per player. | `milsim`, `rp` | `milsim` |
| **`maxCharacterSlots`** | How many characters a player may have. `0` means the profile's default: 1 for milsim, 3 for rp. Milsim is always 1. | 0 – 8 | `0` |
| **`changeWhere`** | Where a player may change his character: on the deploy screens, at a personnel office, or only through the Game Master. There is no office to place yet, so use `deploy` or `gm`. | `deploy`, `office`, `gm` | `deploy` |
| **`changeFace`** | Whether a player may change his face after his character is made. Off: the face is chosen once. | `true`, `false` | `false` |
| **`changeVoice`** | Whether a player may change his voice after his character is made. Off: the voice is chosen once. | `true`, `false` | `false` |
| **`changeName`** | Whether a player may change his name after he first set it. | `true`, `false` | `false` |
| **`changeCooldownHours`** | Hours between two changes of one character. `0` is no waiting time. | 0 – 8760 | `0` |
| **`deployFlow`** | `identity`: Identity's own screens (character, then squad and kit) replace the game's welcome screen and side and squad choice; the deploy map stays for the spawn point. `vanilla`: the game's own screens, with the character screen over them and CHARACTER and KIT buttons on the deploy map — for a unit that keeps another deploy mod. | `identity`, `vanilla` | `identity` |
| **`rejoin`** | What a returning player gets back. `persistent`: his body where he left it, with its gear, also after a server restart. `session`: the same while the server runs; after a restart he starts from the spawn map with his last kit. `none`: every join starts from the spawn map with his last kit. | `persistent`, `session`, `none` | `persistent` |

## The website connection

`$profile:MCF/core/website.json`, on the game server. It belongs to **Core**, so
every module that talks to the [website](Website) uses the same two lines. It is
written the first time the server starts with this version of Core. Restart the
server after changing it.

| Setting | What it does | Values | Default |
|---|---|---|---|
| **`backendUrl`** | The address of your unit's [website](Website). Empty means no website. | an `http://` or `https://` address | empty |
| **`backendKey`** | The key the website gave this server. The website is only used when both this and `backendUrl` are filled in. | text | empty |

Servers that set these two lines in Identity's `settings.json` before: the first
start copies them into `website.json` for you, and Identity's old lines keep
working until you move them (the log reminds you).

## The Workbench component

`MCF_Identity_SetupComponent`, on the game mode entity. Optional; without it
every part is on. The names are as the Workbench shows them.

| Setting | What it does | Default |
|---|---|---|
| **Character Screen** | Players choose and dress up their character before the first spawn. Off: the character is made for them. | on |
| **Squad Select** | Players choose their squad. Off: the roster and the Game Master place them; others go to their side's Reserves. | on |
| **Role Select** | Players choose a free role in their squad. Off: they get the first free role. | on |
| **Kit Editor** | Off: players spawn with their role kit or the side's loadout and cannot change it. | on |
| **Preset File** | A saved preset carried in an addon: the `identity.json` of a preset folder. | — |
| **Preset Name** | Or the name of a preset saved on this server. Used when no preset file is picked. | — |
| **Preset Every Start** | Apply the preset on every start, throwing away what the Game Master changed. Off: only when the scenario has no setup of its own yet. | off |
