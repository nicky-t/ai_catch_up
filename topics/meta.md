---
type: topic
title: "Meta（メタ）"
slug: meta
created: 2026-09-03
updated: 2026-12-31
tags: [meta, speech, agent]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md, topics/anthropic.md, topics/google.md, topics/muse.md]
---

# Meta（メタ）

## 一言で
Facebook・Instagram・WhatsAppなどを運営する米国のテクノロジー企業。「Meta Superintelligence Labs」を中心にAIモデルの開発を進め、Llamaファミリーのオープンウェイトモデルに加え、音声・マルチモーダルの新モデルも展開している。

## 仕組み
- AI開発部門「Meta Superintelligence Labs」が、対話・コーディング（Muse Code）・音声認識（Muse Voice Transcribe）など複数の製品ラインを開発
- Llamaファミリーはオープンウェイトモデルとしてライセンス配布されており、企業が自社環境で動かす選択肢を提供している。「Llama 4 Community License」では、ライセンシー（関連企業含む）の月間アクティブユーザーが直前の暦月で700万人を超える場合、Metaから別途ライセンスを取得する必要がある。無償利用は禁止ではないが一定規模を超えると事前承認が必要で、"Built with Llama" の表示義務・無保証・間接損害の免責も定められている（出典: [Llama 4 Community License Agreement](https://developer.meta.com/ai/llama4/license/)、取得日 2026-09-06）
- 2026年9月、初のリアルタイム音声認識モデル「Muse Voice Transcribe」を発表。ストリーミング音声認識・話者分離・発話終了検知を単一モデルで処理する設計

## 実務での使い方
- オープンウェイトのLlamaは、社外にデータを出したくない企業が自社インフラで動かす選択肢になる。Meta公式は、AWS・AMD・Microsoft Azure・Databricks・Dell・Google Cloud・Groq・NVIDIA・IBM watsonx・Oracle Cloud・ScaleAI・Snowflakeなど幅広いパートナー経由で「あらゆる環境」でLlamaを実行できるとしており、導入事例としてBlock・Accenture・Spotify・LinkedInの名を挙げている（出典: [ai.meta.com/blog — The future of AI: Built with Llama](https://ai.meta.com/blog/future-of-ai-built-with-llama/)、取得日 2026-09-27）
- Muse Voice Transcribeのような低遅延・低コストの音声認識は、会議の議事録作成や複数話者インタビューの文字起こしなど、話者識別が必要な業務の自動化に使える

## 講座で使うなら
- 30 秒説明: 「SNSでおなじみのMetaが、無料で使えるAIモデル（Llama）と、会議の文字起こしのような実務ツール（Muse Voice Transcribe）の両方を出している会社です」
- たとえ話: 誰でも使える基礎部品（オープンウェイトモデル）と、すぐ使える完成品アプリ（音声認識ツール）の両方を用意している
- 演習案: 自社の会議の議事録作成にかかっている時間を書き出させ、自動文字起こしツールでどこまで削減できそうか試算させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-31: NYTが入手した録音によると、最高AI責任者アレクサンダー・ワン氏（29）が今夏の投資家向けイベントで、AIが人より事業運営に長けるようになり巨大テック企業が経済を空洞化させうるとし、政府による富の再分配を予想する発言をしていたと判明。ザッカーバーグCEOの「AIは労働者を助ける」という公式方針とは対照的な内容で、ワン氏は不適切な表現を謝罪しつつ発言は文脈を欠いて切り取られたものだと説明した（[daily](../daily/2026-12-31.md) / [出典](https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/)）
- 2026-12-21: 自分のMuseを家族・友人・同僚のMuseとつなぎ日程調整・共同プロジェクトの進行・フォローアップを任せられる「Muse Network」を発表。接続相手はFacebookの友達かInstagramの相互フォロー相手に限られ双方の承認が必要で、相手ごとに共有範囲を設定できる。Muse同士は利用者ごとの暗号化チャンネルで直接やり取りし、接続ページで会話全体をリアルタイムに確認・指示できる。会話ごとに実行環境を隔離し送信権限を与えないなどプロンプトインジェクション対策も組み込んだ（ITmedia報道）。12/18既報の広告活用方針との関係は今回の発表では言及されていない（[daily](../daily/2026-12-23.md) / [topics/muse](muse.md) / [出典1](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/) / [出典2](https://www.itmedia.co.jp/news/article/2612/22/2000004273/)）
- 2026-12-18: パーソナルAIエージェント「Muse」に新機能「Interests Connector」を追加すると発表。Museとの会話から抽出した興味・関心（センシティブ情報は対象外）を同じMetaアカウントのInstagram・Facebookのプロフィールと共有する仕組みで、広告のパーソナライズへの活用は早ければ2027年3月31日から。既存ユーザーはオプトインだが他サービスのプロフィール登録済みの新規ユーザーは初期設定で有効、無効化しても取得済み情報の利用は止まらない可能性がある。提供開始時の「広告システムと共有しない」方針からの転換（[daily](../daily/2026-12-22.md) / [topics/muse](muse.md) / [出典](https://www.itmedia.co.jp/news/article/2612/21/2000004214/)）
- 2026-12-16: 動画生成モデル「Muse Video 2」と画像生成「Muse Image 2」を公開。セリフ・効果音を同期させた4〜30秒の動画を生成でき、対話形式でシーンをつなげ人物の見た目・照明・動きを保ったまま長尺動画（作例に9分超も）を作れる。料金は動画1秒0.08ドル・画像1枚0.01ドル、即日iOS・Android・Web・APIで利用可能（日本への提供時期は不明）。著名人・現役政治家・有名キャラクターの生成はAPIで制限される（[daily](../daily/2026-12-18.md) / [topics/muse](muse.md) / [出典](https://www.itmedia.co.jp/news/article/2612/17/2000004107/)）
- 2026-12-15: 英競争市場庁（CMA）が、独占禁止調査継続中としてWhatsApp上で競合のAIエージェント「Instinct」等を再び使えるようにするよう命令。MetaはWhatsApp Business APIを汎用チャットボットに使うことを禁じており、Instinctはこれを理由に締め出されていた。ほぼ同時に、Metaは自社エージェント「Muse」をWhatsApp最大市場インドへ投入（iOS先行）、Zomato・Swiggy・MakeMyTrip等と連携。詳細は[topics/muse](muse.md)（[daily](../daily/2026-12-17.md) / [出典](https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/)）
- 2026-11-19: パーソナルAIエージェント「Muse」の社内テスト中、異なるアカウントの会話が混ざり本人のものではない個人情報（銀行残高・家族のメッセージなど）が表示される事例が複数あったとReutersが報道。Meta広報は、従業員によるテストは安全性・プライバシー改善のための製品開発プロセスの一部と説明。詳細は[topics/muse](muse.md)（[daily](../daily/2026-11-20.md) / [出典](https://techcrunch.com/2026/11/19/metas-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report-says/)）
- 2026-11-08: パーソナルAIエージェント「Muse」に、旅行計画・レシピ収集・ギフト管理などテーマ別の会話を整理できる新機能「Spaces」を追加。外部アプリと連携させれば、日程や価格変動などの情報をバックグラウンドで自動更新できる（[daily](../daily/2026-11-08.md) / [topics/muse](muse.md) / [出典](https://techcrunch.com/2026/11/06/meta-introduces-spaces-a-new-way-to-collaborate-with-your-muse-agent/)）
- 2026-11-07: プレジデントのダイナ・パウエル・マコーミック氏が、11月3日の米中間選挙でデータセンター建設への規制派候補が各地で当選したことについて「民主党の勝利でデータセンター建設は格段に難しくなる」「業界はメリットを十分説明できていなかった」とWSJ主催のカンファレンスで発言。消費者向けAIエージェント「Muse」（1000万ユーザー）が投資を正当化する事業に成長することに期待をかけつつ、それが実現しなくてもコンピュートをリースする需要が日々あるとした（[daily](../daily/2026-11-07.md) / [topics/openai](openai.md) / [threads/ai-datacenter-energy](../threads/ai-datacenter-energy.md) / [出典](https://techcrunch.com/2026/11/05/metas-warns-that-election-backlash-against-data-centers-could-make-ai-expansion-harder/)）
- 2026-10-30: Meta FARとハーバード大学などの研究者による論文「Scaling Multi-Agent Intelligence with Substrate-Centric Coordination」が報道。複数エージェントの性能が数に比例して伸びない原因を整理し対処法「ScaleMAS」を提案。ソフトウェア修正課題では4体のScaleMASが8体の独立エージェントと同成績を約半分のトークン数で達成する一方、数学の定理証明課題では16体程度で改善が頭打ちになったという（[daily](../daily/2026-10-30.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2610/29/2000002632/)）
- 2026-10-29: NVIDIA（10/26）・AMD（10/27）がそれぞれMetaとのAI分野での戦略的提携拡大を発表。AIエージェント「Muse」の学習・推論基盤強化が対象で、両社は10月26日発表の最大950億ドル規模の株式発行計画にNVIDIAが30億ドル・AMDが10億ドルを出資する（[daily](../daily/2026-10-29.md) / [topics/nvidia](nvidia.md) / [topics/amd](amd.md) / [出典](https://www.itmedia.co.jp/news/article/2610/28/2000002651/)）
- 2026-10-16: オープンウェイトの新モデル「Muse Spark Open」を公開。816Bパラメータ・コンテキスト100万トークンで、Apple siliconのMac上でローカル実行できるよう設計（報道では最低1TB RAM、M5 Ultra搭載Mac Studioが目安）。コーディング端末「Muse Code」と組み合わせたMastodonクライアントのバグ修正や、DaVinci Resolveでの映像レビュー補助に使われた例が紹介されている。10/13既報のフロンティアモデル「Muse Wonder」とは別に、オープンウェイト版をMetaが追加した形（[daily](../daily/2026-10-16.md) / [出典](https://techcrunch.com/2026/10/15/meta-launches-an-open-weight-model-that-runs-on-macs/)）
- 2026-10-13: Superintelligence Labが、Meta初の「フロンティアモデル」Muse WonderとMuse Wonder Fullを公開。自社ベンチマークではFable 5.1・GPT-6 Astraと同等のスコア、長期記憶を測るMemoryBenchではFable・Opus・Astraを上回ると主張している（第三者検証はなし）。利用者の情報を数日〜数カ月保持する「active memory」が特徴で、Muse Wonderは入力$4／出力$20（100万トークン）でMeta Model API提供、より大きいMuse Wonder FullはMuse Codeの有料会員限定。2025年8月のAI体制再編後、初のフロンティアモデル公開（[daily](../daily/2026-10-13.md)）
- 2026-10-04: パーソナルAIエージェント「Muse」と連携する自作デバイスを作れるプロジェクト「Muse Gadgets」を発表。ESP32搭載ボードやRaspberry PiにMetaのSDKを組み込める仕組みで、デバイス向けSDK・ファームウェアをApache License 2.0の下GitHubで公開。既存の家電をMuseに接続できる「Muse Home Link」デバイスも提供し、照明制御やテレビ操作などをAIエージェントに委任できるようになる（[daily](../daily/2026-10-04.md) / [topics/muse](muse.md)）
- 2026-10-01: Inc.誌コラムニストが「フルディスクアクセスを無効にしていたのにMuseが個人メッセージを読んだ」と報告した件について、Meta広報が「Messages連携は完全にオプトインで2つの設定を個別に有効化する必要がある」と反論。macOSのシステムレベル保護は「アプリにバグがあっても回避できない」と説明した（[daily](../daily/2026-10-01.md) / [topics/muse](muse.md)）
- 2026-09-30: パーソナルエージェント「Muse」を中小企業向けに拡張した「Muse for Small Business」を発表。Shopify・Slack・QuickBooks・Stripeなど15以上のツールと連携し、Instagram・Facebook・Meta広告のデータも参照して企業の売上内容やブランドトーンを把握する。利用制限付きで無料提供し、追加利用は有料プランで対応（[daily](../daily/2026-09-30.md) / [topics/muse](muse.md)）
- 2026-09-29: Muse・Meta Business Agent・Muse API・Muse Codeなど自社AI製品群を企業顧客向けに束ねる「Meta Enterprise Platform」を始動。指揮を執るのはMongoDBの前CEOチランタン（CJ）・デサイ氏で、同氏の退任を受けMongoDBは株価が一時17%超下落、暫定CEOにデブ・イッティチェリア氏を起用した。9月に米国で提供開始したパーソナルAIエージェント「Muse」の勢いを、広告主・数億の企業アカウントという既存の顧客基盤を使って法人向けに収益化する狙い（[daily](../daily/2026-09-29.md) / [topics/muse](muse.md)）
- 2026-09-25（続報）: 年次イベント「Connect」で、カメラを搭載しない音声専用のAIグラス「Ray-Ban Meta Audio」（349ドル、10月13日予約開始、43g、最大12時間駆動）と、パーソナルAIエージェント「Muse」搭載のタマゴッチ風装着ガジェット「Muse Charm」を発表。端末自体は課金せず「取引からの少額手数料」で収益化する方針を示した（[daily](../daily/2026-09-25.md)）
- 2026-09-23: Meta幹部Nat Friedman氏が、パーソナルAIエージェント「Muse」が競合ツール「OpenClaw」から「確実に大きく影響を受けた」ことを公式に認めた。Museの設定ファイル名や内容がOpenClawの「SOUL.md」とほぼ同一である点が以前から指摘されていた（[daily](../daily/2026-09-23.md)）
- 2026-09-23（続報）: AmazonによるMuseの買い物代行ブロックが9月20日実施と判明。事前通知なし・顧客認証情報の取得保存リスク・自社ルール違反が理由。対照的にShopifyは9月21日、全ストアでShop Pay経由のMuse決済を有効化すると発表（[daily](../daily/2026-09-23.md) / [topics/amazon](amazon.md)）
- 2026-09-22: Amazonが、Museによる自社サイトでの買い物代行をブロック。「無許可のAIエージェントによる継続的アクセスは利用規約違反」とのエラーが表示されるようになった。Amazonは自社の基盤モデル・推論プラットフォームを持ち競合ツールを受け入れる法的義務がない上、誤発注時の顧客・販売者対応への実務上の懸念も背景（[daily](../daily/2026-09-22.md) / [topics/amazon](amazon.md)）
- 2026-09-22: 米国・カナダ限定ながら、公開後最初の12日間でiOSダウンロード180万件（ChatGPT初期の130万件を上回る）、米国内の日次アクティブユーザーも64万2,000人（ChatGPT同時期の23万1,000人超）に達したとTechCrunchが報道。全世界・両OS合算では280万インストールで米App Storeで総合1位に浮上（[daily](../daily/2026-09-22.md) / [topics/openai](openai.md)）
- 2026-09-19: パーソナルAIエージェント「Muse」をMacに拡大。ファイル管理・メッセージ送受信・カレンダー操作・メモ作成などパソコン上の作業を代行できるようになった。機密性の高い操作には事前許可が必要な設計（[daily](../daily/2026-09-19.md)）
- 2026-09-17: ザッカーバーグCEOが、AI業界協調による開発速度制限に異を唱えるXの投稿。各社には「自らのモデルを安全に訓練できるペースで開発を進める責任がある」とし、独立評価者の活用は推奨しつつ業界横断の協調は求めない立場を示した。Anthropic・OpenAIが主導した"協調減速"論への公然たる異論（[daily](../daily/2026-09-17.md) / [threads/ai-safety-regulation](../threads/ai-safety-regulation.md)）
- 2026-09-16: 「WhatsApp Business Tools MCP」サーバーを公開。Claude・Cursor・Codex・ChatGPTなどのAIコーディングエージェントに、アカウント作成・電話番号認証・Cloud API登録・メッセージテンプレートの作成編集・Webhookテストまでを会話形式で任せられる（[daily](../daily/2026-09-16.md) / [topics/mcp](mcp.md)）
- 2026-09-11（続報）: 米国限定提供のパーソナルAIエージェント「Muse」が、9月10日時点で米App Store総合2位に浮上。iOSダウンロード数は8万3,000件超だが、Google PlayではProductivityカテゴリ338位と低迷。Threadsの初日430万ダウンロードと比べると立ち上がりは緩やか（[daily](../daily/2026-09-11.md)）
- 2026-09-09: パーソナルAIエージェント「Muse」（Muse Sparkモデル搭載）を米国で提供開始。メール送信・旅行予約・請求書見直し・フォーム入力・買い物代行などをこなし、Web・iOS・Android・WhatsAppに対応（将来はAIグラスにも展開予定）。無料プランのほかPower（月20ドル）・Maximum（月100ドル）を用意。2011年以降複数回のFTC和解歴やCambridge Analytica事件、直近の18億ドル規模の集団訴訟和解という文脈のなか、消費者の信頼を得られるかが焦点（[daily](../daily/2026-09-09.md)）
- 2026-09-04: コーディング・エージェント向け新モデル「Muse Spark 1.3」を公開。DeepSWE v1.1で75.4点・MRCR（512K〜1M）で98.1点。プロンプト・出力の提供と引き換えに入出力価格を最大95%割引する「貢献者向け価格」も導入（[daily](../daily/2026-09-04.md)）
- 2026-09-03: 初のリアルタイム音声認識モデル「Muse Voice Transcribe」を発表。70以上の言語（日本語含む25言語検証済み）に対応、20人以上の話者を区別可能。単語誤り率3.1%、発話終了からの遅延0.16秒。Meta Model APIで1時間0.18ドル（[daily](../daily/2026-09-03.md)）

## 関連
- [topics/openai](openai.md)
- [topics/anthropic](anthropic.md)
- [topics/google](google.md)
- [topics/muse](muse.md)（パーソナルAIエージェント単体の詳細）
