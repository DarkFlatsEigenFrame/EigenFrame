---
title: It says "Boundary candidate" on my flats. What do I do?
description: "What each flat verdict badge means (Clean, Flagged frames, Whole batch suspect, Possible dew, Rotation groups, Unlit, Saturated, Boundary candidate) and what to do about each one."
---

# It says "Boundary candidate" on my flats. What do I do?

Every night and filter of flats gets a verdict badge, computed automatically as soon as the flats are cataloged. The badge tells you whether that batch is trustworthy on its own, and whether it still matches the flats around it.

## The badges

- **✓ Clean.** This batch is consistent with its siblings. No action needed.
- **⚠ Flagged frames.** One or more individual frames deviate from the rest of the batch.
- **⚠ Whole batch suspect.** The whole batch reads elevated together, so the verdict is about the batch, not about any one frame in it. When the frames move together as a smooth gradient, the likely cause is a passing cloud or a veil sweeping across the field during the run; when they disagree with each other with no stable majority, no single cause fits. Either way every frame in the batch is flagged, and rejecting the batch does not strand that night's lights: a flat master from another night in the same epoch covers them.
- **⚠ Possible dew.** The morning batch is softer or noisier than the evening batch of the same filter, consistent with dew or haze on the optics. When the rig's tube temperature also shows a real overnight drop, this promotes to **⚠ Dew**. On a narrowband filter it reads **Possible dew (not validated on narrowband)**: its frames are still flagged, but the check has not been proven on narrowband flats.
- **◐ Rotation groups.** The night's flats for this filter were shot at rotator angles further apart than the rig's flat rotation tolerance, 5° by default, and the groups measure as genuinely different surfaces. No individual frame is flagged: the verdict is about how the batch combines, not about frame quality. The build plan for the night keeps the groups apart, one master per rotation group, unless you choose **Merge anyway**.
- **⚠ Unlit.** Half or more of the batch's frames are below 5% of full scale: no light reached the sensor. The thumbnail badge is **○**.
- **⚠ Saturated.** Half or more of the batch's frames are at or above 90% of full scale, or clipped: overexposed. The thumbnail badge is **●**.
- **⚡ Boundary candidate.** This batch shows a localized, persistent difference against the previous night's flats, the signature of a new dust mote or an actual change to the optical train, not a one-off bad frame.

## Why the badge is what it is

A single bad frame and a real optical change can look identical if you only glance at one flat. The distinction is how the disagreement behaves over the run.

An isolated frame that stands out from its neighbors, and nowhere else, is a transient: a flicker, a passing bit of debris, a brief wobble. That's a **Flagged frame**.

An unlit or saturated frame is flagged on its own level, whatever the rest of the batch does, and never joins the comparison the other verdicts make. When fewer than half of a batch's frames fail this way, the batch reads **Flagged frames**, or the verdict of the rest when that is not clean, and its detail counts the unlit and saturated frames left out of the batch.

A batch that gradually softens or gets noisier as the run continues, especially a morning batch compared to the evening before it, is a progressive trend, and that's what **Possible dew** and **Dew** track.

A difference that shows up in the same place on the sensor and holds steady when compared against the previous night, rather than fading in or out, is a persistent shift. That's what **Boundary candidate** flags: something about the optical path itself has changed since the last time flats were shot.

**Whole batch suspect** sits apart from all three: it's a whole batch reading elevated together, either as a smooth gradient (a cloud sweeping through) or without one, and the conclusion names the batch rather than any frame in it.

**Rotation groups** is the one verdict that is not about quality at all. A night's flats sometimes arrive at more than one rotator angle, one set per target, and that alone is unremarkable: everything downstream of the rotator, dust motes included, turns with the camera, so sets shot at different angles usually measure as the same surface and combine into one deeper master. The night's panel shows the receipt either way: the rotation groups with their angles and frame counts, and the measured difference between their surfaces stated against the threshold that would matter. The batch stays **Clean** when they agree. When the surfaces measure as genuinely different, the cause sits upstream of the rotator, an illumination pattern that is not centered on the sensor and so sweeps around the field as the camera turns. That is what the verdict flags: one merged master would miscorrect the lights at both angles, so the groups are kept apart instead. The split is the night's build plan from that point: the build panel opens with the per-rotation split already checked, for a single filter's build and for **Build all filters** alike.

The rig's **Flat rotation tolerance** decides which angles count as one group. Changing it on the Equipment page measures the rig's flat nights again at the new tolerance, so badges dim and pulse while they recompute, and a night can gain or lose its **Rotation groups** verdict.

## When dew is not checked

The dew check compares a morning batch with the evening batch of the same filter. Under each batch the strip and the night's panel say when that comparison did not happen, and why:

- **Dew not checked: no evening flats of this filter this night.** A morning-only filter has nothing to compare with, so it reads clean on the other checks alone.
- **Dew not checked: fixed exposure, read as panel flats.** A batch shot at one fixed exposure looks like panel flats, which are not checked for dew. On a rig that uses sky flats, set its flat light source to **Sky flats** and those batches are checked.
- **Dew not checked: this rig uses a flat panel.** The rig's flat light source is set to **Flat panel**.
- **Dew not checked: the evening batch could not be compared.** The evening and morning flats of the filter differ in a way that keeps them from being compared, such as their size.
- **Dew check not yet validated on narrowband.** A narrowband morning was compared, but the check is not yet proven on narrowband flats, so a clean result is not proof of a dry morning.
- **Dew not applicable: this rig never dews.** You have told EigenFrame this rig never dews.

An evening batch is never checked for dew: it is the batch a morning is compared with.

Both rig settings live on the Flats page, on the line under the rotator angle line: **Flat light source** (Automatic, Flat panel or Sky flats) and **This rig never dews**. Automatic reads each batch's exposures: a batch at one fixed exposure counts as panel flats. Changing either measures the rig's flat nights again, so badges dim and pulse while they recompute. The same line carries the rig's target level and its choice for when both halves are clean; see [the rig's flat settings](./build-flat-masters.md#the-rigs-flat-settings).

## What to do about it

Which actions are offered depends on the badge:

- **Reject N flagged.** Rejects the specific frames the verdict named outright, the same as rejecting them by hand. Flats are never down-weighted, only rejected or kept. This button appears whenever the verdict identified frames worth removing, whether the badge is Flagged frames, Whole batch suspect, Dew, Unlit or Saturated.
- **Reject N flickering.** The same reject, worded this way on a **Rotation groups** verdict, where the frames it names are the ones flagged for a flicker or a spike. It is cleanup of individual frames and stands apart from the rotation split, which it does not resolve either way.
- **Build split masters.** Offered on a **Rotation groups** verdict while the night is set to split. It opens the build panel for that night with the per-rotation split already checked, ready for you to review the selection and submit. It does not submit anything by itself.
- **Mark optical-train change.** Only offered on a **Boundary candidate** verdict. Confirming it records the date as the point your optical train changed, which is what tells EigenFrame that a flat from one side of this point never calibrates a light from the other. Read [how long a flat is good for](./flat-epochs.md) for what that boundary actually does.
- **Merge anyway.** Only offered on a **Rotation groups** verdict. The default plan builds one master per rotation group, and [calibration assignment](./how-calibration-is-assigned.md) matches each light to the master nearest its own angle. Merge anyway sets this night to build one combined master instead; **Revert to split** puts the default back. The choice covers the whole night, every filter at once, and it sticks until you change it. **split / merge** beside the night's date on [Build masters](./build-flat-masters.md#rotation-groups-on-the-checklist) is the same setting.

Nothing is ever auto-rejected, and no boundary is ever created without you confirming it. A Boundary candidate badge is only ever a proposal until you click **Mark optical-train change**.

A related cross-filter banner can appear above a night's flats when a morning batch across multiple filters dewed together, with the same two-tier reject: the frames the dew actually touched, or, more aggressively, every filter's entire morning batch at once.

> **Screenshot:** Session page, flat verdict banner showing Boundary candidate.

## Where verdicts appear

Verdict badges sit on the flat thumbnails wherever a night's flats are shown: the per-night panel you open from a session or from the equipment group's flat timeline. Each evening and morning batch for a filter carries its own badge. Evening is noon to midnight and morning is midnight to noon, by the local time each flat was taken, so a night shot only at dawn shows its flats in the morning box and reads **no evening flats** beside them.

Under each box the batch's level reads as a share of full scale, for example **level 44%**, marked **dim** or **bright** when it falls outside the rig's target level, 30 to 70% by default. Hover it for the range of its frames. A dim or bright set is not flagged; Build masters leaves it unchecked.

While a verdict is still being computed, the badge area shows a progress readout instead, counting how many sub-batches are ready. Once a verdict exists but is being recomputed, for example right after you reject a frame, the badge dims and pulses until the fresh verdict lands.

> **Screenshot:** Flat night panel with one batch's badge dimmed and pulsing during a recompute.

## Related

- [How does EigenFrame decide which masters calibrate which lights?](./how-calibration-is-assigned.md)
- [How long is a flat good for?](./flat-epochs.md)
- [How do I free the disk space my flats take?](./delete-flats.md)
- [Why is my dark or flat not being applied?](./when-calibration-does-not-bind.md)
- [Working a night](../inspect/review-a-night.md)
- [Culling frames](../inspect/culling-frames.md)
