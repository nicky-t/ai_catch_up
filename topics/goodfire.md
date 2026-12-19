---
type: topic
title: "Goodfire（グッドファイア）"
slug: goodfire
created: 2026-12-17
updated: 2026-12-20
tags: [anthropic, safety, interpretability]
level: beginner
audience: [engineer, business, instructor]
related: [topics/anthropic.md, topics/openai.md, threads/ai-safety-regulation.md]
---

# Goodfire（グッドファイア）

## 一言で
2024年創業の米AI安全スタートアップ。AIラボに「中に入り込んで」モデルの内部構造・挙動を解釈（interpretability）し、なぜそのモデルがそう振る舞うのかを説明・監査する。

## 仕組み
- 「embedded evaluator（組み込み評価者）」として、AI開発企業の内部に入りモデルの構成・挙動を監査する
- OpenAIは2026年11月、Apollo Research・METR・Transluceと並ぶ安全評価の担当者としてGoodfireを受け入れたと説明している（[topics/openai](openai.md) 2026-11-16既報）
- 2026年12月、NEA主導のシリーズCで2億ドルを調達し評価額21億ドルに到達。Zanbato・Battery Ventures・Sound Venturesが新規参加、Lightspeed・Juniper Ventures・Menlo Park Ventures・Salesforceが既存投資家として再出資した

## 実務での使い方
- 自社でAIを導入する立場では直接関わる機会は少ないが、「モデル提供企業の安全性は誰が検証しているか」を説明する際の具体例になる
- 独立評価者が「企業の内部スタッフ並みのアクセス」を得られるかどうかが実効性の分かれ目になる点は、社内でAIガバナンス体制を設計する際の参考になる。日本企業ではRakutenがGoodfireと協業し、スパースオートエンコーダ（SAE）によるプローブで顧客の個人情報（PII）が外部モデル提供事業者へ渡らないようRakuten AIの安全性を高めた例があるが、これは「監査される側の顧客」としての関わりであり、日本企業が監査・評価を行う側に回った事例はまだ確認できていない（要追記のまま：日本企業が評価者側に立つ事例）

## 講座で使うなら
- 30 秒説明: 「AIを作っている会社の“中”に入って、そのAIがなぜそう動くのかを調べる専門会社です」
- たとえ話: メーカーの品質保証を、メーカー自身ではなく専門の外部監査人が担当するイメージ
- 演習案: 「AIモデルの安全性を自己申告ではなく外部が検証する」としたら、何にどこまでアクセスできれば検証として成立するかを受講者に議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-20（週次整理・要追記対応）: 日本企業との関わりを確認。RakutenがGoodfireと協業し、SAEプローブでRakuten AI（国内月間4,400万超のアクティブユーザー）のPII漏洩防止に取り組む事例があるが、Rakutenは「顧客」であり独立評価者側の日本企業の事例はまだ確認できなかった（[出典](https://www.longtermwiki.com/wiki/goodfire)、取得日2026-12-20）
- 2026-12-15: NEA主導のシリーズCで2億ドルを調達し評価額21億ドルに到達。同日、Anthropicがフロンティア企業に独立評価者を組み込む法制度に向けた7原則を公表しており、安全評価のエコシステムが政策提言と資金調達の両面で拡大した（[daily](../daily/2026-12-17.md) / [topics/anthropic](anthropic.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/)）

## 関連
- [topics/anthropic](anthropic.md)
- [topics/openai](openai.md)（評価者として受け入れた経緯）
- [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)
</content>
