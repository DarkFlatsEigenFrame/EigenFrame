---
title: Troubleshooting
description: "Fixes for common EigenFrame problems: blank windows, failed scans, misclassified frames, unapplied flats, stalled stacks, cache pressure, and performance tuning."
---

# Troubleshooting

Find the symptom below.

## The window is blank on Windows

EigenFrame renders through the WebView2 runtime. Windows 11 and recent Windows 10 updates ship it already; an older or locked-down Windows install may not have it, and the window stays blank on launch. Install the free Evergreen bootstrapper from [https://developer.microsoft.com/microsoft-edge/webview2/](https://developer.microsoft.com/microsoft-edge/webview2/) and relaunch. See [Installing EigenFrame](../start/install.md).

## macOS will not open it

The installer isn't signed with an Apple Developer certificate, so Gatekeeper blocks a plain double-click. Right-click (or Control-click) the installer, choose Open, and confirm once. You only need to do this the first time. See [Installing EigenFrame](../start/install.md).

## The scan found nothing

Work through these in order:

- **File extensions.** EigenFrame catalogs `.xisf`, `.fits`, `.fit`, and `.fts`. Anything else in the folder is invisible to the scan. See [Supported file formats](../library/supported-file-formats.md).
- **Intake scope.** A library folder can be scoped to specific frame types. If the scope excludes the type you added, those files are skipped on purpose.
- **Include subdirectories.** If your files sit in nested session folders, confirm the folder was added with subdirectories included.
- **Added versus scanned.** Adding a folder registers it; scanning is what actually walks it. Check that a scan has run since the folder was added.

See [Adding your library](../start/add-your-library.md).

## Everything came in as Unclassified

A file lands in Unclassified when EigenFrame can't read a usable header, or the header is missing the fields needed to tell Bias/Dark/Flat/Light apart. On the Artifacts page, open the Unclassified view: each row shows a Reindex control that forces a fresh read of that one file, and a bulk "Reclassify all errored" button re-reads every file stuck in a read error at once. Files that already decode fine but simply lack classifying keywords stay Unclassified until you set the type yourself.

## My masters came in as light frames

An integrated master built outside EigenFrame (PixInsight, WBPP) often carries `IMAGETYP=LIGHT` in its header, because the stacking tool that produced it wrote the type of the frames it stacked, not the type of the result. EigenFrame reads that header value literally unless told otherwise.

Fix it with the library folder's Override setting: pick a type there and every file scanned under that folder from then on uses it instead of the header. For finer control, a folder also accepts ordered import rules, pattern-matched and first-match-wins, where a rule's action can be Exclude or a type hint. Both the Override and the rules are forward-only: they affect files as they're scanned, not files already cataloged. To fix records that already came in wrong, use "Re-apply to existing records" next to the rules editor. It is record-only, never rewrites files on disk, and never flips a frame into a master or back.

## My session date is a day off

A session is one night for one rig. EigenFrame assigns the session date by taking the local capture time, subtracting twelve hours, and using the resulting date. A frame shot at 1 a.m. therefore belongs to the previous evening's session, and the date shown is always the evening the session started.

## Thumbnails are black

Linear data renders black until it is stretched. Adjust the black point and midtone in the viewer, and save the result to the rig so every frame on it opens the same way. The stretch is a display transform only, so it changes what you see and never the stored pixel values. If a frame is still black after the data has loaded and the stretch has settled, check that it isn't genuinely blank.

## A thumbnail says "Can't read this file"

EigenFrame tried to read the frame and the file is damaged: it is shorter than its header says, or its image data fails its checksum or does not decompress. Hover the tile to read the exact reason. EigenFrame stops trying to build that frame, leaves it out of background preparation, and a stack that includes it stops and names the frame. A master in this state is never assigned to a light, and a stack whose frames are assigned to it does not run, and names the master.

Press **Reject** on the tile to set the frame aside. If you replace the file with a good copy, EigenFrame picks the new file up on its own. If you repaired the file in place, use **Reindex** on its row on the Artifacts page to read it again.

## A flat is not being applied

The calibration assignment step looks for a flat master matching the light's filter, rig, and epoch, and reports why one couldn't be found. Common reasons:

- **No flat master exists yet** for that filter and date on this rig.
- **The light and the available flats sit on opposite sides of an epoch boundary.** An epoch is the stretch over which one flat still corrects your lights, and it ends when the optical response changes. A flat from before an optical-train change does not calibrate a light from after it, or the reverse.
- **The match fields don't line up.** The frame dimensions, binning, or filter differ between the light and the candidate flat.
- **No flat sits within the rig's flat rotation tolerance of the light's rotator angle,** on a rig whose flats depend on rotator angle. The row names the nearest flat and offers it in one click. See [flats and rotator angle](../calibration/how-calibration-is-assigned.md#flats-and-rotator-angle).

The session and target pages show the specific unresolved reason next to the affected frames, along with a link to build a flat for that filter and date when one is missing. For many nights at once, **Build masters** on the rig's Flats page lists every master the rig could build, with the reason each row is unchecked. See [building masters for many nights at once](../calibration/build-flat-masters.md#building-masters-for-many-nights-at-once).

## Alignment fails on many frames

Work through the likely causes:

- **Reference quality.** A poor alignment reference (odd rotation, out-of-focus, low star count) drags down every fit against it. Re-evaluate against a better reference.
- **Stale detection.** If stars were detected before a recalibration or a significant change to the frame, the detection is out of date and refitting won't help until it's redone.
- **Rig tolerance too tight.** A legitimate field rotation between sessions can exceed the rig's configured rotation or scale tolerance and land as Out of band even though the fit itself is fine. The tolerances are on the Equipment page.
- **Genuinely hard fields.** Sparse star fields, dense star fields, and large rotations between frames are harder to match and fail more often regardless of tuning.

A frame marked **Out of band** did produce a self-consistent fit, but its scale or rotation falls outside the rig's tolerance. It is advisory, and you can accept the fit yourself if you know the rotation is real. **Won't align** means no match was found at all. Nothing is culled automatically in either case.

For the full decision tree, see [when frames will not align](../stack/when-frames-will-not-align.md).

## My stack is sharp in the middle and soft in the corners

The fits read Aligned and the corners still drift a pixel or two. That is the field itself rather than a bad match: refraction compresses a field shot low in the sky, and a meridian flip turns the corner pattern of the optics with the camera. Press **G** in the Alignment Viewer for the corners grid to see it, choose **Rig** under **Distortion correction** and press **Apply to set** so the frames it helps drop out of the group, and where the drift follows a flip, stack one side of the meridian at a time from the **Mount side** selector in the stacking lab. See [the center is sharp but the corners drift](../stack/when-frames-will-not-align.md#the-center-is-sharp-but-the-corners-drift).

## A stack swirls or has dark holes near the corners

A stacked master whose corners swirl, smear into arcs, or carry empty holes was built from a distortion correction that does not describe the field. Run **Evaluate alignment** for that filter and stack it again. A correction is applied only when it passes a check first: it may not fold the image, move pixels further than the cap, or leave the corners no better than the plain fit. A correction that fails any of the three is refused, and those frames stack on their plain fit. See [distortion correction](../stack/alignment-viewer.md#distortion-correction).

## A stack failed or was cancelled

A stack fails when one of its source frames couldn't be prepared, usually a decode failure on that specific file. The failure names the artifact involved, so you can go straight to it instead of guessing. Reject that source and rerun the stack, or investigate the named file (corrupt download, unsupported variant, damaged on disk) if it's unexpected.

If the error begins **Stack source** and says the named file is unreadable, the problem is in the tile cache and the file is fine. Run the stack again.

## A flat master build failed

Open that night's filter in the flat dock. A banner at the top reads **✗ build failed**, or **✓ master · last rebuild failed** where an earlier attempt already produced a master, and carries the error text with a **Retry** button beside it. Retry resubmits the same build, and the banner clears once an attempt succeeds. The same night's row under Flats this night reads **✗ last rebuild failed** until then.

On **Build masters**, a failed master is listed under the progress line with its error, and its row reads **The last build failed**. Once the build has ended, **Retry and resume** checks that master again and builds it with every other checked master of those nights not built yet.

A failure that names a source flat is the decode problem described above: reject that frame and retry. The Stacks page holds the full record of the attempt, and in the Activity tray the job's error line expands to its full text when you select it.

## The app is slow, or it is using all my RAM

Performance Settings has the levers:

- **Read Concurrency**, how many whole-frame reads run in parallel for tile and thumbnail builds, counted per drive. Lower it for a library on a spinning disk. Network shares and cloud sources read 16 at a time, or this value when set higher.
- **Compute Concurrency**, tile build threads. Defaults to your CPU count, capped at 16.
- **In-Flight Memory Budget**, the ceiling on memory held by reads in progress. Reads back off once this fills rather than piling up.

Lower these on a memory-constrained machine and raise them on a workstation with headroom to spare. Both Read and Compute Concurrency at 2 or below noticeably slows everything down, and the settings page warns you if you land there. Changes apply immediately with no restart.

## My cache drive filled up

The tile cache is fully disposable. Every tile rebuilds on demand from your source frames, so nothing is lost if it is emptied. Performance Settings controls its footprint:

- **Cache Size Cap**, the overall disk ceiling for cached tiles.
- **Drive Free-Space Reserve**, keeps at least this much free on the cache drive regardless of the cap.
- **Drive Eviction Target**, how much to reclaim in one pass once the reserve is breached, so eviction doesn't thrash right at the edge.

If the cache is on the wrong drive entirely, changing the Cache Location field opens a guided relocation: move the existing cache to the new location, start fresh with an empty one, or switch and clean up the old files yourself later.

## My NAS was offline when I opened the app

An unreachable library folder is skipped during startup, not swept for missing files. It shows as Unreachable rather than losing its catalog: nothing is deleted, and once the drive or share comes back, the next scan reconciles it normally. If you're deliberately taking a folder offline for a while, pausing it avoids the Unreachable state entirely.

Network-mounted library folders on Linux have separately produced a stall report where background work appeared to hang. The underlying causes have been diagnosed and mitigated; if you're on Linux with a library folder on a network mount and see stalled progress, update to the latest version first.

## Still stuck

See [Reporting a problem](./reporting-a-problem.md).
