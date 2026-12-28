# Multi-Object Tracking — Research Overview

**Earlier observations (t−2, t−1) → Current observation (t)**

![Illustrative top-down view of vehicles retaining IDs 17 and 24 across three successive observations.](../../assets/v1-tracking-identity-cover.jpg)

*Concept illustration — Faded vehicles represent earlier observations; solid vehicles represent the current observation. Each vehicle retains its ID (17 or 24) across time, illustrating temporal association rather than independent detections. Actual V1 research outputs appear in the gallery.*

## Research Notes

**Research question:** Can detections be associated across successive frames while retaining useful observations and persistent object identities?

**What we tried:** YOLOv8m detections with ByteTrack; raw-versus-tracked comparisons and investigation of track activation, confidence settings, lost detections and identity switches.

**Decision:** Treat the default tracking configuration as a precision–recall trade-off, not an unqualified improvement over detection alone, and investigate why detections are lost.

**Headline result:** Compared with raw YOLOv8m, default ByteTrack output increased precision from 0.749 to 0.885 but reduced recall from 0.736 to 0.498; F1 fell from 0.743 to 0.637.

**What this does not prove:** These box-matching statistics do not by themselves quantify identity persistence, and a single tracked still cannot establish tracking accuracy or operational reliability.

## Visual Demonstrations

[Open the Visual Gallery](Visuals.md) — archived model outputs, comparisons, failure cases and measured results.

## Research Documentation

- [Technical Research Report (PDF excerpt, 16 pages)](Report_Excerpt.pdf) — original methodology and results for this research area; shared methodology may overlap the other report excerpts.
- [Browse Multi-Object Tracking Documentation](Research_Documentation.md) — historical project log, source code and supporting evidence.

[Back to research areas](../../Visuals.md)
