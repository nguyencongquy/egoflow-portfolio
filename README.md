# EgoFlow | 3D LiDAR annotation and tracking

**Personal portfolio by Nguyen Cong Quy** · Computer vision and software engineering

![Illustration of a vehicle turning between two keyframes and a box fitted to the current scan](keyframes.svg)

When a vehicle turns between two labelled frames, a straight path between its endpoints can put a 3D box outside the vehicle. EgoFlow lets an annotator inspect that estimate against the LiDAR points, adjust the box and check the object's identity across six camera views.

## My work on EgoFlow

I integrated scan-assisted box fitting, keyframe interpolation and short-term motion prediction into the annotation workflow. I also built paired evaluations for the dashboard so reviewers could compare box overlap, centre position and heading frame by frame.

The viewer uses Three.js to display point clouds and oriented boxes. The evaluation workflow uses Python, NumPy and SciPy.

## What the evaluation measured

I replayed the same inputs and timestamps for each method on eight selected objects from [nuScenes mini](https://www.nuscenes.org/). The two tasks have different information available to them.

| Task | Baseline | Assisted method | Result |
| --- | --- | --- | --- |
| Interpolate between known keyframes | Automatic interpolation | Refine the box using each intermediate scan | Mean 3D IoU rose from **0.426 to 0.957** across 51 scorable frames |
| Predict the next position using past frames only | Bounded constant velocity | History-based prediction | Mean centre error fell from **31.70 cm to 25.51 cm** across nine forecasts |

Two intermediate positions lacked reference boxes and were excluded. The forecasting error fell by 19.5% on this small sample. The interpolation method uses a scan from the frame being labelled, so its result cannot be interpreted as forecast accuracy.

## Scope and attribution

I developed this portfolio around my contributions to the original Team G05 project. It contains an original schematic and aggregate results. The team repository, individual annotations and sensor data remain private. These retrospective results describe selected cases. Performance on unseen driving sequences and the effect on annotation time remain open questions.

Dataset reference — Caesar et al., [nuScenes: A Multimodal Dataset for Autonomous Driving](https://openaccess.thecvf.com/content_CVPR_2020/html/Caesar_nuScenes_A_Multimodal_Dataset_for_Autonomous_Driving_CVPR_2020_paper.html), CVPR 2020.
