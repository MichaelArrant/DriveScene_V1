# Object Detection — Research Overview

![Illustrative class-labeled boxes around vehicles and a pedestrian.](../../assets/v1-object-detection-concept.jpg)

*Concept illustration — Recognizing object classes and bounding boxes in a single camera frame, not linking identities over time. Not a measured research output.*

## Research Notes

**Research question:** Compare camera-based object detectors and confidence thresholds on the BDD100K development benchmark.

**What we tried:** YOLOv8m, YOLO11m and RT-DETR-L, with confidence sweeps and analysis by time of day, class and object size.

**Decision:** Carry YOLOv8m into the tracking investigation after the detector comparison.

**Headline result:** At confidence 0.20, YOLOv8m achieved F1 = 0.750, versus YOLO11m at 0.747. RT-DETR-L achieved F1 = 0.679 at confidence 0.40. These are selected-threshold development results.

**What this does not prove:** The small detector ranking difference does not establish superiority on an independent test set, nor was controlled real-time inference performance benchmarked.

## Visual Demonstrations

[Open the Visual Gallery](Visuals.md) — archived model outputs, comparisons, failure cases and measured results.

## Research Documentation

- [Technical Research Report (PDF excerpt, 20 pages)](Report_Excerpt.pdf) — original methodology and results for this research area; shared methodology may overlap the other report excerpts.
- [Browse Object Detection Documentation](Research_Documentation.md) — historical project log, source code and supporting evidence.

[Back to research areas](../../Visuals.md)
