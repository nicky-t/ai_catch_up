---
type: topic
title: "TSMC（台湾積体電路製造）"
slug: tsmc
created: 2026-12-06
updated: 2026-12-06
tags: [tsmc, nvidia]
level: beginner
audience: [engineer, business, instructor]
related: [topics/nvidia.md, topics/microsoft.md, topics/anthropic.md]
---

# TSMC（台湾積体電路製造）

## 一言で
台湾の半導体ファウンドリ（受託製造）大手。NVIDIA・AMD・Apple・Qualcommなど主要AIチップ企業の多くが自社設計のチップの製造を委託しており、「AIチップの実際の生産を担う工場」として業界の土台を支えている。

## 仕組み
- 自社でチップを設計せず、他社が設計したチップを最先端の微細化プロセス（2nm級など）で製造するファウンドリ専業企業。MicrosoftはTSMCの2nm級プロセスで自社AIアクセレータ「Maia 300」を製造している（出典: [daily 2026-10-14](../daily/2026-10-14.md)）
- AnthropicのIPO（2026年11月）では、AMD・Broadcom・Google・Micron・Microsoft・Nvidia・TSMCの7社が計260億ドル分の無議決権株（Class N）を私募購入し、TSMCも主要AI企業への出資者の一つになっている（出典: [daily 2026-11-19](../daily/2026-11-19.md)）
- 2026年12月、米アリゾナ州の半導体製造拠点にさらに1000億ドルを投資すると発表。5棟目のウエハー工場の起工式には Apple・AMD・Broadcom・Qualcomm の各CEOが出席したが、顧客であるNVIDIAのフアンCEOは欠席したと報じられた。2020年の最初の投資決定（120億ドル）から積み上げた総投資額は265億ドル超からさらに拡大した（出典: [daily 2026-12-06](../daily/2026-12-06.md)）

## 実務での使い方
- AIチップの供給は「設計企業（NVIDIA・AMD・Microsoft等）」と「製造企業（TSMC）」に分かれており、どちらかの事情（増産投資・地政学リスク・生産遅延）がもう一方のコスト・供給安定性に直結する構図を理解しておくと、AI計算資源のコスト動向を読む材料になる
- 主要AIチップ企業の多くが同じ製造元（TSMC）に依存しているため、台湾情勢・工場立地（台湾・米国アリゾナ等）の分散状況は、AI業界全体のサプライチェーンリスクとして押さえておく価値がある

## 講座で使うなら
- 30 秒説明: 「AIチップを設計する会社（NVIDIAなど）と、実際にそれを作る工場（TSMC）は別の会社です。多くの大手AI企業が同じ工場に生産を頼っています」
- たとえ話: 複数の自動車ブランドが、それぞれ違うデザインの車を同じ下請け工場に作らせているような関係
- 演習案: 受講者に、自分が知っているAIチップ企業（NVIDIA・AMD・Microsoft等）を1つ挙げさせ、その設計と製造が同じ会社か別の会社かを調べさせる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-06: アリゾナ州の半導体製造拠点にさらに1000億ドルを投資すると発表（5棟目のウエハー工場の起工式）。2020年の最初の投資決定（120億ドル）から積み上げた総投資額は265億ドル超からさらに拡大。起工式にはApple・AMD・Broadcom・QualcommのCEOが出席したが、顧客であるNVIDIAのフアンCEOは欠席したと報じられた（[daily](../daily/2026-12-06.md) / [topics/nvidia](nvidia.md) / [出典](https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/)）
- 2026-11-19（週次整理・追記）: AnthropicのIPO私募で、AMD・Broadcom・Google・Micron・Microsoft・Nvidia・TSMC Partnersの7社が計260億ドル分の無議決権株を購入したと判明（[daily](../daily/2026-11-19.md) / [topics/anthropic](anthropic.md) / [出典](https://techcrunch.com/2026/11/17/amazon-and-google-will-together-own-nearly-30-of-anthropic-after-its-ipo/)）
- 2026-10-14（週次整理・追記）: Microsoftが、TSMCの2nm級プロセスで製造した自社開発AIアクセレータ第3世代「Maia 300」を発表（[daily](../daily/2026-10-14.md) / [topics/microsoft](microsoft.md) / [出典](https://www.itmedia.co.jp/news/article/2610/13/2000002200/)）

## 関連
- [topics/nvidia](nvidia.md)
- [topics/microsoft](microsoft.md)
- [topics/anthropic](anthropic.md)
