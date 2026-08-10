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

---

## 日本語概要

**仮題：** 閉鎖コース自動運転における YOLOP 学習を補完する仮想データ生成手法

**状況：** 卒業論文を執筆中

**最終確認日：** 2026年8月6日

### 課題

構造整合性を保つ Unity データ生成環境を閉鎖コース向けの車線認識フローに統合し、車線検出に特化したモデルが公開済み YOLOP ベースラインに対してどのような挙動を示すかを検討しています。

### 本人の貢献

実コースの Unity 再構成、同期した RGB 画像と車線マスクの生成、選定した仮想データとラベル付き実データの統合、車線検出向け YOLOP 派生モデルの学習・評価環境を実装しました。現在は、セグメンテーション品質、連続性、横断歩道への反応、推論時間の評価と、公開済み YOLOP／YOLOPv2 ベースラインとの比較を進めています。

### 方法

Unity で生成した RGB／車線マスクのペアから一部を選定し、ラベル付き実画像と組み合わせて車線検出向けモデルを学習します。ラベル付き検証セットで評価した後、1件の AI Formula 走行記録を用いて提案システム、YOLOP、YOLOPv2 を比較し、現在の試験条件で CPU 推論時間も計測します。

### 根拠と範囲

現段階の実験では、学習データだけでなく、モデル構成、出力ヘッド、損失、前処理・後処理など複数の条件が同時に変化しています。そのため、仮想データ単独の効果や閉ループ走行性能の向上はまだ主張できません。卒業論文の提出と必要な比較実験が完了するまで、本ページは手法と評価計画を記録するものであり、論文原稿、非公開データセット、モデル重み、未公開の数値結果は公開しません。
