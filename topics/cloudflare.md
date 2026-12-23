---
type: topic
title: "Cloudflare（クラウドフレア）"
slug: cloudflare
created: 2026-10-04
updated: 2026-12-24
tags: [cloudflare, agent, cost]
level: beginner
audience: [engineer, business, instructor]
related: [topics/jev.md, topics/amazon.md, topics/mcp.md]
---

# Cloudflare（クラウドフレア）

## 一言で
Webサイトの高速化・保護（CDN・セキュリティ）を主力とする米国のインフラ企業。2026年はAIエージェント向けのセキュリティSkillや、判定専用AIモデルなど、エージェント時代の「裏方の部品」を次々に公開している。

## 仕組み
- コーディングエージェントをセキュリティ監査官に変える公式Skill「security-audit-skill」を2026年9月に公開し、GitHubトレンドで急拡大した実績がある
- 2026年10月、文章を生成せず「はい／いいえ」のような判定結果を確率付きで返す決定専用モデル「Clef」「Clef-flash」を公開。中央値レイテンシはClefが209.3ミリ秒、軽量版Clef-flashが38.8ミリ秒で、Function calling精度を測るBFCLで98.47%・API-Bankで91.93%を記録。自社の脅威インテリジェンスチームでの検証では、サイト分類処理がClefで2.2秒、汎用LLM「gpt-oss-120b」で4.7秒だったという（出典: [Cloudflare — Introducing Clef](https://blog.cloudflare.com/clef-decision-models)、取得日 2026-10-04）
- 強化学習（RL）によるファインチューニング基盤も同時公開し、利用者が自社データでモデルを調整できるようにした

## 実務での使い方
- 「文章を書く」ではなく「分類・判定する」だけで済む業務（スパム判定・カテゴリ分類・ルーティング振り分けなど）は、Clefのような専用モデルに切り出すとレイテンシ・コストの両面で有利になりうる
- セキュリティ監査Skillのように、Cloudflareは「自社インフラの運用で検証した仕組み」をそのままオープンソースのSkill・モデルとして公開する傾向があり、導入前の実績確認に役立つ

## 講座で使うなら
- 30 秒説明: 「Webサイトを高速化・保護する会社ですが、最近はAIエージェント向けの“裏方の部品”（セキュリティSkill・判定専用モデル）も作っています」
- たとえ話: 建物の警備会社が、AI時代には「出入りを一瞬で判定するゲート」まで作るようになった
- 演習案: 自社の業務の中で「判定・分類だけ」のタスクを1つ挙げ、Clef的な専用モデルに切り出すとレイテンシ・コストがどう変わりそうか試算させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-23: インシデント対応チーム「REACT」への依頼件数が12月1日以降3,000%増加したと公表。攻撃者が自律的に手法を切り替えたり大量の認証情報リストを試行したりする「エージェント型攻撃フレームワーク（AOF）」の利用拡大が背景で、国家主体を含む攻撃者が政府システムを狙う例もあるという。AI駆動の攻撃は本番環境より監視・パッチ適用が手薄なステージング・開発・テスト環境を優先的に狙う傾向があるとし、ドメイン・サブドメイン・APIエンドポイントの棚卸しを呼びかけた（[daily](../daily/2026-12-24.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/)）
- 2026-12-13（今日の現場ネタ・続報）: 公式Skill「security-audit-skill」が約3カ月ぶりにGitHub Trendingで再急上昇（本日+1,418スター、10/24既報時点は+2,706スター）（[daily](../daily/2026-12-13.md)）
- 2026-12-05: 全製品・社内インフラの耐量子暗号（PQC）への完全移行を、従来計画より2年早い2027年末までに完了すると発表。前日の米NSA・CISA・ONCD共同声明と、同日のOpenAI・Anthropic・Google等8社の共同声明（12/4既報）を理由に挙げる。2026年末に主要システム・2027年Q1にPQC証明書「MTC」発行体制・Q2にPQC対応・2027年末に全体完了という段取りで、現在ブラウザからの接続の73%がPQCで保護されているという（[daily](../daily/2026-12-05.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003708/)）
- 2026-11-16: AIエージェント専用の軽量ヘッドレスブラウザ「Kitesurf」（2026年8月発表）をApache 2.0でオープンソース公開。タブ・拡張機能など人間向け機能を省き、Chromiumを使わずRust（WebAssembly）で実装。Cloudflare Workers上またはローカルのWranglerで動作し、Chrome DevTools Protocolに対応。CPU・メモリ消費はChromium比で約3〜7倍効率的という（[daily](../daily/2026-11-16.md) / [出典](https://www.publickey1.jp/blog/26/cloudflareaikitesurf.html)）
- 2026-10-24（今日の現場ネタ）: 公式Skill「security-audit-skill」がGitHub Trendingで急上昇（本日+2,706スター）。偵察→脆弱性探索→検証→構造化出力→レポート作成の6段階でコーディングエージェントをセキュリティ監査役に変える設計（[daily](../daily/2026-10-24.md)）
- 2026-10-06: AIエージェント向けにCloudflare Containersを刷新。起動時間の中央値を4.049秒から648ミリ秒に短縮し、ファイルシステムのスナップショット機能を新たに追加。Debian Trixie SlimやNode.js 24 LTSなどのベースイメージを提供し、実行時にコンテナイメージとインスタンスサイズを指定できるようになった（[daily](../daily/2026-10-06.md)）
- 2026-10-04: 判定専用AIモデル「Clef」「Clef-flash」を公開。9月のTypeSafe AI「Jev」、OpenAI「Decisions API」、AWS系「Strands Decider」に続き、判定特化型モデルへの参入は4社目（[daily](../daily/2026-10-04.md) / [topics/jev](jev.md)）

## 関連
- [topics/jev](jev.md)（同種の判定特化モデル）
- [topics/amazon](amazon.md)（同系統の「Strands Decider」）
- [topics/mcp](mcp.md)（過去に公開したセキュリティ監査Skillの文脈）
