---
type: thread
title: "AI学習と著作権をめぐる訴訟・議論（ai-copyright）"
slug: ai-copyright
created: 2026-08-24
updated: 2026-12-13
tags: [copyright, regulation]
status: active
related: [topics/anthropic.md]
---

# AI学習と著作権をめぐる訴訟・議論（ai-copyright）

## 何の流れか
著作権のある書籍・記事などをAIモデルの学習に使うことの合法性をめぐる訴訟・判例を追うストーリーライン。1976年に制定された著作権法をAI時代にどう解釈するかが判例ごとに積み上がっている段階で、企業の学習データ調達方針・講座での「AIと著作権」の説明材料になる。

## 現在地（最新の要約）
<!-- 新規作成時に 3〜5 行で埋める。以後は週次 agent が更新 -->
- 【最新】New York Timesが、対話AI「Grok」がNYTの報道コンテンツで学習されたとして運営会社SpaceXAIを著作権侵害で提訴（NYTはすでにOpenAI・Microsoft・Perplexityにも同種の訴訟を起こしている、12/9）。同じ週、歌手のAdoさんが生成AIを使ったファンアート投稿を控えるよう呼びかけ（法的適法性とは別の権利者本人の意向という軸、12/7）、AI作曲サービスSunoは人間の関与度合いを示す新ラベル導入を発表（12/7・YouTubeの「完全AI」収益除外方針に続く事業者側の線引きの動き）
- 【12/6】YouTubeが、「完全AI生成」の楽曲をサブスクリプション収益の分配対象から除外する方針を発表。プラットフォームからの削除はせず、アーティストによるAI音声模倣の削除依頼の仕組みと人間制作音楽の推奨優先も導入。11月のTidalの同種の方針に続く動き
- 【11/10】「ガードレールがある」ことと「実際に既存IPを生成しない」ことは別問題だと数字で実証：ソニーAIなどが画像生成AI14モデルを調査し、拒否率（約1〜50%）にかかわらず全14モデルが10%以上の確率で認識可能なIPを生成、半数近くは40%超。名前を伏せた間接的な指示でも平均27〜28%の確率でIPが生成された（11/10）
- 【2026-11-03】NYTなど4メディアによるBrave提訴（Anthropic・Perplexity・Mistral・xAI・Cohereを「盗品コンテンツの販売先」と名指し）で動きが再開し、4週間ぶりに`dormant`から`active`へ復帰。訴訟の矛先が「AI企業」から「データ供給元（ブラウザ・検索）」まで広がったことを示す事例
- 国内では、ライセンス作品を扱う広告配信の現場でもリスクが現実化：宅配ピザチェーン「ピザーラ」が、TikTok広告のAI自動生成・配信機能が既定で有効になっていたため無許可のAI生成広告が配信されたとして謝罪（11/6）
- 訴訟・行政府の意見表明に加え、サイト運営者側の技術的な対抗手段（Cloudflareのrobots.txt新設定）、フェアユース判断の分裂（Thomson Reuters対Ross）、Anthropic著作者和解をめぐる配分の実務論点、日本の「プリンシプル・コード」によるゆるやかな自主対応路線は、これまで積み上げた背景として変わらず有効

## 経緯
<!-- agent が日付順に追記。新しいものを上に -->
- 2026-12-09: New York Timesが、対話AI「Grok」がNYTの報道コンテンツで学習されたとして運営会社SpaceXAIを著作権侵害で提訴。訴状は「生成AI技術と独立系ジャーナリズムは両立しないものではない」としつつ、AIチャットボットがニュース的サービスを提供できるのは人間が作ったジャーナリズムのコピーに依存しているためだと主張。NYTは既にOpenAI・Microsoft・Perplexityにも同種の訴訟を起こしている（[daily](../daily/2026-12-09.md) / [topics/xai](../topics/xai.md) / [出典](https://techcrunch.com/2026/12/08/the-new-york-times-sues-spacexai-for-allegedly-training-grok-on-its-copyrighted-work/)）
- 2026-12-07: 歌手のAdoさんが、Xで生成AIを使ったファンアートの投稿を控えるよう呼びかけた。対象は生成AIで一から制作した作品に加え、他のクリエイターの作品をAIに入力して生成したイラストやGIFも含む。AIの有用性自体は認めつつ「クリエイターの方々を傷つけることになります」「創作活動がAIに取って代わられることになれば、多くのクリエイターが悲しむ」と述べた。権利者本人による懸念表明が、法的な適法性とは別の軸で問題になりうることを示す事例（[daily](../daily/2026-12-08.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2612/07/2000003758/)）
- 2026-12-07: AI作曲サービスのSunoが、複数回のプロンプトで人間の関与があった楽曲にその旨を示すラベルを導入する計画を発表。単一のプロンプトのみで生成した楽曲には「人間の関与がごくわずか」という開示が付く。プラットフォーム側がこれを「完全なAI生成物ではない証明」として受け入れるかは不明だが、12/6既報のYouTubeの「完全AI」楽曲の収益分配除外方針に続き、AI生成音楽の線引きを事業者側が運用に落とす事例が積み上がっている（[daily](../daily/2026-12-08.md) / [出典](https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/)）
- 2026-12-06: YouTubeが、人間のアーティストをAIの影響から守る措置を発表。AI生成音楽自体の削除はしないが、完全にAIが生成した「fully AI」楽曲はサブスクリプション収益の分配対象から除外する。「ファンが音楽サブスクリプションに支払ったお金は、その音楽を作った人に還元されるべきだ」と説明し、アーティストが自分の声を模倣したAI音源を検出・削除依頼できる仕組みと、人間制作の高品質な音楽を推奨で優先する取り組みも導入。広告収益への扱いは言及がなく、「完全にAI」の線引きの詳細も不明。11月にTidalが完全AI楽曲を禁止した動きに続く（[daily](../daily/2026-12-06.md) / [出典](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/)）
- 2026-11-10: ソニーAIなどの研究者が、画像生成AI14モデル（オープンウェイト3種・商用11種）を対象に既存の知的財産（有名人・アニメキャラ・企業ロゴなど201件）の再現度を調査。オープンウェイト3種は拒否率0%、商用モデルも拒否率にかかわらず全14モデルが10%以上の確率で認識可能なIPを生成し、半数近くは40%を超えた。名前を伏せた間接的な指示でも平均27〜28%の確率でIPが生成されたという。「ガードレールがある」ことと「実際にIPを生成しない」ことが別問題であることを数字で示した研究（[daily](../daily/2026-11-10.md) / [出典](https://www.itmedia.co.jp/news/article/2611/09/2000002982/)）
- 2026-11-07: 宅配ピザチェーン「ピザーラ」を運営するフォーシーズが、アニメ「Dr.STONE」とのコラボCMに関し謝罪。TikTok広告プラットフォームのAI自動生成・配信機能が有効になっていたことが原因で、製作委員会の事前監修・許諾を得ていない動画が配信されていたという。米国での訴訟ラッシュとは異なる「広告プラットフォームの既定機能が無断でAI生成物を配信した」という、ライセンス作品を扱う事業者側のリスクの実例（[daily](../daily/2026-11-07.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2611/06/2000002937/)）
- 2026-11-03: New York Timesが、プライバシー重視ブラウザ「Brave」をニューヨーク連邦地裁に提訴。NYTの著作権コンテンツを無断収集し、Anthropic・Perplexity・Mistral・xAI・Cohereという名指しした顧客企業へ不正配信したと主張。同日Daily News・Chicago Tribune・Orlando Sentinelも同様の訴訟を起こした。Braveは独自クローラーで300億ページ超を索引化しサイト側がブロックできない点、有料記事の壁を回避する機能も問題視されている。4週間動きがなく`dormant`としていたが本件で`active`に戻す（[daily](../daily/2026-11-03.md) / [topics/anthropic](../topics/anthropic.md) / [出典](https://techcrunch.com/2026/11/02/new-york-times-and-other-outlets-sue-web-browser-brave-over-alleged-content-scraping/)）
- 2026-09-18: Cloudflareが、Webサイト運営者が検索エンジンのクロールを許可したまま同じクローラーによるAI学習だけを拒否できる新機能を発表。従来はGoogle・Apple・Microsoftなど「検索とAI学習を兼ねるクローラー」を拒否すると検索クロールごとブロックされていたが、robots.txtの記載でこの両立が可能に。GoogleとAppleは対応済み、Microsoftは2027年初頭までに対応予定。OpenAI・Anthropic・Meta・Amazonは元々検索用と学習用のクローラーを分けており、この機能を使わずとも学習用のみ拒否できる。訴訟・行政府の介入とは別の、サイト運営者側の技術的な対抗手段が一つ増えた形（[daily](../daily/2026-09-18.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2609/17/2000001584/)）
- 2026-09-07: Anthropicの著作権和解金（15億ドル・約50万タイトル・1作品3,000ドル）の配分方法をめぐり著者らが出版社に異議。現役契約作品は50-50分配だが、自費出版・版権失効済み作品は著者全額のはずが、出版社の過大請求（例：版権失効から17年以上経過した作品へのHarperCollinsの請求）が複数報告された。Writers BewareのVictoria Strauss氏は「単純なシステムエラーを超えた体系的な問題の可能性」を指摘（[daily](../daily/2026-09-07.md) / [出典](https://techcrunch.com/2026/09/06/authors-push-back-as-publishers-and-agents-seek-share-of-anthropic-settlement/)）
- 2026-09-03: トランプ政権が、NYT対OpenAIの著作権訴訟（米ニューヨーク州南部地区連邦地裁）にOpenAI寄りの立場を示す20ページの意見書を提出。「AI産業の競争力維持」を理由にフェアユースの狭い解釈を批判。法的拘束力はないが行政府の立場表明として注目される（[daily](../daily/2026-09-03.md) / [出典](https://techcrunch.com/2026/09/02/u-s-government-sides-with-openai-on-issue-of-training-llms-on-copyrighted-material/)）
- 2026-09-03: Anthropicが「Claude Fable 5.1」のシステムプロンプトに、歌詞・詩・書籍の一節を一切再生成しない新しい制約を追加していたことをSimon Willison氏が確認。8月末のSony Music・Warner Chappellによる歌詞学習訴訟のタイミングと符合すると指摘（[daily](../daily/2026-09-03.md) / [出典](https://simonwillison.net/2026/Sep/2/claudes-new-system-prompt/)）
- 2026-08-29: Sony Music・Warner Chappellら音楽出版社がAnthropicを提訴。歌詞・楽譜を含む著作物を違法トレント経由で取得したと主張し「意図的な海賊行為」と表現。2026年1月のConcord・UMG訴訟（2万曲規模）に続く音楽業界からの追加提訴（[daily](../daily/2026-08-30.md) / [出典](https://techcrunch.com/2026/08/29/sony-music-warner-sue-anthropic-alleging-a-brazen-campaign-of-intellectual-property-theft/)）
- 2026-08-26: 日本政府が生成AI事業者向けに「プリンシプル・コード」を策定。情報公表・権利者からの照会対応など透明性確保と知財保護を促す内容だが、法的拘束力はなく事業者の自主的対応を求めるもの（[daily](../daily/2026-08-26.md) / [出典](https://www.itmedia.co.jp/aiplus/article/2608/25/2000000767/)）
- 2026-08-24: TechCrunchが著作権のある書籍でのAI学習の合法性を整理。Anthropicの15億ドル和解（Alsup判事：データ入手経路は違法だが学習行為自体は適法）とThomson Reuters対Ross Intelligence（競合目的の学習は著作権侵害）を対比（[daily](../daily/2026-08-24.md) / [出典](https://techcrunch.com/2026/08/23/is-it-legal-to-train-ai-models-on-copyrighted-books-its-complicated/)）

## 論点・見立て
- 「データの入手経路が適法か」と「学習の目的が競合製品作りかどうか」の2軸で判断が分かれる傾向が見えてきている
- 著作権法自体が1976年制定のためAI時代を想定しておらず、判例の積み重ねが実質的なルール形成を担っている

## 関連
- [topics/anthropic](../topics/anthropic.md)
