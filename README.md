# フォトクイックPDF

工事写真・点検写真などの**写真台帳**を、A4 の PDF や Excel で作る道具です。
**HTML ファイル 1 つ**で動きます。インストール不要・ネットにつながっていなくても動き、写真がよそへ送られることはありません。

![フォトクイックPDF の画面（サンプルを開いたところ）](docs/screenshot.png)

## ダウンロード

| ファイル | 大きさ | こんな人に |
|---|---|---|
| [**PhotoQuickPDF_sample.html**（サンプル入り）](https://github.com/shu1551/photoquick-pdf/releases/latest/download/PhotoQuickPDF_sample.html) | 約 2.9MB | まず触って試したい人。上の「サンプル」ボタンで工事写真台帳の見本が開きます |
| [**PhotoQuickPDF.html**（サンプル無し）](https://github.com/shu1551/photoquick-pdf/releases/latest/download/PhotoQuickPDF.html) | 約 1.0MB | 普段使い・自分用に改造したい人 |

落としたファイルを、パソコンの **Chrome か Edge** で開くだけです（ダブルクリック、またはブラウザにドラッグ）。
2 つの違いはサンプルの有無だけで、機能は同じです。サンプルは試し終えたら「初期化」で消せます。

## できること

- 写真をまとめて入れて、1 ページ 2・3・6 枚の台紙に並べる（ドラッグで並べ替え・説明欄は直接打てる）
- 表紙・頁番号・定型見出し・撮影日の自動入力
- **ハイブリッドPDF**：見た目は普通の PDF のまま、中に編集データを入れて保存。あとでこの PDF を読み込めば、写真・説明・見出しを続きから直せます
- 提出PDF（編集データ無し）・Excel 出力・印刷
- **図形コンボ**：写真に矢印・丸・寸法線・引出し線・黒板・文字などを書き込む（線種 14 種・いつもの 3 つ・書き込みを別の写真へ写す）
- **写真整理**：フォルダの写真を撮影日時で並べて、台帳へ取り込む（Chrome・Edge）
- 作業中の内容はブラウザの中に自動で控えが取られ、次に開くと続きから始まります

使い方は、画面右上の「?」の使い方ガイドにまとめてあります。

## サンプルについて

サンプルの会社名・現場は架空です。写真は生成 AI（Gemini）で作った画像です。

## ライセンス

本体（写真台帳・図形コンボ・写真整理）は [MIT License](LICENSE) です。

PDF を作るために [pdf-lib](https://github.com/Hopding/pdf-lib) v1.17.1 を手を加えずに同梱しています。pdf-lib の中に含まれる部品とそのライセンスは次のとおりです。各ライセンスの全文は HTML ファイルの先頭（`<head>` の中の注記）に載せています。

| 部品 | ライセンス |
|---|---|
| pdf-lib v1.17.1 | MIT License（Copyright (c) 2019 Andrew Dillon） |
| @pdf-lib/standard-fonts v1.0.0 | MIT License（Copyright (c) 2018 Andrew Dillon） |
| @pdf-lib/upng v1.0.1 | MIT License（Copyright (c) 2017 Photopea） |
| pako v1.0.11 | MIT License（Copyright (C) 2014-2017 by Vitaly Puzrin and Andrei Tuputcyn）／中の zlib 移植部分は zlib License |
| tslib | Apache License 2.0（Copyright (c) Microsoft Corporation） |
