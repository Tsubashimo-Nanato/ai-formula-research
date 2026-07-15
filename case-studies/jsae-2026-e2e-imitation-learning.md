# Visual End-to-End Imitation Learning for an AI Formula Robot

**Presented:** May 29, 2026, 13:55–14:15, at JSAE Forum Yokohama

**Paper:** *Autonomous Driving Control of an AI Formula Robot Based on Visual End-to-End Imitation Learning*

**Authors:** Owen Zi-Wen Zhou, Wei Zhao, and Wenjing Cao

## Problem

A modular autonomous-driving stack separates perception, path representation, and control. That structure is interpretable, but errors and latency can accumulate across modules on an embedded robot. This study investigated whether a compact visual imitation-learning model could map front-camera images directly to robot motion commands.

## My contribution

I worked on the visual end-to-end imitation-learning study and presented the completed work at JSAE Forum Yokohama. The paper, experimental platform, and evaluation are credited to all authors and the Sophia Control Engineering Laboratory.

## Method

- Manually drive the AI Formula robot on the race course.
- Record front-camera video together with the corresponding driving commands.
- Include inner/outer and clockwise/counter-clockwise laps in the collected demonstrations.
- Train a modified ResNet-18 for 10 epochs on 22 recorded laps.
- Predict translational and angular velocity from each camera image.
- deploy the trained model on the robot and evaluate repeated autonomous laps;
- compare the current end-to-end system with the modular reference pipeline used in the study.

## Reported comparison

| Metric | End-to-end | Modular comparison |
| --- | ---: | ---: |
| Lap time | **174.13 ± 3.12 s** | 193.64 ± 6.23 s |
| Mean trajectory error | **0.37 ± 0.05 m** | 1.11 ± 0.14 m |
| Maximum trajectory error | **1.23 m** | 3.87 m |
| Mean speed | **1.579 m/s** | 1.424 m/s |

In the reported outer-course counter-clockwise experiment, the robot completed stable autonomous laps without a major oscillation or course departure.

## Interpretation

Within the reported course, platform, and comparison configuration, the visual end-to-end controller produced smoother and faster autonomous driving than the modular reference. The result supports the feasibility of compact vision-to-control imitation learning under the robot's embedded constraints.

It does not by itself establish:

- generalization to a new course or camera;
- robustness to weather, lighting, obstacles, or other robots;
- superiority over every modular controller;
- safety outside the controlled experimental course.

## Public source

- [JSAE Forum Yokohama 2026 session 26-Y8](https://www.jsae.or.jp/assoc/event/gakkai/forum/2026YOKOHAMA/prog_26-Y8/)
