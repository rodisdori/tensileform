# TensileForm user guide

Version 1.0.0 · Blender 5.0 or newer

<p><a href="https://rodis3d.gumroad.com/l/tensileform" style="display:inline-block;background:#0000ff;color:#ffffff;padding:12px 22px;border-radius:10px;font-weight:600;text-decoration:none;">Get TensileForm on Gumroad</a></p>

Pay what you want · Blender 5.0+ · full source (GPL)

## What TensileForm does

TensileForm shapes shells, vaults, membranes and tensile roofs in Blender, live. You draw a coarse mesh called the **cage**, choose where it is supported, and the add-on relaxes a smooth surface, the **form**, between those supports while you edit.

- Move a support and the form follows instantly.
- Set a load to make it stand up as a vault, hang as a net, or pull tight as a membrane.
- Cover the form with panels, tiles or ribs that update with it.

TensileForm is a design tool for early form-finding. It gives believable, balanced shapes quickly, but it is not structural analysis: check any real structure with an engineer.

## Requirements and installation

| Requirement | Details |
| --- | --- |
| Blender | 5.0 or newer (tested in 5.0 and 5.3) |
| Extra software | None: it uses only Blender’s own Python and NumPy |
| System | Any system Blender runs on |
| Memory | Up to about 64 MB per cage at Resolution 5; heavy panel styles need what Blender needs for meshes that size |

**Install**

1. In Blender, open Edit > Preferences > Add-ons.
2. Click the arrow at the top right and choose **Install from Disk**.
3. Pick `tensileform.py` and tick **TensileForm** in the list.
4. In the 3D Viewport, press N and open the **TensileForm** tab.

**Update to a new version:** remove the old version first (Preferences > Add-ons > TensileForm > Remove), then install the new file. If you ever used the early test version called SagForm, remove it too: both use the same internal names.

**Files and sharing:** cages, forms and panels are saved in your .blend as normal Blender data. Someone opening the file without the add-on sees the last result; nothing updates until the add-on is on.

## Quick start

Your first form takes about five minutes.

1. In the TensileForm tab, click **New > Grid**. A cage appears with its four corners anchored, and the form relaxes beneath it.
2. In the redo panel at the bottom left, try **Size**, **Density** and **Anchors** (Corners, Outer edges or None).
3. Select the cage and press Tab for Edit Mode. Select a corner point and press G, Z, then move the mouse: the form follows as you drag.
4. Press O to turn on proportional editing and drag a middle point up with G, Z. Scroll the mouse wheel while dragging to change how wide the change spreads.
5. Back in the TensileForm tab, change **Load**: positive stands the form up as a vault, negative hangs it, 0 pulls it tight.
6. Press Tab to leave Edit Mode, then open **Panels > Add Panels > Ridge Tiles**. The tiles cover the form and follow every later edit.
7. Click **Snapshot** to keep a frozen copy of the version you like.

## The cage and the form

The cage is the only thing you edit; the form is always computed from it. The cage is drawn as a cyan wireframe over a separate object called `<cage>_Form`.

**Starting shapes.** New offers Grid, Disc, Triangle, Hexagon and Star. Each starts with its corners or tips anchored.

**Your own mesh.** Select any mesh and click **Use Active Mesh as Cage**. The corners of its outer outline start anchored; a round outline gets its two farthest-apart points instead. The edges of holes stay free.

**What makes a good cage**

- Keep it coarse: a few dozen points is plenty. The form adds the detail.
- Use quads where you can. Concave faces with many sides can fold, and the tab warns you.
- Keep the surface open. Closed shapes, like a cube or a sphere, are not supported.

**Editing the cage**

- Move points in Edit Mode; the form updates as you drag. Points you anchored are supports, the others are free control points.
- Use **proportional editing (O)** for smooth changes. It moves nearby points with falloff, so a single drag lifts a whole region gently instead of making a spike.
  - Scroll the mouse wheel while dragging to change its radius.
  - Pick the falloff from the header: Smooth or Sphere for soft domes, Sharp for pointed peaks.
  - Turn on **Connected Only** (Alt+O) to affect only points joined by edges.
  - Anchored points inside the circle move too, which raises or lowers those supports.
- Lock moves to height with G, Z, and type a value for an exact height (G, Z, 3, Enter).
- Snap points to the grid or to other objects with Blender’s snapping tools to align supports.

## Supports

Supports (anchors) are the parts of the cage that hold the form; everything else hangs or stands between them. The select mode in Edit Mode decides the kind of support:

| Select mode | Support | Example |
| --- | --- | --- |
| Vertex | A point | A column or a mast |
| Edge | A line | A wall, a beam or an edge cable fixed to the ground |
| Face | A patch | A flat roof area or a slab that stays put |

Anchoring a face also anchors its edges and corners; anchoring an edge also anchors its two ends.

**Anchor and release.** Select points, edges or faces and click **Anchor** or **Release** in the Anchors and regions box. **Select Anchored** and **Select Free** pick them again later.

**Strength.** Each support has a strength from 0 to 1. At 1 it is fixed; lower values act like a spring that gives way under the load. Select anchored parts and drag the **Strength** slider, or use the menu below. Soft supports show yellow, fixed ones red.

**Height of a support.** Selected points show their height; type a value in **Height** to set them all at once.

**Shift+Alt+A menu** (Edit Mode on the cage):

- Anchor, Release
- Strength 100%, 75%, 50%, 25%
- Stiffness ×2 and ×0.5 (selected faces)
- Cable ×2 and ×0.5 (selected open edges)
- Select Anchored, Select Free

## Shaping the form

The Form box sets how the surface behaves between its supports.

| Setting | What it does |
| --- | --- |
| Load | Positive: the form stands up as a vault (compression). Negative: it hangs like a net (tension). 0: a tight membrane, like a soap film. |
| Rise | Instead of a load, type the height you want. The peak then sits that far above the lowest support; a negative value sets how far the low point hangs below the highest support. The load needed is shown as Load used. |
| Resolution | How finely the cage is subdivided, from 1 to 5 (default 2). Higher is smoother and slower; the shape stays the same. |
| Keep plan (lock XY) | On: points only move up and down, which makes dragging instant. Off: full 3D relaxation, so points can also slide sideways. |
| Bending | 0 to 1. The surface carries its slope across inner supports instead of folding sharply, and overhangs keep curving past the last support. |
| Free-edge cable | How tightly open edges are pulled in. Higher keeps edges straighter; lower lets them curve inward. |

**Bending needs a support inside the surface.** A form held only along its outline or at its corners does not change with Bending, and the tab says so. Add a point support in the middle, like a column, and Bending shapes how the surface flows over it.

**Regions.** Two local settings change parts of the form:

- **Stiffness ×** on selected faces (face select mode): stiffer areas curve less, softer areas curve more. They are tinted blue (stiffer) or red (softer).
- **Cable ×** on selected open edges (edge select mode): a stronger cable pulls that edge straighter; a weaker one lets it sag in. Cables are drawn in magenta, thicker when stronger.

**Speed.** With Bending or Keep plan off at Resolution 4 or 5, a quick draft at Resolution 3 shows while you edit. The full result follows a moment after you stop.

## Panels

Panels are separate objects that cover the form and follow it. Add them from **Panels > Add Panels**; each new one is placed beside the form along Y so you can see both. Press Alt+G on it to put it back exactly over the form.

| Style | What you get |
| --- | --- |
| Frame | A frame along the panel edges |
| Split Panels | Separate panels with an optional gap |
| Ridge Tiles | A ridged tile on every panel |
| Facet Tiles | A faceted tile on every panel |
| Ribs + Folded Tiles | Ribs along the panel edges with a folded tile on every rib face |
| Tiles From Selected Mesh | Your own mesh as the tile (select it before adding) |

The built-in tiles are kept in a collection called **TensileForm Tiles**. Edit a tile mesh and every panel using it updates. The look of each style comes from ordinary Blender modifiers on the panel object, so you can change or add modifiers freely.

**Panel settings** (select the panel object, or click its name in the Panels list):

- **Panel grid**: how many panels, from 1 (few, large) up to the cage’s Resolution. **Uncapped** allows finer grids; every level is four times the panels.
- **Flip side**: turns the panels to face the other side of the form.
- **Gap** (Split): shrinks each panel towards its centre.
- **Tile**, **Tile height**, **Offset** (1 on the surface, 0 centred, -1 below), **Orientation** (Aligned or Face order), **Rotate** (0 to 270°), **Merge** (weld tiles where their sides meet).
- **Rib thickness**, **Rib offset**, **Even**, **Relative**, **Boundary** (Ribs).
- **Smooth shading**, **Rebuild** (reads the tile again), **Detach** (makes it a plain mesh).

**Weight formulas.** The Weight field fills a vertex group called `tf_weight` with values from 0 to 1, which modifiers can use. On Split panels the Smooth modifier’s Factor sets the overall amount. Pick a preset from the arrow next to the field, or type your own:

| Write | Meaning |
| --- | --- |
| x y z | Position in metres |
| rx ry rz | Position from 0 to 1 across the panel object |
| nx ny nz | Direction of the surface (its normal) |
| slope | 0 flat, 1 vertical |
| abs sqrt sin cos tan exp log min max clip where floor, pi | Functions and π |

**What the weight does.** Each point gets a value from 0 to 1. A modifier that uses the `tf_weight` group has its full effect where the weight is 1 and no effect where it is 0. Values below 0 count as 0, and values above 1 count as 1.

- **Split Panels** come with a Smooth modifier already linked to the group: 1 means fully smoothed, 0 means the panel stays flat.
- **Frame and tile styles** fill the group too, but none of their modifiers use it yet. Add a modifier that has a Vertex Group field (Displace, Solidify, Smooth and others) and pick `tf_weight` there.
- Frame panels get one value per point. Split, tile and rib panels get one value per panel, measured at its centre, so each panel or tile is treated as a whole.

**The presets** (the arrow next to the Weight field):

| Preset | Formula | Weight 1 (full effect) | Weight 0 (no effect) |
| --- | --- | --- | --- |
| Top & Bottom | `abs(0.5-rz)*2` | The lowest and the highest parts | Halfway up |
| Rising | `rz` | The highest part | The lowest part, growing evenly with height in between |
| Facing Up | `clip(nz,0,1)` | Parts that face straight up | Vertical parts and parts that face down |
| Steep | `slope` | Vertical parts | Flat parts |
| Centre Fade | `1-clip(sqrt((rx-0.5)**2+(ry-0.5)**2)*2,0,1)` | The centre, seen from above | The middle of each side and the corners |
| Ripples | `sin(sqrt((rx-0.5)**2+(ry-0.5)**2)*pi*10)*0.5+0.5` | Rings around the centre, seen from above | The rings in between |
| Waves | `sin(rx*pi*6)*0.5+0.5` | Three soft bands running across X | The bands in between |
| Diagonal | `(rx+ry)/2` | The corner where X and Y are largest | The opposite corner, growing evenly in between |
| Stripes | `floor(rx*8)%2` | Four sharp stripes across X | The four stripes in between |

**None (no weight group)** clears the field and removes the group, so the modifiers act evenly everywhere.

**Writing your own.** Combine the variables and functions above with `+ - * /`, `**` (power) and `%` (remainder). Comparisons work too: `where(slope>0.5, 1, 0)` gives 1 on steep parts and 0 elsewhere. `rx`, `ry` and `rz` run from 0 to 1 across the panel object, whatever its size. The direction values (`nx ny nz`, `slope`) always come from the form's own surface, even with Flip side on. If a formula has a mistake, the panel settings show what is wrong (for example *formula: unknown name 'q'*) and the weights are not updated until you fix it.

**Heavy panels.** The panel settings show about how many vertices the panel will have in the viewport. Panels over 250,000 update when you stop editing instead of while you drag. To stop very heavy panels from building at all, turn on the size limit in the add-on’s preferences.

## Snapshots, copies and deleting

**Snapshot** (its own button under the Panels box, in Object Mode) makes an independent copy of the selected object, named `<name>_Snapshot_01`, `_02` and so on. It keeps the modifiers and never updates again.

- Select the form, or the cage, to copy the form. It is placed on top of the original; tick **Place to the side** in the redo panel to move it beside it.
- Select a panel object to copy that panel. Each snapshot of a panel steps one panel-width along X, so they line up side by side.

**Shift+D copies** of a form are different: they stay linked to their cage. Selecting one shows *Snapshot of \<cage> (not updated)* with **Edit Cage** and **Detach**. Detach turns it into a plain mesh. It works on panel objects too.

**Deleting**

| You delete | What happens |
| --- | --- |
| The cage | Its form and panels stay where they are, as plain meshes linked to nothing |
| The form | It comes back: every cage keeps its form |
| A panel object | It is gone; the form is unaffected (the X next to it in the Panels list does the same) |
| Everything, the tidy way | Remove TensileForm deletes the form and turns the cage back into a normal mesh; panels stay as plain meshes |

## Display, Advanced and Refresh

**What you see in the viewport**

| Colour | Meaning |
| --- | --- |
| Cyan lines | The cage |
| Red dots, lines and patches | Fixed supports |
| Yellow | Soft supports (strength below 100%) |
| Grey dots | Free cage points |
| White dots with a dark rim | Selected points in Edit Mode |
| Magenta lines | Open-edge cables: thin, normal or thick |
| Blue or red tint | Stiffer or softer regions |
| Blue to orange surface | Height of the form, with a legend at the bottom left |

Labels show the height of raised or soft supports, of selected points and of the peak, plus cable and stiffness values.

**Display box** (click its header to fold it): **Height colours**, **Labels**, and **Result selectable**. With Result selectable off, clicks always land on the cage.

**Advanced box**

- **Exact supports**: on, the form passes exactly through anchored points, edges and faces. Off, it only approaches the cage, like a Bezier control polygon.
- **Max iterations**: a limit for the solver. Raise it only if the status line says the result did not converge.
- **Live**: off stops updates while you edit; click Refresh to update by hand.
- The add-on’s version number.

**Status and Refresh** are on the very last line of the tab. The status shows how long the last update took, or Ready. **Refresh** recomputes the form and rebuilds all its panels. Use it whenever the form or a panel stops following.

## Add-on preferences

Open Edit > Preferences > Add-ons and expand TensileForm. The page holds:

- **How to use**: the six steps of the quick start and the Shift+Alt+A shortcut.
- **Weight formulas**: the variables, functions and examples from the Panels section.
- **Panel size limit**: off by default, so every panel is built however heavy. Turn it on to stop panels above the limit (1,000,000 vertices unless you change it) from building; they then say so in their settings. Raise the limit or turn it off to build them.
- **User Guide** and **Report a Problem** buttons, which open this guide and the issues page on GitHub.

## Workflow tips

1. **Supports first, shape second.** Place and anchor the supports, then shape the free points. The form depends far more on where it is held than on the free points.
2. **Shape with proportional editing.** Turn on O before lifting free points. One drag with a wide radius gives a smooth dome or saddle; several small drags give a lumpy cage. Keep the radius small near supports you don’t want to move.
3. **Work at Resolution 2 or 3, finish at 4 or 5.** Low resolution keeps every drag instant. Raise it at the end for the final surface.
4. **Use Rise for an exact height.** Switch Load to Rise and type the peak height you need instead of hunting for a load value.
5. **Add panels late.** Heavy tile styles slow down every update. Add them once the form is settled, or keep the Panel grid low while you design.
6. **Snapshot your options.** Take a snapshot of each version you like, step it aside, and compare them before choosing.
7. **Make your own tile.** Model a small tile mesh (flat in X and Y, height in Z), select it, then the cage, and choose Add Panels > Tiles From Selected Mesh. Edges you mark as seams in the tile are dissolved, which joins the faces on either side.
8. **Finish with normal Blender tools.** Panels are regular objects with ordinary modifiers. Add materials, a Bevel modifier or change Solidify thickness as you would on any mesh. Apply the modifiers or Detach when you want a fixed result for export.

## Troubleshooting and limits

| You see | What to do |
| --- | --- |
| No anchors: anchor some cage vertices, edges or faces | Nothing holds the form yet. Anchor at least one point, edge or face. |
| The cage needs faces | The mesh is only points or edges. Fill it with faces. |
| Closed shape, not supported | Delete one face to open the surface. |
| Part(s) without anchors kept as drawn | A separate piece of the cage has no support. Anchor something on it or join it to the rest. |
| Folded faces, split concave n-gons into quads | Split the faces with many sides into quads (select two opposite corners of a face and press J to cut it). |
| Rise not reachable with these anchors | The supports can’t give that height. Lower the Rise or move the supports. |
| Bending needs a support inside the surface | Add a point support inside the outline; see Shaping the form. |
| Not converged, raise Max iterations | Raise Max iterations in Advanced, or lower the Resolution. |
| Not built: about … vertices, over your limit | The panel is above the size limit in preferences. Lower the Panel grid, or raise or turn off the limit. |

**The form or a panel stops following.** Click **Refresh** at the bottom of the tab. If **Live** in Advanced is off, updates only happen when you click Refresh.

**The form does not change with Bending.** Bending only works around supports inside the surface; see Shaping the form.

**Blender pauses for a few seconds.** The first update with Bending, or with Keep plan off, at Resolution 5 can take a few seconds on a large cage. Work at a lower resolution and raise it at the end.

**A panel updates only after I stop dragging.** Panels above about 250,000 viewport vertices update when you pause, to keep dragging smooth.

**Limits**

- Closed surfaces are not supported.
- The result is an approximate, balanced shape for design. It is not structural analysis.

**Reporting a problem.** Use Report a Problem in the add-on preferences. Include your Blender version, the add-on version (shown in Advanced) and any red TensileForm lines from the System Console (Window > Toggle System Console on Windows).

## Shortcuts and quick reference

| Keys | Where | Does |
| --- | --- | --- |
| N | 3D Viewport | Shows the sidebar with the TensileForm tab |
| Tab | Cage selected | Enters or leaves Edit Mode |
| 1, 2, 3 | Edit Mode | Vertex, edge or face select mode: point, line or patch supports |
| Shift+Alt+A | Edit Mode | TensileForm menu: anchor, release, strength, stiffness, cable, select |
| O | Edit Mode | Proportional editing on or off |
| Mouse wheel while dragging | Proportional editing | Changes the radius of the change |
| Alt+O | Edit Mode | Connected Only for proportional editing |
| G, Z | Edit Mode | Moves points up and down only |
| G, Z, a number, Enter | Edit Mode | Moves points by an exact height |
| Alt+G | Object Mode | Puts a moved panel back over the form |
| Shift+D | Object Mode | Copies the form as a linked copy (see Snapshots) |

| Default | Value |
| --- | --- |
| Anchors on a new shape | Corners |
| Load | 0.25 (a gentle vault) |
| Resolution | 2 |
| Keep plan | On |
| Bending | 0 |
| Free-edge cable | 3 |
| Tile orientation | Aligned |
| Panel size limit | Off |

---

Don't have TensileForm yet? [Get it on Gumroad](https://rodis3d.gumroad.com/l/tensileform) (pay what you want).
