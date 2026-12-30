# DriveScene V1 - 2026

[![DriveScene V1 — Dash Computer Vision. Three vehicles tracked with colored paths and IDs 4, 9, and 17. Explore the research.](docs/V1/assets/banner.webp)](docs/V1/Visuals.md)

Independent computer vision research by **Michael Arrant**. DriveScene V1 investigates how camera-based perception detects objects, follows them over time and identifies road and lane regions using BDD100K driving data. The emphasis is on measuring performance, understanding failure cases and evaluating improvements — **not a road-ready driving system**.

**[Explore the Three Research Areas](docs/V1/Visuals.md)** — object detection, multi-object tracking, and road and lane segmentation through research overviews and visual demonstrations.

[Watch the YouTube overview](https://www.youtube.com/watch?v=-aNRKurDHWU)

## Selected experimental results

| Research area | Main finding |
|---|---|
| Object detection | YOLOv8m reached F1 = 0.750 at confidence 0.20 on the development benchmark, narrowly ahead of YOLO11m (0.747). |
| Multi-object tracking | Default ByteTrack increased precision from 0.749 to 0.885 but reduced recall from 0.736 to 0.498. |
| Road and lane segmentation | DeepLabV3 improved mean foreground IoU from 0.249 to 0.305 versus U-Net, but lane IoU decreased from 0.160 to 0.138. |

F1 balances precision and recall. IoU measures overlap with the reference annotation. These are measured development-benchmark results; the segmentation comparison changed both architecture and initialization.

[Detailed results, benchmark plots and experimental scope](docs/V1/Experimental_Results.md)

## Core perception pipeline

![DriveScene V1 camera perception architecture: detector comparison, YOLOv8m and ByteTrack tracking, U-Net and DeepLabV3 segmentation, and evaluation](docs/V1/assets/perception-architecture.png)

## Technical investigations

- **Object detection:** Compared YOLOv8, YOLO11 and RT-DETR; examined confidence thresholds, lighting, weather, object size and detection errors.
- **Multi-object tracking:** Investigated detections lost during tracking, activation rules, confidence settings, identity switches and image resolution.
- **Semantic segmentation:** Prepared training masks, investigated U-Net background collapse and loss functions, and compared U-Net with pretrained DeepLabV3.

## Start here

[Explore the Three Research Areas](docs/V1/Visuals.md)

## Research Documentation

[Browse all research documentation](docs/V1/README.md) — technical report, historical project log, source code, experimental data, and supporting evidence.

## Reproduction

If you are interested in reproducing the experiments, see the [Reproduction Guide](docs/V1/Reproduction.md).
