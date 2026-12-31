# Afterwerks release notes

[← back to Afterwerks](afterwerks.md)

---

## 1.0.0-beta.3

- **Affinity:** send vector art and pixel layers straight from Affinity into your comp. See
  [Artwork from Affinity](afterwerks.md#artwork-from-affinity).
- New comps are 24 fps and 10 seconds long.
- The guide shortcuts now only work in the Afterwerks tab, like the rest.

---

## 1.0.0-beta.2

**Updating:** **Edit ▸ Preferences ▸ Get Extensions ▸ Check for Updates**, then restart Blender.

> ⚠ **Save a copy of any project you're in the middle of before you update.** Beta 1 files open in beta 2 and
> are upgraded as they load. Going back to beta 1 afterwards isn't supported.

### The workspace

- Afterwerks is now a normal workspace tab, with a second one called **Drawing**. New files get both.
- Panels use your Blender theme and sit in Blender's own headers.
- Property rows have keyframe arrows, and Shift+click and Cmd+click select layers as in After Effects.
- Two comps can be open at once, each in its own window.
- Comps can have a background color or a transparent background, set from the bar below the viewer.

### New tools

- **Cloner** with grid, circle and path layouts, and falloffs you drag around the viewer
- **Layer groups** that fold, fade, hide and nest
- **Edit inside a group:** double-click a group in the viewer to work inside it, and press Esc to step out
- **Divide:** cut overlapping shapes into pieces, each on its own layer
- **Boolean groups:** Unite, Minus Front, Minus Back, Intersect, Exclude, Trim or Crop the shapes in a group. They stay live
  layers, and you can switch back at any time. This replaces Merge Paths, and merged layers in old comps open
  as boolean groups.
- **3D objects in the timeline**, with keyframes, In and Out
- **Drawing layers** for frame-by-frame work with Blender's brushes
- **Stagger**, with a handle on the timeline
- **One Brush** with taper, presets and an Eraser
- **Arrow** and **Connect** tools, with line ends and Draw On
- **Null** button that makes a null from the selected layers, and nulls for single path points
- **Split Into Layers**, **Merge Into One Layer** and **Convert to Bezier Path**
- **Kerning** for single letters, plus the font's own kerning, and backgrounds behind text
- **No Fill** and **No Stroke**, with colors you can set before you draw
- **Layers from Video Edit**, which brings a cut from Blender's sequencer in as trimmed layers
- **New effects:** Wide Glow, Long Shadow, Motion Tile, Halftone and Lens Flare

### Faster

- Layers outside their In and Out are skipped. In a test with 100 text layers and 10 on screen, the time to
  update a frame dropped from 46 ms to 7 ms.
- Text on screen updates much faster with most fonts. Fonts whose letters are built from overlapping shapes,
  such as Inter, gain less.
- Editing is quicker in comps with many layers.

---

## What to test

Any of these helps. Windows matters most, because nobody has tried it there yet.

1. **Start to finish:** make a comp, animate a few layers, save, reopen and export an MP4.
2. **An old file:** open a beta 1 comp and check that it looks the same.
3. **Mouse work:** drag falloffs, drag layers into and out of groups, and drag bars and keyframes.
4. **Playback:** does it stay smooth, and does anything flicker?
5. **Your own 3D scene:** choose **Composition ▸ Layers in This Scene** and add labels.
6. **Drawing:** make a Drawing layer, ideally with a tablet.

### Reporting a problem

Please include:

- your system and Blender version
- what you did, what you expected and what happened
- a screenshot, and the `.blend` file if you can share it
- any red error text. On Windows it's in **Window ▸ Toggle System Console**. On a Mac, start Blender from
  Terminal to see it.
