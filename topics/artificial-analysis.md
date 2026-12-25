---
type: topic
title: "Artificial Analysis（アーティフィシャル・アナリシス）"
slug: artificial-analysis
created: 2026-12-13
updated: 2026-12-26
tags: [benchmark, evaluation]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md, topics/anthropic.md, topics/microsoft.md]
---

# Artificial Analysis（アーティフィシャル・アナリシス）

## 一言で
特定のAIベンダーに属さない独立系のAIベンチマーク企業。言語・画像・動画・音声・音楽のモデル、AIエージェント、それらを動かすクラウド・チップ（NVIDIA・AMDのGPU、Google TPU、AWS Trainiumなど）を独自に測定し、無料の公開リーダーボードや有料のレポート・カスタム検証を提供している。

## 仕組み
- 共同創業者はMicah Hill-Smith氏（CEO）とGeorge Cameron氏（CPO）。自社を"independent optimization company for AI"と位置づけている（出典: [artificialanalysis.ai/about](https://artificialanalysis.ai/about)、取得日2026-12-13）
- 主要モデルの新版が出ると概ね1日程度でベンチマークを行い、品質・速度・価格を同じ条件で比較できる公開リーダーボードを維持している
- 「Coding Agent Index」などタスク別の指標を持ち、日次ダイジェストでもモデル・サービス間の性能・コスト比較の出典として繰り返し引用されている（12/12: MicrosoftのMAI Code 2.1とOpenAIのGPT-6.2 AstraをCoding Agent Indexで比較）

## 実務での使い方
- ベンダー各社が自社発表するベンチマーク数値（「〇〇より高性能」等）を検証する際の、第三者による比較値として参照できる
- 同じ指標でも測定条件（タスクの種類・推論設定・コスト算出方法）によって結果が変わるため、リーダーボードの数字だけでなく測定方法の注記も確認する姿勢が必要

## 講座で使うなら
- 30 秒説明: 「特定のAI企業に属さず、AIモデルやエージェントの性能・コストを独自に測定して公開している第三者機関です」
- たとえ話: 自動車メーカー各社の「自社調査」とは別に、第三者機関が同じ条件で燃費を測り直す自動車専門誌
- 演習案: 受講者に、自社・他社が発表したAIベンチマーク数値を1つ挙げさせ、Artificial Analysisのような第三者評価と比較する際に確認すべき点（測定条件・対象タスク・コスト算出方法）を考えさせる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-26: 米エンジニアLukas Schwab氏が、Artificial Analysisの対数軸コストチャートを線形軸に描き直したところ、「Claude Fable 5.2」と「GPT-6.3 Astra」は同一単価にもかかわらずタスク完了コストが4.3倍差になっていたと指摘。対数軸は大きなコスト差を目立たなくする効果があると注意喚起した（[daily](../daily/2026-12-26.md) / [topics/anthropic](anthropic.md) / [出典（経由: キーマンズネット）](https://kn.itmedia.co.jp/kn/article/2612/25/2000004372/)）
- 2026-12-13（週次整理・新規作成）: 2026年8月〜12月の daily で10回にわたり繰り返し引用されており（直近は12/12のMicrosoft MAI Code 2.1 vs OpenAI GPT-6.2 Astraの比較）、独立系ベンチマークという役割が講座教材として一般化できるため新規トピックとして作成（[daily](../daily/2026-12-12.md)）

## 関連
- [topics/openai](openai.md)
- [topics/anthropic](anthropic.md)
- [topics/microsoft](microsoft.md)
