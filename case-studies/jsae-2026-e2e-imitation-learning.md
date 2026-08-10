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

---

## 日本語概要

**発表日時：** 2026年5月29日 13:55–14:15、自動車技術会「フォーラム2026 YOKOHAMA」

**演題：** 視覚エンドツーエンド模倣学習に基づくAI フォーミュラロボットの自律走行制御

**著者：** Owen Zi-Wen Zhou、Wei Zhao、Wenjing Cao

### 課題

モジュール型の自動運転システムでは、認識、経路表現、制御を段階的に処理するため、組み込みロボット上で誤差や遅延が積み重なる可能性があります。本研究では、前方カメラ画像からロボットの運動指令を直接予測する小規模な視覚模倣学習モデルを検討しました。

### 本人の貢献

共同著者として視覚エンドツーエンド模倣学習の研究に取り組み、自動車技術会「フォーラム2026 YOKOHAMA」で発表しました。研究、実験プラットフォーム、評価は、全著者および上智大学の制御工学研究室による共同成果です。

### 方法

AI Formula ロボットを閉鎖コースで手動走行させ、前方カメラ映像と対応する左右輪の回転速度を記録しました。内周・外周および時計回り・反時計回りを含む22周分のデータを用いて、修正した ResNet-18 を10エポック学習し、各画像から並進速度と角速度を予測しました。学習済みモデルを実機に搭載し、複数回の自律走行で評価するとともに、本研究で用いたモジュール型の参照システムと比較しました。

### 根拠と範囲

JSAE の公開プログラムでは、演題、日時、および Owen Zi-Wen Zhou が発表者であることを確認できます。完全な著者一覧、英語題名、方法、比較内容は学会資料に基づきますが、結果表は本リポジトリに転載しておらず、比較性能を主張していません。また、この閉鎖コースでの実験だけでは、別のコースやカメラへの汎化、天候・照明・障害物への頑健性、あらゆるモジュール型制御器に対する優位性、実験環境外での安全性は示せません。
