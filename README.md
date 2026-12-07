# ブクマ画廊

X（Twitter）のブックマークを、画像と動画の一覧で見るためのページです。スマホ向け。

- データは開いた端末のブラウザ（IndexedDB）の中だけに保存し、どこにも送りません。
- 画像と動画は X のサーバーから直接表示します。

## 使い方

1. PC のブラウザに [Tampermonkey](https://www.tampermonkey.net/) を入れ、[twitter-web-exporter](https://github.com/prinsss/twitter-web-exporter) を追加する
2. PC で `x.com/i/bookmarks` を開き、いちばん下まで送る
3. 小窓の「Bookmarks」→ Export Data で JSON を保存する
4. JSON をスマホへ送り、このページの「JSON を読み込む」で読み込む

読み込みは今のデータに足されます（同じポストは新しい方で置き換え）。
iPhone では「ホーム画面に追加」して使うと、保存したデータが消されにくくなります。
