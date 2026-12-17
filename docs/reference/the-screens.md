---
title: What screen am I looking at?
description: "A one-paragraph lookup for every screen in EigenFrame: what it is, how you get to it, and which task page covers it."
---

# What screen am I looking at?

The rest of this site is organized by task. This page is the opposite: pick the screen you are staring at and find out what it does and where to read more.

The nav bar runs Targets, Sessions, Artifacts, Stacks, and Equipment, in that order. Everything else is either an overlay opened from one of those screens, or a settings screen reached from the gear menu next to the version number in the header, not from the nav bar.

## Targets

The landing page of the library: one row per object per rig, sorted by when you last shot it. Each row shows a thumbnail, the total integration, and the hours per filter in columns that line up down the list. Click a row to open the target detail page, which adds an Overview tab and one tab per filter; a filter tab is where you inspect frames, evaluate alignment, and integrate a stack, and its calibration status line reports any lights that were reassigned a different flat, with **Restore previous**. See [targets](../library/targets.md), [review a project](../inspect/review-a-project.md), and [choose an alignment reference](../stack/choose-an-alignment-reference.md).

## Linear processing

A full-screen page over a target, opened from the **LRGB** row in the **Color** section of the target's Overview tab once the target has an L, R, G and B master. The toolbar holds the modes **View**, **Crop** and **Background**: the crop as the image, the crop handles, and the background points. The panel holds the input cards with **Show alone** and any newer stack to **Compare** or **Use**, the views with the flip button, **Pin** and **Side by side**, the **Gradient** switch, the crop size, **White balance**, **Super luminance weights**, the noise readout, the stretch, the **Exports** list with **Set as target thumbnail**, and **Export** at its foot. See [how do I combine my L, R, G and B masters into a color image?](../stack/linear-processing.md)

## Sessions

A list of every night you have cataloged, newest first, one card per date. Click a date to open the session page: one rig's night at a time, with sky conditions, calibration status, and calibrated contact sheets for catching a bad flat before you stack. See [sessions](../library/sessions.md) and [review a night](../inspect/review-a-night.md).

## Artifacts

A single table of everything in the catalog: three tabs for Frames, Masters, and Unclassified, four subtype pills under Frames and Masters, and a filter bar for narrowing by file path, object name, or camera signature. This is where you fix files that came in wrong, correct object names and filters in bulk, and manage frames in bulk rather than inspect one night. See [artifacts and Unclassified](../library/artifacts-and-unclassified.md).

## Stacks

A list of every stacking run, with status, settings, and source frames for each. A finished master whose lights have since been reassigned a different flat says how many. Filter by status or subtype to find a run you started earlier. See [find and manage your stacks](../stack/find-and-manage-your-stacks.md).

## Equipment

One card per rig, discovered from your frame headers. From here you rename a rig, edit its grouping rule and its settings, including whether its flats depend on rotator angle and its flat rotation tolerance, jump to its most recent session, mark an optical-train change, or open its Flats page. See [rigs and equipment groups](../library/rigs-and-equipment-groups.md) and [how long is a flat good for](../calibration/flat-epochs.md).

> **Screenshot:** The library nav bar with the gear menu open.

## Flats

One rig's flat history: **Build masters** in the header; a line stating whether its flats depend on rotator angle and what has been measured, with **Change** for both flat rotation settings; a line with the rig's flat light source, dew setting, target level and what to do when both halves are clean; **Delete problematic flats** and **Delete mastered flats**; then a session timeline broken into epochs, with a dock per night and filter for reviewing frames, reading that batch's flat verdict, and building or managing a master. Flats has no nav-bar entry of its own; open it for one rig at a time from that rig's card on Equipment, or from the Flats this night section on a session page. See [how long is a flat good for](../calibration/flat-epochs.md), [what the flat verdicts mean](../calibration/flat-quality-verdicts.md) and [how to free the disk space your flats take](../calibration/delete-flats.md).

## Build masters

One rig's checklist of every flat master it could build over a window of nights, opened with **Build masters** on its Flats page. Each row is one master, grouped by night and filter, with its frames, level, verdict, dew check, bias, existing master, output file and the reason it starts checked or unchecked. Check the rows, choose halves and rotation splits, and build them in the background; then review the sessions whose lights use the new masters and delete the window's mastered flats. See [building masters for many nights at once](../calibration/build-flat-masters.md#building-masters-for-many-nights-at-once).

## The image viewer

A full-screen overlay for one frame: canvas on the left, a collapsible panel of tabs on the right, a filmstrip along the bottom. Its **Calibration** tab shows the frame's bias, dark and flat, each marked **Automatic** or **Chosen by you**, with a picker to override it and **Return to automatic** to undo an override. The flat picker lists flats in ranked order, with the reason the top one ranks first. Opens from a session contact sheet, from Cull by metric, from the Artifacts page, or from a target's filter tab; Escape closes it. See [how do I look at a frame properly](../inspect/image-viewer.md).

## The Alignment Viewer

The frame-by-frame fit review for one target and filter: flip between a frame and the alignment reference, read the fit numbers, and accept, reject, or reset a frame's alignment. **G** swaps the canvas for a grid of nine fixed cells, the corners, the edge midpoints and the center at 1:1, for judging a field that holds in the middle and drifts at the edges. **P** flips through the filter on its own, and **[** and **]** hop between the frames whose corners drift. Opens from the Needs attention panel's Review action, or by clicking into any frame from a filter's contact sheet. See [evaluate alignment](../stack/evaluate-alignment.md) and [judging a fit yourself](../stack/alignment-viewer.md).

## The stacking lab

A full-screen page over a target's filter tab, opened with **Integrate aligned frames** or from a running stack's row in the Activity tray, titled with the object, the filter and **Stacking lab**. Tune rejection, normalization, quality weighting and pixel repair against a single stacked tile before committing the full stack. On the left, a bar with the **Overlay** and **Mosaic** controls, and **Compare** once a candidate is pinned, the tile preview filling the space under it, one line of measurements with **Details**, and a band with the tile selector, your candidates and the stretch histogram. On the right, four tabs. **Settings** holds the preset control and every input. **Ranking** lists every contributing frame with its combine weight and its share of the stacked signal, under the **Projected relative SNR** gauge and a line stating how many frames have a Transparency value, with **Detect stars on N frames** when some frames need their stars detected again. **Flats** lists each flat master the stack applies with its night, rotator angle and light count. **Stacks** lists every stack run for this target and filter. Under the tabs, a line sums up the flats, a banner lists any assignment that changed since the lab showed it, a line tracks a running stack, and **Integrate N frames** submits. **✕**, Escape or Back closes it. See [integrate aligned frames](../stack/integrate-aligned-frames.md), [quality weighting](../stack/quality-weighting.md), [rejection and normalization](../stack/rejection-and-normalization.md), and [stack presets](../stack/stack-presets.md).

## The Activity tray

A running list of background work, opened from an icon in the header on every screen: scans, re-index passes, star detection, background preparation of new frames, alignment runs, flat analysis, flat deletes, flat master builds, stacks, color exports, and update downloads. Open it to watch progress or cancel a job after navigating away from the page that started it. A failed job carries its error on one truncated line; select that line to expand the full text in place, and select it again to collapse it.

## Manage Library

Reached from the gear menu. Add, scan, pause, or remove library folders, edit a folder's intake scope, type override and import rules, and add a read-only cloud source. See [library folders](../library/library-folders.md) and [import rules](../library/import-rules.md).

## Stack Outputs

Reached from the gear menu. Set the filename templates EigenFrame uses when it saves a stacked master, with a live preview and the folder coverage each template resolves into. See [where stacks are saved](../stack/where-stacks-are-saved.md).

## Performance Settings

Reached from the gear menu. Tune read, compute, and scan concurrency, the in-flight memory budget, the tile cache size and location, and cache migration between drives, and turn on background preparation of new frames. See [performance and cache](./performance-and-cache.md).

## Diagnostics

A floating, draggable, text-only overlay opened from its own header icon beside the Activity tray. It prints live counters for tile builds, cache state, and background work, and copies them to the clipboard for a problem report. See [reporting a problem](../help/reporting-a-problem.md) and [diagnostics and telemetry](./diagnostics-and-telemetry.md).

## Related

- [Glossary](./glossary.md)
- [Settings](./settings.md)
- [Review a night](../inspect/review-a-night.md)
- [Review a project](../inspect/review-a-project.md)
- [Keyboard shortcuts](./keyboard-shortcuts.md)
