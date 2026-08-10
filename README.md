# AI Formula Research — Owen Zi-Wen Zhou

This repository collects my public notes and source links for autonomous-driving research in Sophia University's Control Engineering Laboratory for AI Formula, a JSAE/SICE technical challenge supported by Honda R&D.

It is **not** an official JSAE, SICE, Honda R&D, or Sophia University repository. Team code is maintained separately by the [Sophia AI Formula Team](https://github.com/Sophia-AI-formula-team).

## Research direction

The work here covers three parts of a closed-course autonomous-driving system:

1. reconstruct course geometry and generate synchronized virtual RGB images and lane masks;
2. train and evaluate lane-perception models with real and virtual data;
3. study visual end-to-end imitation learning for direct robot motion control.

Together, these projects follow the path from data generation and model training to evaluation on the robot.

## Research map

| Date | Work | Main idea | Status |
| --- | --- | --- | --- |
| March 6, 2026 | [Structure-consistent virtual lane data](case-studies/mscs-2026-virtual-lane-data.md) | Reconstruct a closed course in Unity and export synchronized RGB/lane-mask pairs without manual pixel annotation | Presented at MSCS 2026 |
| May 29, 2026 | [Visual end-to-end imitation learning](case-studies/jsae-2026-e2e-imitation-learning.md) | Predict robot translational and angular motion directly from front-camera images | JSAE Forum presentation; co-author and presenter |
| 2026, in progress | [Complementary YOLOP training](case-studies/graduation-thesis.md) | Integrate selected virtual data into a lane-only YOLOP workflow and compare the current system with released baselines | Thesis in progress |

## System relationship

```mermaid
flowchart LR
    A["Aerial course reference"] --> B["Unity course reconstruction"]
    B --> C["Virtual RGB frames"]
    B --> D["Synchronized lane masks"]
    C --> E["Lane-perception training"]
    D --> E
    F["Real AI Formula data"] --> E
    E --> G["ROS 2 / embedded evaluation"]
    F --> H["Imitation-learning dataset"]
    H --> I["Visual end-to-end controller"]
    I --> G
```

## Scope

The MSCS project documents the Unity data-generation workflow. The JSAE project covers visual imitation learning evaluated on the AI Formula robot, while the graduation-thesis page describes ongoing work rather than final results. Team projects retain their full author lists. This repository does not redistribute conference papers, private datasets, or model weights.

## Related engineering

- [ROSBagel](https://github.com/Tsubashimo-Nanato/ROSBagel) — offline ROS 1/2 bag inspection and export.
- [LazyROS2](https://github.com/Tsubashimo-Nanato/LazyROS2) — workspace-aware ROS 2 development shell.
- [Sophia AI Formula Team](https://github.com/Sophia-AI-formula-team) — public team code and organization context.

## Sources and rights

Bibliographic and event sources are listed in [SOURCES.md](SOURCES.md). Repository rights and third-party exclusions are described in [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
