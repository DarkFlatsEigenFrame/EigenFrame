---
title: How do I stack?
description: Opening the stacking lab, dialing settings against a single-tile preview, the mixed-flat opt-in, watching progress, and where the finished Light master lands.
---

# How do I stack?

Stacking runs from the target's filter tab, once [alignment](./evaluate-alignment.md) has produced a reference plus at least one Accepted or Aligned frame. Until then **Integrate aligned frames** is unavailable, and before any frame in the filter has been screened, **Evaluate alignment to stack.** sits above it.

Press **Integrate aligned frames**. While a stack of the filter runs, the button reads **Stacking · Open the lab**, and once the filter has a stacked master, **Stacked ✓ · Open the lab**. The stacking lab fills the screen over the target page, titled with the object, the filter and **Stacking lab**: the single-tile lab on the left, a panel on the right with four tabs, **Settings**, **Ranking**, **Flats** and **Stacks**, and **Integrate N frames** at the foot of the panel. **✕**, Escape or Back closes it. A reload keeps it open.

> **Screenshot:** The stacking lab filling the screen, with the tile preview, the band under it, and the panel's Settings tab.

## The Settings tab

The preset control sits at the top. Under it: normalization, rejection method and its sigma parameters, output pedestal, quality weighting (importance weights, **Weight floor**, **Reference frames**, **Localized quality weighting**), and pixel repair last. [Rejection and normalization](./rejection-and-normalization.md) covers what each of these settings does.

A stack warps each frame by whatever [distortion correction](./alignment-viewer.md#distortion-correction) that frame carries, and stacks a frame with none on its plain fit.

## The stacking lab

The lab stacks one 512 pixel output tile synchronously, so a change to rejection, normalization or weighting repaints the tile within seconds. Use it to see the rejection map, compare two settings against each other, and read the projected relative SNR and each frame's combine weight and share before you spend the time on a full stack. The lab reads the same settings the full stack submits, so what you dial in is what you get.

Across the top runs a bar with the **Overlay** and **Mosaic** controls, and **Compare** once you pin a candidate. The tile preview fills the space under it and holds its size whatever the settings are doing, so a tuning change shows as a change in the pixels and never as the image moving. While a tile stacks, **Stacking** shows on the preview. Under the preview, one line of measurements, and under that a band with the tile selector, your candidates and the stretch histogram side by side.

> **Screenshot:** The stacking lab with the control bar, the preview, the measurement line, and the band under it.

**Overlays.** **Rejection** tints each pixel by how many samples got clipped there, so a satellite trail reads as a red streak that shrinks as you tighten high sigma. **Repair** tints hot repairs red and cold repairs blue, so a sensor defect reads as a tight cluster and a star being eaten reads as repairs sitting on bright cores. **Normalization** paints the localized normalization's correction across the tile, warm where it adds brightness and cool where it removes it, to match the reference's background; it is available while localized normalization is on. **Off** leaves the tile plain. Where the frames carry several channels, **Rejection channel** appears beside the overlay while **Rejection** is on, and picks the channel the rejection overlay and the frame counts read.

**Stretch.** The histogram in the band is a display stretch for the lab, shared by every slot you compare, so two settings are always judged through the same transfer. Drag the feet sideways for the black and white points and the dot on the curve up to lift the faint end. Under it, **Black**, **White** and **Midtone** read the handles, and **Clip** appears when part of the tile is drawn as pure white. It changes nothing about what gets stacked.

**Tile selector.** The grid over your reference frame picks which output tile is stacked, and the label under it names the selected tile, for example `Tile 7, 4`. Move it around the field to check the settings somewhere else, a bright core, a dust lane, an empty corner. A dot marks a cell with candidates already stacked there, and a ring marks one already stacked with the current settings, so you can tell at a glance which tiles are instant to revisit. Hover a cell for its candidate count.

**Mosaic.** **Mosaic** shows every tile stacked so far in place, at its true position in the field, so the seams between independently stacked tiles are directly visible. Drag to pan, scroll to switch between full-resolution detail and a wider view. Nothing is stacked from inside the mosaic, it only shows what is already there; picking a tile in the selector while mosaic is on stacks that tile and its eight neighbours.

**Measurements.** The line under the preview counts the frames in the tile, for example `106 frames`. Where some pixels of the tile have fewer frames behind them, **fewest** gives the smallest count, with a ⚠ at 2 or fewer: **Too few frames here for rejection to work.** **Details** opens the rest over the bottom of the preview:

- **Time per step**, the tile's stacking time step by step, with **Per frame**, the time each frame took, and **Full stack**, the time and memory the full stack is projected to take; hover it for the tile count. A center tile projects well, a corner tile does not.
- **Coverage**, the median number of frames per pixel, when it differs from the frame count.
- **Rejection rounds** and **Still rejecting at the cap**, how many rounds the rejection needed and the share of pixels still rejecting when it hit the iteration limit.
- **Normalization reference**, the frames the normalization matches to, with their median and MAD; hover it for the file names. **Normalization** gives the localized correction's offset and its range across the tile.
- **Repaired hot** and **Repaired cold**, with pixel repair on: how many pixels it repaired, split into **guided**, found with the dark master, and **statistical**, found from the frame alone.

The **Ranking** tab lists every contributing frame with its combine weight and its share of the stacked signal. See [quality weighting](./quality-weighting.md#the-ranking-tab-and-projected-relative-snr).

## Comparing two settings

Every settings change stacks the tile again and keeps the result as a **candidate**, a thumbnail beside the tile selector labelled with what you changed to reach it, in the Settings tab's own words, for example `Reference frames 3 → 5`. The count above them reads, for example, `12 candidates`, and **‹** and **›**, or **[** and **]**, step back and forward through the ones you visited. Click one to jump back to it, which restores its settings into the Settings tab and repaints instantly. **×** discards it; discarding the one on screen moves to the nearest one you visited.

Pin one candidate as **A** and another as **B** with the buttons under its thumbnail. **Compare** appears in the bar above the preview once a candidate is pinned: **Live** is what the Settings tab currently says, **A** and **B** are the two pins, and **A−B** paints their signed difference, red where A is brighter and blue where B is. The slots stay unavailable until both pins have been stacked on the tile you are looking at; move to a tile they share and they light up.

Click a slot to switch to it, or **hold** it to flip to it and release to flip back. Holding is the one to reach for: you keep your eyes on the pixel you care about instead of tracking your cursor between two buttons, and the eye catches a difference in a flip far faster than in two static images. A and B paint through one shared stretch, so a difference you see is a difference in the data.

Mosaic stays available while comparing, so you can flip A against B across the whole field rather than one tile. Each pin shows the tiles it has stacked. The signed **A−B** view is per-tile only.

## When some frames lack a valid flat

If the frame set for this filter is mixed, some frames fully calibrated and some missing a valid flat or carrying one from before an optical change, the stack defaults to the fully-calibrated frames alone. Over **Integrate N frames**, a line counts the frames left out, for example `1 frame left out · Show`; **Show** opens the Ranking tab at the first of them, where a ⚠ marks each one. Including the rest is an explicit opt-in: check **Include N frames without a valid flat** in the Settings tab to add them. **Show the N affected frames →** under it opens the same list. A light left without a flat because none sits within its rig's flat rotation tolerance counts as missing a flat here; see [no flat close enough to the light's rotator angle](../calibration/when-calibration-does-not-bind.md#no-flat-close-enough-to-the-lights-rotator-angle).

## Which flats the stack applies

Above **Integrate N frames** a line sums up the flat masters the stack will apply, for example `8 flats · Apr 7 to Dec 2`. Select it to open the **Flats** tab, which lists one row per flat master, newest night first: its night, its rotator angle, and how many lights it calibrates. Hover a row for the master's file name.

Read it before you commit: it shows which flat calibrates which lights.

If an assignment changes after the lab showed you the frames, while it is open or when you press **Integrate**, a banner says how many lights moved, for example `4 G lights are now assigned a different flat.` **Show** lists each change from the earlier master to the new one, with its light count and, where EigenFrame has one, the reason, such as *nearer night*, *nearer rotator angle* or *outside the rotation tolerance*. Pressing **Integrate** re-evaluates the filter's automatic flat assignments first, so a flat cataloged or rejected since the lab opened shows here before the stack starts. Then pick one:

- **Use the new assignments** refreshes the lab and integrates with the masters assigned now.
- **Keep the previous assignments** records the earlier masters as chosen by you for those lights, then integrates.

## Stacking one side of the meridian

Where the frames for this filter come from both sides of the meridian, a **Mount side** selector appears in the Settings tab with a count on each option: **Both**, **East**, **West**. It is absent when every frame sits on one side, since there is nothing to choose.

Picking a side stacks that side alone. The counts are the frames that would actually go in, so the number on the button is the number **Integrate N frames** commits to. The lab tile restacks against the chosen side too, and the choice is recalled with the rest of the settings and saved into a preset like any other.

Reach for this when a filter's corners drift in opposite directions on either side of a flip: two masters, one per side, keep two different corner patterns out of one average. See [the center is sharp but the corners drift](./when-frames-will-not-align.md#the-center-is-sharp-but-the-corners-drift).

The alignment reference stays the output canvas whichever side you stack, so both masters land on the same geometry. Its own pixels are combined in only when it sits on the side you picked.

A stack whose frames all share one side names itself with that side where the output template carries the `{.PierSide?}` token. See [where stacks are saved](./where-stacks-are-saved.md).

## Committing the stack

**Integrate N frames** at the foot of the panel submits the stack, where N is the frame count actually going in, the fully-calibrated set alone unless you opted the rest in. The lab stays open after you submit, so you can watch it or dial in another set of settings.

A submitted stack calibrates each frame with the masters assigned when you submitted it. An assignment that changes while the stack waits in the queue or runs leaves it alone.

Progress moves through four phases: **Preparing frames**, **Planning**, **Combining**, and **Saving**. While a stack runs, a line over **Integrate N frames** shows its phase, its percent and **Cancel**; with several running, **N more** opens the **Stacks** tab. If you navigate away from the target page, the **Activity** tray keeps tracking the run and lets you cancel from there too. Selecting a running stack's row opens the stacking lab on that filter; a finished stack's row opens the filter's Masters mode.

## Stacks you have run

The **Stacks** tab lists every stack of this target and filter, newest first, with **More** past the first 20. Each row shows the stack's status, when it was submitted and how many frames went in, with its percent and **Cancel** while it runs. A row whose normalization or rejection differs from the newest stack's names them. **View** on a finished stack opens its master in the viewer, where you can flip through every finished master of the filter. A failed stack shows its error.

## Where it lands

A finished stack is a Light master, sitting in your library as an artifact you can open in the viewer right away. See [Where stacks are saved](./where-stacks-are-saved.md) for output paths and naming.

The output canvas is the alignment reference frame's own dimensions. Each contributing frame is warped into that canvas and clipped to it.

## Related

- [How do I register my subs, and what do the results mean?](./evaluate-alignment.md)
- [What is the alignment reference and how do I change it?](./choose-an-alignment-reference.md)
- [What do rejection and normalization do?](./rejection-and-normalization.md)
- [Where stacks are saved](./where-stacks-are-saved.md)
- [How calibration is assigned](../calibration/how-calibration-is-assigned.md)
- [Culling frames](../inspect/culling-frames.md)
- [Troubleshooting](../help/troubleshooting.md)
