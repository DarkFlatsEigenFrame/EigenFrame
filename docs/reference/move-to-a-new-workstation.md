---
title: How do I move EigenFrame to a new workstation?
sidebar:
  label: Moving to a new workstation
description: "Carry your library list, rigs, calibration assignments, rejections, alignment work and settings to a new workstation: what to copy, and in what order."
---

# How do I move EigenFrame to a new workstation?

Copy your frames to the new workstation, then copy EigenFrame's `EigenFrame` application-data folder, described in [where EigenFrame stores its data](./where-eigenframe-stores-its-data.md), then start EigenFrame. It carries on where the old one stopped: the same library folders, rigs and logbook, calibration assignments, rejections, alignment references and fits, presets, settings, and remembered view preferences. If you moved prepared data out of the `EigenFrame` folder, that folder comes too.

EigenFrame finds each frame, master and stack by the full path it had on the old workstation. The move carries everything across when both workstations run the same operating system, are set to the same time zone, and have each of these at the same path:

- Every library folder listed in **Manage Library**.
- The folders your masters and stacks are saved to, from the **Stack Outputs** page and any rig's own **Stack output paths**.
- **Prepared data location** in **Performance Settings**, when you set it to a folder of your own.

On Windows, the same path means the same drive letters, and the same user name for anything under your user folder. Give each drive, and each mapped network share, the letter it had on the old workstation before you copy anything to it. The default stack output folders sit in your `Pictures` folder, under your user folder. On Linux and macOS, the same path means the same mount points and the same home directory.

Frames on a network share or NAS stay where they are. Nothing in them needs copying: connect the share on the new workstation at the path EigenFrame knows it by. A library folder added by drive letter, such as `Z:\Astro`, needs the share mapped to that letter. One added by network path, such as `\\nas\astro`, needs the same server and share name. The two are different paths to EigenFrame, so map the share the same way it was on the old workstation.

## Before you start

On the old workstation, note the paths that must exist on the new one:

- Each library folder's path, from **Manage Library**.
- The four templates on **Stack Outputs**, and any rig's own **Stack output paths** in its Equipment Groups editor.
- **Prepared data location**, from **Performance Settings**. Note **Cache Location** too; step 5 uses it.

Let any running scan or stack finish, or stop it, and let a **Cache Location** or **Prepared data location** move complete. Then quit EigenFrame.

## Move it

1. **Copy your frames, masters and stacks to the new workstation at the same paths.** Frames on a network share need no copy; connect the share instead. Use a copy that keeps each file's modified date: File Explorer, `robocopy`, `rsync -a` and `cp -p` all do. A frame whose size or modified date differs from its record is read again from its header, which replaces anything you set on it with **Edit / reclassify** and any type an [import rule](../library/import-rules.md) gave it.
2. **Install EigenFrame on the new workstation** from [installing EigenFrame](../start/install.md), at the same version as the old one or newer. If EigenFrame opens after installing, quit it.
3. **Replace the new workstation's `EigenFrame` folder with the old one.** If the new workstation already has an `EigenFrame` folder, delete it, then copy the old workstation's `EigenFrame` folder into its place whole, every file and subfolder included. Copy it from the old workstation only while EigenFrame is closed there.
4. **Copy the prepared data folder, if you set Prepared data location,** to the same path on the new workstation. It holds the thumbnail and surface model of every flat you deleted with **Delete mastered flats**, and those exist nowhere else. The rest of it rebuilds as you open frames. While its drive is not connected, EigenFrame keeps prepared data in its own folder.
5. **Check Cache Location, if you set it.** The tile cache needs no copying: it rebuilds as you view frames. When **Cache Location** names a folder the new workstation cannot create, such as one on a missing drive or under another user's folder, EigenFrame closes as it starts. Open `performance.json` in the `EigenFrame` folder and set `"cacheLocation"` to `""` before starting EigenFrame; the cache then lives in the `EigenFrame` folder.
6. **Start EigenFrame.** It checks every library folder against the disk in the background. When that finishes, **Manage Library** shows each folder **Ready** with the frame count it had before.

## Start EigenFrame after the copy finishes

On every start, EigenFrame compares each library folder with what is on disk.

- A folder that is not there at all shows **Unreachable**, and its records stay exactly as they were. See [my NAS was offline when I opened the app](../library/offline-drives-and-nas.md).
- A folder that is there but still filling up reads as a folder whose files were deleted, and the frames not yet copied leave the catalog. When they arrive, they return as new frames: un-rejected, with their rig assigned afresh, and without anything you set on them with **Edit / reclassify**.

So finish step 1 before step 6. A library folder on a drive or share you connect later is safe while its path does not exist. Connect it once its copy is complete, then press **Re-index** on the folder. A library folder that is itself a mount point is there even when nothing is mounted on it, so mount it before starting EigenFrame.

## After the first start

- **Performance Settings.** **Compute Concurrency** and **Alignment evaluate concurrency** hold the values sized to the old workstation's CPU, and any memory budget you set was sized to its RAM. Set them for this one. See [performance and cache](./performance-and-cache.md).
- **Cloud sources.** Their credentials come across with the `EigenFrame` folder, so any copy of that folder holds them.

Keep the old `EigenFrame` folder until the new workstation shows your library as it was.

## Related

- [What should I back up, and how do I start over?](./where-eigenframe-stores-its-data.md)
- [Library folders](../library/library-folders.md)
- [My NAS was offline when I opened the app](../library/offline-drives-and-nas.md)
- [Where stacks are saved](../stack/where-stacks-are-saved.md)
- [Performance and cache](./performance-and-cache.md)
- [Installing EigenFrame](../start/install.md)
