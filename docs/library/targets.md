---
title: Why do I have two M31 targets, and why didn't my two nights merge?
description: A target is an object name paired with a rig, matched literally with no normalization. Why two rigs on one object make two targets, and how the Targets list works.
---

# Why do I have two M31 targets, and why didn't my two nights merge?

A target is one object name on one rig. Every light with the same object header and the same rig lands on the same target, no matter how many sessions or how many months separate them. See [rigs and equipment groups](./rigs-and-equipment-groups.md) for how a rig is discovered; a target assumes a frame already carries one.

## The object name is read literally

EigenFrame takes the object string straight from the frame's header. It is not normalized, not trimmed to a catalog form, and not fuzzy-matched against anything. Two nights that carry the same object string on the same rig land on one target, whatever the gap between them.

Two spellings of the same object name in your capture software (`M31` versus `M 31`) produce two separate targets with no way in EigenFrame to merge them, so keep the object field consistent across a target's sessions.

The same rule read the other way: one object name used for two different projects (a `Panel 2` in a Veil Nebula folder and a `Panel 2` in a Heart and Soul folder, on the same rig) lands both sets of lights on one target. To separate them, rename the object on one set: open **Artifacts**, pick Frames and the Light subtype, type part of the folder path into the **File path** filter to isolate one project's frames, select them, and use **Edit / reclassify** to set a new object name. The Targets list then shows one row per name. Frames that move to a new name lose their alignment fits and are screened again on the new target.

## No object name

A light with no object header at all is grouped under `Unknown Target` rather than left out of the catalog. It still gets a target, on whichever rig it matched, and behaves like any other target from there.

## Two rigs, two targets

The same object shot on two rigs produces two separate targets, and this is deliberate. Two rigs mean two focal lengths and, usually, two sensors, so their frames cannot align to a shared framing or combine into one stack. Each rig's data is kept as its own target, with its own alignment reference, its own filters, and its own stacks.

That is the answer to the two M31 targets: one target per rig, each carrying the data that can actually be stacked together.

> **Screenshot:** The Targets list showing two M31 rows, one per rig.

## The Targets list

Open **Targets** from the library nav. The line at the top left counts the targets in view and totals their integration hours; it follows the search box and the rig menu, so with one rig picked it is that rig's total.

The search box filters by object name and by rig name together, matching either.

The rig menu narrows the list to one rig, or **All rigs**. Frames that matched no rig are listed as **Unassigned**, last. The menu only appears once you have more than one rig; a single-rig library has nothing to filter.

**Sort** offers four orderings: **Last imaged** (default, newest first), **Integration time**, **Last accessed**, and **Alphabetical**.

The top line, the search box, the menus and the filter column headings stay in place; only the rows scroll. Changing the search, the rig or the sort starts the rows from the top. While EigenFrame stays open, the list keeps your search, rig and sort: coming back with **← Targets** on a target page, **Targets** in the nav or Back returns to the same list at the same place.

Each row shows a thumbnail, the object name, the session count, the total integration, the hours for each filter, and the date the target was last imaged. When more than one rig is in view, the rig name sits beside the session count. Filters have one column each, headed by the filter name, so a filter's hours line up from row to row and a filter a target lacks leaves its cell empty. A thin line under each filter's hours, in the filter's colour, is drawn relative to the target's largest filter, so a short line marks a filter that is behind the others. On a narrow window the filter hours wrap onto one line under the object name.

> **Screenshot:** The Targets list with the rig menu open and the filter columns lined up across several rows.

## Opening a target

Click a row to open its target page. The header carries the alignment reference and a status badge: **Stacked** once the target has a completed master, otherwise **Culled** once any of its frames are rejected, otherwise **Acquiring**; the tabs below it are **Overview**, a per-filter coverage summary for the whole target, then one tab per filter you have data for. Each filter tab is the workbench for that filter's frames and masters, covered in [culling frames](../inspect/culling-frames.md), [choosing an alignment reference](../stack/choose-an-alignment-reference.md) and the stacking pages. Once the target has an L, R, G and B master, Overview also carries a **Color** section that opens [Linear processing](../stack/linear-processing.md).

## Related

- [Rigs and equipment groups](./rigs-and-equipment-groups.md)
- [How nights are grouped into sessions](./sessions.md)
- [What is the alignment reference and how do I change it?](../stack/choose-an-alignment-reference.md)
- [Culling frames](../inspect/culling-frames.md)
