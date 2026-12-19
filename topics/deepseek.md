---
type: topic
title: "DeepSeek（ディープシーク）"
slug: deepseek
created: 2026-09-11
updated: 2026-12-20
tags: [deepseek, open-weights]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openrouter.md, topics/qwen.md, topics/glm.md, topics/moonshot-ai.md]
---

# DeepSeek（ディープシーク）

## 一言で
中国発のAIラボ。オープンウェイトの大規模言語モデルを低価格・高性能で提供し続け、欧米の主要ラボとの価格・性能競争の震源地の一つになっている。

## 仕組み
- モデルはMoE（Mixture of Experts、専門家混合）アーキテクチャを採用し、パラメータ規模の割に推論コストを抑える設計を特徴とする
- API料金は「キャッシュヒット時」「キャッシュミス時」で入力価格が分かれ、ピーク・オフピークでも変動する時間帯別料金制を採用。ピーク時間帯は毎週月〜金曜のUTC 01:00〜04:00・06:00〜10:00で、それ以外はオフピーク（オフピーク料金はピークの半額）。現行の主力モデルは、軽量版「DeepSeek-Flash」がオフピークで入力0.003ドル（キャッシュヒット時）／0.15ドル（キャッシュミス時）・出力0.6ドル（100万トークンあたり）、上位版「DeepSeek-V4-Pro」がオフピークで入力0.022ドル／0.66ドル・出力1.98ドルと、モデルの格に応じて価格帯が分かれる（出典: [DeepSeek API Docs — Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)、取得日 2026-09-13。過去の改定の全履歴は公式ドキュメントに記載がなく未確認）
- モデル・重み（ウェイト）を公開するオープンウェイト路線を取り、OpenRouterなど他社サービス経由でも広く使われている（[topics/openrouter](openrouter.md)）

## 実務での使い方
- 低コストでフラッグシップ級の性能をうたうモデルは、コスト重視のバッチ処理・大量トークンを消費する用途で検討価値がある。日本語対応は2024年12月の「V3」以降、2025年1月の「R1」で改善されたとされ、要約・箇条書き・定型のビジネス文書では高精度・低コストと評される一方、長文での敬語レベル・表記統一の不安定さや、専門法令・最新固有名詞の誤認識リスクが指摘されている（出典の数値には食い違いがあり、厳密な日本語ベンチマークは限定的。要追記：第三者機関による定量的な検証）
- 料金改定が頻繁なため、コスト試算は契約時点の料金表を都度確認する必要がある

## 講座で使うなら
- 30 秒説明: 「中国発のAIラボで、性能を保ちながら価格を抑えたモデルを次々出し、欧米ラボとの価格競争を引っ張っています」
- たとえ話: 高性能な自転車を大手メーカーの半額以下で出し続けるチャレンジャーブランド
- 演習案: 同じ作業をGPT系・Claude系・DeepSeek系のモデルで見積もった場合のトークン単価を比較させ、性能差とコスト差のどちらを優先するか議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-20（週次整理・要追記対応）: 日本語対応の経緯と弱点を確認。2024年12月「V3」以降対応、2025年1月「R1」で敬語・自然さが改善。長文での敬語レベル・表記統一の不安定さ、専門法令や希少な固有名詞の誤認識リスクが残るとされる。ただし出典記事は価格表記に内部矛盾があり第三者検証ではないため参考情報にとどまる（[出典](https://craftai.jp/deepseek-japanese-support-guide/)、取得日2026-12-20）
- 2026-12-14（続報）: 「DeepSeek-V4.1-Flash-1017」の後継「DeepSeek-V4.1-Flash-1214」をMITライセンス（商用可）で公開。総パラメータ763億。コンピューター操作タスクの自律遂行能力向上に加え、Huawei製「Ascend 950DT」チップ向けカーネル記述など「AIシステム自体の改善」能力を強化。学習にはNVIDIA製GPUに加えAscend 950DTも併用し、「再帰的自己改善（RSI）に向けて構築を進めている」とコメント（[daily](../daily/2026-12-16.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/15/2000004049/)）
- 2026-11-07: 国内ソフトウェア開発企業フィックスターズが、国内GPUサーバ上でオープンウェイトモデルを使えるサービスを発表。入出力データは国内GPUサーバのみで処理・保存しないとし、最初に提供するのは「DeepSeek-V4.1-Flash-1017」。価格は100万トークンあたり入力48円・出力192円・キャッシュ読み取り0.96円（[daily](../daily/2026-11-07.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2611/06/2000002955/)）
- 2026-10-23: Bloomberg報道によると約150億ドル（約100億人民元）規模の資金調達を実施したとみられ、CATL・Tencent等が出資先候補に挙がる。10/21既報の米国土安全保障省によるDeepSeek排除命令からわずか数日後の報道で、6月の500億ドル評価・7月の約710億ドル評価からさらに評価額が上昇した可能性がある（[daily](../daily/2026-10-23.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/10/22/deepseek-reportedly-raises-15b-days-after-us-restrictions/)）
- 2026-10-21: 米国土安全保障省（DHS）が連邦官報で、連邦民間機関の調達・既存ITシステムからDeepSeek（および同社の実装を使った第三者製品）を排除する命令を発表。2018年のFASCSAに基づき、FASCの勧告を受けて発令された。10/17のV4.1-Flash-1017公開の直後の措置だが、記事は両者を直接関連づけていない（[daily](../daily/2026-10-21.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://www.itmedia.co.jp/news/article/2610/20/2000002405/)）
- 2026-10-20（続報）: 「DeepSeek-V4.1-Flash」の新版「V4.1-Flash-1017」を公開。商用利用可能なMITライセンスで重みを公開し、コーディングエージェント向けベンチマーク「DeepSWE v1.1」の「max」推論設定で成功率77%を達成、GPT-6 Astraを上回りつつ前バージョンより低コストと主張。価格は前バージョンから変更なし（[daily](../daily/2026-10-20.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2610/19/2000002357/)）
- 2026-09-18: 米NSA・CISA・FBIが、中国のAI企業が米国製フロンティアAIモデルから「知識蒸留」の手法で機能を抽出し、低コストで効率的な自社モデルの開発に利用していると警告（9月8日発表）。対象としてDeepSeek・Moonshot AI・Alibaba Group・MiniMax・StepFun・Z.AIの6社を挙げ、APIプロキシの悪用やプロンプトインジェクションなどの抽出手法をMITRE ATLASフレームワークとともに列挙（[daily](../daily/2026-09-18.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)）
- 2026-09-11: 552BパラメータのMoEモデル「DeepSeek-V4.1-Flash」を発表。KVキャッシュ要件を削減する改良アーキテクチャで、GPT-5.6 SolやClaude Opus 5を一部ベンチマークで上回ると主張。8月13日の値上げから一転し、オフピーク料金を入力0.003ドル（キャッシュヒット時）／出力0.6ドル（100万トークンあたり）に値下げ（[daily](../daily/2026-09-11.md)）

## 関連
- [topics/openrouter](openrouter.md)
- [topics/qwen](qwen.md)
- [topics/glm](glm.md)
- [topics/moonshot-ai](moonshot-ai.md)
