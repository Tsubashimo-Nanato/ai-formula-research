# Graduation Thesis: Complementary Virtual Data for YOLOP Training

**Working title:** *Virtual Data Generation Method for Complementary YOLOP Training in Closed-Course Autonomous Driving*

**Status:** Thesis in progress

**Snapshot date:** July 15, 2026

> [!IMPORTANT]
> This page intentionally includes the complete current numerical snapshot. It is preliminary, covers a limited evaluation setting, and must not be read as a final causal claim about synthetic data.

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

## Dataset snapshot

| Split | Real | Virtual | Total |
| --- | ---: | ---: | ---: |
| Training | 987 | 511 | 1,498 |
| Validation | 245 | 40 | 285 |

The reported checkpoint was trained for 282 epochs.

## Labeled validation results

| Metric | Current checkpoint |
| --- | ---: |
| Pixel accuracy | 0.988 |
| Lane IoU | 0.608 |
| Dice | 0.756 |
| Precision | 0.617 |
| Recall | 0.979 |
| Predicted/target foreground ratio | 1.59 |

The high recall and foreground ratio indicate that the model often preserves lane response but also predicts more foreground than the target. Pixel accuracy is dominated by background pixels and should not be treated as the primary lane-quality measure.

## One recorded-run comparison

The current recorded-run evaluation contains 1,545 images.

| Metric | Proposed | YOLOP | YOLOPv2 |
| --- | ---: | ---: | ---: |
| Custom lane score | **0.663** | 0.633 | 0.652 |
| Continuity | **0.705** | 0.669 | 0.680 |
| Crosswalk excess-response ratio | **0.522** | 0.630 | 0.935 |
| Predicted lane width | **2.98 px** | 4.74 px | 6.09 px |

The crosswalk quantity is a task-specific excess-response measure, not a standard false-positive rate.

## CPU timing

| System | Mean | 95th percentile |
| --- | ---: | ---: |
| Proposed lane-only model | **58.6 ms/frame** | 66.9 ms/frame |
| YOLOP | 102.1 ms/frame | 124.6 ms/frame |
| YOLOPv2 | 171.2 ms/frame | 194.1 ms/frame |

Under the current setup, the proposed system's mean CPU time is 42.6% lower than YOLOP and 65.8% lower than YOLOPv2. Most of this difference is expected to come from the lane-only architecture and removed heads, not from the virtual data.

## Current interpretation

The combined system currently produces usable lane output. On this one recorded run and under the present task-specific metrics, it shows:

- a higher custom lane score and continuity than the two released baselines;
- less excess response around the crosswalk region;
- lower CPU inference time for the lane-only model.

## Evidence limits

The current experiment changes several factors at once:

- training data;
- architecture and output heads;
- loss configuration;
- hard-negative handling;
- preprocessing and postprocessing.

Therefore, the current results do **not** isolate the effect of virtual data. Additional limitations are:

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

Until those experiments are complete, this page will use system-level and preliminary wording rather than causal wording.
