---
type: topic
title: "Claude Duet"
slug: claude-duet
created: 2026-10-23
updated: 2026-12-12
tags: [anthropic, agent]
level: beginner
audience: [engineer, business, instructor]
related: [topics/anthropic.md]
---

# Claude Duet

## 一言で
Anthropicが2026年10月に研究プレビュー公開した、常時稼働するAIエージェントアプリ。ユーザーが離席中も作業を続け、注意が必要なときだけ通知する「秘書」的な設計。

## 仕組み
- ベースは「Claude Opus 5.5」。タスクの優先度判断に優れるとされ、朝の情報要約（Gmail・Slack等）、日中の監視・選択的通知、会議調整・事務作業・開発タスクの依頼を受け付ける
- 独自ブラウザを持つ仮想マシン上で動作し、ノートPCやスマートフォンを閉じても作業が継続する
- Claude Marketplaceのコネクタ・プラグインで拡張できる
- 機密情報漏えい対策として専用の分類器とシステムプロンプトを持ち、クレジットカード・身分証明書の共有要求は拒否。メール・メッセージ送信前には宛先を必ず確認し、健康・家計等の機微情報は明示的な指示がない限り外部送信しない設計

## 実務での使い方
- 多忙な専門職・中小企業経営者など「タスクが多すぎて管理しきれない」層を主な想定利用者とする
- 常時稼働かつ複数サービスに接続するため、導入時はエージェントにどこまでのアクセス権限を与えるかの線引きが実務上の論点になる

## 講座で使うなら
- 30 秒説明: 「Claudeをベースにした、ユーザーが席を外していても動き続ける秘書エージェントです」
- たとえ話: 毎朝メール・チャットをまとめて報告し、必要な時だけ声をかけてくる秘書
- 演習案: 自分の業務でエージェントに「任せたい作業」と「任せたくない作業（機密情報を含む等）」を1つずつ挙げさせる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-10: 研究プレビューを終了し、ウェイトリストを撤廃。Pro・Max・Ultra・Teamの全契約者がiOS・Android・Mac・Web（claude.ai/duet）で利用可能になった（Team向けは12月17日提供開始）。追加費用はなく既存の利用上限を消費する方式で、メール・カレンダー・文書作成タスクでの承認要求は改善により約3分の1減少。EEA・英国・スイスは対象外（[daily](../daily/2026-12-12.md) / [topics/anthropic](anthropic.md) / [出典](https://www.itmedia.co.jp/news/article/2612/11/2000003939/)）
- 2026-11-26: 研究プレビューの提供地域を日本・インド・ブラジル・インドネシアに拡大（米国外は11/25発表、日本では11/26提供開始）。対象はウェイトリスト登録済みのPro/Max/Ultra利用者（Teamは管理者が有効化）。研究プレビュー期間中、Proには利用上限リセット権3回、Max/Ultraには1回が付与され、未使用分は12月15日に失効する（[daily](../daily/2026-11-27.md) / [topics/anthropic](anthropic.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2611/26/2000003483/)）
- 2026-10-23: Anthropicが研究プレビューを公開（10/21発表）。Claude Opus 5.5ベースで、朝のダイジェスト・日中の選択的通知・仮想マシンでの継続実行・機密情報保護の分類器を備える。Web・iOS・Androidで提供され、Pro・Maxプランのウェイトリスト登録者がアクセス可能（[daily](../daily/2026-10-23.md) / [topics/anthropic](anthropic.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2610/22/2000002490/)）

## 関連
- [topics/anthropic](anthropic.md)
