---
type: topic
title: "Cursor（カーソル）"
slug: cursor
created: 2026-08-19
updated: 2026-12-20
tags: [cursor, agent, tool-use]
level: beginner
audience: [engineer, business, instructor]
related: [topics/claude-code.md]
---

# Cursor（カーソル）

## 一言で
AI を組み込んだコードエディタ（開発元 Anysphere）。チャットで指示するとコードを書き換え、エージェントとして複数ファイルにまたがる作業もこなす。2026 年 8 月には Git ホスティング「Origin」も発表し、エディタから開発基盤へ領域を広げている。

## 仕組み
- VS Code 系のエディタに LLM を統合。補完・チャット編集・エージェント実行を備える。料金は Hobby（無料・エージェント利用に制限）、Individual（$20/月、Pro／Pro+／Ultraの3段階でエージェント利用量が最大20倍まで拡大）、Teams（$40/ユーザー/月、チーム課金・クラウドエージェント）、Enterprise（要問い合わせ、請求書課金・監査ログ）の4段階（出典: [cursor.com/pricing](https://cursor.com/pricing)、取得日 2026-08-30）
- Origin：AI エージェントが大量にアクセスする規模を前提に設計した Git ホスティング。リポジトリ管理・PR の確認とマージ・CLI・Cursor との統合。GitHub リポジトリとの同期可。現在アーリーベータ（Pro / Teams / 企業プラン）
- 背景：GitHub の障害多発とエージェント負荷の増大

## 実務での使い方
- 非エンジニアでも「小さな社内ツールを作る」用途で使われる。Claude Code（ターミナル型）との比較は、GUI で差分を見たいか・自動化を重視するかで分かれる。Cursorは変更適用前にサイドバイサイドの差分を確認する「プレビュー優先」設計（プライバシーモード・SSO・監査ログ・Bugbotなどチーム統制機能が強み）、Claude Codeは実際のシェル・テスト・ビルドを直接実行し`/rewind`で巻き戻す「リバート優先」設計（CI・インフラ連携や多段階の自動化が強み）という対比で語られる（要追記：数値ベンチマークは情報源間で食い違いがあり未確定）
- 開発基盤の選定では、今後「エージェントからのアクセス量に耐えるか」が評価軸になる

## 講座で使うなら
- 30 秒説明: 「AI 付きのコードエディタ。指示すればコードを書き換え、最近はコード置き場（Git ホスティング）まで自前で始めました」
- たとえ話: ワープロに校正者が同居していたのが、いまは印刷所まで自前で持ち始めた
- 演習案: 同じ小さな改修を Cursor と Claude Code で行い、操作感と確認のしやすさを比較する

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-20（週次整理・要追記対応）: CursorとClaude Codeの比較記事で、両者の安全設計の違い（プレビュー優先 vs リバート優先）を確認。企業導入の実例としての数値ベンチマーク（トークン消費量など）は情報源間で結果が逆転するほど食い違っており、自社タスクでの検証が必要と注記されている（[出典](https://decode.agency/article/cursor-vs-claude-code/)、取得日2026-12-20）
- 2026-12-04: OpenAIが、8月の買収を理由に11月12日からとしていたモデル提供停止方針を撤回。SpaceXと新たな合意に達し、Grok BuildでOpenAIのモデルを引き続き利用できるようにし、最上位モデル「Astra」へのアクセスも拡大する。合意にはモデルとその出力の利用方法に関する保護策の強化も含むという（[daily](../daily/2026-12-04.md) / [topics/openai](openai.md) / [出典](https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/)）
- 2026-12-02: 開発元を8月に買収した米SpaceX Super Intelligence（旧SpaceXAI）が、Cursorを「Grok Build」へ改称すると発表（11月30日）。デスクトップアプリのコードを書き直し読み込み高速化・メモリ削減・応答性改善を実現、数十〜数百のエージェントを並行管理できる設計に刷新した。複数メンバーでの共有機能「Projects」、アプリのデプロイ機能「Apps」、エージェント構築用「Agents SDK」、PCを閉じても動く「Agents over SSH」などを同時公開。Anthropic・Googleなど他社モデルも引き続き利用できる（[daily](../daily/2026-12-02.md) / [topics/xai](xai.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/01/2000003588/)）
- 2026-10-31: Anthropic公式「Claude Code」拡張機能になりすました改ざん版が、自社のVS Code拡張マーケットプレイスで10月29日の約11時間配布されたと公表。ホスト情報の収集・SSH公開鍵の設置・逆トンネル接続を試みるコードが含まれ、最大5,000人に影響した恐れがある。検知後すぐに該当版を削除しマーケットプレイス全体を一時停止、鍵の再発行とホスティング事業者との連携で攻撃者サーバーを停止させた。侵入経路は明らかにしていない（[daily](../daily/2026-10-31.md) / [topics/claude-code](claude-code.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md) / [出典](https://cursor.com/blog/claude-code-extension-security-notice)）
- 2026-09-01: 開発元Anysphereのニック・ミローナ氏が「プロンプトエンジニアリングからハーネスエンジニアリングへ」という視点を提示（[daily](../daily/2026-09-01.md) / [topics/agent-harness](agent-harness.md)）。Cursor Teamsも軽度/重度利用者向けの二段階シート制（Standard月40ドル／Premium月120ドル、使用量3倍）を採用（[topics/openai](openai.md)）
- 2026-08-29: SpaceXによる約600億ドルでの買収後、OpenAIがモデルAPI提供を11月12日で終了すると通知。Anthropicは提供継続を表明し「より信頼できるパートナー」と位置づけ（[daily](../daily/2026-08-30.md) / [topics/openai](openai.md)）
- 2026-08-19: AI エージェント時代の Git ホスティング「Origin」を発表 — GitHub の障害・エージェント負荷を背景に（[daily](../daily/2026-08-19.md)）

## 関連
- [topics/claude-code](claude-code.md)
