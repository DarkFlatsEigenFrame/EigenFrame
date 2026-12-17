---
title: How do I combine my L, R, G and B masters into a color image?
description: "Linear processing: choose four masters, place background points, crop, compare RGB, LRGB and Super LRGB, read the noise, and export a linear color XISF."
sidebar:
  label: Linear processing
---

# How do I combine my L, R, G and B masters into a color image?

**Linear processing** combines one stacked master per filter, L, R, G and B, into a linear color image. It builds three versions, **RGB**, **LRGB** and **Super LRGB**, shows them at one shared stretch with a noise readout, and exports the one you choose as a cropped, linear three-channel XISF.

> **Screenshot:** Linear processing on M 78, Super LRGB on the canvas, the panel showing Inputs, View and Background.

## Opening it

A target's **Overview** tab carries a **Color** section once the target has a Light master for each of L, R, G and B, matched by filter name: `L`, `Lum` or `Luminance` for L, `R` or `Red` for R, `G` or `Green` for G, and `B` or `Blue` for B. The section holds one row, **LRGB**:

- The image is the thumbnail of the latest export, or **not exported yet**.
- Beside it, the latest export's version and date, for example **Super LRGB · Dec 13**.
- The link opens the page: **Compose →** the first time, **Open →** after that, and **Compare new L →** when a newer stack of one of the inputs exists (see [a newer stack](#a-newer-stack)).

Clicking the image opens the page too, as does an export's row in the Activity tray. The page fills the screen over the target, titled with the object name and **Linear processing**: the canvas on the left, the panel on the right, and the mode control in the toolbar. **✕** closes it. **Escape** steps back one level at a time, then closes it; see [keyboard shortcuts](../reference/keyboard-shortcuts.md).

> **Screenshot:** The Overview tab of M 78 with the Color section's LRGB row under Filters.

## Inputs

The **Inputs** section holds one card per role, **L**, **R**, **G** and **B**. Each card shows the master's filter and a picker whose text describes the master, for example `23.0h · 230 frames · stacked Dec 12`, or `23.0h · imported` for a master built outside EigenFrame. The picker lists the masters of the role's own filter first, newest first, then every other Light master of the target under **Other masters**. Any master can fill any role. When some of the master's lights have since been assigned a different flat, a ⚠ on the card says how many, for example **3 of 40 lights have a different flat since this stack.**

A role with no choice of yours takes the master the latest export used for it, or else the newest master of its filter. Once a master fills a role, it stays there until you choose another. A role with no master reads **No master for this filter**.

The four masters must be stacked against the same [alignment reference](./choose-an-alignment-reference.md) and share one image size. A card whose master does not shows ⚠; hover it for the reason:

- **Stacked against a different reference. Restack it to use it here.**
- **Different image size from the other masters.**
- **Can't read this file**, when the master's pixels cannot be read.
- **This master was rejected or deleted. Choose another.**

When the four masters cannot be combined, a line says **These masters cannot be combined.**

When all four masters share a reference other than the target's current one, a line says **These masters use a different alignment reference. Restack them to use the current one.** The page still works on them as they are.

The canvas and the rest of the panel appear once all four cards hold a usable master. Your choices are saved with the target.

The eye on each card, **Show alone**, shows that master by itself in gray.

### A newer stack

When a role's filter has a master stacked after the one in use, its card adds a muted line, for example **Newer stack · Dec 20 · 25.1h**, with **Compare** and **Use**.

**Compare** shows the composition with the newer master in that role, without changing anything saved. The card reads **Comparing L from Dec 20** with **Use** and **Stop comparing**, the canvas carries the same words in its corner, and the noise readout and the Background numbers are the comparison's. Hold the flip button or **Space** to see the composition with the master in use; the button names it, for example **Flip to Super LRGB · L from Dec 12**. When both masters were stacked the same day, the time is added, for example **L from Dec 20, 21:14**. Release to return to the comparison. To export, stop comparing first.

**Use** puts the newer master into the role and keeps everything else: points, crop, stretch, white balance and weights.

When the newer master was stacked against a different reference, its line carries the ⚠ **Stacked against a different reference. Restack it to use it here.**

**Compare new L →** on the Overview row opens the page with that comparison already running.

## Modes

The toolbar holds three modes, **View**, **Crop** and **Background**. The page opens in **Background** on a target with no points, and in **View** otherwise.

| Mode | The canvas shows | You can |
|---|---|---|
| **View** | The crop, as the whole image | Pan and zoom |
| **Crop** | The whole image, dimmed outside the crop | Drag the crop's corners and edges |
| **Background** | The whole image, dimmed outside the crop | Add, move and remove background points |

## Background points

Each master's background is set from points you place across the frame, in **Background** mode. Click the image to add a point. Drag a ring to move it. Select a ring and press **Delete** or **Backspace**, or right-click it, to remove it. A ring is drawn at the size of the sky box it samples in every master.

Until you place a point, the darkest sky common to all four masters sets each master's background level, and an amber line asks you to **Place background points across the frame.**

The number of usable points decides the shape of each background:

| Usable points | Background |
|---|---|
| 1 to 4 | One level across the frame |
| 5 to 9 | A tilt |
| 10 or more | A curved gradient |

With points placed but too few for a tilt, a line suggests **Add points across the frame to fit a gradient.** Points in a straight line, or one point far from the rest, hold the background at a simpler shape, and a line says which: **Points too close together for a gradient. Spread them across the frame.** or **One point stands alone. Add points near it.**

A ring marks a point that does not fit:

- **Amber ring with ⚠.** The point disagrees with the background the other points describe. Hover the ⚠: **Brighter than the background the other points describe. Move it away from bright objects.** usually means it sits on faint nebulosity or a star halo; **Does not fit the background the other points describe.** covers the rest.
- **Dashed, muted ring.** **Too little sky here. Move it.** Most of the box falls outside the area all four masters cover, or on clipped stars.

Points are saved with the target and belong to the alignment reference the masters were stacked against. **Points placed on another reference are not shown.** appears when the target holds points for a different one.

### Gradient

Once the background is a tilt or a curved gradient, the **Background** section holds a **Gradient** switch and a table. Turn **Gradient** off to replace each master's background by its single level, to see what the gradient takes out. To export, turn it back on. The table gives each master's **Range (DN)**, how far its background rises and falls across the crop.

## Crop

The crop starts on the largest area all four masters cover. In **Crop** mode, drag its corners or edges to change it; it is saved when you let go. **Reset crop** returns it to the start. The **Crop** section gives its size in pixels.

In **View** mode the canvas shows the crop as the whole image. The stretch histogram and the export read the crop alone in every mode. When part of the crop has fewer frames behind it than the rest, a ⚠ appears on the **Crop** mode and in the **Crop** section: **Part of the crop has fewer frames behind it.**

## Views

The **View** section holds two rows of views:

- **RGB**, **LRGB**, **Super LRGB**: the color image built from R, G and B alone, with L applied as luminance, and with the super luminance applied.
- **L**, **RGB luminance**, **Super luminance**, **L - RGB luminance**: the luminances in gray, and the difference between L and the RGB luminance.

**Show alone** on an input card adds the single masters **R**, **G** and **B** to these.

A [super luminance](../reference/glossary.md#super-luminance) is a weighted combination of all four masters, with more signal to noise than L alone. In LRGB and Super LRGB, star cores bright enough to clip take their color from the RGB image.

The page opens on **Super LRGB** when the target has points, and on **L** when it has none.

### Flipping

The button under the views names what the flip shows, for example **Flip to LRGB**. Hold it, or hold **Space**, to show that state; release to return. **Space** does nothing while a text field, a picker, a switch or **Per channel** has focus. While the flip is held, the canvas names what it shows in its corner.

By default the flip goes to **LRGB** in the color row and to **L** in the gray row, and from those views to **Super LRGB** and **Super luminance**. The pin button beside it, **Pin**, makes what is on screen the flip's other side: the view and whether **Gradient** is on. It shows while the screen differs from the pin. A dot marks the view the flip goes to in its row, and when the pin differs in more than the view, the button says so, for example **Flip to LRGB · gradient off**.

Some useful pins:

| To compare | Pin | Then show |
|---|---|---|
| RGB against LRGB | RGB | LRGB |
| One master against another | R, with **Show alone** | G, with **Show alone** |
| The gradient on and off | Gradient off | Gradient on |

The flip keeps the stretch of the state on screen, so a difference in brightness between the two shows as it is.

### Side by side

**Side by side** in the **View** section opens a second pane beside the first, showing the view the flip goes to, with its own view picker in the pane's bar. The two panes pan and zoom together. Points, the crop handles and the flip stay on the left pane. **Full-resolution detail** in either pane's bar fetches native tiles for both.

## White balance

**White balance** holds the R, G and B multipliers. By default, equal signal in R, G and B is white. Type a multiplier and press Enter, or leave the field, to apply it.

**Set from stars** sets the multipliers from the field stars the four masters share; hover it for the star multipliers and the stars' R/B ratio before you apply them. A ⚠ beside it warns when **The field stars are much redder than white. Balancing on them turns the image blue.** With **Too few matched stars.** the button is unavailable.

Multipliers you set are saved with the target, and **Reset** returns them to the default. A target with no multipliers of its own uses the ones most recently set by **Set from stars** on another target of the same rig.

## Super luminance weights

**Super luminance weights** shows the weight of R, G and B relative to L, which stays at 1. The defaults give the best signal to noise the four masters allow. Type a weight to change it, and **Reset** returns to the defaults; when the result falls below the best, a line reads, for example, **96% of the best signal to noise**.

Turn on **Color-exact** for weights that never change the brightness of a color.

## Noise

The **Noise** table reads **L**, **RGB luminance** and **Super luminance**:

- **Noise (DN)**, measured on the background boxes.
- **vs L**, each luminance's signal to noise over the L master's, measured. **Super luminance** at **1.36** carries 1.36 times the signal to noise of L. Hover a figure for **Predicted**, the same ratio worked out from each master's own noise, as if the masters shared nothing.

**Per channel** under the table opens a second one with the R, G and B noise of each color view. In both tables, and in the Background table, the row of the view on screen is highlighted.

## Stretch

One stretch applies to every view. It is anchored on the L master, so the screen opens looking like the L master does in the image viewer, and a view with less noise looks less noisy. The histogram reads the crop, and its controls work as they do in the [image viewer](../inspect/stretch-and-histogram.md). The stretch starts from the rig's saved stretch, and changes made here are saved with the target, never to the rig.

**Linked** is on by default. Turn it off to stretch each channel of a color view on its own noise; the gray views keep the linked stretch.

## Exporting

**Export** at the foot of the panel names the color view it writes, for example **Export Super LRGB**: the last of **RGB**, **LRGB** or **Super LRGB** you picked, **Super LRGB** until you pick one. It writes the crop as a linear three-channel XISF and records in its header the four source masters, the background points, the white balance, the weights and the crop.

The file is saved where the rig's Light stacks go, through the Light template on [Stack Outputs](./where-stacks-are-saved.md), with the view name, `RGB`, `LRGB` or `SuperLRGB`, in place of the filter. With the default template, a Super LRGB export of M 78 lands in `EigenFrame/Integrations/M 78/` as `M 78_SuperLRGB_` followed by the most recent session date among the four masters, for example `M 78_SuperLRGB_20261202.xisf`, the same date the masters carry in their own names. A later export with the same name gets `_2`, `_3` and so on.

The export runs in the background as a row in the Activity tray, where **Stop** cancels it and leaves no file behind. When it finishes, the file appears under **Exports** in the panel with its name and date.

### The target's thumbnail

**Set as target thumbnail** on an export's row makes that export the target's thumbnail on the Targets list; a ✓ then marks the row. **Change card thumbnail** on the target page lists the target's exports ahead of its frames, so you can pick another or clear the choice there.

## Related

- [Integrate aligned frames](./integrate-aligned-frames.md)
- [What is the alignment reference and how do I change it?](./choose-an-alignment-reference.md)
- [Stretch and histogram](../inspect/stretch-and-histogram.md)
- [Where stacks are saved](./where-stacks-are-saved.md)
- [Keyboard shortcuts](../reference/keyboard-shortcuts.md)
- [Glossary](../reference/glossary.md)
