# Structure-Consistent Virtual Lane Data Generation

**Presented:** March 6, 2026, at the 13th SICE Multi-Symposium on Control Systems (MSCS 2026), Toyama, Japan

**Presentation title:** *A Structure-Consistent Virtual Lane Data Generation Method for Complementing Real-World Lane Data*

**Authors:** Owen Zi-Wen Zhou, Hongkang Yu, Zhewen Zheng, and Wenjing Cao

## Problem

Closed-course lane perception needs labeled images from the same camera and course geometry used by the robot. Collecting and labeling enough real images is slow, while arbitrary synthetic scenes may not preserve the structural relationships found on the physical course.

## My contribution

I proposed using a simulated environment to generate additional training data and implemented the Unity-based virtual lane-data environment, including course reconstruction, virtual-camera setup, and synchronized export of RGB frames and binary lane masks. I also integrated the generated outputs into the lane-perception research workflow.

The paper and presentation are collaborative work; the complete author list is retained wherever the work is referenced.

## Method

1. Start from a top-down aerial reference of the physical closed course.
2. Reconstruct the course geometry in Unity rather than generating unrelated random roads.
3. Configure a virtual camera to approximate the robot's front-camera viewpoint;
4. render a normal RGB scene and a corresponding binary lane mask from the same pose;
5. vary camera position, heading, and environmental appearance while preserving lane geometry;
6. export paired images for use in a YOLOP-oriented lane-training pipeline.

Because both outputs come from the same rendered scene, labels remain aligned and do not require manual pixel-by-pixel annotation.

## Relationship to the graduation thesis

The MSCS work describes the generation method. Later thesis experiments use a selected subset and are reported separately; this page does not combine the two stages into a single quantitative comparison.

## What this work establishes

- A closed-course reconstruction can produce structurally consistent RGB/mask pairs.
- The generated labels can be consumed by the lane-training workflow.
- The pipeline reduces manual annotation requirements for generated frames.

## What this work does not yet establish

- that synthetic data alone improves accuracy;
- transfer across different courses, cameras, or robots;
- a controlled label-efficiency advantage over random synthetic generation;
- an improvement in closed-loop driving performance.

Those claims require controlled real-only versus real-plus-virtual experiments with the same architecture, loss, preprocessing, evaluation set, and random-seed protocol.

## Public sources

- [MSCS 2026 official site](https://mscs2026.sice-ctrl.jp/)
- [MSCS 2026 official program page](https://mscs2026.sice-ctrl.jp/program)
- [MSCS program session 3A7, including presentation 3A7-4](https://www.gakkai-web.net/sice-ctrl/temporary/program.html#point3A7)
- [Sophia University 2025 Faculty of Science and Technology activity report](https://fst.sophia.ac.jp/wp/wp-content/themes/sophiafst/pdf/2025%E5%B9%B4%E5%BA%A6%E7%9B%AE%E6%AC%A1_%E6%A9%9F%E8%83%BD%E5%89%B5%E9%80%A0%E7%90%86%E5%B7%A5%E5%AD%A6%E7%A7%91.pdf)
