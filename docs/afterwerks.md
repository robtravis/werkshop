# Afterwerks

**An After Effects style workspace, built on native Blender.** Comps, layers, a timeline with
stopwatches, effects, masks, mattes and precomps. Every layer is a normal Blender object with
normal keyframes, so a saved comp renders the same with the add-on switched off.

Switch: **Blender · Afterwerks**, at the top right of the window

> ⚠ **Beta 1, and it needs Blender 5.3 or newer.** It has been tested on a Mac only so far.
> Windows and Linux reports are very welcome.

---

## Install

1. In **Edit ▸ Preferences ▸ System**, tick **Allow Online Access**.
2. In **Edit ▸ Preferences ▸ Get Extensions ▸ Repositories ▸ + ▸ Add Remote Repository**, paste:

   ```
   https://robtravis.github.io/werkshop/index.json
   ```

3. Tick **Check for Updates on Startup** and press **Create**.
4. Find **Afterwerks** under Get Extensions and press **Install**. Updates then arrive through Blender.

---

## Your first comp

1. Click **Afterwerks** at the top right. Click **Blender** beside it to go back to your own workspace.
2. Choose **Composition ▸ New Composition**, or **Composition ▸ New from Template** for a finished design.
3. Choose **Layer ▸ New ▸ Text**, then double-click the text in the viewer and type. Press **Esc** when you're done.
4. Twirl the layer open in the timeline and click the stopwatch beside **Position** to set a keyframe.
   Move the playhead, then drag the value to set the next one.
5. Select both keyframes and choose **Animation ▸ Easy Ease**.
6. Drag an effect from **Effects & Presets** onto the layer. Its settings are in **Effect Controls**.
7. Press **Space** to play, and choose **Composition ▸ Export** for an MP4, a ProRes movie or PNG frames.

If the panels are ever missing, choose **Window ▸ Reset Panel Layout**.

---

## Labels over a 3D scene

1. Open your scene, switch to **Afterwerks** and choose **Composition ▸ Layers in This Scene**.
2. Add a text layer. It stays flat on the screen, like a title.
3. To make it follow something, open its **Parent** menu, choose **3D Object** and pick the object.
4. To place it inside the scene, turn on **Layer ▸ 3D Layer**. At 0° X Rotation it lies flat, at 90° it stands up.
5. Turn on **Layer ▸ Always in Front** if walls should never hide it.

A look such as AgX or ACES also changes label colors. **Colors**, in the bar below the viewer, decides:

| Choice | Label colors | 3D scene |
|---|---|---|
| **Standard** | As typed | No look |
| **Scene Look** | Shifted by the look | Keeps its look |
| **Exact Color** | As typed | Keeps its look |

For a heavy scene, **Composition ▸ Render 3D as Footage** renders the 3D once and puts the frames
under your layers.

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
- **Movies.** A movie that is partly see-through may not blend correctly over other layers.
- **Exact Color** has no effect while a movie layer sits over a live 3D scene.
- **Not included:** particles, physics and cloth. The Illustrator panel isn't part of this beta.

---

## License and credits

GPL-3.0-or-later. The download holds the complete Python source.

Afterwerks includes code adapted from **BlenderEffects** by Blender Everything, and the font lookup from
[ToothPaste](https://github.com/todormotion/toothpaste-for-blender) by Todor Hlebarov (Cosmonavt Ltd.).
`CREDITS.md` in the download has the details. It isn't affiliated with or endorsed by Adobe.
