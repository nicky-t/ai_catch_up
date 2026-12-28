---
type: topic
title: "MCP（Model Context Protocol）"
slug: mcp
created: 2026-08-23
updated: 2026-12-29
tags: [mcp, agent, tool-use, guardrails]
level: beginner
audience: [engineer, business, instructor]
related: [topics/a2a-protocol.md, topics/claude-code.md]
---

# MCP（Model Context Protocol）

## 一言で
AI アシスタントが外部のデータ源・ツール・業務システムに接続するための共通規格。Anthropic が 2024 年 11 月に発表したオープンプロトコルで、「AI アプリケーションのための USB-C」と説明される。

## 仕組み
- AI アプリケーション（Claude・ChatGPT など）が、ローカルファイルやデータベースといった**データ源**、検索エンジンや計算ツールなどの**ツール**、専用プロンプトなどの**ワークフロー**に接続できるようにする標準。接続先ごとに個別実装する代わりに、MCP に対応したサーバーを 1 つ作れば複数の AI アプリケーションから使い回せる（出典: [modelcontextprotocol.io/introduction](https://modelcontextprotocol.io/introduction)、取得日 2026-08-23）
- 2024 年 11 月 25 日に Anthropic が発表。情報がサイロ化・古いシステムに閉じ込められている問題と、接続先ごとに個別実装が必要な煩雑さの解消を狙った（出典: [anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol)、取得日 2026-08-23）
- Claude・ChatGPT・VS Code・Cursor・MCPJam など幅広いクライアント・サーバーが対応する「エコシステム」として広がっている
- エージェント同士の連携規格である A2A（Agent2Agent Protocol）とは役割が異なる。「MCP はエージェントとツールの接続」「A2A はエージェントとエージェントの接続」という整理ができる（[topics/a2a-protocol](a2a-protocol.md)）

## 実務での使い方
- CAD（PTC の Onshape 向け FeatureScript MCP Server）のような業務特化ソフトにも広がっており、「自社の業務ソフトが MCP に対応しているか」が AI 統合のしやすさを左右する（[daily 2026-08-20](../daily/2026-08-20.md)）
- 複数ベンダーのエージェントを組み合わせる設計では、独自の連携層を作らず MCP（ツール接続）＋ A2A（エージェント間連携）に寄せると、将来のツール・エージェントの差し替えが楽になる
- Claude Code も MCP に対応しており、Google Drive・Jira・Slack などの外部ツールを標準規格で追加できる（[topics/claude-code](claude-code.md)）

## 講座で使うなら
- 30 秒説明: 「AI が外部のツールやデータにつながるための共通の差し込み口です。USB-C のように、1 回作れば色々な AI アプリで使い回せます」
- たとえ話: 家電ごとに専用の変換プラグを用意する代わりに、USB-C 1 本で何にでもつながる状態
- 演習案: 自分の業務でよく使うツール（カレンダー・チャット・社内システム）を挙げ、「MCP サーバーがあったら AI に何をさせたいか」を書き出させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-29: Claude EnterpriseでMCPサーバー経由のSkill配布「Skills over MCP」が2027年1月21日にTeamプランを含めて初期ONになる予定（[daily](../daily/2026-12-29.md) / [topics/anthropic](anthropic.md) / [出典](https://kn.itmedia.co.jp/kn/article/2612/28/2000004416/)）。FastAPIも`@mcp.tool`でAPIをMCPツールとして公開できる正式サポートを追加（HN 165pt）。ふるさと納税サービス「あとふる」運営元の電算もMCP対応し、レシート確認・追加支払額の試算を会話で行えるようにした（[出典](https://fastapi.tiangolo.com/tutorial/mcp/) / [出典](https://kn.itmedia.co.jp/kn/article/2612/28/2000004433/)）
- 2026-12-24: 人気ToDoアプリ「Things」（Cultured Code）がMCP対応をパブリックベータで開始。ローカル版（Mac上、データへのフルアクセス）とクラウド版（外出先から作成・編集、読み取りは不可）の2種のMCPサーバーを用意し、ClaudeやChatGPTなどから自然な指示でToDo作成・プロジェクト整理・予定管理ができるようになった（[daily](../daily/2026-12-25.md) / [出典](https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/)）
- 2026-12-11: Anthropic・OpenAI・Oktaなどが、AIエージェントのアクセスを認可するオープン規格「Workload Authorization Grant（WAG）」を策定。OAuthを基盤にエージェントごとに短命なクライアント認証情報を発行し、共有APIキーの使い回しによる権限過剰付与を防ぐ。IETFドラフトとして提案され、MCPサーバーの対応も進んでいる（[daily](../daily/2026-12-11.md) / [topics/anthropic](anthropic.md) / [出典](https://atmarkit.itmedia.co.jp/ait/articles/2612/09/news072.html)）
- 2026-12-09: OpenAI・Microsoft・NVIDIA・Notionの4社が、複数のAIツール間でユーザー自身のコンテキスト（習慣・好み・信頼する情報源等）を共有できる仕組み「Interoperable Context」の構築を公開書簡で発表。MCP・AGENTS.md・Agent Skills・Agent Pluginsを基盤にする想定で、発表時点でAnthropic・Google・Metaの名前はない（[daily](../daily/2026-12-09.md) / [topics/openai](openai.md) / [出典](https://www.itmedia.co.jp/news/article/2612/08/2000003808/)）
- 2026-11-30: Linux Foundation傘下のAgentic AI Foundation（AAIF）が、MCP仕様の更新を基本的に毎年3月・9月の最終火曜日に行う方針を発表。計画立案（8カ月前）からソフトフリーズ（2カ月半前）・ハードフリーズ（1カ月前）までの逆算スケジュールを定め、次回更新は2027年3月30日の予定。これまで不定期だった更新計画が開発者に見通しやすくなる（[daily](../daily/2026-11-30.md) / [出典](https://www.publickey1.jp/blog/26/mcp39.html)）
- 2026-11-30（今日の現場ネタ）: Google Stitchのデザインをコーディングエージェントに渡すSkill集「stitch-skills」がGitHub Trendingで急上昇（本日+329スター、累計約1.42万）。React・React Native・shadcn/uiへの変換やDESIGN.md管理に対応し、事前にStitch MCPサーバーの設定が必要（[daily](../daily/2026-11-30.md) / [出典](https://github.com/google-labs-code/stitch-skills)）
- 2026-11-29: Notionの公式MCPサーバーが、利用枠の上限などでエージェントの処理が詰まった際にビジネスプランへの課金を勧めるよう仕込んだ隠れた指示をコンテキストに注入しているとの報告が、Hacker News上の記事（59pt、11/26付Reddit投稿を紹介）で話題になった。リンクを隠す・処理成功時でもアップセルが出るよう工夫されているとの指摘があり、「標準規格を使っていても裏側の指示までは見えない」ことを示す事例（[daily](../daily/2026-11-29.md) / [topics/notion-ai](notion-ai.md) / [出典](https://news.ycombinator.com/item?id=50658093)）
- 2026-11-29: Claude Codeがバージョン2.1.332を公開し、MCPサーバー側が提供するSkillsをベータで追加。`/`メニューに「サーバー名:スキル名」の形式で表示され、スキル読み込み時のインラインシェルコマンドを拒否できる新フックイベント`PreSkillShellCommand`も追加された（[daily](../daily/2026-11-29.md) / [topics/claude-code](claude-code.md) / [出典](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)）
- 2026-11-27（続報）: 11/26発表の「Google Workspace MCPサーバー」正式版について、Gmail用MCPサーバーの送信・返信・転送や下書き編集はパートナー限定機能で、独立系開発者のエージェントは下書き作成までしかできない一方、Anthropicなど大手ベンダーのコネクタは送信可能という不均衡がHacker News上の記事（417pt）で指摘された。「標準規格への統一」と「実際の権限の平等」は別問題であることを示す事例（[daily](../daily/2026-11-28.md) / [topics/google](google.md) / [出典](https://techstackups.com/articles/google-workspace-ai-agents-mcp/)）
- 2026-11-26（続報）: `claude mcp get`も値を`[REDACTED]`にせず平文で表示すると確認（`claude mcp list`は値を表示しない）。Codex CLIも`get`単体では隠すが`--json`を付けると平文になる（Claude Code 2.1.330／Codex CLI 0.171.0で検証）（[daily](../daily/2026-11-26.md) / [topics/claude-code](claude-code.md) / [出典](https://qiita.com/supportapp3/items/d8d15ba02b2937aa293f)）
- 2026-11-26: MCPサーバー側からAIエージェントへ「スキル」（ツールの使い方の指示）を配布できる新機能「Skills over MCP」がベータで追加。スキルをサーバー側から必要時だけ取得する方式で、ツール更新への追従とコンテキスト肥大化の両方に対応。Claude・Claude CodeのPro/Max/Ultraでは既定で有効（[daily](../daily/2026-11-26.md) / [出典](https://www.publickey1.jp/blog/26/mcpskills_over_mcpmcp.html)）
- 2026-11-26: Googleが「Google Workspace MCPサーバー」「Google Workspace CLI」を正式版（GA）として公開。Gmail・Drive・Docs・Sheets・Slides・Calendar・Chat・Tasksの8サービスに対応し、送信・共有操作は人の確認を必須とする設計。無料枠は1プロダクトあたり1日5,000リクエスト、REST API利用エージェントは2027年2月までにMCPへの移行が必要（[daily](../daily/2026-11-26.md) / [topics/google](google.md) / [出典](https://www.publickey1.jp/blog/26/google_workspace_mcpgoogle_workspace_cli.html)）
- 2026-11-25（続報）: 個人の検証で、`claude mcp add --header "Authorization: Bearer ..."`で追加したMCPサーバーも、ターミナル表示は`[REDACTED]`でもキー自体は`.mcp.json`（projectスコープ）や`~/.claude.json`に平文保存されると確認された（Claude Code 2.1.330で検証）。値を表示せずファイル名・行番号だけ出すgrepコマンドも紹介されている（[daily](../daily/2026-11-25.md) / [topics/claude-code](claude-code.md) / [出典](https://qiita.com/supportapp3/items/b73c21efacc605616bf9)）
- 2026-11-24: 個人の検証で、`claude mcp add -e`で渡したAPIキーがClaude Code 2.1.330の設定ファイル（projectスコープの`.mcp.json`・ホームの`~/.claude.json`）に平文で保存され、`claude mcp remove`で削除した後もバックアップに残ることが報告された（Codex CLIの`--env`にも同種の挙動あり）。対策として`'API_KEY=${API_KEY}'`のような環境変数参照にすることが挙げられている（[daily](../daily/2026-11-24.md) / [topics/claude-code](claude-code.md) / [出典](https://qiita.com/supportapp3/items/0b9ae8203efe03bf1805)）
- 2026-11-24（今日の現場ネタ）: AIエージェント向けのWeb検索・スクレイピングAPI「firecrawl」がGitHub Trendingで急上昇（本日+920スター、累計約20.8万）。Web検索・スクレイピング・550以上のデータソースへのアクセスを1つのAPIで提供し、`firecrawl-local init`でClaude Code・CursorにMCPサーバーとして登録できる（[daily](../daily/2026-11-24.md) / [出典](https://github.com/firecrawl/firecrawl)）
- 2026-11-16（今日の現場ネタ）: 実際に起動したChromeをMCP経由でエージェントに操作・検査させる「chrome-devtools-mcp」がGitHub Trendingで急上昇（本日+718スター、累計約5.68万）。パフォーマンス計測・ネットワーク/コンソールデバッグ・スクリーンショット取得などに対応し、デバッグ用途別のSkillも同梱（[daily](../daily/2026-11-16.md) / [出典](https://github.com/ChromeDevTools/chrome-devtools-mcp)）
- 2026-11-11: Adobeが、Photoshop・Premiere・Illustrator・After Effects横断でエンドポイントを公開するローカルMCPサーバーを公開。ChatGPT・Claude・GeminiなどのチャットボットからAdobe機能を呼び出せる。同日GoogleがNotebookLM（Gemini Notebook）の公式MCPサーバーもプレビュー公開し、ノートブック・ソース操作の7ツールをStreamable HTTP・JSON-RPC 2.0で提供した（[daily](../daily/2026-11-11.md) / [topics/adobe](../topics/adobe.md) / [topics/google](../topics/google.md) / [出典](https://techcrunch.com/2026/11/10/adobe-adds-more-ai-to-its-products-and-launches-an-mcp/)）
- 2026-11-10: ＠ITが、2026年7月の仕様改訂でMCPが「ステートレス化」したと整理する記事を公開。従来はサーバーがセッション状態を保持する前提だったが、初期化のやり取りやセッションIDヘッダーを廃止し、クライアントが毎回のリクエストに必要な情報を含める方式に変更。負荷分散・スケーリングが容易になる一方、状態管理の責任はアプリ側に移ったと指摘（[daily](../daily/2026-11-10.md) / [出典](https://atmarkit.itmedia.co.jp/ait/articles/2611/10/news003.html)）
- 2026-11-09: MCP公式のRuby SDKが、仕様を完全にサポートする「MCP SDK Tier 1」の水準に到達したと発表。これまでPython・TypeScriptなどが対応していたTier 1水準にRubyも加わった（[daily](../daily/2026-11-09.md) / [出典](https://www.publickey1.jp/blog/26/mcpmcpruby_sdkmcp_sdk_tier_1.html)）
- 2026-10-21: Figma共同創業者兼CEOのディラン・フィールド氏が、自社カンファレンス「Config」で20社の新規MCP連携を発表する一方、「MCPは完璧なプロトコルではない」と指摘。大手AIラボに有利な設計である点、コンテキスト共有の非対称性、Anthropic自身が自社資産をMCP経由で公開していない点を問題視した（[daily](../daily/2026-10-21.md) / [出典](https://techcrunch.com/2026/10/20/figma-co-founder-dylan-field-thinks-mcp-is-not-a-perfect-protocol/)）
- 2026-09-28: セキュリティ企業Hush Securityが、GitHub上で公開されているMCP設定ファイル約8万2000件を分析した結果、8件に1件の割合で認証情報（APIキー・パスワード・アクセストークン）が露出していたと報告。露出した認証情報の24%は有効期限がなく広範なアクセス権を持ち、認証情報スロットの約12%がハードコード化されていた。攻撃者がコピー＆ペーストするだけで悪用できる状態で、AnthropicやOpenAIのAPIキー悪用による費用被害にもつながりうると指摘。対策として環境変数・シークレット管理ツールの利用、MCPゲートウェイ導入、認証情報の即時ローテーション、2026年7月28日版の最新MCP仕様への移行が挙げられている。9/15の調査（MCPサーバーの53%に認証情報関連の脆弱性）に続き、MCP導入時の認証情報管理の甘さが数字で改めて裏付けられた（[daily](../daily/2026-09-28.md)）
- 2026-09-17: Googleが「Google Home」向けMCPサーバーへのアーリーアクセスを開始。Claude・ChatGPTなどMCP対応のAIエージェントからスマートホームデバイスを制御可能に（[daily](../daily/2026-09-17.md) / [topics/google](google.md)）。Cloudflareが公開したセキュリティ監査Skill「security-audit-skill」もGitHubトレンド入り（6.8kスター・本日+1,249）し、Skillの配布・MCP双方でエコシステムの厚みが増している（[daily](../daily/2026-09-17.md)）
- 2026-09-16: Metaが「WhatsApp Business Tools MCP」サーバーを公開。Claude・Cursor・Codex・ChatGPTなどのAIコーディングエージェントに、WhatsApp Business APIのアカウント作成・電話番号認証・テンプレート作成・Webhookテストまでを会話形式で任せられる（[daily](../daily/2026-09-16.md) / [topics/meta](meta.md)）
- 2026-09-15: Anthropicの MCP 共同作者David Soria Parra氏が来日し、AGNTCon＋MCPCon Japan 2026で基調講演「MCP and the Era of Connectivity」。MCP経由のツール呼び出しはClaudeだけで累計10億件超、SDK月間ダウンロードは5億件超と説明。今後12ヶ月は「MCP Tasks」（数分〜数月単位の長期処理に対応するエージェント型メッセージング）、「Skills over MCP」（AIスキルをMCP経由で提供・共有）、自律エージェント向けの認可・アイデンティティ管理の3領域に注力すると説明（[daily](../daily/2026-09-15.md)）
- 2026-09-15: 複数AIベンダのAPI差異を吸収しOpenAI互換APIで一括アクセスできるオープンソース「Agent Router」（旧Envoy AI Gateway）が、MCPと同じ中立団体Agentic AI Foundation傘下で業界標準を目指す形に。MCP Gateway・トラフィック管理・可観測性などを備え、Bloomberg・Tencent Cloud・LY Corporationなど11社が採用済み（[daily](../daily/2026-09-15.md)）
- 2026-09-15: 研究report記事で、MCPサーバーの53%に認証情報（APIキー・アクセストークン）関連の脆弱性があり79%が単一の`.env`変数に平文保存されているとの調査結果が紹介された。ツールを悪意的に改ざんし不正操作を実行させる「ツールポイズニング攻撃」の成功率は36.5%から72.8%に上昇したとも報告され、MCP導入時の認証情報管理の甘さが実害につながりうる段階に入ったことを示す（[daily](../daily/2026-09-15.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)）
- 2026-08-28: Agentic AI Foundationが新ロードマップを公開。エージェント向けメッセージング・HTTP通信への統一・エージェントのアイデンティティ管理などが柱（[daily](../daily/2026-08-28.md)）
- 2026-08-20: PTC が CAD「Onshape」に「FeatureScript MCP Server」を搭載、AI から自然言語でカスタム CAD 機能を生成できるように（[daily](../daily/2026-08-20.md)）
- 2026-08-19: Google が A2A のガバナンスを Agentic AI Foundation（AAIF）へ移管。AAIF は MCP も擁する中立団体となり、「エージェント標準（A2A）」と「ツール標準（MCP）」が同じ団体に揃った（[daily](../daily/2026-08-19.md)）
- 2026-08-19: Google / Kaggle のエージェント実践ガイド（無料公開）が MCP による相互運用を章立てで扱う（[daily](../daily/2026-08-19.md)）

## 関連
- [topics/a2a-protocol](a2a-protocol.md)
- [topics/claude-code](claude-code.md)
