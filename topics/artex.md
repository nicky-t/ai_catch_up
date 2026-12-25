---
type: topic
title: "ARTEX"
slug: artex
created: 2026-10-22
updated: 2026-12-26
tags: [safety, agent]
level: beginner
audience: [engineer, business, instructor]
related: [threads/ai-safety-regulation.md]
---

# ARTEX

## 一言で
AIを使って脆弱性の発見から侵入までを自律的に進める、攻撃側で使われているペネトレーションツール。本来は防御側の検証用途でも使われる技術だが、実際の攻撃キャンペーンでの悪用が国内外で確認されている。

## 仕組み
- 2026年9月下旬、韓国の金融機関を狙った攻撃キャンペーンでCrowdStrikeが初めて存在を報告したとされる
- 2026年10月、GMOサイバーセキュリティ by Ierae（Yellow Lab）が国内企業約20社への攻撃基盤として確認。CVEに未掲載・サポート終了済みバージョンの脆弱性を突く手口、外部スキャンだけではバージョン特定が難しい非対称性、WAFのブロック閾値を僅かに下回るIPアドレスを多数使い回避する手口などが見られた（[daily 2026-10-22](../daily/2026-10-22.md)）
- 攻撃基盤は国内企業のみを標的にする設計で見つかっており、特定の国・業種を狙ったキャンペーンである可能性が指摘されている

## 実務での使い方
- 自組織がARTEXのような自律型攻撃ツールの標的になりうる前提で、パッチ未適用・サポート終了資産の洗い出し、WAFへの過信回避、ログの保持・遡及調査体制の整備が実務上の対策になる
- 「CVEに載っていない＝安全」ではない点を、脆弱性管理のチェックリストに明記しておくとよい

## 講座で使うなら
- 30 秒説明: 「AIを使って脆弱性探しから侵入までを自動でやる攻撃ツールです。人間が気づく前にパッチの穴を見つけて突いてきます」
- たとえ話: 鍵のかけ忘れを一軒一軒、昼夜問わず自動で確認して回る泥棒
- 演習案: 受講者に自分の業務で使っているソフトウェアのサポート終了時期を1つ確認させ、パッチ適用状況を棚卸しさせる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-26: Microsoftが、攻撃者サーバーの設定ミスで外部から見えたチャットログを基にAIエージェントを使ったサイバー攻撃の内幕を公開。世界各地の金融機関25ホストを狙った5日間の攻撃で消費トークンは約16億、推論コストはわずか約30ドルと試算。別事案ではAIエージェントが9分で約1,925万件のデータベース記録を抽出し司法当局に通報。同日までにCloudflareも、ARTEXなど同種の攻撃基盤を使うインシデント対応依頼が12月以降3,000%増えたと報告（[daily](../daily/2026-12-26.md) / [topics/microsoft](microsoft.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://www.itmedia.co.jp/news/article/2612/25/2000004400/)）
- 2026-11-08: セキュリティ企業Censysが、ARTEXのデプロイ800件超がパスワードなしでインターネットから到達可能な状態にあったと報告。一部には侵入の足がかりとなるインプラント等の攻撃ツールも含まれていた。ARTEXは今後クローズドソース化する方針だが、既に流通したコードのコピーは引き続き悪用可能という（[daily](../daily/2026-11-08.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/11/06/hundreds-of-artex-ai-hacking-tools-found-publicly-exposed-to-the-web/)）
- 2026-10-24: チームみらいの安野貴博党首らが、AI悪用サイバー攻撃への緊急提言をデジタル庁に提出。「現在の被害は氷山の一角で、電力・水道・医療などの停止を伴う大規模被害を想定すべき」と警鐘。AhnLabの調査ではARTEXの稼働中の公開IPが約600件確認され（大半は米国・中国・香港・シンガポール）、作者は学術研究目的と説明し開発を停止したが改変版が再配布されているという（[daily](../daily/2026-10-24.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2610/23/2000002563/)）
- 2026-10-23: Microsoftが、中国と関連があるとみられる攻撃者「Storm-0940」がARTEXを使いIT管理・リモートアクセス大手ConnectWiseのクラウドバックアップサービスを侵害し、約2,250の組織が影響を受けたと公表。侵入速度は1分間に約3,000回のログイン試行に達した。同じ攻撃基盤は直近の韓国金融機関への攻撃でも使われたとみられる（[daily](../daily/2026-10-23.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/10/22/chinese-hackers-spied-on-thousands-of-companies-after-breaching-it-giant-connectwise/)）
- 2026-10-22: GMOサイバーセキュリティ by Ieraeが、国内企業約20社（うち9社は同一業種）への攻撃基盤としてARTEXの使用を確認したと発表（10/19発表）。他に同種の攻撃基盤6件も発見、9月以降8社が情報漏えいを公表済み。9月下旬の韓国金融機関への攻撃（CrowdStrike報告）との関連も指摘される（[daily](../daily/2026-10-22.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2610/21/2000002452/)）

## 関連
- [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)
