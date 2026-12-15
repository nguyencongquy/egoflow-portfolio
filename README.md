# EgoFlow | 3D LiDAR annotation and tracking

**Nguyen Cong Quy · Computer vision and software engineering**

I worked on Team G05’s 3D annotation tool from planning through evaluation. My focus was helping annotators decide when to trust an automatically placed box and when to correct it. I developed and refined the LiDAR assistance workflow, integrated it into Studio and built the comparisons used to review its results.

![Illustration of a vehicle turning between two keyframes and a box fitted to the current scan](keyframes.svg)

When a vehicle turns between two labelled frames, a straight path between its endpoints can put a 3D box outside the vehicle. EgoFlow lets an annotator inspect that estimate against the LiDAR points, adjust the box and check the object's identity across six camera views.

## What I designed and built

| Area | My contribution |
| --- | --- |
| Planning and architecture | I mapped out how motion estimates, scan-based corrections and human review should interact. I proposed acceptance tests for changes to the tracking workflow. |
| Algorithm development | I implemented the Studio integration for two-keyframe interpolation and short-term prediction. The workflow compensates for sensor motion before estimating the object's path. |
| Algorithm refinement | I adapted the box-fitting logic to use points from each intermediate scan and retain the original estimate when too few points support a correction. I checked which individual boxes improved or regressed. |
| Product interface | I added controls for replaying research cases in Studio and revised the inspector, timeline and review panels. I also developed the English interface for my portfolio edition. |
| Evaluation | I built paired replays and a dashboard that compares predicted and reference boxes frame by frame. Reviewers can inspect centre error, heading error and 3D overlap together. |

**Tools I used** · Python, NumPy and SciPy for geometry and evaluation · React, TypeScript and Three.js for the interface and 3D viewer

## A design decision I made

A tight box around a cluster of points can still follow the wrong vehicle. I proposed keeping the motion estimate and the scan-fitted box separate so a reviewer could trace a correction back to its source. In Studio, an annotator can check the track against six camera views before accepting a change.

## What the evaluation measured

I replayed the same inputs and timestamps for each method on eight selected objects from [nuScenes mini](https://www.nuscenes.org/). The two tasks have different information available to them.

| Task | Baseline | Assisted method | Result |
| --- | --- | --- | --- |
| Interpolate between known keyframes | Automatic interpolation | Refine the box using each intermediate scan | Mean 3D IoU rose from **0.426 to 0.957** across 51 scorable frames |
| Predict the next position using past frames only | Bounded constant velocity | History-based prediction | Mean centre error fell from **31.70 cm to 25.51 cm** across nine forecasts |

Two intermediate positions lacked reference boxes and were excluded. The forecasting error fell by 19.5% on this small sample. The interpolation method uses a scan from the frame being labelled, so its result cannot be interpreted as forecast accuracy.

## Scope and attribution

This personal case study covers my work on a shared Team G05 project. The diagram uses synthetic points. Explore the [EgoFlow source code, algorithms and tests](https://github.com/nguyencongquy/egoflow) for implementation details. These retrospective results describe selected cases. Performance on unseen driving sequences and the effect on annotation time remain open questions.

Dataset reference — Caesar et al., [nuScenes: A Multimodal Dataset for Autonomous Driving](https://openaccess.thecvf.com/content_CVPR_2020/html/Caesar_nuScenes_A_Multimodal_Dataset_for_Autonomous_Driving_CVPR_2020_paper.html), CVPR 2020.
