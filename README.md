# MemoryHeatmapR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=TWVtb3J5SGVhdG1hcFI)</sup></sub>

Windows のアプリ別メモリ使用量を、株価マップ風のヒートマップで表示するツールです。
四角の面積が専用 RAM 使用量、背景色は約10秒前からの実測増減を示します。

**[本体をダウンロード](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases/download/v1.3.4/MemoryHeatmapR-v1.3.4.zip)**　｜　v1.3.4・Windows 11 x64・ZIP・約516 KB

<sup>[図解マニュアル（HTML）](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases/download/v1.3.4/MemoryHeatmapR-v1.3.4-manual.html)　｜　[更新内容](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases/tag/v1.3.4)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases/download/v1.3.4/MemoryHeatmapR-v1.3.4.zip.sha256.txt)</sup>

Windows 11 22H2の2023年9月更新以降と [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。管理者権限なしで起動できます。

![MemoryHeatmapR の画面例（架空データ）](images/overview.png)

## 起動方法

ZIPをすべて書き込み可能な場所に展開し、`MemoryHeatmapR-v1.3.4` 内の `MemoryHeatmapR.exe` を起動してください。インストールは不要です。

## ヘルプを開く

F1 キーを押すと、監視を続けたまま使い方を確認できます。ヘルプ下部の「詳しい使い方を開く」から、アプリと同じフォルダーにある画像付きの説明書を開けます。説明書がなくてもアプリ内のヘルプは読めます。

タイトルバーの「ヘルプ」から「このアプリについて」を選ぶと、起動中のバージョンを確認できます。

![MemoryHeatmapR の使い方を表示した画面](images/help.png)

## できること

- 同じ実行ファイルのフルパスでプロセスを合算し、専用 RAM 使用量の面積比で表示。
- 約 10 秒前との差を実測値で表示。更新間隔は0.5・1・2・5・10秒から選択。
- 背景色は最新の実測増減を反映。
- アプリ一覧はアプリ名・専用 RAM・増減の見出しから昇順／降順にソート。
- アプリ名、PID、パスで検索。選択アプリの PID 別内訳とコミット量を確認。
- 一時停止／再開、小さい四角のツールチップ、キーボード操作。
- PC 全体の使用量、利用可能量、使用率を表示。
- 通常起動時は「ヒートマップ」のすぐ右に「管理者で再起動」を表示。Windows の確認画面で許可すると、一部のプロセスのメモリ使用量を取得できます。
- 「空き領域を表示」で左端に現在の利用可能 (空き) を追加。右側のアプリ表示と検索は従来どおり。
- 上部のタイトルバーにアプリアイコン、計測状態、ウィンドウ操作ボタンをまとめて表示。最大化はウィンドウがあるモニターの作業領域に収まります。

日本語 UI、オフライン動作。四角・アプリ行・PID 行をダブルクリックすると整理の確認画面を開きます。右クリックから対象を確認して、メモリ整理・タスク終了・ファイルの場所を開く操作ができます。自動整理・自動常駐は行いません。

## 表示の読み方

赤は増加、緑は減少、暗色は変化が小さい状態または計測中です。背景色は約10秒前からの実測増減をそのまま反映し、1 MiB未満は暗色です。使用量・増減の数値、四角の面積、ソートも実測値を使います。
起動・再開・更新間隔変更後は約 10 秒分の履歴を集めます。マップの初回配置は使用量順で、その後は既存アプリの配置順を維持します。一覧のソートでマップの配置順は変わりません。

<details>
<summary>空き領域とアプリの面積の計算方法</summary>

空き領域 OFF の面積は、表示中に取得できたアプリのプライベートワーキングセットを基準にします。
OS・共有メモリなどを含む PC 全体の使用量とは一致しません。通常権限で情報を取得できないプロセスは「取得不可」となり、ゼロとして扱いません。

検索の左の「空き領域を表示」を ON にすると、左端に利用可能 (空き) を追加します。
空きの幅は利用可能量 ÷ 総物理メモリ。右側は表示中アプリの専用 RAM 比で配置し、検索すると右側を検索結果で再計算します。
アプリが 1 件だけなら右側をそのアプリが占め、検索結果なしでは右側は空白になります。空きの幅は検索に影響されません。
アプリの面積は右側での相対比です。利用可能量には再利用できるスタンバイメモリも含みます。
専用 RAM 合計と「約10秒差」の表示は、上部の PC 全体の使用量の下にあります。
初期設定は空き領域 OFF・更新2秒・専用 RAM 降順です。

</details>

![空き領域を表示した画面例（架空データ）](images/whole.png)

タスク終了は強制終了で、未保存のデータが失われる可能性があります。メモリ整理後もコミット量は残り、再アクセスで RAM 使用量が戻る場合があります。

詳しい操作は [使い方（HTML）](https://github.com/mezon-web/MemoryHeatmapR-Releases/releases/download/v1.3.4/MemoryHeatmapR-v1.3.4-manual.html) にまとめています。起動からアプリの確認までを3ステップで案内し、右クリック操作や困ったときの対処も読めます。
ZIP 内の `使い方.html` をブラウザーで開くと、画像付きでオフライン閲覧できます。説明書だけをダウンロードする場合も同じ内容です。画像は架空データによる画面例です。

## 設定と更新

v1.3.4から、空き領域の表示・更新間隔・並べ替えの設定を起動用EXEの隣の`UserData\MemoryHeatmapR.settings.json`に保存します。

- **v1.3.3以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v1.3.4から次の版への更新**　アプリを終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

起動後に設定を保存できない場合は、画面に警告を表示します。

## ファイルの確認

PowerShell で ZIP の SHA-256 を計算し、配布している `.sha256.txt` の値と照合できます。

```powershell
Get-FileHash .\MemoryHeatmapR-v1.3.4.zip -Algorithm SHA256
```

ZIP の内容は `MemoryHeatmapR.exe` と `使い方.html` です。
GitHub が自動表示する **Source code (zip / tar.gz)** は、この案内リポジトリの文書です。アプリを利用する場合は上記の名前付き ZIP をダウンロードしてください。

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。

<!-- 配布案内の更新手順: 実行用Assetは版番号付きのため、次回リリース公開時にREADMEの版番号・直リンク・展開先名を新しいAssetに合わせて更新する。更新内容・過去バージョンへのリンクを残し、匿名のHEADリクエスト等で直リンクの到達先を確認する。GitHub Actionsは使用しない。 -->
