---
title: "Towards Generalizable Vision-Language Robotic Manipulation: A Benchmark and LLM-guided 3D Policy"
date: 2026-03-24
tags: ["robotics", "manipulation", "LLM", "computer-vision", "benchmark"]
description: "言語条件付きロボット操作の汎化性能を測る新しいベンチマーク GemBench を提案し、LLM と VLM を組み合わせた 3D policy によって未知タスクへの汎化を改善した論文。"
links:
  - name: arXiv
    url: https://arxiv.org/abs/2410.01345
---

## What is this paper about?

- 言語で条件付けをするロボット方策の未知タスクへの一般化は、適切なシミュレーションベンチマークの不足により、いまだに難しい。本論文ではvision-language robotics manipulation policiesの汎化能力を測定する新しいベンチマークであるGemBench(simulation benchmark)を導入する。
- state-of-the-art のアプローチをGemBenchで評価する
  - Level1: 未知の配置
  - Level2: 未知の剛体を扱う
  - Level3: 未知の物体（可動域などがある）を扱う
  - Level4: 長く、手順の複数ある動作
- 独自の手法である3D-LOTUSは既知のタスクには強いが未知タスクには弱い
- この問題に対処するために3D-LOTUS++という手法を提案。これは3D-LOTUSの動作計画能力とLLMのタスク計画能力、VLMの物体対応付け精度を統合したものである。
- これがGemBenchの未知タスクでSOTAを達成

## What makes it better than prior work?

- 現実世界のロボット操作において重要な「未知タスクへの汎化」を測るためのベンチマークを明示的に作っている
- 既存のVIMA-BenchやColosseumsでは十分に扱えていなかった、未知配置・未知剛体・未知の可動物体・長いマルチステップ動作まで段階的に評価できる
- 単にpolicyを提案するだけでなく、GemBenchという評価基盤そのものを整備している点が大きい
- 3D-LOTUS++では、3D policy単体では弱かった未知タスクへの対応を、LLMによるタスク計画とVLMによる物体対応付けで補っている
- GemBenchの未知タスクでSOTAを達成している

## What are the key technical ideas or methods?

- 3D-LOTUS (Language cOnditioned poinT cloUd tranSformer) を提案
- 入力表現としてpoint cloud transformerを用いる
- 連続値を予測する（regression）代わりに、離散化（binに分ける）してclassification問題として解く
- GemBench is built upon RLBench simulator
- 3D-LOTUS++では、3D-LOTUSの動作計画能力に加えて、LLMのタスク計画能力とVLMの物体対応付け精度を組み合わせる
- LLMとしてLLaMa3-8B、VLMとしてOWLv2を用いる
- We train 3D-LOTUS with batch size of 8 and initial learning rate of 1e-4 for 150k iterations with linear learning rate decay. Training takes around 11 hours on a single Nvidia A100 GPU.

## How did they validate its effectiveness?

- 4つのカメラ、1タスク20episodes、trainingと異なる5つのシード、92タスク。合計20*5*92episodesで評価
- SR(success rate)(=成功エピソード数/全エピソード数)で評価
- RLBench-18Task と GemBenchで評価
- Baseline:
  - Hiveformer: 2d image based
  - RVT-2: 3d based
  - Polarnet: 3d based
  - 3D diffuser actor: 3d based
- 3D-LOTUSのablation(classificationの代わりにregression)
- 現実のロボットハンドで実験　6DoF UR5 robotic arm equipped with three RealSense d435 cameras

## Are there any discussions or limitations?

## What papers should I read next?
