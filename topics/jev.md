---
type: topic
title: "Jev（TypeSafe AI）"
slug: jev
created: 2026-09-19
updated: 2026-12-20
tags: [agent, cost]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md, topics/google.md, topics/amazon.md, topics/cloudflare.md]
---

# Jev（TypeSafe AI）

## 一言で
米新興TypeSafe AI（創業者ディオゴ・アルメイダ氏）が開発した、文章を生成する従来のLLMとは違い、あらかじめ定義した選択肢に対する「確率・信頼度スコア」を返す新しいタイプのAIモデル。

## 仕組み
- 出力がテキストではなく確率・信頼度スコアである点が最大の特徴。ユーザーが事前に出力の選択肢を定義するため、原理的に「幻覚」が生じにくいとされる
- TypeSafe AI自身は、Jevを人間との対話用ではなく「機械が直接使うことを前提にした新しい種類のモデル（System One Models）」と位置づけ、新しいアーキテクチャ・新しいサンプラー・新しい学習アルゴリズム「RLCD（Reinforcement Learning for Calibrated Decisions）」の3点で構成されると説明。RLHF（人間のフィードバックによる強化学習）が引き起こす「モード崩壊・過信・信頼性の欠如」への対策として、文章ではなくソフトウェアが直接扱える「型付き出力（typed outputs）」と較正済みの信頼度を返す設計を採るという（アーキテクチャの詳細な仕様は非公開）（出典: [TypeSafe AI公式サイト](https://www.typesafe.ai/)、取得日 2026-09-20）
- 入力トークンの課金単位が従来LLMの百万単位ではなく十億単位になるとされ、大量の分類・判定タスクを低コストで処理できる設計とみられる
- 導入企業の実測値：Vercelは既存のOpenAI「Luna」モデルからの置き換えで「5〜18倍高速化、精度も向上」と報告。Bryo AIはメール分類タスクでGoogleの「Gemini」と比較し「Geminiがわずかに高精度だが10〜20倍高コスト」（Jev側が10〜20倍安価）と評価（出典: [TechCrunch — A new kind of AI model from a ChatGPT inventor is thrilling developers](https://techcrunch.com/2026/09/18/a-new-kind-of-ai-model-from-a-chatgpt-inventor-is-thrilling-developers/)、取得日 2026-09-19）

## 実務での使い方
- 「文章を書かせる」のではなく「Yes/No判定」「カテゴリ分類」「エージェントの出力が正しいかの検証」など、選択肢が決まっているタスクに向く
- 汎用LLM1本で全工程をこなす設計から、判定・分類のステップだけを専用モデルに切り出す設計への移行例として参考になる。日本語タスクでの検証例として、ごみ分別・選挙に関する質問など305件の評価データでJev・LLM・decision model・BERTを比較したところ、正答率・確信度の信頼性・応答時間・費用を総合して「最もバランスが良かったのはJev」という結果が個人の検証で報告されている（月間約296万件を超える大量処理では学習コストを継続負担できるならBERT系が安価になるが正答率はJevより低い）

## 講座で使うなら
- 30 秒説明: 「文章を書くAIではなく、『この分類は合っていますか』に確率で答える専門のAIモデルです」
- たとえ話: 何を聞いても長文で答える顧問より、YES/NOと自信の度合いだけを即答してくれる査定士
- 演習案: 自分の業務の中で「分類・判定」だけの作業を1つ挙げ、それを専用モデルに切り出すとしたら何が変わるかを議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-20（週次整理・要追記対応）: 日本語データでの比較検証事例を確認。ごみ分別・選挙関連の質問305件でJev・LLM・decision model・BERTを比較し、正答率・確信度の信頼性・応答時間・費用の4指標を総合するとJevが最もバランスが良かったと報告された（著者個人の検証データであり、条件が変われば結果も変わりうると注記。公式ドキュメントも漢字言語は英語と同等品質ではないとしている）（[出典](https://business.ntt-east.co.jp/content/cloudsolution/ih_column-294.html)、取得日2026-12-20）
- 2026-12-15: GoogleとNVIDIAが同日に新顔を投入。Googleの「Gemini Decision 2」は先代より判断能力が向上しつつ処理時間を約4割短縮、料金は入力100万トークン0.1ドル・出力無料で据え置き。NVIDIAは80億パラメータの初のオープンウェイト判断モデル「Nemotron 3.5 Decision」をHugging Faceで無料公開し、自社データでの追加学習にも対応する。Jevが同分野のリクエストの約4分の1を占めるとされる中、「Jev」「Clef」「Strands Decider」「Decisions API」「Microsoft-Decision-1」に続き6・7社目の参入（[daily](../daily/2026-12-17.md) / [topics/google](google.md) / [topics/nvidia](nvidia.md) / [出典1](https://www.itmedia.co.jp/aiplus/article/2612/16/2000004066/) / [出典2](https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/)）
- 2026-10-23: OpenAIが「Decisions API」を全顧客に一般提供開始。応答時間を約100〜180ミリ秒に短縮したが、ベンチマークでは先行するJevにまだ後れ（AIM System One Indexで8位対Jev7位、Artificial Analysis Decision Indexで14位対Jev3位）。「Jev」「Clef」（Cloudflare）「Strands Decider」（AWS）「Microsoft-Decision-1」に続き判定特化モデル競争が一段と具体化した（[daily](../daily/2026-10-23.md) / [topics/openai](openai.md) / [出典](https://techcrunch.com/2026/10/22/openai-makes-its-jev-competitor-widely-available-as-decision-model-competition-heats-up/)）
- 2026-10-13: Microsoftが、判断特化モデル「Microsoft-Decision-1」をMicrosoft FoundryとOpenRouterで公開。Alibaba「Qwen3.5-9B」ベースで、価格はJevと同じ入力100万トークン0.042ドル・出力無料。36ベンチマークで最高正答率・応答速度GPT-6 Solの35倍と主張するが、公開後に追記されたJevとの比較ではキャリブレーション（確率の正確さ）は3位にとどまった。「Jev」「Clef」（Cloudflare）「Strands Decider」（AWS）「Decisions API」（OpenAI）に続き5社目の参入（[daily](../daily/2026-10-13.md) / [topics/microsoft](microsoft.md)）
- 2026-10-11: 開発元TypeSafe AIが、Andreessen Horowitz主導・Sequoia・DCVC参加で8億7,000万ドルを評価額75億ドルで調達。9月15日の公開から1カ月足らずでの急成長で、Fortune 500企業の3分の1が既に利用していると同社は主張している（[daily](../daily/2026-10-11.md)）
- 2026-10-04: Cloudflareが判定専用モデル「Clef」「Clef-flash」を公開。中央値レイテンシ209.3ミリ秒（Clef-flashは38.8ミリ秒）、BFCL精度98.47%。汎用LLM比2倍以上速いと報告され、「Jev」「Decisions API」「Strands Decider」に続き判定特化型モデルへの参入は4社目となった（[daily](../daily/2026-10-04.md) / [topics/cloudflare](cloudflare.md)）
- 2026-10-02: AWS傘下のStrands Labsが、同種の判断特化型モデル「Strands Decider 2B」（Qwen3.5-2Bベース、オープンソース）を公開。あらかじめ定義した選択肢から最適なものを選び確信度スコアを返す設計で、「Jev」「Decisions API」に続き大手が同系統のアプローチに参入した形（[daily](../daily/2026-10-02.md) / [topics/amazon](amazon.md)）
- 2026-10-01（続報）: OpenAIの「Decisions API」について、Jev同種の低コスト分類モデルによるエージェント監視のデモが判明。フロンティアLLMでの監視コスト372ドルに対し、Jev同等モデルでは2.94ドルまで圧縮できたと報告された（[daily](../daily/2026-10-01.md) / [topics/openai](openai.md)）
- 2026-09-30: OpenAIがDevDay 2026で発表した「Decisions API」（プレビュー版）が、あらかじめ定めた質問と回答候補を低コストモデル「Luna」に与えて数分の1秒で判定を返す、Jevと同種のアプローチを採用。文章生成ではなく構造化された判定に特化するJevの設計思想を、大手プラットフォームが自社サービスに取り込んだ形（[daily](../daily/2026-09-30.md) / [topics/openai](openai.md)）
- 2026-09-21: 創業者ディオゴ・アルメイダ氏（元OpenAI研究者、「InstructGPT」論文共著者）によるX上の発表投稿が、9月20日時点で3700万回以上表示され話題化。同社は既存LLM比「20〜200倍速く」「40〜1000倍安い」とうたい、応答時間70〜500ミリ秒・入力単価100万トークンあたり0.042ドル（一般的なLLMは0.20〜10ドル）という数字を示した（[daily](../daily/2026-09-21.md)）
- 2026-09-19: TypeSafe AIが新型モデル「Jev」を発表。Vercelが既存のOpenAI「Luna」から置き換えて5〜18倍高速化、Bryo AIがGoogleの「Gemini」比10〜20倍安価と報告（[daily](../daily/2026-09-19.md)）

## 関連
- [topics/openai](openai.md)（比較対象のLunaモデル）
- [topics/google](google.md)（比較対象のGeminiモデル）
- [topics/amazon](amazon.md)（同種モデル「Strands Decider 2B」）
- [topics/cloudflare](cloudflare.md)（同種モデル「Clef」）
