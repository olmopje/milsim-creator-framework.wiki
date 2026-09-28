# Adding an intel object

A phone somebody left behind. A letter on a body. A desktop computer in an
office. A map board on a wall. Anything a player walks up to, reads, and
sometimes has to break into first.

**All of it is done in the Workbench. No scripting.** Pick a template,
duplicate it, put your model on it, change four fields.

---

## 1. Pick a template

MCF ships four, in `MCF_Intelligence/Prefabs/`. They already carry every
component, every setting and one placeholder page, so a duplicate works
before you have changed anything.

| Template | Use it for |
|---|---|
| `MCF_Template_Handheld` | anything a player picks up: a phone, a letter, a notebook, a folder |
| `MCF_Template_StaticDevice` | furniture: a desktop computer, a wall terminal, a radio set |
| `MCF_Template_ScreenDevice` | the same, but with a screen that is readable across the room |
| `MCF_Template_MapBoard` | a board that draws the terrain the mission is on |

**Inherit rather than copy.** In the Workbench, right-click the template and
choose to create a new prefab **from** it. Your prefab then holds only the
things you changed, and any fix we make to the template reaches you. A
straight copy is frozen on the day you made it.

## 2. Put your model on it

One field: `MeshObject` - `Object`. Point it at your `.xob` and the
placeholder is gone.

If the prompt then appears at one end of the object and nowhere else, widen
`ActionsManagerComponent` - `ActionContexts` - `Radius`. It is a sphere around
a point, not the size of the model. The static template starts at 0.6, which
covers a tower and a monitor.

## 3. Change four fields

All on `MCF_Intel_CarrierComponent`.

| Field | What it is |
|---|---|
| Device name | the header on the screen: Office terminal, Nokia 3310 |
| View | `PHONE`, `LAPTOP`, `PAPER`, `NOTEPAD`, `DOCUMENT` - which skin the reader wears |
| Action verb | the word on the prompt: Use, Read, Search |
| Entries | the pages. **Leave at least one** |

### Why at least one

**A device holding nothing has no prompt.** That is deliberate: an empty
prompt on a prop promises something that is not there. But it is also the
single most common reason a new device comes out dead, because the log looks
healthy while it happens - the action still reports that it registered, and
the hiding happens later and says nothing at all.

So leave the placeholder entry in until you have written your own.

## 4. Optional: lock it

`MCF_Devices_LockComponent` is already on every template, switched off. Set
**secured** and pick a **difficulty**, and the thing has to be broken into
before it opens. Nothing else to do.

## 5. That is a working device

Place it, walk up, press Use. You get the same reader the shipped laptop
gets, the same break-in game, and the same live authoring.

---

## Writing the contents without the Workbench at all

A Game Master does not need the prefab. Place the object, right-click it:

- **Edit device** - apps, messages, contacts, photographs
- **Edit intel** - plain pages

Everything typed there is saved with the mission and survives a restart, so a
unit can write its own paperwork without anybody opening the Workbench.

Pictures have their own page: **Device pictures**.

---

## The screen that lights up

Only for `MCF_Template_ScreenDevice`, and it is the one part a template
cannot do for you, because it lives on **your model**.

The engine draws a live screen by resolving the texture name `$rendertarget`.
So the screen face has to be its own material, and that material has to ask
for it:

```
MatPBRBasic {
 Color 1 1 1 1
 RoughnessScale 0.4
 MetalnessScale 0
 Emissive 0.5 0.5 0.5 1
 EmissiveMap "$rendertarget"
 BCRMap "$rendertarget"
}
```

`EmissiveMap` is the line that matters. `Emissive` on its own is a flat colour
over the whole face: at 0.2 a map and a blank sheet of paper came out the same
grey, because a flat term cannot carry a picture, it can only veil the one
underneath. With `EmissiveMap` pointed at the render target the screen glows
with its own image and keeps its contrast, and `Emissive` becomes the
brightness knob.

Then two settings on the template:

| Setting | What to think about |
|---|---|
| Width and height | an **aspect ratio**, not a resolution. Must match the shape of the screen face or the picture arrives stretched. A 0.95 by 0.65 m board is 1024 by 700, not 1024 by 768 |
| Activation distance | past this the screen is torn down entirely. 10 m for a desk, 15 m for a board read across a room |

**Where they go.** The surface and the screen component are looked up on the
same entity as each other, so they belong wherever the screen mesh is. Monitor
and tower in one mesh: leave them where the template has them. Monitor as its
own mesh: make it a child entity holding the mesh and those two, and leave the
carrier on the root. The carrier and the lock are found by walking the tree,
so they can sit anywhere.

> Do not paint a nice monitor image into your texture. The live screen is drawn
> over the face, so a plain dark panel is what you want underneath.

---

## If the model is new too

- **Real-world scale.** Store models lie about this constantly. Of four we
  bought, the notepad arrived 75 by 115 cm and the laptop 3.6 cm.
- **Origin at the base centre**, sitting flat.
- **A `UTM_` box for collision.** The templates use `ModelGeometry`, which
  takes the physics shape from that mesh. Without one your computer falls
  through the desk. If your exporter cannot make one, write the box on the
  `RigidBody` by hand and **do not give it a `Layers` line** - vanilla sets
  none on the dozens of boxes it hand-authors.
- **Textures at 1024 square.** Ours went from 4096 and the set dropped from
  45.6 MB to 5.7 MB.

> **The trap that eats an afternoon.** Many store models keep their meshes
> parented to empties. Delete the empties first and the children silently
> collapse onto each other - our envelope came out 3 cm wide instead of 6.2,
> with no error anywhere. Unparent with **keep transform** first.

---

## When it does not work

| What you see | Almost always |
|---|---|
| No prompt at all | **The carrier holds no entries.** The action hides itself and the log still says it registered. Give it one |
| No prompt, and there are entries | The read action is not on the same entity as the carrier. The log says so |
| Prompt only from one angle | The context radius is smaller than the object |
| Prompt vanished after you added a component | A second `ActionsManagerComponent`. The interaction system reads only one of them. Override the existing one instead of adding another |
| Two devices share their contents | They share a **profile id**. Clear it or give each its own |
| Screen stays black, everything else fine | The material is not sampling `$rendertarget`, or the wrong face got it |
| Screen is a flat grey plate, no picture | `Emissive` is set but `EmissiveMap` is not |
| Picture is stretched | Width to height does not match the aspect of the face |
| It falls through the table | No `UTM_` collision mesh survived the import |
| Cannot pick it up, no message | Item dimensions written in centimetres. They are inventory **cells** |
| Works for you, invisible to everyone else | A child entity marked **RuntimeOnly** is never created on a client. This cost us an evening of a missing laptop lid |

The `[MCF]` lines in your log are usually the whole answer: every part of the
framework writes one when it starts and another when it does something.
