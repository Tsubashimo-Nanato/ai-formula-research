# AI Formula Research — Owen Zi-Wen Zhou

This repository is my personal, evidence-linked research index for autonomous driving work conducted in Sophia University's Control Engineering Laboratory around the Honda AI Formula platform.

It is **not** an official Honda or Sophia University repository. Team code is maintained separately by the [Sophia AI Formula Team](https://github.com/Sophia-AI-formula-team).

## Research direction

My work connects three layers of a closed-course autonomous-driving system:

1. reconstruct course geometry and generate synchronized virtual RGB images and lane masks;
2. train and evaluate lane-perception models with real and virtual data;
3. study visual end-to-end imitation learning for direct robot motion control.

The common goal is to reduce the cost of perception data preparation while keeping the full path from data generation to embedded robot testing visible and testable.

## Research map

| Date | Work | Main idea | Status |
| --- | --- | --- | --- |
| March 6, 2026 | [Structure-consistent virtual lane data](case-studies/mscs-2026-virtual-lane-data.md) | Reconstruct a closed course in Unity and export synchronized RGB/lane-mask pairs without manual pixel annotation | Presented at MSCS 2026 |
| May 29, 2026 | [Visual end-to-end imitation learning](case-studies/jsae-2026-e2e-imitation-learning.md) | Predict robot translational and angular motion directly from front-camera images | Presented at JSAE Forum Yokohama 2026 |
| 2026, in progress | [Complementary YOLOP training](case-studies/graduation-thesis.md) | Integrate selected virtual data into a lane-only YOLOP workflow and compare the current system with released baselines | Preliminary thesis snapshot |

## System relationship

\`\`\`mermaid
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
\`\`\`

## How to read the results

- The MSCS work establishes a data-generation method and a usable output pipeline.
- The JSAE work reports real-robot end-to-end imitation-learning results against a modular comparison system.
- The graduation-thesis page includes the complete current numerical snapshot, but it is not a final causal result.
- Claims about individual contribution are separated from team authorship.
- Conference papers, university documents, private datasets, and model weights are not redistributed here.

## Related engineering

- [ROSBagel](https://github.com/Tsubashimo-Nanato/ROSBagel) — offline ROS 1/2 bag inspection and export.
- [LazyROS2](https://github.com/Tsubashimo-Nanato/LazyROS2) — workspace-aware ROS 2 development shell.
- [AI Formula ROSMASTER Adapter](https://github.com/Tsubashimo-Nanato/aiformula_rosmaster) — ROS 2 bridge and robot-side test environment.
- [Sophia AI Formula Team](https://github.com/Sophia-AI-formula-team) — public team code and organization context.

## Sources and rights

Bibliographic and event sources are listed in [SOURCES.md](SOURCES.md). Repository rights and third-party exclusions are described in [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
