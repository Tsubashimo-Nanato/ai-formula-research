# Graduation Thesis: Complementary Virtual Data for YOLOP Training

**Working title:** *Virtual Data Generation Method for Complementary YOLOP Training in Closed-Course Autonomous Driving*

**Status:** Thesis in progress

**Last reviewed:** August 6, 2026

> [!NOTE]
> The thesis is still in progress. No thesis manuscript, private dataset, model weights, or unpublished numerical results are published here.

## Research question

Can a structure-consistent Unity data generator be integrated into a closed-course lane-perception workflow, and what behavior does the resulting lane-only model show relative to released YOLOP baselines?

## Current pipeline

1. Reconstruct the physical course in Unity.
2. Generate paired RGB frames and binary lane masks.
3. Combine a selected virtual subset with labeled real images.
4. Train a lane-only YOLOP-derived model.
5. Evaluate the checkpoint on a labeled validation set.
6. Compare the proposed system, YOLOP, and YOLOPv2 on one recorded AI Formula run.
7. Measure CPU inference timing under the current test configuration.

## Current status

- Implemented a Unity course reconstruction and paired RGB/lane-mask export workflow.
- Integrated selected virtual data into a lane-only YOLOP-derived training workflow alongside labeled real data.
- Built validation scripts for segmentation quality, continuity, crosswalk response, and inference timing.
- Set up comparisons with released YOLOP and YOLOPv2 baselines.
- Continuing controlled ablations and additional real-run evaluation before making a final claim about the effect of virtual data.

## Evidence limits

The current experiment changes several factors at once:

- training data;
- architecture and output heads;
- loss configuration;
- hard-negative handling;
- preprocessing and postprocessing.

The current work does **not** yet isolate the effect of virtual data. Remaining limitations include:

- one recorded run on one course;
- generated evaluation references rather than independent human ground truth for part of the analysis;
- custom metric weights and tolerances;
- no multi-seed uncertainty analysis;
- no controlled real-only versus real-plus-virtual ablation;
- no demonstrated improvement in closed-loop control.

## Experiments required for the final claim

- Same architecture and training settings: real-only versus real-plus-virtual.
- A separately human-labeled real test set.
- Multiple random seeds with uncertainty reporting.
- Label-efficiency curves at several real-data budgets.
- Targeted versus randomly generated synthetic-data comparison.
- Camera, lighting, and geometry ablations.
- Additional runs, courses, and closed-loop evaluation.

Until those experiments are complete and the thesis is submitted, this page documents the method and evaluation plan rather than unpublished results.
