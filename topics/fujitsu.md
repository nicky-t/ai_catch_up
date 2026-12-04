---
type: topic
title: "富士通（Fujitsu）"
slug: fujitsu
created: 2026-12-05
updated: 2026-12-05
tags: [japan-company, open-weights]
level: beginner
audience: [engineer, business, instructor]
related: [threads/japan-ai-adoption.md]
---

# 富士通（Fujitsu）

## 一言で
日本のITベンダー。自社でフルスクラッチ学習した国産LLM・独自アーキテクチャ・独自CPUまで組み合わせ、企業が自社内で安全に使える「ソブリンAI基盤」を目指している。クラウド大手の海外モデルに依存せず、モデル・計算基盤（CPU）・運用の全層を自社で揃える方向性が特徴（要追記：事業全体の位置づけは今後の報道で補う）。

## 仕組み
- 独自アーキテクチャ「PHOTON」（2026年6月発表）を使い、Transformerベースのオープンウェイトモデルを変換して処理効率を高める
- 2026年12月、フルスクラッチ学習の国産LLM「Fujitsu Kozuchi PHOTON 35B A3B」を発表。Googleの「Gemma 4 26B A4B」との26ベンチマーク比較で21種で上回ったと説明（平均スコアは37.6%対56.5%、いずれも自社発表の数値で第三者検証ではない）
- 独自CPU「FUJITSU-MONAKA」などハードウェアとモデルを組み合わせる方向性を示している（要追記：具体的な統合方法は今後の発表で補う）

## 実務での使い方
- 企業のプライベート環境で複数のAIモデルを組み合わせ、性能・コスト・セキュリティを両立させる「Multi LLM Orchestrator」の実証実験を2026年12月4日から開始。許可された必要最小限の情報に限り社外のAIを使う仕組みも備えるとされる（要追記：実証の対象企業・結果は今後補う）
- 自社発表のベンチマーク数値は、比較対象・測定条件（第三者検証の有無）を確認してから使う

## 講座で使うなら
- 30 秒説明: 「大手ITベンダーの富士通が、国産LLM・独自アーキテクチャ・独自CPUまで一式そろえて、企業が自社内で使えるAI基盤を目指している会社です」
- たとえ話: 海外製の部品に頼らず、エンジン（モデル）からシャーシ（CPU）まで自社で作る車メーカー
- 演習案: 「自社発表のベンチマーク数値」と「第三者機関による検証」の違いを、受講者に別の企業の発表例と比べて議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-05: フルスクラッチ学習の国産LLM「Fujitsu Kozuchi PHOTON 35B A3B」を発表。独自アーキテクチャ「PHOTON」（6月発表）を採用し、Googleの「Gemma 4 26B A4B」との26ベンチマーク比較で21種で上回ったとする（平均スコア37.6%対56.5%、自社発表）。同日、企業のプライベート環境で複数モデルを組み合わせる「Multi LLM Orchestrator」の実証実験も開始（[daily](../daily/2026-12-05.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003723/)）

## 関連
- [threads/japan-ai-adoption](../threads/japan-ai-adoption.md)
