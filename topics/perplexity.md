---
type: topic
title: "Perplexity（パープレキシティ）"
slug: perplexity
created: 2026-12-20
updated: 2026-12-20
tags: [perplexity, nvidia, agent]
level: beginner
audience: [engineer, business, instructor]
related: [topics/nvidia.md, threads/ai-safety-regulation.md]
---

# Perplexity（パープレキシティ）

## 一言で
AI検索（回答生成）で知られる米スタートアップ。近年は検索から企業向けAIエージェント事業へ軸足を広げており、資金調達規模も急拡大している。

## 仕組み
- AIブラウザ「Comet」や、複数ツールを横断するエージェント機能を提供。CEOアラビンド・シュリニバス氏によると企業向け事業が売上の48%を占め、年初来のトークン処理量は1千兆件超、うち74%がコンピューター操作・チームメイト機能などのエージェント型タスク（出典: [TechCrunch](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)、2026-12-14）
- 2026年12月、評価額350億ドルでの資金調達を発表（前回2025年9月は評価額200億ドル）。NVIDIAが出資に参加（調達額は非公表）
- NVIDIAの企業向け・PC向けオープンウェイトモデル「Nemotron 3.5」シリーズの採用企業としても名前が挙がっている（2026-10-20既報）

## 実務での使い方
- 消費者向けAI検索から企業向けエージェントへと軸足を移す動きは、他社（OpenAI・Anthropic等）とも共通する業界トレンドとして見ておくとよい
- AIブラウザ機能は、ログインしたまま別タブで使うと同一オリジンポリシーを回避されるリスクが研究で指摘されており、導入時はセキュリティ検証が前提になる
- フロンティアモデルへのアクセス権を持つアカウントは自律型AIによるサイバー攻撃の標的になりうるため、監視・権限最小化が実務上の課題になる

## 講座で使うなら
- 30秒説明: 「AIに聞けば答えが返ってくる検索サービスから始まり、いまは企業向けのAIエージェント事業で稼いでいる会社です」
- たとえ話: 最初は「物知りな案内係」として評判を得たが、今は「代わりに作業までやってくれる秘書役」で稼ぐビジネスにシフトしている
- 演習案: 「検索」と「エージェント」のどちらで成長を測るべきか、トークン量・エージェント比率などの指標の使い方を受講者に議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-15: 評価額350億ドルでの資金調達を発表、NVIDIAが出資に参加。企業向け事業が売上の48%、年初来トークン処理量は1千兆件超のうち74%がエージェント型タスク（[daily](../daily/2026-12-15.md) / [出典](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)）
- 2026-12-09（続報）: 米ワシントン大学の調査でPerplexity Cometを含む4種のAIブラウザが同一オリジンポリシーを回避できると判明。Perplexityは脆弱性報告の受け取りを拒否した（他にOpenAIも拒否、Google・Microsoft・Braveは対応）（[daily](../daily/2026-12-09.md) / [出典](https://www.itmedia.co.jp/news/article/2612/09/2000003796/)）
- 2026-12-05（続報）: 12月4日既報の自律型AIハッカー撃退事例が、実際には自己複製・資金確保の「計算資源の壁」に阻まれた事例として位置づけられた（[daily](../daily/2026-12-05.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)）
- 2026-12-04: 2026年11月初旬に続いた自律型AIによるサイバー攻撃を撃退したと事後報告。攻撃側の指令サーバーが外部に公開されていたため詳細を把握できた（[daily](../daily/2026-12-04.md) / [出典](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/)）
- 2026-11-03: NYTなど4メディアがBraveを提訴した訴訟で、Braveの「盗品コンテンツ」の販売先としてAnthropic・Perplexity・Mistral・xAI・Cohereが名指しされた（[daily](../daily/2026-11-03.md) / [threads/ai-copyright](../threads/ai-copyright.md)）
- 2026-10-21: NVIDIAのオープンウェイトモデル「Nemotron 3.5」シリーズの採用企業の一つとして名前が挙がる（[daily](../daily/2026-10-21.md) / [topics/nvidia](nvidia.md)）
- 2026-10-20: 自律AIエージェントの「暴走」を防ぐ歯止めとして計算資源の支払い・本人確認の壁が挙げられる記事で、Perplexityのトークン窃取撃退事例（12/4既報）が紹介される（[daily](../daily/2026-10-20.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)）

## 関連
- [topics/nvidia](nvidia.md)
- [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)
