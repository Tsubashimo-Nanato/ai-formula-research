# Visual End-to-End Imitation Learning for an AI Formula Robot

**Forum presentation:** May 29, 2026, 13:55–14:15, at JSAE Forum Yokohama

**Presentation title:** *Autonomous Driving Control of an AI Formula Robot Based on Visual End-to-End Imitation Learning*

**Authors (conference materials):** Owen Zi-Wen Zhou, Wei Zhao, and Wenjing Cao

## Problem

A modular autonomous-driving stack separates perception, path representation, and control. That structure is interpretable, but errors and latency can accumulate across modules on an embedded robot. This study investigated whether a compact visual imitation-learning model could map front-camera images directly to robot motion commands.

## My contribution

I co-authored the study, contributed to the visual end-to-end imitation-learning work, and delivered the presentation at JSAE Forum Yokohama. The study, experimental platform, and evaluation are credited to all authors and the Sophia Control Engineering Laboratory.

## Method

- Manually drive the AI Formula robot on the race course.
- Record front-camera video together with the corresponding driving commands.
- Include inner/outer and clockwise/counter-clockwise laps in the collected demonstrations.
- Train a modified ResNet-18 for 10 epochs on 22 recorded laps.
- Predict translational and angular velocity from each camera image.
- Deploy the trained model on the robot and evaluate repeated autonomous laps.
- Compare the current end-to-end system with the modular reference pipeline used in the study.

## Evidence boundary

The system was evaluated over repeated laps on the controlled AI Formula course and compared with the modular reference used in the study. The public JSAE program confirms the corresponding Japanese title, date, time, and Owen Zi-Wen Zhou as presenter. The full author list, English title, method details, and comparison come from the conference materials; the result table is not reproduced here, and this portfolio makes no comparative-performance claim.

The controlled experiment does not by itself establish:

- generalization to a new course or camera;
- robustness to weather, lighting, obstacles, or other robots;
- superiority over every modular controller;
- safety outside the controlled experimental course.

## Public source

- [JSAE Forum Yokohama 2026 session 26-Y8](https://www.jsae.or.jp/assoc/event/gakkai/forum/2026YOKOHAMA/prog_26-Y8/)
