---
source_url: "https://www.cps-i.com/en/lab"
captured_at: 2026-12-29T05:00:32Z
title: "The Lab: Decapsulation, Delayering & Die Imaging | CPS"
tool: firecrawl
---

> **网页快照**：2026-12-29 05:00 UTC 抓取自 [原始页面](https://www.cps-i.com/en/lab)（工具：firecrawl）。

# The Lab: Decapsulation, Delayering & Die Imaging | CPS

Technical foundation

# Circuit analysis is only as good as the lab behind it

No amount of care in schematic recovery can make the result more accurate than the imagery it was built from. That is why decapsulation, delayering and imaging all happen in house.

## Four processes

Any one of them can be where a project stalls.

1. 01

### Decapsulation

Grounded in experimental work on silicon and chemical reagents, samples are opened and decapsulated. A dedicated R&D team develops our own wet chemistry to suit different package materials.

![Exposed die after decapsulation, showing the full die surface and surrounding package structure](https://www.cps-i.com/images/decap-800.jpg)

Decapsulation: exposed die after lid removal, with X-ray reference
2. 02

### Delayering

RIE equipment performs reactive ion etching on the bare die, removing silicon dioxide, silicon nitride and similar dielectrics layer by layer. Depending on the part we also use CMP slurry with silicon carbide, or a chemical etch followed by polishing. Each method has trade-offs and both are often needed.

![Layer structure of a die: metal layers stacked above the substrate](https://www.cps-i.com/images/delayer-stack-640.jpg)

Delayering: M1–M12 layer stack imagery
3. 03

### Die imaging

A modified scanning electron microscope with custom software captures imagery at large scale, wide area and very high speed, then our own stitching software assembles it into a complete die image. Magnification is chosen per layer according to process, composition and routing density.

![Scanning electron microscope and supporting equipment in the CPS lab](https://www.cps-i.com/images/lab-800.png)

Die imaging: SEM equipment in the lab
4. 04

### Cross-section

Site-specific cross-sectioning, vertical structure SEM imaging and dimensional measurement. Resolving the structure of advanced processes helps customers judge process generation and layer construction accurately.

![SEM image of a die cross-section with seven dimensional annotations, the smallest 495.7 nm](https://www.cps-i.com/images/cross-section-800.jpg)

Cross-section: SEM with dimensional annotation

## The same region, captured one layer at a time

This is what delayering actually looks like — every layer has to be removed, refocused and imaged again, and no two look alike.

Top

Bottom

![Die imagery of metal 6, the same region captured layer by layer](https://www.cps-i.com/images/layer-M6-1100.webp)![Die imagery of metal 5, the same region captured layer by layer](https://www.cps-i.com/images/layer-M5-1100.webp)![Die imagery of metal 4, the same region captured layer by layer](https://www.cps-i.com/images/layer-M4-1100.webp)![Die imagery of metal 3, the same region captured layer by layer](https://www.cps-i.com/images/layer-M3-1100.webp)![Die imagery of metal 2, the same region captured layer by layer](https://www.cps-i.com/images/layer-M2-1100.webp)![Die imagery of metal 1, the same region captured layer by layer](https://www.cps-i.com/images/layer-M1-1100.webp)![Die imagery of poly layer (devices), the same region captured layer by layer](https://www.cps-i.com/images/layer-POLY-1100.webp)

Metal 6Layer 1 of 7Pick a layer, or use the arrow keys

Below are seven layers of the same region on the same die. Stepping from M6 at the top down to the poly layer, the metal routing changes completely at each level until the devices underneath are exposed. Schematic recovery is the work of comparing these seven captures — and the layers below them — against one another.

## The four kinds of difficult sample

Delayering is the most universal step in the lab, and the one most likely to stall.

### Uneven surfaces and 3D packaging

Uneven surface treatment or 3D packaging makes delayering the hardest part of the flow. Since mobile devices became ubiquitous, small-form, 3D and SiP multi-die packages have become common.

### 3D NAND beyond 128 layers

The more layers, the harder cumulative delayering error is to contain — any one layer can be the one that writes off the whole part. We are currently working on 3D flash memory with more than 128 layers.

### SiP with 10 dies

On the packaging side, we have successfully handled SiP assemblies containing as many as 10 ICs.

### 3nm process

More than ten 3nm process ICs have now been analysed. In 2016, the node we had just solved was 16nm.

## Equipment

What the circuit analysis flow actually uses.

| Equipment | Used for |
| --- | --- |
| **Scanning Electron Microscope** SEM | Primary tool for layer-by-layer die imaging, and for observing cross-section structure |
| **Focused Ion Beam** FIB | Site-specific sectioning to prepare cross-sections for internal structure examination |
| **Optical Microscope** OM | Surface inspection and low-magnification imaging |
| **Reactive Ion Etcher** RIE | Removing silicon dioxide, silicon nitride and other dielectrics, layer by layer |
| **CMP polishing** CMP | Chemical mechanical polishing with silicon carbide, grinding metal and via layers at constant rate |

## The detail in imaging

After separation, every layer needs its capture conditions decided again.

Once layers are separated, magnification is set per layer according to process, material composition and routing density. Different metal layers on the same die do not share the same conditions.

The large volume of captured frames is then stitched by our own software into a complete die image. That image is the sole basis for schematic recovery — and it is exactly what you step through layer by layer inside BrigenOne.

![Stitched full-die image showing one complete metal layer](https://www.cps-i.com/images/full-die-800.jpg)

Stitched full-die image: whole-chip view of a single metal layer

## Send us the difficult sample first

Advanced nodes, 3D packaging and SiP are all welcome for evaluation. The evaluation report tells you feasibility, scope and cost.

[Get in touch](https://www.cps-i.com/en/contact/)
