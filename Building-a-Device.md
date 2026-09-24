# Building your own device

How to take a model — one you made, or one you bought — and turn it into
something players walk up to, read, and break into. A desktop PC, a radio set,
a wall terminal, a clipboard.

Nothing here is special to the laptop. The laptop is three components bolted to
a mesh, and you can bolt the same three to anything.

---

## The three pieces

Take the ones you want. They do not know about each other.

| Component | What it gives you | Leave it off and |
|---|---|---|
| `MCF_Intel_CarrierComponent` | Content, and a "Use" action that opens the reader | there is nothing to read |
| `MCF_Core_ScreenSurface` + `MCF_Device_ScreenComponent` | A live screen on the model itself, readable from across the room | the object still reads, just with a dark screen |
| `MCF_Devices_LockComponent` | It has to be broken into first | it opens straight away |

A desktop PC wants all three. A wall-mounted status display wants only the
middle one. A paper map wants only the first.

---

## 1. The model

Two things matter, and one of them is the whole trick.

### Give the screen face its own material

The engine draws a live UI onto a surface by resolving the special texture name
`$rendertarget`. So the monitor's glass has to be a **separate material** from
the case, and that material has to ask for the render target.

This is the laptop's, and you can copy it as-is:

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

`EmissiveMap` is the one that matters and it is the lesson that cost us a day.
`Emissive` on its own is a **flat colour laid over the whole face** — at 0.2 a
map and a blank sheet of paper came out the same grey, because a flat term
cannot carry a picture, it just veils the one underneath. `EmissiveMap` pointed
at the render target makes the screen glow with its own image and keep its
contrast, and `Emissive` becomes the brightness knob.

Turn that brightness down for anything read at arm's length. The wall board
uses 0.6, the laptop 0.5, because a lid at full strength is a torch in the
face. A CRT in a dark room probably wants less again.

### Get the geometry boring

- **Real-world scale.** Store models lie about this constantly — of the four we
  bought, the notepad arrived at 75 × 115 cm and the laptop at 3.6 cm.
- **Origin at the base centre**, model sitting flat.
- **A `UTM_` box for collision.** `RigidBody { ModelGeometry 1 }` takes the
  physics shape from the model, so if the `UTM_` mesh does not survive import,
  your PC falls through the desk.
- **Textures at 1024².** Ours went from 4096² and the whole set dropped from
  45.6 MB to 5.7 MB.

> **The trap that eats an afternoon.** Many store models keep their meshes
> parented to empties. Delete the empties first and the children silently
> collapse onto each other — our envelope came out 3 cm wide instead of 6.2,
> with no error anywhere. Unparent with **keep transform** *before* removing
> the empties.

### Note the face's aspect ratio

Measure the screen face in metres. You will need the ratio in step 2, because a
UI drawn at a different aspect arrives stretched. The wall board's face is
0.95 × 0.65 m, which is 1.46:1, which is why its surface is 1024 × 700 and not
1024 × 768.

---

## 2. The prefab

### Where each component goes

One rule, and everything follows from it:

**`MCF_Core_ScreenSurface` and `MCF_Device_ScreenComponent` go on the entity
whose mesh carries the screen material.** They are looked up on the same
entity. The carrier and the lock can sit anywhere in the prefab's tree — they
are found by walking it.

So you have a choice, and the model decides it for you:

- **Monitor and tower are one mesh** → everything goes on one entity. Simplest.
- **Monitor is its own mesh** (or you want it to move) → make it a child
  entity with the screen mesh, the surface and the screen component; the
  carrier, the lock and the read action stay on the root.

The laptop takes the second route because the lid swings. A desktop almost
certainly wants the first.

### A carried device

Inherit `Prefabs/Items/Core/Item_Base.et` and keep `InventoryItemComponent`.
Watch two things:

- `ItemDimensions` is in **grid squares, not centimetres.** We wrote a laptop
  as `36 25 3` with volume 2700, which is bigger than any container a player
  carries, and pick-up was silently refused. It is `1 1 1`, volume 1.
- The inventory thumbnail is a **live render**, not an image. Without
  `PreviewRenderAttributes` the camera uses defaults meant for a small upright
  item and a wide flat object comes out cropped. `CameraOrbitAngles` is
  *pitch, yaw, roll*.

### A static device

A desktop PC is furniture. Start from a bare `GenericEntity` — no `Item_Base`,
no `InventoryItemComponent` — with `MeshObject`, `RplComponent`, `RigidBody`
and the components you picked. That is exactly what the operations board is.

### The screen settings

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
```

| Setting | What to think about |
|---|---|
| `m_sLayout` | Leave it. It is the frame that holds the render target. |
| `m_sContentLayout` | `MCF_IntelDesktop.layout` is the laptop desktop. Use it and your PC shows the same desktop the reader shows. |
| Width / height | Must match the render target in the layout **and** your screen face's aspect. |
| Activation distance | The screen is torn down entirely past this. 10 m for a laptop, 15 m for a board you read across a room. |
| Frames per second | A still screen needs almost none. The board runs at 4. |
| Resolution scale | Below 1 turns FSR on. A big monitor can take 0.75. |

Out of range the surface **destroys** the widget tree and takes the render
target off the mesh, so an idle device costs one distance check twice a second
and nothing else. It rebuilds from data when someone comes back.

### Widen the interaction

`Item_Base` gives you a 20 cm sphere at the entity origin. That is fine for an
envelope and useless for anything desk-sized — aim at either end of a laptop
and there is no prompt at all. The laptop widens it to 0.35; a tower and
monitor want more, or a `Position` offset onto the part people will aim at.

```
ActionsManagerComponent {
 ActionContexts {
  UserActionContext { Radius 0.6 }
 }
 additionalActions {
  MCF_Intel_ReadAction { ParentContextList { "default" } ... }
 }
}
```

---

## 3. What the Game Master gets, free

Put the components on and these rows appear in the properties panel with no
extra work:

| Row | From |
|---|---|
| Read range, fade, refresh rate, sharpness | `MCF_Core_ScreenSurface` |
| Object size | any screen |
| Secured, break-in difficulty | `MCF_Devices_LockComponent` |

Content is authored live: right-click the object → **Edit device** for the
apps and messages, or **Edit intel** for plain pages. You do not have to ship
text in the prefab.

---

## When it does not work

| What you see | Almost always |
|---|---|
| Screen stays black, everything else fine | The material is not sampling `$rendertarget`, or the wrong face got it |
| Screen is a flat grey plate with no picture | `Emissive` is set but `EmissiveMap` is not |
| Picture is stretched | Surface width:height does not match the face's aspect |
| It falls through the table | The `UTM_` collision mesh did not survive import |
| Cannot pick it up, no message | `ItemDimensions` written in centimetres |
| No interaction prompt unless you stand in one spot | Action radius still at the inherited 20 cm |
| Works for you, invisible for everyone else | A child entity marked **RuntimeOnly** is never created on a client. This cost us an evening. |
| Model loads with a material error in the log | A baked reference to a `.gamemat` that does not resolve. Removing `SurfaceProperties` from the `.xob.meta` is not enough — it is inside the `.xob`, so rebuild the mesh |

If something else goes wrong, the `[MCF]` lines in your log are usually the
whole answer: every part of the framework writes one when it starts and another
when it does something.

---

## Worth knowing before you start

The laptop's own screen texture is a **placeholder baked into the model**. The
live screen you get from `MCF_Core_ScreenSurface` is drawn *over* the face, not
into the model's own texture — so do not spend time authoring a nice screen
image for your monitor. Author the face as a plain dark panel and let the
render target do the work.

And the reader interface — the one that opens when you press Use — draws a
model behind it, from `m_sPreviewPrefab`. The laptop needs a *second* prefab
there, posed open, because a preview widget renders the prefab from scratch and
would otherwise render it shut. A desktop PC has nothing to open, so it can
point at itself, or at nothing for a plain panel.
