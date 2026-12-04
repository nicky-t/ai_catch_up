---
type: topic
title: "Amazon（アマゾン）"
slug: amazon
created: 2026-09-12
updated: 2026-12-05
tags: [amazon]
level: beginner
audience: [engineer, business, instructor]
related: [topics/openai.md]
---

# Amazon（アマゾン）

## 一言で
EC・クラウド（AWS）・広告事業を持つ米国のテクノロジー企業。自社AI（Alexa+など）に加え、広告配信網（Amazon DSP）やクラウド基盤を他社のAI事業と組み合わせる「土台としてのAI活用」が特徴。

## 仕組み
- クラウド事業のAWSは、OpenAIを含む複数のAI企業のモデル提供・実行基盤としても使われる。2025年11月3日、AWSとOpenAIは7年間・総額380億ドルの複数年契約を発表。NVIDIA GPU（GB200・GB300）数十万個をAmazon EC2 UltraServers上でクラスター化し、ChatGPTの推論処理と次世代モデルの学習、エージェント型ワークロードに利用する（CPUは数千万個規模まで拡張可能）。OpenAIは即時利用を開始し、2026年末までに全容量の展開を見込む（出典: [iTWire — AWS and OpenAI announce multi-year strategic partnership](https://itwire.com/business-it-news/data/aws-and-openai-announce-multi-year-strategic-partnership.html)、取得日 2026-10-11）
- 広告事業「Amazon Ads」は、自社ECサイトだけでなく他社サービス上での広告配信網（Amazon DSP）を持つ。2026年9月、OpenAIとの提携でChatGPT内への広告配信を開始した
- 自社AIアシスタント「Alexa+」は、Amazon Nova（自社モデル）とAnthropicのモデル両方を組み合わせた新アーキテクチャに刷新。数日にまたがる文脈を記憶した対話、飲食予約・配車手配・サービス予約の代行などエージェント的な機能、Ring連携のカメラ監視やカレンダー同期を特徴とする。料金はPrime会員なら無料、非会員は月額19.99ドル（無料の文字チャット版は機能制限あり）。刷新後は利用回数が旧Alexa比で2倍超、単純な定型リクエストからより複雑な対話への利用シフトが見られるという（出典: [Amazon公式 — Alexa+ now available to everyone in the US](https://www.aboutamazon.com/news/devices/alexa-plus-available-free-prime-members-us)、取得日 2026-09-20）

## 実務での使い方
- 広告主にとっては、Amazon DSP経由でChatGPTという新しい広告面にリーチできる選択肢が増えた。Amazon DSPのマネージドサービスとして提供され、Amazon側の担当チームがキャンペーン設定・最適化を支援し、ターゲティングにはAmazonの自社データ（ファーストパーティーデータ）を利用できる。ただし具体的な審査基準・出稿条件は現時点で公表されておらず、米国の一部広告主に限定したパイロット段階（出典: [ITmedia NEWS — Amazon、OpenAIと広告提携](https://www.itmedia.co.jp/news/article/2609/11/2000001396/)、取得日 2026-09-13）
- 自社サービスがAWS基盤上で動いている場合、他社AI連携の技術的な相性を確認しやすい

## 講座で使うなら
- 30 秒説明: 「EC・クラウド・広告と手広く事業を持つAmazonが、2026年からOpenAIとの提携でChatGPTの広告面にも進出した会社です」
- たとえ話: 街のあらゆる場所に看板を出す広告代理店が、AIチャットの回答欄という新しい看板スペースを見つけた
- 演習案: 「無料のAIチャットに広告が入ること」について、検索エンジン広告との違いを受講者に議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-05: 「AWS AI Factories」の対応範囲を拡大し、OpenAIとAnthropicのモデルを顧客データセンター内でAmazon Bedrock経由で利用できるようにした。モデルの運用もAWSがマネージドサービスとして提供する。両モデルの提供は現在プレビュー版で、価格・提供地域など具体的な数値は非公表（[daily](../daily/2026-12-05.md) / [topics/anthropic](anthropic.md) / [topics/openai](openai.md) / [出典](https://www.itmedia.co.jp/news/article/2612/04/2000003713/)）
- 2026-12-03: re:Invent 2026で、AWS・Azure・Google Cloudで稼働するAIエージェントを自動的に検出・把握する「AWS Continuum for agents」のプレビューを発表。検出したエージェントが使うモデル・フレームワーク・ツール・IDを特定し、設計目的に対して権限が過剰でないかを分析してセキュリティ上の課題を報告する。AWS上のエージェントには、Agent Registryへの自動登録・ポリシー作成支援・プロンプト保護の適用・AWSガバナンスツールとの連携も提供する（[daily](../daily/2026-12-03.md) / [topics/agent-harness](agent-harness.md) / [出典](https://www.publickey1.jp/blog/26/aiawsazuregoogle_cloudaiaws_continuum_for_agents.html)）
- 2026-12-03: re:Invent 2026で、企業が自社データセンター内でAnthropicのClaudeを使える提携を発表。AWSのフルマネージド型AIシステム「AI Factories」とBedrockを通じて提供し、エージェント機能「Claude Managed Agents for Amazon Bedrock」も顧客のAWS基盤内で動かせる。新世代セキュリティ機構「Nitro v7」により、プロンプト・出力・アップロードファイルをモデル提供元やAWSが参照できない仕組みにした（[daily](../daily/2026-12-03.md) / [topics/anthropic](anthropic.md) / [出典](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)）
- 2026-12-02: re:Invent 2026で、AIエージェントによる挙動推定と証明言語Leanでの形式検証を組み合わせたデバッグ手法「Project C2」を発表。コード・仕様・顧客の期待から本来の動作をエージェントが推定しLeanで記述、境界付きモデル検査で実コードとの一致を検証する。過去1カ月でAmazon Aurora・DynamoDB・EC2のバグを発見・修正し、22のOSSから競合状態など約800件のバグを発見した。現在は特定顧客向けの限定提供（[daily](../daily/2026-12-02.md) / [topics/agent-harness](agent-harness.md) / [出典](https://www.publickey1.jp/blog/26/awsproject_c2ailean.html)）
- 2026-12-02: re:Invent 2026で、自社開発初のオープンウェイトモデル「Ergo」（1.1兆パラメータ、長時間タスク向け）を発表。企業が自社インフラにダウンロードして実行でき、プロンプトやデータを外部のモデル提供企業に渡さずに済む「米国製」の選択肢として位置づける。Amazon Bedrock・Trainium3上では通常400トークン/秒超、ターボモードでは2,200トークン/秒超を実現。開発期間は約半年でモデルとチップを一体設計する方針を採った（[daily](../daily/2026-12-02.md) / [出典](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)）
- 2026-12-01: 既存のエージェント型ワークスペース「AWS Quick」にドキュメント・表計算・プレゼン作成のAIネイティブアプリ「Quick Docs」「Quick Sheets」「Quick Slides」を追加すると発表。AIエージェント「Quick」が専用カーソルを持ちファイルを編集・コメント・修正提案を行い、社員個人の過去の会話・案件の文脈を踏まえた編集もできるとする。Quick Docsは12月にプレビュー開始、Quick Sheets・Slidesは2027年1月予定。AWS Quick全体の価格は1ユーザー月額20ドルから。OpenAI（Space・Pages）・Anthropic（Docs・Slides）に続きオフィス文書市場に参入（[daily](../daily/2026-12-01.md) / [出典](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/)）
- 2026-11-26: 約2カ月ブロックしていたMetaのAIエージェント「Muse」によるAmazon上での購入について、直接連携を認める方向で交渉中と報道（Fortune）。検索結果の表示方法と広告の扱いが論点で、合意には両社CEOの承認が必要（[daily](../daily/2026-11-26.md) / [topics/muse](muse.md) / [出典](https://techcrunch.com/2026/11/25/amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse/)）
- 2026-11-23: イスラエルのAI最適化企業Decartの技術「Decart Optimization Stack」・創業チームを、Bloomberg報道によると約75億ドルで取得。同スタックはNVIDIA・Amazon・Google製ハードウェア上でAIモデルを高速化するソフトウェアで、Amazonは自社AIチップ「Trainium」の外販準備を進めており、Decartの技術で自社チップの性能を引き上げる狙いとみられる（[daily](../daily/2026-11-24.md) / [topics/nvidia](nvidia.md) / [出典](https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/)）
- 2026-11-17: Anthropicとの大型出資契約の詳細が判明。2023・2024年の出資時に取得した転換可能な約束手形の一部を、IPOに伴い無議決権の特別種類株式に転換。IPO後の保有比率は14.7%（全転換した場合23.8%）。Anthropicは今後10年でAWSに1,000億ドル超を支出する約束をしており、AWSの収益にもつながる（[daily](../daily/2026-11-19.md) / [topics/anthropic](anthropic.md) / [threads/anthropic-ipo](../threads/anthropic-ipo.md) / [出典](https://techcrunch.com/2026/11/17/amazon-and-google-will-together-own-nearly-30-of-anthropic-after-its-ipo/)）
- 2026-11-12: 無料ツール「AWS Emulator」を正式公開。AWS APIをローカルで再現し、AWS CLI・SDKの接続先を環境変数で切り替えるだけで既存コードを書き換えずに使える。開発は週末の個人的な実験から始まり、AWSのAI開発環境「Kiro」に「テスト作成→実際のAWS環境で成功するまで修正→実装作成」の3段階を指示する形で進め、人間はコードを一切書いていないという。ソースコードはCC0ライセンスでGitHub公開（[daily](../daily/2026-11-13.md) / [topics/agent-harness](agent-harness.md) / [出典](https://www.itmedia.co.jp/news/article/2611/12/2000003126/)）
- 2026-11-12: AWS Nitro Systemを基盤にした軽量仮想マシン「Nitro Sandboxes」を発表。EC2上でハードウェアレベルの隔離を保ちながらほぼネイティブのEC2性能を出せるとし、EC2のサンドボックスやECS・EKSのPodとして利用できる。ゲストOSはホストや他のコンテナから完全に独立し、システムコールもゲストカーネルの外には届かない。コンテナ型仮想化のカーネル共有によるAIエージェント実行時の隔離不足への対応とみられる（[daily](../daily/2026-11-12.md) / [出典](https://www.publickey1.jp/blog/26/awsaiec2vmaws_nitro_sandboxes.html)）
- 2026-10-12（続報）: TechCrunchが、10/4既報のデータセンター交渉でのNDA（秘密保持契約）撤廃方針について識者パネルの評価を紹介。Anthony Ha氏は「良い第一歩」としつつ反対派をすぐに味方に変えるものではないと指摘、Sean O'Kane氏は業界側の説明不足が反発の一因と分析。背景として、ニューヨーク州での大規模プロジェクト許可の約1年停止やサンフランシスコでの同様の規制承認が挙げられ、司会のRebecca Bellan氏は「データセンターが稼働するのは今後2〜5年先」と効果に懐疑的な見方を示した（[daily](../daily/2026-10-12.md)）
- 2026-10-04: AWSのマット・ガーマンCEOが、データセンター建設への地域からの批判に反論。「過去3年間で地域コミュニティに10億ドル超を寄付した」と説明し、政府機関との契約でのNDA（秘密保持契約）使用を今後取りやめると表明。水使用についても「データセンターの直接消費は米国の産業用水使用量の0.5%」と主張したが、米国内では100件超のデータセンター建設モラトリアムが検討されており透明性への懸念は続く（[daily](../daily/2026-10-04.md)）
- 2026-10-02: AWS傘下のStrands Labsが、判断特化型のオープンソースモデル「Strands Decider 2B」を公開。Qwen3.5-2Bベースの小型モデルで、事前定義した選択肢から最適なものを選び確信度スコアを返す。文章生成ではなく構造化判断に特化する点で、同時期の「Jev」（TypeSafe AI）・OpenAI「Decisions API」と同じ系統（[daily](../daily/2026-10-02.md) / [topics/jev](jev.md)）
- 2026-09-30: 数行のコードでAIエージェントを構築できるオープンソースフレームワーク「Strands」を公開。シェル実行・ファイル読み書き・Web検索などのツールを標準装備し、プロンプトキャッシングとセッション記憶にも対応。Bedrock上のモデルだけでなくAnthropic Claude・OpenAI GPT・Google Gemini・Ollama・LiteLLMなど複数プロバイダーに対応し、コード上の1パラメータ変更でモデルを切り替えられる（[daily](../daily/2026-09-30.md) / [topics/agent-harness](agent-harness.md)）
- 2026-09-23（続報）: Museのブロックが9月20日実施と判明。理由はMetaの事前通知なし・顧客認証情報の取得保存リスク・自社ルール違反。対照的にShopifyは9月21日、全ストアでShop Pay経由のMuse決済を有効化すると発表しており、プラットフォーム側の対応が分かれている（[daily](../daily/2026-09-23.md) / [topics/meta](meta.md)）
- 2026-09-22: Metaのパーソナルエージェント「Muse」による自社サイトでの買い物代行をブロック。「無許可のAIエージェントによる継続的アクセスは利用規約違反」とのエラーメッセージが表示されるようになった。自社の基盤モデル・推論プラットフォームを持ち競合ツールを受け入れる法的義務がない点、誤発注時の顧客・販売者対応への実務上の懸念が背景とみられる（[daily](../daily/2026-09-22.md) / [topics/meta](meta.md)）
- 2026-09-12: Amazon AdsがOpenAIと提携し、Amazon DSPの広告主がChatGPT内（Free・Goプランの成人ログインユーザー向け）に広告を出稿できる仕組みを発表。米国限定のパイロット運用（[daily](../daily/2026-09-12.md) / [topics/openai](openai.md)）

## 関連
- [topics/openai](openai.md)
- [topics/meta](meta.md)
- [topics/muse](muse.md)
- [topics/jev](jev.md)
