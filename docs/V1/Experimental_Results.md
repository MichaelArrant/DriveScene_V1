# DriveScene V1 — Experimental results

[Project overview](../../README.md) · [Technical report](DriveScene_V1_FinalReport.pdf) · [Project log](V1_project_log.md)

This page explains the measured results from the three research areas: object detection, multi-object tracking, and semantic segmentation. The tables show development-benchmark performance, not an independent final test or a safety certification.

## Experimental Scope

| Metric | Value |
|---|---:|
| Driving sequences evaluated | 12 |
| Total benchmark source frames | 2,329 |
| Frames with ground-truth objects | 2,316 |
| Labeled object instances | 27,922 |
| Object categories | 6 |
| Detector architectures compared | 3 |
| Segmentation architectures evaluated | 2 |
| Segmentation training images | 160 |
| Segmentation validation images | 40 |

Dataset: BDD100K.

The object detection and tracking investigations evaluate sequences of driving images. Of the 2,329 source frames, 2,316 contain annotated objects; the 27,922 labeled object instances count appearances across frames, not 27,922 unique road users. The benchmark compares model predictions against these human-provided reference labels. The segmentation investigation is separate, using 160 images for training and 40 for validation. This small development split is useful for comparing approaches, but it limits how broadly the results can be generalized.

## Selected Experimental Results

### Object Detection Benchmark

This experiment compares three detectors that predict bounding boxes and object classes in individual camera frames. The confidence threshold is the minimum model score required to retain a detection. It is different from intersection over union (IoU), which measures how much a predicted bounding box overlaps a reference box.

| Model | Confidence | Precision | Recall | F1 | Mean matched IoU |
|---|---:|---:|---:|---:|---:|
| YOLOv8m | 0.20 | 0.796 | 0.709 | 0.750 | 0.828 |
| YOLO11m | 0.20 | 0.807 | 0.695 | 0.747 | 0.831 |
| RT-DETR-L | 0.40 | 0.819 | 0.580 | 0.679 | 0.840 |

**How to read the metrics:** Precision is the fraction of reported detections that correctly match an annotated object. Recall is the fraction of annotated objects that are successfully detected. F1 combines precision and recall using their harmonic mean, so neither a high precision nor a high recall alone guarantees a strong score. Mean matched IoU measures bounding-box overlap only for successful matches; missed detections are not included in that average.

**What the results show:** At the selected confidence thresholds, YOLOv8m achieved the highest F1 (0.750), narrowly ahead of YOLO11m (0.747). RT-DETR-L had the highest precision (0.819) and mean matched IoU (0.840), but lower recall (0.580): its accepted detections were more often correct, yet it missed more annotated objects. YOLOv8m offered the best precision–recall balance on this development benchmark and was carried into the tracking investigation. The small F1 difference between the two YOLO models does not establish that one is generally superior; the confidence thresholds were selected using the development results rather than an independent test set.

[View detector benchmark plots](../../results/benchmark/plots/)

### Tracking Failure Investigation

A detector reports objects in each frame independently; a tracker attempts to associate detections across consecutive frames, assigning identities to the same road users over time. This comparison asks whether adding the default ByteTrack configuration to YOLOv8m preserves the quality and coverage of the detections delivered downstream.

| Configuration | Precision | Recall | F1 |
|---|---:|---:|---:|
| Raw YOLOv8m | 0.749 | 0.736 | 0.743 |
| Default ByteTrack output | 0.885 | 0.498 | 0.637 |

**What the results show:** Precision increased from 74.9% to 88.5%, while recall fell from 73.6% to 49.8%. The saved benchmark counts make the trade-off concrete: raw YOLOv8m reported 20,560 correctly matched detections and 6,880 false alarms; the default tracked output had 13,904 correct matches and 1,800 false alarms. Although the tracker produced fewer false alarms, it also returned fewer correct matches, and the number of missed annotated instances increased from 7,362 to 14,018. F1 therefore declined from 0.743 to 0.637.

This motivated the investigation of tracker activation, confidence thresholds, and detection survival in challenging driving conditions. These are per-frame detection-matching metrics, not measures of how consistently a tracker preserves the same identity over time. A higher precision alone does not imply better tracking.

[View tracking comparison results](../../results/benchmark/raw_vs_tracked_overall.csv)

### Semantic Segmentation

Unlike object detection, which draws bounding boxes, semantic segmentation assigns a class to each image pixel. Here, U-Net and DeepLabV3 predict the background, main drivable area, alternative drivable area, and lane markings. Class IoU is the number of pixels correctly assigned to a class divided by the total number of pixels assigned to that class in either the prediction or the reference. Mean foreground IoU averages the three non-background class IoUs so background performance cannot dominate the result.

| Class | U-Net | DeepLabV3 |
|---|---:|---:|
| Background IoU | 0.874 | 0.909 |
| Main drivable area IoU | 0.431 | 0.562 |
| Alternative drivable area IoU | 0.156 | 0.216 |
| Lane IoU | 0.160 | 0.138 |
| Mean foreground IoU | 0.249 | 0.305 |

**What the results show:** DeepLabV3 improved mean foreground IoU from 24.9% to 30.5% (5.6 percentage points), with its strongest improvement in main drivable area, from 43.1% to 56.2%. But lane IoU dropped from 16.0% to 13.8%. Thin lane markings are a difficult pixel-level target: small errors in their position can substantially reduce overlap. A better overall foreground average therefore does not mean the model improved at every task.

Architecture and initialization both changed (the DeepLabV3 model used pretrained weights), so this comparison does not isolate the contribution of either model architecture or transfer learning. The small training and validation datasets also limit the conclusion. A predicted road mask identifies visually estimated road regions; it does not establish that they are physically unobstructed or safe to drive on.

## Benchmark Visualizations

The saved plots provide more detail than the aggregate tables: the confidence sweep shows how the precision–recall trade-off changes with the acceptance threshold, while the time-of-day, class, and object-size plots reveal which conditions and object groups drive performance differences. The raw-versus-tracked plot visualizes the trade-off discussed above.

- [Overall detector metrics](../../results/benchmark/plots/01_overall_detector_metrics.pdf)
- [Confidence threshold sweep](../../results/benchmark/plots/02_confidence_threshold_sweep.pdf)
- [Time-of-day performance](../../results/benchmark/plots/03_timeofday_f1.pdf)
- [Class-level F1 scores](../../results/benchmark/plots/04_class_level_f1.pdf)
- [Object-size recall](../../results/benchmark/plots/05_object_size_recall.pdf)
- [Raw YOLO versus ByteTrack](../../results/benchmark/plots/06_raw_yolo_vs_bytetrack.pdf)

## Limitations

DriveScene V1 is an experimental perception project,
not a complete autonomous driving system.

- No vehicle control or trajectory planning.
- No metric depth or velocity estimation.
- No controlled real-time inference benchmark.
- Limited segmentation training dataset.
- No independent final test benchmark.
- Continued performance degradation under
  challenging lighting and small-object conditions.

## Technologies

Python | PyTorch | OpenCV | Ultralytics |
YOLOv8 | YOLO11 | RT-DETR | ByteTrack |
U-Net | DeepLabV3 | BDD100K

## Dataset Acknowledgment

This research uses the BDD100K driving dataset.

Official dataset website: https://bdd-data.berkeley.edu/

## Related material

- [Original project specification](DriveScene_v1_Assignment.pdf)
- [V2 roadmap (historical)](v2_roadmap.md)
- [Raw data (numerical data, plot inputs and results)](../../results/)
