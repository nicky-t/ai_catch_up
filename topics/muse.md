---
type: topic
title: "Muse（ミューズ）"
slug: muse
created: 2026-09-27
updated: 2026-12-29
tags: [meta, agent, multimodal]
level: beginner
audience: [engineer, business, instructor]
related: [topics/meta.md, topics/openai.md, topics/amazon.md]
---

# Muse（ミューズ）

## 一言で
Metaが2026年9月に米国限定で提供を始めたパーソナルAIエージェント。メール送信・旅行予約・買い物代行・ファイル管理など、ユーザーに代わって複数のアプリ・サイトをまたいだ作業をこなす。

## 仕組み
- 対話エンジンには「Muse Spark」モデルを搭載。Web・iOS・Android・WhatsAppに対応し、将来的にはAIグラスへの展開も予定される
- 無料プランに加え、Power（月20ドル）・Maximum（月100ドル）の有料プランを用意
- Meta幹部Nat Friedman氏は、Museの設計が競合ツール「OpenClaw」から「確実に大きく影響を受けた」と公式に認めている。設定ファイル名や内容がOpenClawの「SOUL.md」とほぼ同一である点が以前から指摘されていた（[daily 2026-09-23](../daily/2026-09-23.md)）
- ハードウェア展開も進行中で、2026年9月のConnectでは、Museエージェントを搭載したタマゴッチ風の装着ガジェット「Muse Charm」を発表。端末自体は課金せず「取引からの少額手数料」で収益化する方針（[daily 2026-09-25](../daily/2026-09-25.md)）

## 実務での使い方
- 公開後最初の12日間でiOSダウンロード180万件（ChatGPT初期の130万件を上回る）、米国内の日次アクティブユーザーも64万2,000人に達するなど、急速に利用が拡大している（米国・カナダ限定、[daily 2026-09-22](../daily/2026-09-22.md)）
- エージェントによる自動購買は「相手先が許可するか」が実務上のボトルネックになる好例：Amazonは「無許可のAIエージェントによる継続的アクセスは利用規約違反」としてMuseの自社サイトでの買い物代行をブロックした一方、Shopifyは全ストアでShop Pay経由のMuse決済を有効化するなど、プラットフォーム側の対応が分かれている（[daily 2026-09-22](../daily/2026-09-22.md) / [daily 2026-09-23](../daily/2026-09-23.md)）
- 業務でパーソナルエージェントの導入を検討する際は、「代行させる操作の範囲」と「連携先サービス側の受け入れ可否」を分けて評価する必要がある

## 講座で使うなら
- 30 秒説明: 「Metaが出した“何でも代行してくれる”パーソナルAIエージェント。買い物や旅行予約を代わりにやってくれますが、Amazonのように受け入れを拒否するサイトもあります」
- たとえ話: 何でも屋の秘書を雇ったのに、出入り禁止にしている取引先がある状態
- 演習案: 受講者の業務で「エージェントに代行させたい作業」を1つ挙げ、その作業の相手先（取引先・システム）がエージェントによるアクセスを許可しそうか議論させる

## この話題の流れ
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-29（続報）: 12/21公開の「Muse Network」を実際に試した利用者の体験記。20年来の友人と「近況と趣味」の共有を許可したところ互いのMuseが想定を超えた内容を相手のMuseに話してしまい、筆者は始めた翌日に利用をやめたという。共有範囲の設定と実際の会話内容がずれうる実例（[daily](../daily/2026-12-29.md) / [topics/meta](meta.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/28/2000004452/)）
- 2026-12-24（続報）: 12/23発表の日本向け新規7社連携について、メルカリが12月22日付で連携を開始し商品の検索・出品が可能に。既存連携先のマネーフォワード MEは連携利用者の84.1%が過去1カ月以内にデータを実際に使っているという定着率が判明。日本では10月23日の提供開始から2カ月間、1日を除きApp Store無料アプリランキングで首位を維持。無料・有料プランで使える機能に差はなく、ほとんどの利用者は無料の範囲で使えているという（[daily](../daily/2026-12-28.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典](https://www.itmedia.co.jp/news/article/2612/24/2000004346/)）
- 2026-12-23: 日本でfreee・HIS・一休.com・NEWT・アソビュー！・STORES・TimeTreeの7社と新たに連携すると発表（既存はメルカリ・マネーフォワード ME・チケットぴあ）。代表の味澤将宏氏はfreeeとの提携を例にB2B展開への注力を表明。同日の説明会では日本での利用用途の上位3つがクリエイティビティー・ショッピング・個人の生産性向上と紹介され、利用者数はMetaが手がけた中で最速ペースで伸びApp Store無料アプリランキングでほぼ首位を維持しているという（[daily](../daily/2026-12-24.md) / [topics/meta](meta.md) / [threads/japan-ai-adoption](../threads/japan-ai-adoption.md) / [出典1](https://www.itmedia.co.jp/aiplus/article/2612/23/2000004339/) / [出典2](https://www.itmedia.co.jp/aiplus/article/2612/23/2000004342/)）
- 2026-12-21: 自分のMuseを家族・友人・同僚のMuseとつなぎ日程調整・共同プロジェクトの進行・フォローアップを任せられる新機能「Muse Network」を発表。接続相手はFacebookの友達かInstagramの相互フォロー相手に限られ双方の承認が必要で、相手ごとに共有範囲を設定できる。通信は利用者ごとの暗号化チャンネルで直接結び、接続ページで会話全体をリアルタイムに確認・指示できる。会話ごとに実行環境を隔離し送信権限を与えないなどプロンプトインジェクション対策も組み込んだ（ITmedia報道）。既存機能「スペース」も相手と共有でき、WhatsApp対応も予定（[daily](../daily/2026-12-23.md) / [topics/meta](meta.md) / [出典1](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/) / [出典2](https://www.itmedia.co.jp/news/article/2612/22/2000004273/)）
- 2026-12-18: 新機能「Interests Connector」を追加。Museとの会話から抽出した興味・関心（センシティブ情報は対象外）を同じMetaアカウントのInstagram・Facebookのプロフィールと共有し、広告のパーソナライズへの活用は早ければ2027年3月31日から。既存ユーザーはオプトインだが他サービスのプロフィール登録済みの新規ユーザーは初期設定で有効、無効化しても取得済み情報の利用は止まらない可能性がある。提供開始時の「広告システムと共有しない」方針からの転換（[daily](../daily/2026-12-22.md) / [topics/meta](meta.md) / [出典](https://www.itmedia.co.jp/news/article/2612/21/2000004214/)）
- 2026-12-15: WhatsApp最大市場のインドへMuseを投入（米国デビューから3カ月超、iOS先行）。Zomato・Swiggy（フード）・Blinkit・BigBasket（食料品）・MakeMyTrip・BookMyShow（旅行）・Practo・cult.fit（健康）等の現地サービスと連携し、UPI決済にも対応。料金はPowerプラン月1,599ルピー・Maximumプラン月8,999ルピー（基本は無料）。直前にWhatsAppから締め出されていた競合エージェント「Instinct」は英当局の命令を受けており、詳細は[topics/meta](meta.md)（[daily](../daily/2026-12-17.md) / [出典](https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/)）
- 2026-11-26: Amazonが約2カ月ブロックしていたMuseによる購入について、両社が直接連携を認める方向で交渉中と報道（Fortune）。検索結果の表示方法と広告の扱いが論点（[daily](../daily/2026-11-26.md) / [topics/amazon](amazon.md) / [出典](https://techcrunch.com/2026/11/25/amazon-and-meta-reportedly-in-talks-to-lift-blockade-on-ai-agent-muse/)）
- 2026-11-20: Museのメール送受信代行機能で使う専用メールアドレスを、無料ユーザーを含む全ユーザーが取得できるように拡大（[daily](../daily/2026-11-22.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2611/20/2000003372/)）
- 2026-11-19: Reutersの報道によると、Metaの従業員が社内テスト中、異なるアカウントの会話が混ざり、頼んでいない銀行残高の通知や家族宛メッセージへの返信を促すリマインダーなど本人のものではない情報が表示される事例を複数報告した。Meta広報は、従業員によるテストは安全性・プライバシー改善のための製品開発プロセスの一部であり、一般公開版とは異なるバージョンを使っていると説明している（[daily](../daily/2026-11-20.md) / [出典](https://techcrunch.com/2026/11/19/metas-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report-says/)）
- 2026-11-10: Museブランドで最も軽量・低コストなモデル「Muse Ember」を発表。ツール呼び出し・小規模コーディング・ルーティング・情報抽出など、エージェントが日常的に繰り返す作業向けに設計。入力100万トークンあたり10セントで、Anthropic「Haiku」やOpenAI「Luna」より安価・高性能だと主張。上位モデル「Muse Wonder」が計画を立て、Emberが大量処理を担う役割分担を想定している（[daily](../daily/2026-11-10.md) / [出典](https://techcrunch.com/2026/11/09/meta-releases-muse-ember-a-new-lightweight-model-for-agent-execution/)）
- 2026-11-06: 音声通話・ビデオチャット機能「Muse Voice」を米国の全ユーザー向けに展開。アニメ調のアバター（愛称「Jolly」）が会話のトーンに応じた表情・身振りを示すが、Museがユーザーの姿を「見る」わけではなく音声のみに反応する。対応はモバイル・ウェブ・Mac、年内発売予定のウェアラブル端末「Muse Charm」にも対応予定（[daily](../daily/2026-11-06.md) / [出典](https://techcrunch.com/2026/11/05/meta-says-us-users-can-now-video-chat-with-their-muse-ai-avatar/)）
- 2026-10-22: Sensor Tower集計で、公開から40日間の米国内ダウンロードが1,020万件（世界累計1,090万）に到達したと判明。この水準に達したアプリは過去11個のみ（直近はThreads）。継続率は7日30%・14日23%（競合平均19%・16%）、DAUは10/16時点250万人。同条件の比較でChatGPTは米国内370万・Grok50万・Claude20万ダウンロードだった（[daily](../daily/2026-10-22.md) / [出典](https://techcrunch.com/2026/10/20/metas-muse-hits-10m-u-s-downloads-in-40-days-a-milestone-reached-by-only-11-other-apps/)）
- 2026-10-04: Museと連携する自作デバイスを作れるプロジェクト「Muse Gadgets」を発表。ESP32搭載ボードやRaspberry PiにMetaのSDKを組み込める仕組みで、デバイス向けSDK・ファームウェアをApache License 2.0の下GitHubで公開。既存の家電をMuseに接続できる「Muse Home Link」デバイスも提供（[daily](../daily/2026-10-04.md) / [topics/meta](meta.md)）
- 2026-10-01: 「フルディスクアクセスを無効にしていたのに個人メッセージを読まれた」とのInc.誌コラムニストの指摘に対し、Meta広報が「Messages連携は完全にオプトインで2段階の設定が必要」と反論。macOSのシステムレベル保護はアプリのバグでも回避できないと説明した。別件でYouTuberの住所がFacebookマーケットプレイスに共有されたとの指摘も報じられた（[daily](../daily/2026-10-01.md) / [topics/meta](meta.md)）
- 2026-09-30: 中小企業向けに拡張した「Muse for Small Business」を発表。Shopify・Slack・QuickBooks・Stripeなど15以上のツールと連携し、Instagram・Facebook・Meta広告のデータも参照して企業の売上内容やブランドトーンを把握する。利用制限付きで無料提供し、追加利用は有料プランで対応（[daily](../daily/2026-09-30.md) / [topics/meta](meta.md)）
- 2026-09-28: TechCrunch記者の試用レポートで、Museが「未請求の資金がないか確認する」と提案し実際に受取可能な資金を発見した一方（初回限定の利益）、クレジットカードやGmailなど金融情報をMuseに提供する際の懸念が指摘された。記者は「Metaの本業は広告販売」と述べ、広告事業に依存するMetaが個人の金融データを広告ターゲティングに活用する可能性への不信感を指摘。広告モデルに依存しないAppleのSiriとの対比も示された（[daily](../daily/2026-09-28.md)）
- 2026-09-25: 年次イベント「Connect」で、Muse搭載のタマゴッチ風装着ガジェット「Muse Charm」を発表。端末自体は課金せず「取引からの少額手数料」で収益化する方針（[daily](../daily/2026-09-25.md)）
- 2026-09-23: Meta幹部Nat Friedman氏が、Museが競合ツール「OpenClaw」から「確実に大きく影響を受けた」ことを公式に認めた（[daily](../daily/2026-09-23.md)）
- 2026-09-23: Amazonによる買い物代行ブロックが9月20日実施と判明。対照的にShopifyは9月21日、全ストアでShop Pay経由のMuse決済を有効化すると発表（[daily](../daily/2026-09-23.md) / [topics/amazon](amazon.md)）
- 2026-09-22: Amazonが、Museによる自社サイトでの買い物代行をブロック（[daily](../daily/2026-09-22.md) / [topics/amazon](amazon.md)）
- 2026-09-22: 公開後最初の12日間でiOSダウンロード180万件・米国内日次アクティブユーザー64万2,000人に達したと報道（[daily](../daily/2026-09-22.md) / [topics/openai](openai.md)）
- 2026-09-19: Macに拡大。ファイル管理・メッセージ送受信・カレンダー操作・メモ作成などを代行（機密性の高い操作には事前許可が必要）（[daily](../daily/2026-09-19.md)）
- 2026-09-11: 米App Store総合2位に浮上。iOSダウンロード数8万3,000件超（[daily](../daily/2026-09-11.md)）
- 2026-09-09: 米国で提供開始。Muse Sparkモデル搭載、Web・iOS・Android・WhatsAppに対応（[daily](../daily/2026-09-09.md)）

## 関連
- [topics/meta](meta.md)
- [topics/openai](openai.md)（ChatGPTとの利用者数比較）
- [topics/amazon](amazon.md)（買い物代行ブロックの経緯）
