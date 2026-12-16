---
title: How do I make my good frames count more?
description: "How noise, Transparency, the six importance sliders and the weight floor set how much a frame counts in a stack, and how to read the projected relative SNR and each share."
---

# How do I make my good frames count more?

Every frame in a stack carries a combine weight. A pristine sub can count for more than a marginal one without you having to reject the marginal one outright. The controls for this live in the stacking lab's Settings tab beside rejection and normalization; see [Integrating aligned frames](./integrate-aligned-frames.md) for the lab and [Rejection and normalization](./rejection-and-normalization.md) for the rest of it. This page is about the weight itself: what sets it, and what it costs you when you push it around.

## Objective baseline, subjective importance

Each frame's weight starts from an objective baseline set by two measurements: its background noise and its [Transparency](../inspect/transparency.md). A quieter frame already outweighs a noisier one before you touch a single slider, a frame shot under a brighter sky counts for less in proportion to its extra noise, and a frame dimmed by haze or thin cloud counts for less in proportion to the starlight it lost. A frame without a Transparency value is weighted by its noise alone. That baseline is the mix that maximizes stacked SNR. Your six importance sliders sit on top of it and shift it toward what you care about. With the weight floor at 100% the sliders have no effect and the weighting is the objective baseline alone. Push a slider up and frames that score well on that metric count for more, which can trade away some of that theoretical SNR for a stack that better matches your taste, sharper stars, rounder stars, whatever the slider expresses. The **Projected relative SNR** readout, covered below, is how you see that trade as it happens.

## The six importance axes

Each axis is a slider from 0 to 100, one direction fixed by the metric, lower is better for FWHM, HFR, eccentricity and background, higher is better for star count and SNR. You only set how much a metric matters; the app applies the direction.

- **FWHM**, sharpness. Shipped default **15**.
- **HFR**, half-flux radius. Shipped default **0**.
- **Eccentricity**, roundness. Shipped default **5**.
- **Star count**, transparency and depth. Shipped default **20**.
- **SNR**, per-star detection SNR. Shipped default **0**.
- **Background**, sky background level. Shipped default **0**.

SNR defaults to zero because the objective baseline already weights every frame for stacked SNR. Background defaults to zero because a high background usually means bad data to remove with a threshold or a reject, not data to keep and merely down-weight.

> **Screenshot:** The Ranking tab's importance sliders with their shipped default values.

## Weight floor

A floor limits how far your importance sliders can push a frame down, so a frame that scores poorly on them never vanishes to almost nothing. It reads as a single percentage: the frame that scores worst on your importance settings still keeps at least that fraction of its objective weight. At 100% the sliders have no effect. The shipped default is **20%**.

## Reference frames

Before frames combine, each one is matched to a shared baseline level. That baseline is built from the top **N** frames of the same filter rather than one arbitrary frame, the median of their stats, so a single mediocre frame never anchors the whole stack. The shipped default is **5** frames, set by **Reference frames** in the Settings tab. The baseline sets the level of the stacked output; each frame's share of the stacked signal is the same whichever frames form it.

## Localized quality weighting

Frame quality is not uniform across the field. Corners can be softer than the center, and a meridian flip rotates that pattern relative to the sky. Localized quality weighting weights each region of every frame by its own local sharpness and quality, on top of your importance weights, rather than treating each frame as one flat number. It is on by default; turn it off to weight each frame uniformly across its whole area.

> **Screenshot:** The Localized quality weighting toggle with its helper text about corners, center, and meridian flips.

## The Ranking tab and projected relative SNR

The stacking lab's **Ranking** tab lists every contributing frame in ranked order, so you can see the effect of your importance settings on the actual set of frames before you submit. Each row shows the frame's combine **weight**, with the heaviest frame at 1.00, and its **share**: the percentage of the stacked signal that frame supplies. Shares across the list add up to 100%. Hover a row for the frame's quality score. The list stays live as you move a slider or change **Reference frames**.

Above the list sits **Projected relative SNR**: the percentage of the best SNR these frames allow that your importance weights and weight floor keep. It reads 100% with the weight floor at 100%. Hover it for the same figure for a plain average of the frames. The gauge is the feedback loop for the importance sliders. A value near 100% means your taste is nearly free; a lower value is the stacked signal-to-noise the frames you are favoring cost you.

Under the gauge, **Transparency measured on m of n frames.** counts the frames whose Transparency the weight uses; the rest are weighted by noise alone, even when Cull by metric shows a Transparency value for them. When some of those frames need their stars detected again, a **Detect stars on N frames** button sits beside that line. It detects stars again on just those frames, measures their Transparency and refreshes the list, with its progress counter on the button.

> **Screenshot:** The stacking lab's Ranking tab with the projected relative SNR readout and the Transparency measured line.

## Where importance is authored

The six importance sliders are authored in [Cull by metric](../inspect/culling-frames.md#cull-by-metric), not in the stacking lab. There they are live controls with a histogram; here in the stacking lab they show as read-only context, collapsed to a one-line summary by default with a control to expand and see the full set of sliders. Only **Weight floor** and **Reference frames** stay editable from the stacking lab itself.

A saved set of importance weights can live at three scopes: a single filter, a whole target, or the rig's default. Beside **Quality weighting**, **from this filter**, **from this target** or **from the rig** names the scope supplying the values in use. **Save rig defaults** saves the weight floor, reference frames and localized switches for the rig.

## Related

- [Integrating aligned frames](./integrate-aligned-frames.md)
- [Rejection and normalization](./rejection-and-normalization.md)
- [Culling frames](../inspect/culling-frames.md)
- [Star detection and frame quality](../inspect/star-detection-and-frame-quality.md)
- [Where stacks are saved](./where-stacks-are-saved.md)
