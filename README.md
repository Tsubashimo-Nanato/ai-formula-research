<p align="right"><a href="#english">English</a> | <a href="#japanese-overview">日本語</a></p>

<a id="english"></a>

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

---

<a id="japanese-overview"></a>

## 日本語概要

本リポジトリは、上智大学の制御工学研究室で進めている AI Formula 自動運転研究について、公開可能な研究概要と根拠資料へのリンクを整理したものです。AI Formula は、JSAE・SICE 共催の大学向け技術チャレンジであり、株式会社本田技術研究所の支援を受けています。

本リポジトリは JSAE、SICE、株式会社本田技術研究所、上智大学の公式リポジトリではありません。チームのコードは [Sophia AI Formula Team](https://github.com/Sophia-AI-formula-team) で管理されています。

### 研究の流れ

1. Unity で閉鎖コースの形状を再構成し、同期した仮想 RGB 画像と車線マスクを生成する。
2. 実データと仮想データを用いて車線認識モデルを学習・評価する。
3. 前方カメラ画像からロボットの並進・角速度指令を直接予測する、視覚エンドツーエンド模倣学習を検討する。
4. ROS 2 と組み込みハードウェアを用いて、認識・制御系を実機で評価する。

### 研究一覧

| 日付 | 研究 | 本人の担当 | 状況 |
| --- | --- | --- | --- |
| 2026年3月6日 | [構造整合性を保つ仮想車線データ生成](case-studies/mscs-2026-virtual-lane-data.md#日本語概要) | Unity によるコース再構成、仮想カメラ設定、同期 RGB／車線マスク生成 | MSCS 2026 で発表 |
| 2026年5月29日 | [視覚エンドツーエンド模倣学習に基づくAI フォーミュラロボットの自律走行制御](case-studies/jsae-2026-e2e-imitation-learning.md#日本語概要) | 共同研究者として視覚模倣学習に取り組み、自動車技術会「フォーラム2026 YOKOHAMA」で発表 | 共同著者・発表者 |
| 2026年（進行中） | [卒業研究：YOLOP 学習を補完する仮想データ](case-studies/graduation-thesis.md#日本語概要) | 仮想データ生成、車線検出向け YOLOP の学習・評価 | 卒業論文を執筆中 |

### 公開範囲

MSCS 研究では Unity によるデータ生成手法を扱い、JSAE 研究では AI Formula ロボット上で評価した視覚模倣学習を扱います。卒業研究は進行中であり、最終的な性能向上を主張するものではありません。共同研究については著者全員を記載し、本リポジトリでは学会原稿、非公開データセット、モデル重み、未公開の数値結果を再配布しません。

書誌情報と公開資料は [SOURCES.md](SOURCES.md)、権利と第三者資料の扱いは [LICENSE.md](LICENSE.md) および [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
