---
title: "How do I free the disk space my flats take?"
description: "Delete problematic flats and delete mastered flats: what each button deletes, what it keeps, the confirmation that lists every file, and why a flat is kept."
sidebar:
  label: Delete flats
---

# How do I free the disk space my flats take?

A flat frame's job is to go into a flat master. Once a master you are happy with exists, the frames behind it take up space and do nothing else. The Flats page of a rig has two buttons for clearing them, **Delete problematic flats** and **Delete mastered flats**. Both delete files from disk, permanently. **Build masters** opens **Delete mastered flats** for the nights it built, as the last of its [review steps](./build-flat-masters.md#reviewing-what-was-built).

## Delete problematic flats

Deletes the rig's rejected flats, and the flats a current [flat verdict](./flat-quality-verdicts.md) flagged that no flat master uses. Unlit and saturated flats are flagged, so they are listed here too. A flagged flat is rejected first, then deleted. A flagged flat that a master includes stays, since putting it in a master was your call.

A narrowband night flagged as possible dew is listed but left out, because the dew check is not yet validated on narrowband. Tick the night in the list to include it.

## Delete mastered flats

Deletes the flats a flat master built by EigenFrame accounts for exactly: the master records every frame that went into it, so the list is the master's own. A flat qualifies when all of these hold:

- the master is not rejected, its file is on disk and its library folder is reachable;
- no frame of the master is flagged by the current verdict of its night, and every night it was built from has a current verdict;
- every master that includes the flat is current: none of its frames was rejected after the build, its night's rotation plan still matches it, and no rebuild of it is queued;
- a light in the library is assigned to the master, or you included its frames from Build masters after checking it;
- the flat has its thumbnail and surface model on disk, which it keeps after the delete.

A master whose frames were never checked for dew, such as a morning with no evening batch of the same filter, is counted apart. Its flats stay unless you tick **Also delete the N flats whose master was never checked for dew**.

A deleted flat keeps its thumbnail and its surface model. Its night stays on the strip with its verdict, labelled **deleted, master kept**, and the master remains its picture.

## The confirmation

Both buttons open a preview first. It shows:

- how many flats, how much space, on how many nights, and the space freed on each drive;
- for each master that replaces flats: how many frames it was built from, its verdict, whether its frames were checked for dew, how many lights are assigned to it, **checked by you; no light reviewed** where you included its frames without a light, a later master of the same night if one exists, and its path and the date it was written;
- every file to be deleted, grouped by night and filter, each with the master that replaces it or the reason it goes, such as *rejected*, *flagged: unlit* or *flagged: saturated*;
- the flats that stay, counted by reason.

**Only copy EigenFrame knows of** marks a master that has no second copy anywhere in your library. EigenFrame does not check your backups, so back such a master up before you delete its flats if you keep backups.

Opened from the Flats page, the preview covers the nights before the rig's most recent optical-train change. Opened from Build masters, it covers that page's window, and reads **Nights** with its dates. On a rig with none marked, choose **a range I choose** and set the dates, or leave them empty for every night.

Type the number of flats to arm **Delete N permanently**. Untick a night in the list to keep it. The delete runs in the background with a row in the activity tray, and **Stop after this chunk** stops it between nights. While it runs, the rig's flats are not analyzed and no flat masters are built for the rig. A delete starts once any build of the rig's flat masters has finished. Every chunk is checked again just before it is deleted, so a flat rejected or flagged meanwhile, or one whose master is queued for a rebuild, stays.

## Why a flat is kept

| Reason in the preview | What it means |
|---|---|
| in no master EigenFrame can account for | No master built by EigenFrame lists this flat. A master built in another program does not say which frames went into it |
| a master of that night could not be read | A master of the same night and filter could not be opened, so EigenFrame cannot tell whether it uses this flat |
| a master that uses it is out of date | A frame of that master was rejected after the build, or the night's rotation plan changed |
| a rebuild of its master is queued | A stack of the same frames is waiting or running |
| not analyzed yet (run Analyze flats) | The night has no current verdict |
| its master includes flagged frames | The master is not clean under the current verdict |
| its master's file is missing or its folder is offline | The master cannot be confirmed on disk |
| its master spans several nights | A master built across nights is not offered |
| its master lists frames EigenFrame has no record of | Some of the frames the master was built from were never in your library, so EigenFrame cannot account for all of it |
| no thumbnail yet (run Analyze flats) | The flat has no thumbnail to keep |
| no light in the library is assigned to its master | The master is clean, but nothing in your library uses it yet. Check it, then include its frames from the review steps on Build masters |
| in use by a build | The flat is being read for a build or a thumbnail |
| library folder not reachable | The flat's drive or share is offline |
| in cloud storage | EigenFrame does not delete from cloud storage |

**Analyze flats** on the Flats page measures every flat of the rig, newest night first, and writes each flat's thumbnail at the same time, so a backlog becomes ready for **Delete mastered flats** in one pass. Rejected flats get no thumbnail. The tray shows it as **Analyzing flats**; **Measuring flats** is the lighter pass that refreshes verdicts when the page opens, and it writes no thumbnails. When flats are held only for a missing thumbnail, the preview says so at the top.

## When a file is not deleted

A file already gone from disk, on a library folder that is not reachable, or in cloud storage is never marked deleted. The run reports it as not deleted with the reason, and the frame stays in your library as it was.

## Related

- [What the flat verdicts mean](./flat-quality-verdicts.md)
- [How do I build flat masters?](./build-flat-masters.md)
- [How long is a flat good for?](./flat-epochs.md)
- [Culling frames](../inspect/culling-frames.md)
