# webgis-portal

GitHub Pagesで公開しているWebGISをまとめたポータルページです。

公開URL: https://shonadeshiko.github.io/webgis-portal/

- `index.html` 1ファイルだけの静的ページです（JavaScript・外部ライブラリ・アクセス解析なし）。
- Content-Security-Policy は `<style>` の SHA-256 ハッシュで許可しています。CSSを変更したときは、CSPの `sha256-...` も新しいハッシュに置き換えてください。
- 地図を追加するときは、該当セクションの `<ul class="grid">` に `<li class="card">` を1つ追加します。
- `thumbs/` のプレビュー画像は、各地図のデータ（GeoJSON・Kepler.glの埋め込みデータ・PNG）から自動で描画したものです。陸地の輪郭は Natural Earth（パブリックドメイン）を使っています。

## 新しい地図を追加するとき

Claude のプロジェクトのスレッドで「○○リポジトリの△△を追加して」と地図のURL（またはリポジトリとフォルダ名）を伝えると、説明文とプレビュー画像を作ってPRを出します。
手で追加する場合は、該当セクションの `<ul class="grid">` にカード（`<li class="card">…</li>`）を1つ足し、画像を `thumbs/` に置いてください。画像がなければ `<div class="noimg">プレビュー画像なし</div>` にします。
