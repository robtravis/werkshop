# Afterwerks

**An After Effects style workspace, built on native Blender.** Comps, layers, a timeline with
stopwatches, effects, masks, mattes and precomps. Every layer is a normal Blender object with
normal keyframes, so a saved comp renders the same with the add-on switched off.

Where to find it: the **Afterwerks** and **Drawing** tabs, beside Layout at the top of the window

> ⚠ **Beta 2, and it needs Blender 5.3 or newer.** It has been tested on a Mac only so far.
> Windows and Linux reports are very welcome.

[Release notes and what to test](afterwerks-releases.md)

---

## Install

1. In **Edit ▸ Preferences ▸ System**, tick **Allow Online Access**.
2. In **Edit ▸ Preferences ▸ Get Extensions ▸ Repositories ▸ + ▸ Add Remote Repository**, paste:

   ```
   https://robtravis.github.io/werkshop/index.json
   ```

3. Tick **Check for Updates on Startup** and press **Create**.
4. Find **Afterwerks** under Get Extensions and press **Install**. Updates then arrive through Blender.

New files open with the **Afterwerks** and **Drawing** tabs. In a file you already had, choose
**Window ▸ Add Afterwerks Workspaces**.

---

## Your first comp

1. Click the **Afterwerks** tab. Its menus appear after Blender's own.
2. Choose **Composition ▸ New Composition**, or **Composition ▸ New from Template** for a finished design.
3. Choose **Layer ▸ New ▸ Text**, then double-click the text in the viewer and type. Press **Esc** when you're done.
4. Twirl the layer open in the timeline and click the stopwatch beside **Position** to set a keyframe.
   Move the playhead, then drag the value to set the next one.
5. Select both keyframes and choose **Animation ▸ Easy Ease**.
6. Drag an effect from **Effects & Presets** onto the layer. Its settings are in **Effect Controls**.
7. Press **Space** to play, and choose **Composition ▸ Export** for an MP4, a ProRes movie or PNG frames.

The bar below the viewer holds **Draft**, **Colors** and the comp's background. To move, undock or close
a panel, use the panel's own menu. If panels are ever missing, choose
**Window ▸ Afterwerks Panels ▸ Reset Panel Layout**.

---

## Shapes and drawing

- **Shapes:** hold the shape button for Rectangle, Ellipse, Polygon, Star, Arrow and Connect. Set the fill,
  stroke and width in the bar above the viewer before you draw. Either one can be None.
- **Pen and Brush:** both make paths you can edit, keyframe and trim. The Brush has presets and an Eraser.
- **Connect:** draws a line between two layers that stays attached as they move.
- **Drawing layers:** for frame-by-frame work. The Drawing button makes one and opens the **Drawing** tab,
  which has Blender's own brushes and onion skin.

## Groups and nulls

Select layers and press **Cmd+G** to group them. A group moves, scales, fades and hides its layers together,
and its arrow folds them away. The **Null** button makes a null from the selected layers.

### Combine shapes

Select two or more shapes and click one of the overlapping-squares buttons in the bar below the viewer. The
one in use stays lit: click it again to get the separate shapes back. The small arrow holds **Minus Back**,
**Trim** and **Crop**. You can also click the two squares beside a group's name in the timeline.

- **Unite**, **Intersect** and **Exclude** work as in Illustrator's Pathfinder.
- **Minus Front** cuts the upper shapes out of the bottom one. **Minus Back** cuts the lower shapes out of
  the top one.
- **Trim** cuts away what is hidden behind other shapes. **Crop** uses the top shape to frame the ones below
  it. In both, every shape keeps its own color.
- **Normal** brings the separate shapes back.

The shapes stay as layers inside the group, so you can move, animate or reorder them and the result follows.
Fill, stroke, opacity and effects belong to the group. Only 2D shape, solid and text layers can go in one.

**Divide**, the button beside the row, cuts shapes apart where they overlap and makes a layer from each piece, so every
piece can move on its own. An open path with no fill cuts like a knife. The originals stay in the comp, hidden.

### Edit inside a group

Double-click a group in the viewer to work inside it. A bar across the top shows where you are, and a dashed
frame surrounds the group. Nothing outside it can be clicked in the viewer, and shapes that only cut are
outlined. Double-click again to go into a group within it, or to see a path's points.

What you draw or paste goes into the group. Press **Esc** to step out one level, or click the arrow or a
name in the bar. None of this shows in playback or renders.

## Copies and falloffs

Drag **Cloner** onto a layer to copy it onto a grid, circle or path. In **Effect Controls**, choose
**Add Falloff** to make a shape that changes the copies it touches: their position, scale, angle, opacity or
color. Move or keyframe it like any layer.

---

## Labels over a 3D scene

1. Open your scene, switch to **Afterwerks** and choose **Composition ▸ Layers in This Scene**.
2. Add a text layer. It stays flat on the screen, like a title.
3. To make it follow something, open its **Parent** menu, choose **3D Object** and pick the object.
4. To place it inside the scene, turn on **Layer ▸ 3D Layer**. At 0° X Rotation it lies flat, at 90° it stands up.
5. Turn on **Layer ▸ Always in Front** if walls should never hide it.
6. To animate one of your 3D objects from the timeline, click **+ 3D Object** below it and pick the object.

A look such as AgX or ACES also changes label colors. **Colors**, in the bar below the viewer, decides:

| Choice | Label colors | 3D scene |
|---|---|---|
| **Standard** | As typed | No look |
| **Scene Look** | Shifted by the look | Keeps its look |
| **Exact Color** | As typed | Keeps its look |

For a heavy scene, **Composition ▸ Render 3D as Footage** renders the 3D once and puts the frames
under your layers.

---

## Artwork from Illustrator

A panel in Illustrator sends artwork straight into the open comp, in the same position it had on
the artboard. It's a separate install, for Illustrator 2022 or later.

**[Download the Illustrator panel 1.0.0](../illustrator/Afterwerks-Illustrator-1.0.0.zxp)**

### Install the panel

1. Install Afterwerks in Blender first.
2. Open the downloaded `.zxp` file with a free installer such as **ZXP Installer**. If it warns that the
   publisher isn't verified, choose to install anyway.
3. Quit Illustrator and open it again.

If the installer doesn't work, change the file's ending from `.zxp` to `.zip` and unzip it into a folder
named `Afterwerks`. Put that folder here, then restart Illustrator:

- **Mac:** `~/Library/Application Support/Adobe/CEP/extensions`
- **Windows:** `%APPDATA%\Adobe\CEP\extensions`

### Send artwork to Blender

1. In Blender, open a comp in the **Afterwerks** tab and leave it open.
2. In Illustrator, choose **Window ▸ Extensions ▸ Afterwerks**.
3. Select some artwork and click the main button. Hold it for **Split into layers** or **Combine as one layer**.

The other two buttons make a comp the size of the active artboard, and send every visible layer at once.
The panel also lists your layers: click the arrow beside one to send just that layer. Sending the same
artwork again updates its layer in Blender.

Gradients arrive as a single color, dashed lines arrive solid, and clipping masks are ignored.

The panel hasn't changed since beta 1, so there's no need to reinstall it. It has only been tested on a Mac so far.

---

## Artwork from Affinity

Three scripts send artwork from Affinity straight into the open comp, in the same position it had on
the artboard. They need the current Affinity app, version 3.3 or later, not Affinity Designer 2.

### Set it up once

1. In Affinity, open **Settings ▸ Scripting** and turn on **Enable Affinity Scripting**.
2. In Blender, choose **Layer ▸ New ▸ Add Scripts to Affinity**. Affinity opens and adds them.
3. In Affinity, choose **Window ▸ Scripting ▸ Scripts Library** and dock the panel where you like.

### Send artwork to Blender

1. In Blender, open a comp in the **Afterwerks** tab and leave it open.
2. In Affinity, select some artwork.
3. In the Scripts Library, run one of these:
   - **Push to Afterwerks Vector** makes one layer per selected object. Shapes and text stay editable, and
     pixel layers and embedded images arrive as image layers.
   - **Push to Afterwerks Vector, Split Groups** gives each object inside a group its own layer.
   - **Push to Afterwerks Pixel** sends everything as images that look the way Affinity draws them,
     layer effects and masks included. Use it when the look matters more than editing the shapes.

The first time you run each script, Affinity warns that it isn't trusted. Choose **Trust & Run**.

Sending the same artwork again updates its layer in Blender. To make that work, each object gets a small
hidden tag, so Affinity will ask you to save the document.

The scripts have network access so they can reach Blender. They only talk to Blender on your own computer.

Images are stored inside your .blend file. They arrive at the document's resolution, converted to 8-bit sRGB color, so
scaling one up a lot softens it.

In vector art, gradients arrive as a single color, dashed lines arrive solid, strokes are centered on the
path, and layer effects and masks are left out. Blend modes are never sent, so set them in Afterwerks. An
adjustment layer on its own can't be sent. It has only been tested on a Mac so far.

---

## Shortcuts

Most match After Effects. On Windows, use Ctrl for Cmd and Alt for Option. Keep the mouse over the
timeline, or over the viewer for the tools.

| Action | Keys |
|---|---|
| Position, Scale, Rotation, Opacity, Anchor Point | P, S, R, T, A (add Shift to show more than one) |
| Show animated properties | U |
| Easy Ease | F9 |
| Previous or next keyframe | J, K |
| Move the layer's start or end to the playhead | [ or ] |
| Trim the layer's start or end to the playhead | Option+[ or Option+] |
| Group, ungroup | Cmd+G, Cmd+Shift+G |
| Select a range, add or remove one layer | Shift+click, Cmd+click |
| Kern the letters beside the cursor, while typing | Option+Left or Option+Right |
| Duplicate, split | Cmd+D, Cmd+Shift+D |
| New solid, new mask | Cmd+Y, Cmd+Shift+N |
| Pre-compose | Cmd+Shift+C |
| Composition Settings, Export | Cmd+K, Cmd+M |
| Selection, Hand, Zoom, Rotation, Anchor Point | V, H, Z, W, Y |
| Shapes, Pen, Text, Brush | Q, G, Cmd+T, Cmd+B |

---

## Known limits

- **Speed.** Heavy comps don't play in real time, above all over a 3D scene. Turn on **Draft** below the
  viewer while you animate. Renders are not affected.
- **3D comps inside other comps.** Until you click **Render Precomp** on that layer, only its flat
  layers show.
- **Normal groups** fade each layer on its own, so overlapping layers show through each other. Pre-compose them
  for a flat fade.
- **Cloner.** Every copy shows the same moment of the layer's own animation.
- **Movies.** A movie that is partly see-through may not blend correctly over other layers.
- **Exact Color** has no effect while a movie layer sits over a live 3D scene.
- **Not included:** particles, physics and cloth.

---

## License and credits

GPL-3.0-or-later. The download holds the complete Python source.

Afterwerks includes code adapted from **BlenderEffects** by Blender Everything, and the font lookup from
[ToothPaste](https://github.com/todormotion/toothpaste-for-blender) by Todor Hlebarov (Cosmonavt Ltd.).
`CREDITS.md` in the download has the details. It isn't affiliated with or endorsed by Adobe.
