---
type: topic
title: "Mistral AI（ミストラルAI）"
slug: mistral-ai
created: 2026-09-09
updated: 2026-12-18
tags: [mistral-ai]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md, topics/anthropic.md, topics/google.md]
---

# Mistral AI（ミストラルAI）

## 一言で
フランス・パリ発のAIスタートアップ。米国・中国以外の選択肢として「主権AI（sovereign AI）」——データ処理の地域性やモデル選択の自由度を重視する政府・企業向けにAIインフラとモデルを提供している。

## 仕組み
- 2026年9月、Samsung Electronicsを主導としたシリーズDラウンドで30億ユーロ（約3,580億円）を調達したと発表。調達後の評価額は210億ユーロ（約2兆4,390億円）超となり、欧州テック企業として過去最大の株式調達ラウンド。EQT運用のScaleup Europe Fund・既存投資家PSG Equityも共同リード、a16z・NVIDIA・Salesforce Ventures・BlackRockなども参加（出典: [TechCrunch — Mistral raises €3B as sovereign AI becomes big business](https://techcrunch.com/2026/09/08/mistral-raises-e3b-as-sovereign-ai-becomes-big-business/)、取得日 2026-09-09）
- 「主権AI」の訴求点は、地域内でのデータ処理・顧客が使うAIモデルを自ら選べること・欧州域内の計算基盤。米中のAIベンダーへの依存を減らしたい政府・企業を主な対象とする
- フランスのマクロン大統領は今回の調達を「米中の覇権に対する第三の道（third way）」を築く動きと位置づけている
- モデルラインナップは、2026年9月時点の旗艦モデル「Mistral Large 3」（スパースMoE構成、総パラメータ675B・アクティブパラメータ41B、2026年10月に後継「Mistral Large 4」へ更新）を筆頭に、エッジ向け軽量モデル群「Ministral 3」（3B/8B/14Bの3サイズ、各サイズにベース・指示応答・推論の3種＋画像理解対応）、文書処理特化「Mistral OCR 4」、汎用「Mistral Medium 3.5」、軽量推論「Mistral Small 4」、音声合成「Voxtral TTS」で構成。全モデルをApache 2.0ライセンスでオープンウェイト公開する路線を継続している（出典: [Mistral AI — Mistral 3](https://mistral.ai/news/mistral-3)、取得日 2026-09-20）

## 実務での使い方
- データを国外に出したくない・特定国のベンダーに依存したくない企業にとって、選択肢の1つとして押さえておく価値がある（要追記：日本国内での導入事例・提供状況）
- ベンダー選定の議論で「性能」だけでなく「データ主権」を評価軸に加える必要がある業種（官公庁・金融・医療など）との相性を検討する材料になる

## 講座で使うなら
- 30 秒説明: 「フランス発のAI企業で、"米国か中国か"以外の第三の選択肢を掲げています。今回、サムスン主導で3,580億円を調達し、欧州のAIインフラ拡張を進めています」
- たとえ話: 特定の大国のクラウドに依存したくない企業・政府が選ぶ「地域密着型」の選択肢
- 演習案: 自社がAIベンダーを選ぶとき、性能以外に「データがどこで処理されるか」をどれだけ重視するか、受講者同士で議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-17: 中国オープンモデルへの対抗として新モデル2種を公開。「Mistral Nano」はフロンティアモデルの約10分の1の規模ながらAnthropic「Claude Haiku 5.5」に匹敵する性能を主張（NVIDIA H100 1枚で動作）、「Mistral Flash 5」（4,220億パラメータ）はDeepSeek「V4.1 Flash」に匹敵しMoonshot「Kimi K3.1」にはやや劣後。いずれもNVIDIAと共同でゼロから事前学習し、欧州のデータ・インフラで学習した「追跡可能性」を強みに掲げる（[daily](../daily/2026-12-18.md) / [出典](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)）
- 2026-10-30: 10/7発表の「Mistral Large 4」（Le Chonk）の重みをHugging Face・API経由で公開。「ML4 brings state-of-the-art sovereign cyber defense capabilities to enterprises and governments globally」と説明し、中国のオープンウェイトモデル「GLM-5.3」と同等の性能をタスクあたり47%少ないトークン消費で達成すると主張（[daily](../daily/2026-10-30.md) / [出典](https://techcrunch.com/2026/10/29/mistral-releases-weights-for-its-trillion-parameter-ai-model-targeting-cybersecurity/)）
- 2026-10-07: 新フラッグシップ「Mistral Large 4」（愛称Le Chonk、総パラメータ1兆・アクティブ490億）を発表。学習に使ったNVIDIA GPUは4,000基のみで、担当VPは「中国の競合他社の2〜3倍少なく、クローズドソース競合よりさらに少ない」と説明。Artificial Analysisスコアは38点（前モデルLarge 3は9点）。現時点はガードレール付き公開エンドポイントのみ、オープンウェイト版は数週間以内に公開予定（[daily](../daily/2026-10-07.md)）
- 2026-09-09: Samsung Electronics主導のシリーズDで30億ユーロ（約3,580億円）を調達、評価額210億ユーロ超に。欧州テック企業として過去最大の株式調達ラウンド（[daily](../daily/2026-09-09.md)）

## 関連
- [topics/openai](openai.md)
- [topics/anthropic](anthropic.md)
- [topics/google](google.md)
