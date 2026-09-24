# Building your own device

Take a model — one you made, one you bought — and make it something players
walk up to, read, and break into. A desktop PC, a radio set, a wall terminal,
a clipboard.

**Most of this is adding components to a prefab. No scripting, no Blender.**
There is one part that needs the model touched, and it is optional: lighting
the screen up on the model itself. Start without it.

---

## The five-minute version

You have a prefab with your model on it. Add these in the Workbench:

**1. `MCF_Intel_CarrierComponent`** — what the thing contains and how it reads.

| Field | Set it to |
|---|---|
| Device name | What the header says: "Office terminal", "Nokia 3310" |
| View | `LAPTOP` for a computer, `PHONE`, `DOCUMENT`, `NOTEPAD`, `PAPER` |
| Action verb | The word on the prompt: Use, Read, Search |
| Entries | One per page or message. Or leave empty and author it live in Game Master |

**2. `ActionsManagerComponent`** — the prompt. Add `MCF_Intel_ReadAction` to
`additionalActions` with `ParentContextList` = `default`.

It must sit on the **same entity** as the carrier. If it does not find one it
says so in the log and never shows.

While you are here, widen the context radius. The default is a 20 cm sphere at
the origin, which is fine for an envelope and useless for anything desk-sized —
aim at either end of a laptop and there is no prompt at all. The laptop uses
0.35; a tower and monitor want more.

**3. `SCR_EditableEntityComponent`** — so a Game Master can place it and
right-click it. Copy the block from any MCF prefab.

**4. `MCF_Devices_LockComponent`** — optional. Add it and the thing has to be
broken into; leave it off and it opens straight away. Two settings: secured,
and difficulty.

That is a working device. Press Use and you get the same reader the laptop
gets, with the same break-in games, and a Game Master can author its contents
live with **Edit device**. Nothing was done to the model.

The fastest way to get there: open `MCF_Intel_Laptop.et`, look at what is on
it, and copy the components onto yours.

---

## The optional part: a screen that lights up

Everything above gives you a device you *open*. This gives you a device whose
monitor is readable across the room while it sits there.

It is the only part that needs the model changed, because the engine draws a
live UI onto a surface by resolving the texture name `$rendertarget` — so the
screen face has to be its **own material**, and that material has to ask for
it.

Copy the laptop's:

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

`EmissiveMap` is the line that matters, and it is the lesson that cost a day.
`Emissive` on its own is a **flat colour over the whole face** — at 0.2 a map
and a blank sheet of paper came out the same grey, because a flat term cannot
carry a picture, it only veils the one underneath. `EmissiveMap` pointed at the
render target makes the screen glow with its own image and keep its contrast,
and `Emissive` becomes the brightness knob. Turn it down for anything read at
arm's length.

Then add two components **to the entity whose mesh carries that material**:

```
MCF_Core_ScreenSurface {
 m_sLayout        "{6A50E40BA3B95000}UI/layouts/MCF_Core/MCF_Core_Surface.layout"
 m_sContentLayout "{6A1C4F0B39E00000}UI/layouts/MCF/MCF_IntelDesktop.layout"
 m_fSurfaceWidth      1024
 m_fSurfaceHeight      640
 m_fActivationDistance  10
 m_fFadeBand             2
 m_iFramesPerSecond      6
 m_fResolutionScale    0.5
}
MCF_Device_ScreenComponent { }
```

| Setting | What to think about |
|---|---|
| `m_sLayout` | Leave it. It is the frame holding the render target. |
| `m_sContentLayout` | `MCF_IntelDesktop.layout` is the laptop desktop, so your PC shows the same desktop the reader shows |
| Width / height | Must match your screen face's **aspect ratio**, or the picture arrives stretched. The wall board's face is 0.95 × 0.65 m, so it is 1024 × 700 — not 1024 × 768 |
| Activation distance | Past this the screen is torn down entirely. 10 m for a laptop, 15 m for a board read across a room |
| Frames per second | A still screen needs almost none. The board runs at 4 |
| Resolution scale | Below 1 turns FSR on. A big monitor can take 0.75 |

**One rule about where they go.** The surface and the screen component are
looked up on the same entity, so they belong on whichever entity holds the
screen mesh. The carrier and the lock can sit anywhere in the prefab's tree —
those are found by walking it.

So: monitor and tower in one mesh, everything goes on one entity. Monitor as
its own mesh, make it a child entity with the mesh, the surface and the screen
component, and leave the carrier on the root. The laptop takes the second route
only because its lid swings; a desktop almost certainly wants the first.

> The laptop's screen texture is a **placeholder baked into the model**. The
> live screen is drawn over the face, not into the model's texture — so do not
> author a nice monitor image. Make it a plain dark panel and let the render
> target do the work.

---

## If you are importing the model too

Only relevant if the model is new. Four things:

- **Real-world scale.** Store models lie about this constantly — of four we
  bought, the notepad arrived 75 × 115 cm and the laptop 3.6 cm.
- **Origin at the base centre**, sitting flat.
- **A `UTM_` box for collision.** `RigidBody { ModelGeometry 1 }` takes the
  physics shape from the model, so if the `UTM_` mesh does not survive import,
  your PC falls through the desk.
- **Textures at 1024².** Ours went from 4096² and the set dropped from 45.6 MB
  to 5.7 MB.

> **The trap that eats an afternoon.** Many store models keep their meshes
> parented to empties. Delete the empties first and the children silently
> collapse onto each other — our envelope came out 3 cm wide instead of 6.2,
> with no error anywhere. Unparent with **keep transform** *before* removing
> the empties.

**Carried or furniture?** A desktop PC is furniture: a bare `GenericEntity`
with `MeshObject`, `RplComponent` and `RigidBody`, which is exactly what the
operations board is. Something pocketable inherits
`Prefabs/Items/Core/Item_Base.et` and keeps `InventoryItemComponent` — and
there, `ItemDimensions` is in **grid squares, not centimetres**. We wrote a
laptop as `36 25 3`, which is bigger than any container a player carries, and
pick-up was silently refused.

---

## What the Game Master gets, free

Put the components on and these appear in the properties panel:

| Row | From |
|---|---|
| Secured, break-in difficulty | `MCF_Devices_LockComponent` |
| Read range, fade, refresh rate, sharpness | `MCF_Core_ScreenSurface` |
| Object size | any screen |

Contents are authored live — right-click → **Edit device** for apps and
messages, **Edit intel** for plain pages. Nothing has to ship in the prefab.

---

## When it does not work

| What you see | Almost always |
|---|---|
| No prompt at all | The read action is not on the same entity as the carrier. The log says which |
| Prompt only from one angle | Action radius still at the inherited 20 cm |
| Screen stays black, everything else fine | The material is not sampling `$rendertarget`, or the wrong face got it |
| Screen is a flat grey plate, no picture | `Emissive` is set but `EmissiveMap` is not |
| Picture is stretched | Surface width:height does not match the face's aspect |
| It falls through the table | The `UTM_` collision mesh did not survive import |
| Cannot pick it up, no message | `ItemDimensions` written in centimetres |
| Works for you, invisible for everyone else | A child entity marked **RuntimeOnly** is never created on a client. This cost us an evening of a missing laptop lid |
| Material error in the log on load | A baked reference to a `.gamemat` that does not resolve. Removing `SurfaceProperties` from the `.xob.meta` is not enough — it is inside the `.xob`, so rebuild the mesh |

The `[MCF]` lines in your log are usually the whole answer: every part of the
framework writes one when it starts and another when it does something.
