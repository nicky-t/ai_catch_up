---
type: topic
title: "JetBrains（ジェットブレインズ）"
slug: jetbrains
created: 2026-12-13
updated: 2026-12-22
tags: [jetbrains, agent, tool-use]
level: beginner
audience: [engineer, business, instructor]
related: [topics/cursor.md, topics/claude-code.md, threads/ai-productivity-employment.md]
---

# JetBrains（ジェットブレインズ）

## 一言で
IntelliJ IDEAなど開発者向けIDEで知られるソフトウェア企業。自社IDE群に統合するAIコーディングエージェント「Junie」を開発する一方、AI活用の実測調査（トークン消費量と生産性の関係など）を継続的に発信している。

## 仕組み
- AIコーディングエージェント「Junie」は2026年6月にベータを終了し一般提供へ移行。複数ステップの作業を自律的に計画・実行し、IDEの実際のデバッガでのデバッグ、PRレビュー、バックグラウンドでの長時間タスクに対応する。チャット・専用ツールウィンドウ・ターミナルから使う「Junie CLI」を1つのエージェントが支えている（出典: [jetbrains.com/help/ai-assistant](https://www.jetbrains.com/help/ai-assistant/2026.1/junie-agent.html)、取得日2026-12-13）
- クラウド不要でMac完結型で動く軽量版「Junie Local」（Qwenベース）や、git worktreeでプロジェクトごとに並行作業できるエージェント型IDE「ThinkRail」など、周辺製品も展開している
- 利用にはJetBrains AIのサブスクリプションが必要（無料ティア・ローカルモデルの詳細は地域・プランにより異なる）

## 実務での使い方
- 自社IDEの利用データを使った実測調査を複数回発信しており、AI活用の評価軸として参考になる。例：2026年8月、トークン削減をうたうスキル「Caveman」をJetBrains自身が82ペアのタスクで検証し、実測の削減率は公表値（65%）より低い約8.5%だったと報告。2026年12月、ITエンジニア404人の5週間分データでトークン消費量とコミット数の相関が弱く、消費量の個人差（上位10%と下位10%で39〜240倍）が大きいと報告（[daily 12/10](../daily/2026-12-10.md)）
- 「ベンダー自身が自社ツールの効果を実測して公表する」という情報開示のパターンの一例として、他社の自己検証と比較する教材に使える

## 講座で使うなら
- 30 秒説明: 「IDEで有名なJetBrainsが、自社のAIコーディングエージェント『Junie』を作る一方、AI活用の効果を自社データで実測・公表している会社です」
- たとえ話: 自社の工具を売るだけでなく、その工具を実際使ってみた作業時間を測って公開する工具メーカー
- 演習案: 受講者に、自分が使っているAIツールの提供元が公表した効果の数字を1つ挙げさせ、JetBrainsのトークン消費量調査のように「実測値かどうか」を確認させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-21: 既存IDE製品群の後継となる新製品「JetBrains Focus」を発表。基本構成は無料で、AIエージェントで開発フローを構築する「JetBrains Air」とバージョン管理機能を組み込んだコードエディターを含み、高度機能はプラグインで提供。あらゆるプログラミング言語に対応し既存プロジェクト・プラグイン・ライセンスとの完全互換を維持。開発中の「IDE CLI」はコード解析結果を任意のAIエージェントに正確に渡せる仕組みで、2027年初頭からアーリーアクセス開始（[daily](../daily/2026-12-22.md) / [出典](https://www.publickey1.jp/blog/26/jetbrainsidejetbrains_focusai.html)）
- 2026-12-13（週次整理・新規作成）: 2026-08-19（Cavemanスキルの実測検証）・08-31（Junie Local提供開始）・10-21（インフォスティーラー「Aoki」の標的として言及）・10-28（ThinkRail公開）・12-10（トークン消費量と生産性の相関調査）と約4カ月にわたり繰り返し言及されており、AIコーディング分野の実務的な実測データの発信元として一般化できるため新規トピックとして作成（[daily](../daily/2026-12-10.md)）

## 関連
- [topics/cursor](cursor.md)
- [topics/claude-code](claude-code.md)
- [threads/ai-productivity-employment](../threads/ai-productivity-employment.md)
