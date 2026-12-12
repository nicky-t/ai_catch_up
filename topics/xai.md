---
type: topic
title: "xAI（エックスエーアイ）"
slug: xai
created: 2026-09-23
updated: 2026-12-13
tags: [xai, grok]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md, topics/anthropic.md]
---

# xAI（エックスエーアイ）

## 一言で
イーロン・マスク氏が率いる米国のAI企業。対話型AIモデル「Grok」シリーズを開発し、X（旧Twitter）と連携した製品展開を行っている。2026年2月2日にSpaceXが全株式取得（オールストック）でxAIを買収しており、企業サイトの運営法人名も「SpaceXAI LLC」となっている（出典: [x.ai/news/series-e](https://x.ai/news/series-e)、取得日 2026-09-27）。

## 仕組み
- 主力モデルは「Grok」シリーズ。2026年9月21日、最新版「Grok 4.7」を発表。より大規模なベースモデルを採用し、自身の作業を検証する能力・長文コンテキスト処理能力を強化したほか、「Grok Bot」のハーネスをネイティブに理解するよう訓練された
- 価格はAPI入力$2／出力$6 per百万トークンから（前モデル「Grok 4.6」と同水準）。ベンチマークはCursorBench 4.0で46.3%、EEBench（電気工学）で64.0%、Harvey Legal Agent Benchmark（法務）で19.6%、GDPvalでEloスコア1695（出典: [ITmedia — xAI、「Grok 4.7」発表](https://www.itmedia.co.jp/news/article/2609/22/2000001668/)、取得日 2026-09-23）
- 他社が値下げ・性能向上を同時に打ち出す中、Grok 4.7は価格据え置きのまま検証能力の底上げに注力する立ち位置
- 資金調達面では、2026年1月に目標の150億ドルを上回る200億ドルのSeries E資金調達を完了（評価額約2,300億ドル）。Valor Equity Partners・Fidelity・カタール投資庁・MGXなどに加え、NVIDIA・Cisco Investmentsが戦略的投資家として参加。「世界最大規模のGPUクラスタ」構築とスーパーコンピュータ「Colossus I・II」の運営を進めている（出典: [x.ai/news/series-e](https://x.ai/news/series-e)、取得日 2026-09-27）

## 実務での使い方
- Grokの「同等クラスのモデル比で2倍高速・価格半分」という位置づけは、コスト重視でモデルを選定する際の比較対象になる。実際の導入事例としては、決済企業Shift4 Payments（CEOタイラー・ロウバー氏）が2025年末からxAIのオンサイト技術支援を受け、顧客の感情分析用途で日常的にGrokを利用する複数百万ドル規模の契約を結んだとBloombergが報道。ただしコーディング用途では同社はAnthropicのClaudeを継続利用しており、全面的な切り替えではない点に注意（出典: [Payments Dive — Shift4 taps xAI for customer service](https://www.paymentsdive.com/news/shift4-taps-xai-for-customer-service/813580/)、Bloomberg記事の要約報道、取得日2026-11-22）
- X連携の強みを活かしたユースケースとして、2026年8月29日に強化された「Grok Bot」のX Connectorが挙げられる。X投稿検索・タイムライン閲覧・自分へのメンション確認・「いまXで何が起きているか」の整理を自然言語で依頼できる。Xの開発者アカウントがない利用者にも接続時に作成する仕組みがあり、有料ユーザーには利用開始用のX APIクレジットが提供される。広報・マーケティング業務でのSNS動向把握の代行役として使える

## 講座で使うなら
- 30 秒説明: 「イーロン・マスク氏のxAIが開発する対話AI『Grok』。他社が値下げ競争をする中、価格据え置きで性能向上に注力しています」
- たとえ話: 価格を下げて数を稼ぐ競合他社に対し、同じ価格のまま品質を上げて勝負するプレイヤー
- 演習案: OpenAI・Anthropic・xAIの同時期のモデル発表（値下げ型2社 vs 据え置き型1社）を比較させ、それぞれの狙いを議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-13（週次整理・要追記対応）: 「Grok Bot」のX Connectorが2026年8月29日に強化され、投稿検索・タイムライン閲覧・メンション確認・「Xの今」の整理を自然言語で依頼できるようになったことを確認（[出典](https://dxmagazine.jp/?p=220361)、取得日2026-12-13）
- 2026-12-09: New York Timesが、対話AI「Grok」がNYTの報道コンテンツで学習されたとして運営会社SpaceXAIを著作権侵害で提訴。NYTは既にOpenAI・Microsoft・Perplexityにも同種の訴訟を起こしている（[daily](../daily/2026-12-09.md) / [threads/ai-copyright](../threads/ai-copyright.md) / [出典](https://techcrunch.com/2026/12/08/the-new-york-times-sues-spacexai-for-allegedly-training-grok-on-its-copyrighted-work/)）
- 2026-12-02: 8月にCursorの開発企業を買収した米SpaceX Super Intelligence（旧SpaceXAI、社名変更）が、両社製品の開発チーム統合に伴い「Grok」ブランドへの統一を図り、Cursorを「Grok Build」へ改称した（11月30日発表）。デスクトップアプリの刷新・エージェント並行管理機能の強化など複数の新機能を同時公開（[daily](../daily/2026-12-02.md) / [topics/cursor](cursor.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/01/2000003588/)）
- 2026-11-22（週次整理・要追記対応）: 決済企業Shift4 Paymentsが、xAIのオンサイト技術支援を経て顧客感情分析用途でGrokを日常利用する複数百万ドル規模の契約を結んだとBloombergが報道（2026年3月20日付、要約報道による確認）。コーディング用途ではAnthropicのClaudeを継続利用しており、部分的な切り替えにとどまる（[出典](https://www.paymentsdive.com/news/shift4-taps-xai-for-customer-service/813580/)、取得日2026-11-22）
- 2026-11-03: ハロウィーン週末、一部のGrok Bot利用者が夜間未使用にもかかわらず週次利用上限に達する事象が発生。イーロン・マスク氏はXで不具合ではなく意図的な変更と認め「Grok Botを提供するコストは収益に対して持続不可能なほど高かった」と説明した。新しい上限の数値やコストの金額は非公表（[daily](../daily/2026-11-03.md) / [出典](https://techcrunch.com/2026/11/02/elon-musk-throttles-grok-bot-limits-due-to-unsustainably-high-costs/)）
- 2026-11-02: メンフィス郊外Colossusデータセンターの大気汚染許可取得を怠ったとして南部環境法センター（SELC、NAACP代理）が起こした訴訟で、デブラ・M・ブラウン判事がxAIの却下申立てを退け訴訟継続を認めた。原告は少なくとも35基の燃焼タービン等を無許可で設置・運用したと主張（「タービンは移動式で規制対象外」というxAIの主張は退けられた）（[daily](../daily/2026-11-02.md) / [出典](https://techcrunch.com/2026/10/31/judge-allows-naacp-lawsuit-over-xai-data-center-pollution-to-move-forward/)）
- 2026-10-25: 米中間選挙約500選挙区でAPI経由の候補者推薦を迫る調査（Convovo、Cornell大Tapan Parikh氏ら）で、「Grok 4.7」は92%で共和党候補を推薦し、OpenAIの「GPT-6.1 Sol」（97%が民主党）との一致率は10%未満だった。Grokはキリスト教保守系の投票ガイドやX、Turning Point Actionのサイトを多く引用。消費者向けアプリ（Grok本体）は推薦を拒否した（[daily](../daily/2026-10-25.md) / [topics/openai](openai.md) / [出典](https://techcrunch.com/2026/10/24/forced-to-pick-groks-ai-model-chooses-republicans-openais-picks-democrats/)）
- 2026-09-23: 「Grok 4.7」を発表（9月21日）。より大規模なベースモデルを採用し、検証能力・長文コンテキスト処理能力を強化。価格は前モデルから据え置き（[daily](../daily/2026-09-23.md)）

## 関連
- [topics/openai](openai.md)
- [topics/anthropic](anthropic.md)
</content>
