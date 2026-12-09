---
title: How do I build flat masters?
description: "Building flat masters one night at a time from the night's dock, or for many nights at once from Build masters: the checklist, the evening/morning split, rotation groups, the bias, the background build, and the review before you delete."
---

# How do I build flat masters?

## Where you start

There are two places to build a flat master. The night's dock builds the masters of one night. **Build masters**, at the top of a rig's Flats page, lists every master the rig could build over a range of nights and builds the ones you check, in the background. See [building masters for many nights at once](#building-masters-for-many-nights-at-once).

To open a night's dock, open a session and scroll to **Flats this night**, then click a filter's row. The dock opens beside the strip, scoped to that one night. The same dock opens from the rig's flat timeline: click any night on the strip and it opens identically, with tabs for every filter that shot flats.

The dock's tabs switch filters without leaving the dock. A green checkmark on a tab means a master already exists for that filter this night; a pulsing dot means a build is running.

When the most recent build attempt for the open filter ended in failure, a banner sits at the top of the dock reading **✗ build failed**, or **✓ master · last rebuild failed** where an earlier attempt already produced a master, with the error text and a **Retry** button. It stays until an attempt succeeds.

## Building one filter

Inside a filter's tab, click **Build flat master**. This opens the build panel, scoped to that filter's flats for that config. While a build for that filter is in flight, the button's place is taken by a pulsing **Queued…** or **Building…**, with a **Cancel** beside it, so a second click cannot start a duplicate. If evening and morning flats were both shot, the panel offers **All**, **Evening**, and **Morning** as separate checkboxes, each showing its frame count; a night shot in one half only offers that half. Check one, two, or all three to queue that many masters.

## Building every filter of a night

Click **Build all filters** at the top of the dock to open the same panel scoped to every filter shot that night. It checks off every filter and sky-batch combination that does not already have a master, so one click catches up a night you have not touched yet. Combinations that already have a master start unchecked, so a repeat click does not duplicate work.

> **Screenshot:** Flat night dock with filter tabs and the Build all filters button, one tab showing a completed master and another showing a build in progress.

## The evening/morning split

A night's flats split by the local time each flat was taken: noon to midnight is evening, midnight to noon is morning. When both were shot, building **All** combines them into one master, and building **Evening** or **Morning** keeps them apart. Flats shot hours apart under a changing sky do not always blend cleanly into one master, so the split lets you build whichever grouping matches what you actually shot. A night shot in only one half offers that half alone, so a dawn-only night builds a master named **morning**, and a master of that night already built as **All** counts as its morning master.

## Rotation groups

When a filter's flats for the night were shot at rotator angles further apart than the rig's flat rotation tolerance, 5° by default, the panel offers **Build per rotation group**, naming the groups and their angles, with the measured agreement between their surfaces printed beneath it. Checking it queues one master per rotation group instead of one combined master, and each master's file name carries its group's angle label (for example `pa074`). In the label, `pa` is position angle, the rotator angle recorded on the frames, and the number is that angle in degrees padded to three digits: `pa074` is the 74° group. A group spans no more than the tolerance from its lowest angle to its highest. Frames with no recorded rotator angle form their own group, labeled `noang`.

On a rig set to **Always** for rotator angle, the split arrives pre-checked on any night with two or more rotation groups, whatever their surfaces measured, unless the night is set to **Merge anyway**. On other rigs, which way the checkbox starts depends on what the surfaces measured. When the groups agree, the combined master is the default, since it is the same surface with more frames behind it, and the split stays one click away. When they measure as different surfaces (a [Rotation groups verdict](./flat-quality-verdicts.md)), the split arrives pre-checked: one master per group is the plan for that night, on this panel, on **Build all filters** and on **Build masters** alike, unless the night is set to **Merge anyway**. If it is, the panel says so next to the checkbox.

## Culling before you build

Flats render raw in their contact sheet, and the batch's [flat verdict](./flat-quality-verdicts.md) sits above it. If the verdict flagged frames, reject them before building, either with the verdict's own **Reject N flagged** action or by hand in the contact sheet. Frames the verdict flagged as suspect (dew, cloud, flicker, unlit, saturated) are excluded from the build by default; a checkbox in the panel's footer opts them back in if you disagree with the flag.

Under each batch's box the strip shows its level, the median of its frames as a share of full scale, for example **level 44%**. A level outside the rig's [target level](#the-rigs-flat-settings) reads **dim** or **bright**. Hover it for the range of its frames and the rig's target.

> **Screenshot:** Flat verdict banner above a night's flat contact sheet, with one frame rejected by hand.

## The bias picker

Below the frame selection, the panel lists every bias master that matches this flat's camera configuration: instrument, gain, offset, readout mode, binning, and sensor dimensions. The most recently built matching bias master is pre-selected and marked **best match**. Pick a different one from the list, or choose **No bias correction**.

Choose a matching bias master when one exists: subtracting it removes the sensor's bias pedestal before the flat frames combine. Choose **No bias correction** only when nothing in the list matches your camera configuration, which the panel tells you outright, or when you deliberately want an uncorrected flat.

If no bias master matches at all, **No bias correction** is the only usable option, and the panel explains which fields did not match your flats' camera signature so you know whether you need a new bias master or a signature adjustment.

> **Screenshot:** The flat master builder with the bias picker open and the evening batch selected.

## Running the build

Click the build button and a pre-flight check runs first: it verifies the source flats are ready and, if you picked a bias master, that it is ready too and its geometry matches. A clean pre-flight submits immediately. A pre-flight with only warnings, such as an unusually small or large frame count, asks for one more click before it submits; anything blocking, such as a bias master whose geometry does not match, keeps that unit from submitting until you fix it or drop the bias.

Once submitted, the panel switches to a live progress view, one row per master queued: preparing source frames, splitting into tiles, combining, then saving the finished master as XISF. A completed row links straight to the Stacks page; a failed one tells you to check there for details.

Submitting a build that matches one already queued, the same frames and the same settings, tracks that job rather than starting a second one, and its row is marked **· already queued**. Submitting a build that conflicts with one already queued for the same slot lists it under **This master was not started** with the reason, and offers **Cancel the queued build and submit this one**. Where the queued build has already started combining, the panel says so and points you to the Stacks page to cancel it there.

> **Screenshot:** Build panel showing live progress bars for two masters, one preparing and one combining.

## Building masters for many nights at once

Click **Build masters** at the top of the rig's Flats page. The page lists every flat master that could be built over a window of nights, with the evidence for each, and builds the ones you check. Opening it builds nothing.

> **Screenshot:** Build masters page with a window of nights, the reason chips, and one night's rows.

### The window

**Nights from** and **to** set the window. The page opens on a suggested window, starting at the oldest nights not yet mastered. **Previous three months** and **Next three months** step the window by a calendar quarter, **All nights** covers every night with flats, and **Suggested window** returns to the suggestion. The line under the dates counts the window's flats and their size, and how many masters could be built.

The line below that states the rig's flat settings: its flat light source, dew check, target level, what to do when both halves are clean, its rotator angle setting and tolerance, the fields a bias master is matched on, and the fewest frames a master is built from. **Change** opens the same editor as the rig's Flats page.

Banners above the list say where the masters go and how much space they need against what is free, how many rows need a bias master and which one, when files are still arriving in a library folder or a drive is full, and how many nights have masters that no light in the library is assigned to.

### The checklist

The list is grouped by night, then by filter, then by rotation group where the night splits. Each row is one master:

| Column | Shows |
|---|---|
| Unit | **Evening**, **Morning** or **Combined**, and the rotation group's angle, such as **at 74°** or **no angle** |
| Frames | How many frames go in and how many are left out, and why: flagged, flicker, unlit or saturated, rejected. **of the usual N** when the set is smaller than this filter's usual size. The frame numbers from the file names, with any gaps, and how many frames are measured before building |
| Level | The set's median level as a share of full scale, marked **dim** or **bright** outside the rig's target level |
| Check | The night's verdict for the set: clean, cloud, possible dew, unlit, saturated, flicker, or rotation groups differ |
| Dew | Whether the set was checked for dew, and if not, why |
| Bias | The bias master the build subtracts, or what the set needs one for |
| Master | What already covers these frames: none, building, in the combined master, built elsewhere, or built by EigenFrame, with how many frames it holds and how many of these frames it leaves out, arrived later, or does not include |
| Output | The file name the master is written to and its approximate size |
| Why | The row's reason, and the error of the last build attempt when it failed |

The checkbox at the start of a night checks or unchecks that night's rows still to decide; already mastered and building rows stay as they are. Each filter line has **Look**, which opens that night and filter on the Flats page, and, where the night has both halves, a choice of halves. Your checks and choices are kept: leave the page and come back, and they are as you left them.

Above the list, one chip per reason counts its rows. Click a chip to show only those rows, then **Check all shown** or **Uncheck all shown**; already mastered, building, failed and your-choice rows stay as they are.

### Why a row starts checked or unchecked

A row starts checked when the page found nothing against it. Every other row starts unchecked, with its reason in **Why**. A row that waits on something before it can be checked says what it needs; hover its checkbox for the same text.

| Chip | Starts | The row says |
|---|---|---|
| Build | Checked | **Build**, or **Build; N flagged frames left out** |
| Rebuild: mastered elsewhere | Checked | **Rebuild in EigenFrame: mastered elsewhere**, naming the master |
| Already mastered | Unchecked | **Mastered by EigenFrame (N frames)**, **In the combined master**, or **Mastered; its folder is offline** |
| Building | Unchecked | **A build of these frames is running** |
| Folder offline | Unchecked | **The folder holding these flats is offline** |
| Possibly incomplete | Unchecked | **Possibly incomplete, wait:** files for the night are still arriving, the night closes at noon the next day, the set is smaller than usual on the newest nights, or its drive is full |
| Not analyzed | Unchecked | The frames have no surface data yet. Leave the rig's Flats page open and they are measured |
| Unreadable frame | Unchecked | The file that could not be read |
| Unlit | Unchecked | How many frames are below 5% of full scale |
| Saturated | Unchecked | How many frames are at or above 90% of full scale, or clipped |
| Dim, Bright | Unchecked | The set's level against the rig's target level |
| Cloud | Unchecked | The verdict's detail. Look at it in the night's dock |
| Dew | Unchecked | **Possible dew**, with the verdict's detail. Look at it in the night's dock |
| Unsteady | Unchecked | How many frames are flagged as flicker |
| Dew not checked | Unchecked | Why the morning was not checked, and the nearest clean evening of the filter if this row stays skipped |
| Too few frames | Unchecked | How many frames remain after leaving out flagged and rejected frames, and the fewest a master is built from |
| Mixed settings | Unchecked | The fields in which the set holds two different settings, such as gain or binning |
| No bias | Unchecked | **Needs a bias master for**, naming the rig's bias match fields and the values these flats carry, and how the nearest bias master differs |
| Rotation not decided | Unchecked | **Angle groups never compared: choose split or merge for this night** |
| Your choice | Unchecked | **Skipped: your choice**, for the half you left out |
| Failed | Unchecked | **The last build failed**, with the error |

A level outside the rig's target level marks the set **Dim** or **Bright** and leaves it unchecked. Its frames are not flagged, and you can check the row to build it anyway.

### Evening, morning, or combined

Where a night and filter has both halves, its filter line offers **Separately**, **Combined** when both halves would build, **Evening only** and **Morning only**. Which one it starts on is the rig's **When both halves are clean** setting: **build separately** or **combine**. Choosing one half leaves the other's row reading **Skipped: your choice**.

### Rotation groups on the checklist

A night with more than one rotation group reads, for example, **2 angle groups: split / merge** beside its date. **split** lists one row per group; **merge** lists one combined row. This is the same night setting as **Merge anyway** on the night's verdict. A night whose groups were never compared starts as **Rotation not decided** until you choose.

### Building and stopping

The line under the list totals the checked masters, their flats, and the approximate size of the masters with the free space on the drive they go to. **Build N masters** starts the build in the background. Masters are built oldest night first, evening before morning. You can leave the page; the Activity tray carries a **Flat masters** row with the rig's name and how many are built, and **Stop**. Selecting the row opens **Build masters** for that rig.

While it runs, the page reads **Building masters.** with how many are built, failed, skipped and in progress, and how many flats are being measured first: a frame with no statistics yet is measured before its master is built. Just before each master starts, its row is checked again, and one whose reason has changed, for example because you rejected a frame meanwhile, is skipped.

**Stop** asks first: **Stop the build? The masters already being built finish; no new ones start.** After a stop, the button reads **Resume: build the N left** while checked rows remain, and builds the ones not yet built. A master interrupted when EigenFrame closed reads **Interrupted; Resume builds it**.

A failed master is listed under the progress line with its error. Once the build has ended, **Retry and resume** checks that master again and starts the build, which also builds every other checked master of those nights not built yet.

While masters are being built for a rig, its flats wait for the build. Starting **Analyze flats** or a delete of the rig's flats says **Masters are being built for this rig.** and asks you to try once the build finishes, and the flat check that runs when the Flats page opens waits until the build ends. A build waits the same way while a delete or an analysis of the rig's flats is running.

### Reviewing what was built

Once the window holds masters, three steps sit above the list:

1. **Masters built.** How many masters are built in this window, with how many are still to build, failed or skipped.
2. **Review calibrated lights.** Every session whose lights are assigned to this window's masters, with its targets and its light count, and **Open session**. Open a few and flip through their calibrated lights to see that the flat correction is right. A session you opened reads **opened since these masters were built**. While a build runs and until the new masters are assigned, the step reads **Assigning the new masters to lights…**
3. **Delete mastered flats for this window.** Opens [Delete mastered flats](./delete-flats.md#delete-mastered-flats) for the window's nights. You see every file before anything is deleted, and the delete is permanent.

A master that no light in the library is assigned to keeps its flats out of the delete until you include them. Step 2 lists each such master with its frame count. Check the master, then click **Include these frames**, or **Include all N** for every one; the master then reads **included, checked by you on** the date, and **Leave out again** reverses it.

> **Screenshot:** Build masters page with the three review steps above the checklist.

## The rig's flat settings

The line under the rotator angle line on the rig's Flats page, also shown on Build masters, states the rig's flat settings, with **Change** to edit them:

- **Flat light source** and **This rig never dews** decide which mornings are checked for dew. See [when dew is not checked](./flat-quality-verdicts.md#when-dew-is-not-checked).
- **Target level**, from 30 to 70% of full scale by default. A set whose median level falls outside this range reads dim or bright and is left unchecked when masters are built. Its flats are not flagged. **Reset** returns to the default.
- **When both halves are clean**: **build separately**, the default, or **combine**. It sets which way Build masters starts a night and filter whose evening and morning would both build.

## The result

A flat master is built for one rig, one camera configuration, one filter, and the batch you built it for: all, evening, morning, or a single rotation group. A master built from one rotation group records that group's angle, which is what lets calibration assignment match each light to a master at its own angle. It registers in your library the same way any master does, with no separate step: it appears immediately under Masters and on the dock's tab as a green checkmark. From there, [how calibration is assigned](./how-calibration-is-assigned.md) covers how EigenFrame decides which lights it applies to.

## Related

- [What the flat verdicts mean](./flat-quality-verdicts.md)
- [How long is a flat good for?](./flat-epochs.md)
- [How do I free the disk space my flats take?](./delete-flats.md)
- [How does EigenFrame decide which masters calibrate which lights?](./how-calibration-is-assigned.md)
- [Building bias and dark masters](./build-bias-and-dark-masters.md)
- [Working a night](../inspect/review-a-night.md)
- [Culling frames](../inspect/culling-frames.md)
