# 本部会記録メーカー

フォームに入力すると、本部会記録のPDFを作れるサイトです。

## 公開のしかた

1. GitHubで新しいリポジトリを作る（Public）
2. 「Add file」→「Upload files」で、このフォルダの中のファイルをすべてアップロードして「Commit changes」を押す
3. 「Settings」→「Pages」を開き、Sourceを「Deploy from a branch」、Branchを「main」「/ (root)」にして「Save」を押す
4. 数分待つと `https://ユーザー名.github.io/リポジトリ名/` で開ける

`index.html`、`vendor.js`、`font.ttf` は同じ場所に置いてください。

## 会場や時刻の初期値を変える

`index.html` の「よく変える設定」にある `CONFIG` を書き換えます。

## データの扱い

入力内容は使っている端末のブラウザにだけ保存され、送信されません。
作ったPDFは、公開リポジトリに置くと誰でも見られるので注意してください。

## 使っているもの

- [pdf-lib](https://github.com/Hopding/pdf-lib)、@pdf-lib/fontkit（MIT License）
- BIZ UDPGothic（SIL Open Font License、`font-license.txt`）。PDFで文字が欠けないよう、`font.ttf` は内部データの配置だけを調整しています。元のフォントに置き換えないでください。
