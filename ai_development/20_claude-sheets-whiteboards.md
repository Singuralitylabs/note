# Claudeがオフィススイートになった：SheetsとWhiteboardsで共同作業を回してみる

## はじめに

2026年11月10日、AnthropicはClaudeに **Claude Sheets**（スプレッドシート）と **Claude Whiteboards**（ホワイトボード）をベータ版として追加しました。同じ日に、ダッシュボード機能は **Claude Data** と名前を変えて正式版になっています。

これまで「Claudeに表を作ってもらい、ExcelやGoogleスプレッドシートに貼り付けて直す」という往復をしていた作業が、Claudeの画面の中で完結するようになりました。しかも、同じ表やボードをチームのメンバーとClaudeが同時に編集できます。

本記事では、Claudeで作れる成果物の全体像を押さえたうえで、SheetsとWhiteboardsを体験会の運営やチーム開発で実際に使ってみます。

> 本記事の内容は2026年12月11日時点のものです。対象はclaude.aiのWeb版とデスクトップアプリで、Pro / Max / Ultra / Team / Enterpriseプランを前提にしています（Freeプランでは使えません）。SheetsとWhiteboardsはベータ版のため、上限値や機能は今後変わる可能性があります。

## Claudeで作れる7つの成果物

Claudeの「成果物」は、会話の中でClaudeが作り、人が同じ画面で直したりコメントしたりできる共有ページです。2026年12月時点では、次の7種類があります。

- Sheets：数式付きの共有表。.xlsxやCSVで書き出せます
- Whiteboards：図形や矢印、セクションでアイデアを並べる共有ボード。Docsやスライドへの変換、Miro・Lucidなどへの送信ができます
- Data：社内のデータベースや分析ツールとつないだダッシュボード
- Docs：共同編集できるドキュメント
- Slides：プレゼン資料
- Design：Web画面やバナーなどのデザイン
- Motion：解説用のアニメーション動画

この7つは公式には「テンプレート」と呼ばれます。テンプレートを使わずにClaudeに作らせた自作ツールやミニアプリも、成果物として作れます。

<img src="images/20_claude-sheets-whiteboards/seven-artifact-types.png" width="800px" alt="Claude の 7 つの成果物タイプ。数式付きの共有表 Sheets（ベータ・有料プラン）、アイデアを並べて整理する共有ボード Whiteboards（ベータ・有料プラン）、データにつないだダッシュボード Data（正式版・有料プラン、旧 Dashboards）、共同編集ドキュメント Docs、プレゼン資料 Slides、Web 画面やバナーのデザイン Design（いずれも Free を含む全プラン）、解説用のアニメーション動画 Motion（ベータ・Team / Enterprise）。それぞれの書き出し形式と置き換えのイメージを添えている">

イメージとしては、SheetsがExcelやGoogleスプレッドシート、WhiteboardsがMiroやFigJam、DocsがWordやGoogleドキュメント、SlidesがPowerPointにあたります。Claudeの中に、ひと通りのオフィスツールがそろったと考えると分かりやすいでしょう。なお、使えるプランはタイプごとに異なり、DocsはFreeプランでも使えますが、Sheets・Whiteboards・Dataは有料プランのみ、MotionはTeam / Enterpriseプランのみ（ベータ）です。

成果物のまわりでは、会議にClaudeを参加させて話しながらDocsやWhiteboardsを作れる **Claude Meetings**（ベータ、Team / Enterpriseプラン、Google Meet対応）や、Claudeに作らせた自作ツール（7種類のテンプレート以外）をデスクトップのアプリとしてインストールできる機能（ベータ）も登場しています。

## Claude Sheetsの基本

Claude Sheetsは「Claudeに組み込まれたスプレッドシート」です。会話で「〇〇の表を作って」と頼むと、Claudeがタブや数式、書式を整えた表を作ります。できた表は普通のスプレッドシートとして自分でも直接編集でき、Claudeに続けて修正を頼むこともできます。

主な機能は次のとおりです。

- 複数のタブ、タブをまたぐ数式（250以上の関数）、条件付き書式、プルダウン、チェックボックス、グラフ
- CSV・Excel・Googleスプレッドシートの取り込み
- Claudeが変更したセルは枠で囲んで表示され、取り消し（Undo）もできる
- 共有したメンバーとClaudeが同じセルを同時に編集できる
- 版の履歴から以前の状態に戻せる
- .xlsxやCSVでの書き出し
- Web、デスクトップアプリ、iOS、Androidで利用できる

1つのシートには50万を超えるセルを入れられます。一方で、複数選択のプルダウンやPDFでの書き出しはまだ使えず、マクロやVBAにも対応していません。

> 公開直後のニュース記事には「上限10万セル」といった古い数値が残っています。数値は必ず[公式ヘルプ](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets)で確認してください。

Anthropicは、Sheetsの機能は現時点ではシンプルなもので、Excelの機能がすべて必要な場合は.xlsxやCSVで書き出すか、Excel上で動く「Claude for Excel」を使うよう案内しています。

## Claude Whiteboardsの基本

Claude Whiteboardsは、話す・打ち込む・手描きするといった方法で出したアイデアを、図形や矢印、セクションで並べていく共有ボードです。ブレインストーミングやふりかえりのように「まず意見を出し、あとから整理する」作業に向いています。

- ばらばらのアイデアを、Claudeがテーマごとにまとめ直したり、タイムラインに並べたり、足りない観点を提案したりしてくれる
- ボードの一部をドラッグで囲んで、その部分についてだけClaudeに質問できる
- 複数のメンバーがリアルタイムで書き込める
- ボードをDocsやスライドに変換できる。PNGでの書き出しや、Lucid、Miro、Zoho Vaniへの送信もできる

Whiteboardsの整理は、ボードに書かれた内容だけをもとに行われます。メールやカレンダーなど、接続しているアプリの情報は参照しないので、必要な情報はボードに書き出しておきましょう。

## ハンズオン1：体験会の参加管理表をSheetsで作る

<img src="images/20_claude-sheets-whiteboards/handson-sheets-flow.png" width="800px" alt="ハンズオン1の流れ。1 CSV から表を作ってもらう、2 欠席 2 回以上を色付け（青木さん・上田さんの行）、3 変更の枠表示と Undo を試す、4 上田さんの第 3 回を自分で出席に書き換え（色付けは青木さんだけ、第 3 回の欠席率は 50% から 25% に）、5 .xlsx でダウンロードして手元のアプリで開く">

Web技術体験会の出欠記録から、回ごとの参加人数と欠席率を集計する表を作ってみます。実在の個人情報は使わず、次の架空データで試してください。

```csv
氏名,回,出欠
青木 太郎,第1回,出席
青木 太郎,第2回,欠席
青木 太郎,第3回,欠席
井上 花子,第1回,出席
井上 花子,第2回,出席
井上 花子,第3回,出席
上田 次郎,第1回,欠席
上田 次郎,第2回,出席
上田 次郎,第3回,欠席
江藤 さくら,第2回,出席
江藤 さくら,第3回,出席
```

まず、このデータをCSVファイルとして保存して会話に添付し（貼り付けでも構いません）、次のように頼みます。

```text
このCSVから、Claude Sheets で体験会の参加管理表を作ってください。
- 1つ目のタブ「名簿」に元データを入れる
- 2つ目のタブ「集計」に、回ごとの申込数・出席数・欠席率を数式で出す
- 欠席率の推移を折れ線グラフにする
```

表ができたら、集計タブのセルをクリックして、欠席率が数式で計算されていることを確かめます。続けて、条件付き書式も頼んでみましょう。

```text
名簿タブに「欠席回数」の列を追加して、欠席が2回以上の人の行を薄い赤で色付けしてください。
```

Claudeが変更したセルが枠で囲まれて表示されるはずです。試しに一度取り消してから、もう一度頼み直してみてください。取り消し用のカードは数秒で消えるので、間に合わなかった場合は版の履歴から戻せます（戻した版より後の編集は消えるので注意しましょう）。

<img src="images/20_claude-sheets-whiteboards/sheets-claude-edit.png" width="400px" alt="Claude Sheets の名簿タブ。Claude が追加した D 列「欠席回数」と、欠席 2 回以上の青木さん・上田さんの行が薄い赤で色付けされ、Claude が変更した範囲がオレンジの枠と「Claude」ラベルで示されている">

次に、名簿の「上田 次郎」の第3回を自分で「出席」に書き換えてみます。書き換える前は青木さんと上田さんの行が色付けされ、書き換えた後は青木さんだけになります。第3回の欠席率も50%から25%に変われば、数式がきちんと入っている証拠です。最後に.xlsxで書き出して、ExcelやGoogleスプレッドシートで開けることを確認しましょう。

<img src="images/20_claude-sheets-whiteboards/sheets-after-manual-edit.png" width="400px" alt="上田さんの第 3 回を「出席」に書き換えた後の名簿タブ。色付けは青木さんの行だけになっている">

<img src="images/20_claude-sheets-whiteboards/sheets-summary-chart.png" width="560px" alt="書き換え後の集計タブ。第 3 回の欠席率が 25% に変わり、欠席率の推移の折れ線グラフも更新されている">

運営メンバーとシートを共有すれば、受付担当が出欠を入力しながら、別のメンバーがClaudeに集計方法の変更を頼む、という分担もできます。

## ハンズオン2：チーム開発のふりかえりをWhiteboardsでまとめる

次は、チーム開発のスプリントが終わったあとのふりかえりです。

まずClaudeに「スプリントのふりかえり用のホワイトボードを作って。『良かったこと』『困ったこと』『次にやること』の3つのエリアを用意して」と頼みます。できたボードをチームのメンバーに共有し、各自がアイデアを書き込みます。例として、次のような内容を貼ってみてください。

```text
良かったこと: PRのレビューが1日以内に返ってきた / デプロイ手順をREADMEにまとめた
困ったこと: ブランチ名のルールがばらばら / テストが遅くて待ち時間が長い / 仕様の質問先が分からない / 環境変数の共有方法が決まっていない
```

<img src="images/20_claude-sheets-whiteboards/whiteboard-retro.png" width="800px" alt="ふりかえりボードに意見を書き込んだ状態。3 つのエリアがあり、良かったことに 2 枚、困ったことに 4 枚の黄色い付箋が並んでいる">

意見が出そろったら「困ったことをテーマごとにまとめて」と頼みます。Claudeが内容をグループに分けてくれます。

<img src="images/20_claude-sheets-whiteboards/whiteboard-grouped.png" width="800px" alt="グループ分け後のふりかえりボード。困ったことの付箋が「ルールが決まっていない」「情報の置き場がない」「待ち時間が長い」の 3 テーマに分かれている">

続けて「困ったこと」のエリアをドラッグで囲み、「この中から、次のスプリントで取り組むアクションを3つに絞って」と頼みます。できたアクションを「次にやること」のエリアに置き、担当者を書き込めば完成です。最後に「このボードをふりかえりの議事録としてDocsにして」と頼めば、文書として残せます。

## 他社サービスとの比較

AIが表や文書を作る機能は各社から出ていますが、大きく2つの方向に分かれます。

<img src="images/20_claude-sheets-whiteboards/ai-office-landscape.png" width="800px" alt="AI が表や文書を作るサービスの 2 つの方向。AI チャットの中に作業場所を作るタイプは Claude Sheets / Whiteboards、ChatGPT の Space・Pages・Slides、AWS Quick Docs / Sheets / Slides。既存のオフィスアプリに AI を入れるタイプは Gemini in Google スプレッドシート、Copilot in Excel、Claude for Excel">

### AIチャットの中に作業場所を作るタイプ

- ChatGPT（OpenAI）：2026年9月にSpace・Pages・Slidesを発表。人とエージェントの共有ワークスペースで、文書やスライドを共同編集できます。独立した表計算製品はまだ提供されていません（ExcelとGoogleスプレッドシート用のアドインは提供されています）。7月にはChatGPT Workも登場しています
- AWS Quick（Amazon）：2026年11月30日にQuick Docs・Quick Sheets・Quick Slidesを発表。ChatGPTと同じく人とAIエージェントが同じファイルを編集する前提の製品で、エージェントは変更履歴付きで編集でき、データ更新は出所付きの提案として表示されます。Quick Docsは12月、Quick SheetsとQuick Slidesは2027年1月にプレビュー開始予定です
- Claude：今回のSheetsとWhiteboards。このタイプの中では、共有ホワイトボードまで備えている点が特徴です（MiroやFigJamなど専用のホワイトボードツールにもAI機能はあります）

### 既存のオフィスアプリにAIを入れるタイプ

- Gemini in Googleスプレッドシート（Google）：2026年4月から、1つの指示でピボットや数式、グラフを含む表全体を作れるようになりました。当初は英語のみでしたが、2026年6月に日本語を含む28言語が追加されました
- Copilot in Excel（Microsoft。旧称エージェントモード）：編集モードでCopilotがブックを直接作成・編集します。Windows・Mac・Webで使えます。Copilotを使えるMicrosoft 365のサブスクリプション（Premiumや法人向けCopilotなど）が必要です

選ぶときは、普段どこで作業しているかで考えるのが近道です。日ごろClaudeで作業しているならClaude Sheets、ExcelやGoogleスプレッドシートが仕事の中心ならそのアプリのAI機能が自然です。また、Claude SheetsとWhiteboardsは有料プラン限定なので、体験会などで扱う場合は参加者のプランを事前に確認しておきましょう。

## 使いどころと注意点

おすすめの使い分けは次のとおりです。

- 体験会の名簿、タスク一覧、簡単な集計：Claude Sheets
- ブレインストーミング、ふりかえり、アイデア整理：Claude Whiteboards
- マクロなどExcel固有の機能が必要な表、Excelのまま扱う必要があるファイル：Excel（必要ならClaude for Excel）

注意点もあります。ベータ版のため、機能や上限が予告なく変わることがあります。大切なデータは.xlsxなどで書き出して手元にも残しておきましょう。使用量は契約プランの利用上限に数えられます。また、Teamプランでは最初から使えますが、Enterpriseプランでは管理者が有効にするまで使えません。

## まとめ

要点を3つにまとめます。

- Claudeの成果物は、Sheets・Whiteboards・Data・Docs・Slides・Design・Motionの **7種類** になり、オフィスツールがひと通りそろいました
- **Claude Sheets** は数式やグラフを備えた共有表、**Claude Whiteboards** はアイデアの整理やまとめ直しをClaudeに任せられる共有ボードです。どちらも人とClaudeが同時に編集できます
- 有料プラン限定のベータ版である点に注意し、マクロなどExcel固有の機能が必要な表はExcelに任せるのが安全です

次のアクションとして、身近な名簿やタスク一覧を1つ選び、Claude Sheetsで作り直してみてください。表を「作ってもらう」から「一緒に育てる」への変化を体験できるはずです。

---

## Web技術体験会のご案内
毎月数回、生成AIやプログラミング、その他様々なWeb技術を学べるオンライン講座を開催しております。直接学びたい方はぜひご参加ください。
申し込みフォームは[こちら](https://docs.google.com/forms/d/e/1FAIpQLScCLBSCJvZEl7R15tCDTajcKa7INCTSOKPEXyfIEX69Q_xtEg/viewform)
過去のWeb技術体験会の紹介は[こちら](https://sinlab.future-tech-association.org/school/)

## シンギュラリティ・ラボのご案内
オンラインサロン「シンギュラリティ・ラボ」（通称シンラボ）では、AI駆動開発やプログラミング等のWeb技術やチーム開発について学び、実践する場を準備しております。 初心者から経験者まで、どなたでも参加可能です。
少しでも興味がございましたらお気軽にお越しください。
シンギュラリティ・ラボHPは[こちら](https://sinlab.future-tech-association.org/join/)
お問い合わせ先 sinlab-recruit@future-tech-association.org

## AIでWeb技術を学ぶサービス「Sinlab Study」のご案内
読むだけで終わらせず、手を動かして身につけたい方へ。「Sinlab Study」では、動画で学び、演習を解き、AIレビューで確認するところまで一続きで学べます（ナビゲーターはシンラビ）。詳細は[解説サイト](https://sinlab.future-tech-association.org/sinlab-study)を、お試しは[こちら](https://study.future-tech-association.org)をご参照ください。
