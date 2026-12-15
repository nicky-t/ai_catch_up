---
type: topic
title: "Sakana AI（サカナAI）"
slug: sakana-ai
created: 2026-11-29
updated: 2026-12-16
tags: [japan-company]
level: beginner
audience: [engineer, business, instructor]
related: [threads/japan-ai-adoption.md]
---

# Sakana AI（サカナAI）

## 一言で
東京拠点のAIスタートアップ。海外の大規模モデルに頼らず、日本語・日本文化や国内の安全保障・製造業に強みを持つ独自モデル・システムの開発を進めている。

## 仕組み
- 既存製品「Fugu」は米国AIラボのモデルを含む複数のLLMを組み合わせタスクに応じたAIエージェントを構成するオーケストレーションシステム
- 既存製品「Namazu」はMetaとDeepSeekのオープンウェイトモデルを微調整し、日本語・日本の文化や商習慣への理解を高めたモデル
- 2026年10月、独自の基盤モデル開発計画を発表。新モデル「Sawara」は日本の産業・製造業の強化を主目的としつつ、サイバーセキュリティの脅威増大を踏まえ機密用途向けの国産選択肢も担う。小型版を2027年初頭に学習・公開予定（出典: [TechCrunch](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)、取得日 2026-11-29）
- 防衛省と研究契約（複数情報源の分析・統合へのAI活用）、総務省とは偽情報検知システムで協力

## 実務での使い方
- 「海外クローズドモデルへの依存リスク」を回避する選択肢の一つとして、国内の機密性の高い業務（防衛・インフラ関連など）での採用を検討する企業の参考になる
- オープンウェイトモデルにも開発元の文化的な偏りがありうるという指摘は、モデル選定時に「性能」だけでなく「誰が・どの前提で学習させたか」も確認する視点を持つきっかけになる

## 講座で使うなら
- 30 秒説明: 「日本語・日本の事情に強いAIモデルを作っている東京のスタートアップで、製造業向けだけでなく安全保障用途の国産モデルも開発しています」
- たとえ話: 海外製の万能工具だけに頼らず、自国の事情に合わせた専用工具も自分たちで作っておく
- 演習案: 「海外クローズドモデル」「安全対策済みの海外オープンウェイトモデル」「国産モデル」の3つの選択肢を、業務の機密度別にどう使い分けるか受講者に考えさせる（[threads/japan-ai-adoption](../threads/japan-ai-adoption.md) 11/5既報の安野貴博氏の整理も参照）

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-15: 自社モデル「Sakana Fugu」に最適化したOSSコーディングエージェント「Sakana Code」を発表。コアエンジン・CLIはApache 2.0ライセンスでGitHub公開。初期提供はmacOS向けアプリとmacOS／Linux向けCLI（Windows版は未定）。モデルは同日発表の「Fugu Max v2」が標準（100万トークンあたり入力1ドル・出力4.5ドル）。2027年1月31日まで先着5,000アカウントに10ドル分のクレジットを無料提供（[daily](../daily/2026-12-16.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/)）
- 2026-12-12: 日立製作所とサイバーセキュリティ・ソブリンAIで戦略的提携を発表。セキュリティ特化LLM基盤「Sakana Fugu Cyber」と日立のOT（制御システム）知見を組み合わせ、脆弱性探索・修正コードの生成検証を進める（最終判断は人間）。産業特化モデル「Sakana Sawara」のオンプレミス提供・ソブリンクラウド基盤の構築も計画。日立のAI CoE責任者は「透明性のある国内学習済みモデル」への企業の需要の強さを指摘した（[daily](../daily/2026-12-12.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/11/2000003959/)）
- 2026-12-01: 防衛・インテリジェンス（情報収集・分析）専業の子会社「Sakana Defense」を2026年11月27日付で設立し、11月30日に発表。共同創業者・社長の伊藤錬氏が社長兼代表取締役、同社防衛部門責任者の佐藤元紀氏がCOOに就任。防衛装備庁からの研究委託（3月）・防衛省との試行契約（7月）に続き、防衛を自社事業の柱の一つに位置づける狙いとされる（[daily](../daily/2026-12-01.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2611/30/2000003555/)）
- 2026-11-29: CEOのDavid Ha氏がTechCrunchのインタビューで、自社基盤モデル「Sawara」開発の狙いを説明。長期的には物理AI・製造業・産業向けだが、短期的には安全保障用途の能力も必要とし、海外モデルへのアクセスが制限される場合に備え機密用途には国産の選択肢が必要と述べた。オープンウェイトモデルにも開発元の偏りがあり日本・日本政治に関する質問を拒否する可能性があるとも指摘。小型版は2027年初頭に学習・公開予定で、防衛省・総務省ともすでに協力している（[daily](../daily/2026-11-29.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)）

## 関連
- [threads/japan-ai-adoption](../threads/japan-ai-adoption.md)
