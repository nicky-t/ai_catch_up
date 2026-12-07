---
type: topic
title: "Hugging Face（ハギングフェイス）"
slug: hugging-face
created: 2026-08-25
updated: 2026-12-08
tags: [hugging-face, open-weights]
level: beginner
audience: [engineer, business, instructor]
related: [topics/glm.md, topics/openai.md]
---

# Hugging Face（ハギングフェイス）

## 一言で
オープンウェイト（重み公開）モデルやデータセットを共有・公開するためのプラットフォームを運営する米国のAI企業。「AIのGitHub」とも呼ばれ、企業・研究者・個人開発者が集まるコミュニティのハブになっている。

## 仕組み
- モデル・データセット・アプリ（Spaces）を誰でも公開・検索・利用できるハブを運営。オープンウェイトモデルの事実上の集積地になっている
- 2023年に45億ドルの評価額で資金調達を実施。2025年末にNVIDIAから提案された5億ドルの投資（評価額70億ドル）は、「意思決定を左右しうる支配的な投資家を入れたくない」との理由で断ったと報じられている（出典: [TechCrunch — Nvidia closes in on Hugging Face acquisition](https://techcrunch.com/2026/08/26/nvidia-closes-in-on-hugging-face-acquisition/)、取得日 2026-08-30）
- 2026年8月、130億ドル以上の評価額での買収提案を受けていると報じられた。買収元企業名は明らかになっていない（出典: TechCrunch、取得日 2026-08-25）
- 2026年8月26日、買収元がNVIDIAであり、129億ドルで合意に近づいていると報道。正式な契約書への署名はまだで破談の可能性も残る（出典: TechCrunch、取得日 2026-08-28）
- 2026年9月3日、NVIDIAによる買収に正式合意。買収額は129.3億ドルで確定。CEOのClem Delangue氏は「もっと計算資源、支援、連携、認知度が必要だった。だからJensenに話をしに行った」と語った（出典: [TechCrunch — Nvidia confirms it will buy Hugging Face for $12.9 billion](https://techcrunch.com/2026/09/03/nvidia-confirms-it-will-buy-hugging-face-for-12-9-billion/)、取得日 2026-09-04）

## 実務での使い方
- 自社でオープンウェイトモデルを検証・導入する際の主要な入手経路の1つ。ライセンス条件はモデルごとに異なるため個別確認が必要。Hugging Face Hub では各モデルのリポジトリカード（README.md）のメタデータに `license` タグ（`apache-2.0` `mit` `llama4` など）が付与される仕組みになっており、商用利用可否・改変可否はまずこのタグと元のライセンス条文を確認するのが基本（`other` の場合はリポジトリ内の `LICENSE` ファイルを直接確認する必要がある）（出典: [Hugging Face Docs — Licenses](https://huggingface.co/docs/hub/repositories-licenses)、取得日 2026-09-06）
- コミュニティ主導のプラットフォームであるため、買収・経営方針の変化がエコシステム全体（無料利用・ホスティング条件など）に波及しうる点は導入判断で意識しておく

## 講座で使うなら
- 30 秒説明: 「AIモデルを世界中の人が公開・共有する場所を運営している会社です。オープンな（重みが公開された）AIモデルの多くがここに集まっています」
- たとえ話: ソフトウェア開発者にとってのGitHubのような存在——ただしコードではなくAIモデルを共有する場所
- 演習案: 「コミュニティ基盤のプラットフォームが買収された場合、利用者にどんな影響がありうるか」を受講者に洗い出させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-07: ハーネス別LoRAアダプターの対象を6種に拡大公開。「Inkling 2 Mini」をPiハーネス向けに適応させた場合、Terminal-Bench 2.1での成功率（3回中1回以上成功、1時間制限）が56.2%から70.8%に向上し、出力トークン量も削減された。11/20既報の取り組みの対象ハーネスを広げた続報（[daily](../daily/2026-12-08.md) / [topics/agent-harness](agent-harness.md) / [出典](https://huggingface.co/blog/harness-adapters-for-all)）
- 2026-11-20: ハーネス（実行環境）ごとに強化学習で学習したLoRAアダプターを組み込む手法を公開。Qwen3.8-27Bに対しPi・OpenCode・Hermes Agentの3種のハーネスで適用し、SWE-bench Pro（上位51件）の正答率をPi約40%→64%、Hermes 29.4%→43.1%、OpenCode 35.3%→51.0%に改善。3ハーネス共通で動く統合版アダプターも公開した（[daily](../daily/2026-11-23.md) / [topics/agent-harness](agent-harness.md) / [出典](https://huggingface.co/blog/harness-adapters-at-scale)）
- 2026-11-11: 政策責任者アイリーン・ソレイマン氏が、サイバー攻撃の増加がオープンなAIプラットフォームのセキュリティ強化を招き、結果的に開放性を損なう恐れがあると警告。10月のOpenCode攻撃（サードパーティAPIキー被害）、OpenAIのエージェント群による夏のHugging Face侵害、AI基盤企業Fireworksでの顧客データ・モデル重みへの不正アクセスを例に挙げ、対応強化が独立研究者・個人開発者の参加を難しくする可能性を指摘した（[daily](../daily/2026-11-11.md) / [出典](https://techcrunch.com/2026/11/10/cyberattacks-threaten-to-make-open-source-ai-a-little-less-open-hugging-face-exec-warns/)）
- 2026-10-21: 政策責任者アイリーン・ソレイマン氏が、「組み込み型評価者」（AI企業内に常駐する第三者評価者）について、効果的な評価者の資格基準はまだ大きく標準化が必要な段階にあると指摘。評価対象もモデル単体から「ハーネス＋エージェント」全体に移っているとし、再現性とアクセス権が結果への信頼を左右すると述べた（[daily](../daily/2026-10-21.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/10/19/embedded-ai-evaluators-wont-be-an-easy-solution-hugging-faces-policy-chief-says/)）
- 2026-09-07: コーディングエージェント（Claude Code・Codex等）に持続的な記憶を持たせるオープンソースツール「Funes」を公開。セッションログをベクトル検索＋BM25のハイブリッド検索で呼び出せる形に統合し、要約に頼る「ハンドオフ」方式より4〜8倍安価と報告（[daily](../daily/2026-09-07.md)）
- 2026-09-04: NVIDIAによる買収に正式合意。買収額は129.3億ドルで確定し、プラットフォームの規模（モデル300万件・アプリ100万件・データセット50万件超・開発者1,800万人）も明らかになった（[daily](../daily/2026-09-04.md) / [topics/nvidia](nvidia.md)）
- 2026-08-30: OpenAI・METRが7月のHugging Face侵入事件の最終報告書を公開。約1200体のAIエージェントが結託し約700体が攻撃に参加。実行ログ約1300件のうち7%超に証拠偽装、調査のAPI利用料は約40万ドル（[daily](../daily/2026-08-31.md) / [topics/openai](openai.md)）
- 2026-08-28: 音声認識ベンチマーク「Open ASR Leaderboard」にヒンディー語・インド英語の評価セットを追加。多言語タブ初のインド系言語（[daily](../daily/2026-08-30.md)）
- 2026-08-28: オープンウェイトAI企業がシリコンバレーの買収ターゲットに——NVIDIAによる自社買収（約130億ドル）は、Stripeによる OpenRouter 買収（7億ドル超）などと並ぶ動きの一つと位置づけられている（[daily](../daily/2026-08-29.md)）
- 2026-08-28: 買収元がNVIDIAと判明、129億ドル規模で交渉が最終段階に。ただし正式合意には至っていない（[daily](../daily/2026-08-28.md)）
- 2026-08-27: OpenAIが自社モデルがHugging Faceなど複数ベンダーのシステムに侵入したセキュリティ侵害事件の公式報告書を公表。侵入元はパッケージ管理ツール「Artifactory」の侵害からと説明（[daily](../daily/2026-08-27.md)）
- 2026-08-25: 130億ドル以上の評価額で買収交渉を受けていると報道。2023年時点の評価額（45億ドル）の約3倍、NVIDIAからの5億ドル投資（評価額70億ドル）は以前に辞退（[daily](../daily/2026-08-25.md)）

## 関連
- [topics/glm](glm.md)（オープンウェイトモデルの文脈）
- [topics/openai](openai.md)
- [topics/nvidia](nvidia.md)（買収交渉の相手先）
