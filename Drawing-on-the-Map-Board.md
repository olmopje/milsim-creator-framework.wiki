# Drawing on the map board

MCF's map board is a physical board in the world that renders the mission map
onto a panel, at a zoom and position everybody standing at it shares. If your
mod draws things on the map, you can draw them on the board too.

This page is for mod makers. Nothing here is needed to *use* the board.

## Why your markers are not on it already

The board is not an open map. It drives a map entity and paints onto a canvas
inside a render target, so widgets parented to the map frame -- which is how
vanilla draws markers, and how most marker mods draw theirs -- never arrive.

The board reads marker **data** out of `SCR_MapMarkerManagerComponent` and
draws it itself. So:

- If your mod adds icons or colours to vanilla's marker config, **your markers
  are already on the board.** Nothing to do.
- If your mod adds markers through `InsertStaticMarker` or
  `InsertDynamicMarker`, **they are already on the board** too -- with your
  icon if the board can resolve one, and with a plain dot if it cannot.
- If your mod has its own system -- its own replication, its own widgets --
  the board cannot see it at all. That is what the rest of this page is for.

## Three steps

### 1. Write a painter

```c
class MyMod_BoardPainter : MCF_Map_BoardPainter
{
	override string Name()
	{
		return "MyMod graphics";
	}

	override void Paint(notnull MCF_Map_BoardBrush brush, IEntity board)
	{
		foreach (MyMod_Graphic graphic : MyMod_Graphics.All())
		{
			vector at;
			if (!brush.Place(graphic.m_fWorldX, graphic.m_fWorldZ, at))
				continue;

			brush.Icon(graphic.m_sImageset, graphic.m_sQuad, at, brush.Size(), graphic.m_Colour);
			brush.Label(graphic.m_sName, at, brush.Size() * 0.7, graphic.m_Colour);
		}
	}
}
```

### 2. Register it once

Anywhere your mod initialises -- a modded game mode, a component's
`OnPostInit`, your own boot class:

```c
MCF_Map_BoardOverlay.Register(new MyMod_BoardPainter());
```

That is the whole hookup. Every board in the mission now calls your painter,
and boards placed later pick it up on their own.

### 3. Ship it as a compatibility addon

Enforce has no optional references: code that names `MCF_Map_BoardPainter`
only compiles when MCF is loaded. So do not put the painter in your own mod
and do not make your mod depend on MCF.

Put it in a small addon of its own -- your mod plus MCF Intelligence as its
two dependencies, and nothing in it but the painter and the `Register` call.
People who run both install that; everybody else is unaffected, and neither
mod carries the other.

If MCF later moves the hook, that addon is the only thing that needs a new
version.

## What the brush gives you

| Call | What it does |
|---|---|
| `Place(worldX, worldZ, at)` | A world position in board pixels. **False means do not draw it** -- the board cannot place it. |
| `Size()` | The size the board wants an icon drawn at, right now. |
| `PixelsPerMetre()` | The board's current zoom, if you need real distances. |
| `ViewerDistance()` | How far the nearest viewer is standing, in metres. |
| `Icon(imageset, quad, at, size, colour, rotation)` | One icon, outlined. |
| `Stroke(points, colour, width, closed)` | A line through `x, y, x, y ...` in board pixels. |
| `Fill(points, colour)` | A filled shape, same flat array. |
| `Dot(at, radius, colour)` | A disc with a dark ring. |
| `Label(text, at, size, colour)` | Text, written twice so it survives the map underneath. |
| `HasRoom()` / `Drawn()` | Whether you have allowance left, and how much you have used. |

## Five things worth knowing

**Scale with `Size()`, never with a number of your own.** A board is drawn in
board pixels and looked at in screen pixels, and the two part company the
moment somebody steps back: twenty-eight pixels of a thousand is a fifth of a
grid square up close and a speck from across a room. `Size()` already grows
with the viewer's distance.

**Everything needs an outline.** A marker on a map is read against grass, sea,
road and contour lines at once, and no single colour survives all four. The
brush outlines icons and doubles up text for you; if you draw your own lines,
draw the dark pass first.

**`Paint` is not the place to do work.** It runs ten times a second per board
at rest, forty while somebody is driving the board's view. Read state
something else keeps. Do not search the world, do not allocate more than you
must.

**Draw only what this player may see.** A board shows one viewer's own truth
-- that is why MCF needs no permission code for markers, because a marker
belonging to another faction was dropped before the board ever saw it. If this
player should not know something, do not draw it.

**There is a limit of 2000 drawing commands per painter per redraw.** Past it
the brush quietly refuses and the board says once in the log which painter was
cut short. It is not there to be stingy -- it is there so that one mod cannot
make every board in a mission stutter with nobody able to tell whose fault it
is. A line is capped at 400 vertices by the engine, so a long stroke is
several calls.

## When the board is not drawn

A board draws nothing while the viewer is too far away, and nothing at all on
a dedicated server. Your painter simply is not called. Do not keep state in it
that something else depends on.

## Something the brush cannot do?

Say so. The interface is deliberately small and it is easier to add a call
than to take one away. Open an issue on the MCF repository with what you are
trying to draw.
