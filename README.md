# webgis-portal

GitHub Pagesで公開しているWebGISをまとめたポータルページです。

公開URL: https://shonadeshiko.github.io/webgis-portal/

- `index.html` 1ファイルだけの静的ページです（JavaScript・外部ライブラリ・アクセス解析なし）。
- Content-Security-Policy は `<style>` の SHA-256 ハッシュで許可しています。CSSを変更したときは、CSPの `sha256-...` も新しいハッシュに置き換えてください。
- 地図を追加するときは、該当セクションの `<ul class="grid">` に `<li class="card">` を1つ追加します。
- プレビュー画像はカード用 `thumbs/<名前>.webp`（480×300）と、トップのモザイク用 `thumbs/s/<名前>.webp`（360×225）の2種類です。どちらもWebP（品質72）にしています。
- `thumbs/` のプレビュー画像は、各地図のデータ（GeoJSON・Kepler.glの埋め込みデータ・PNG）から自動で描画したものです。陸地の輪郭は Natural Earth（パブリックドメイン）を使っています。

## 新しい地図を追加するとき

Claude のプロジェクトのスレッドで「○○リポジトリの△△を追加して」と地図のURL（またはリポジトリとフォルダ名）を伝えると、説明文とプレビュー画像を作ってPRを出します。
手で追加する場合は、該当セクションの `<ul class="grid">` にカード（`<li class="card">…</li>`）を1つ足し、画像を `thumbs/` に置いてください。画像がなければ `<div class="noimg">プレビュー画像なし</div>` にします。

## セキュリティ方針

- JavaScript・外部ライブラリ・外部フォント・アクセス解析は使いません（読み込むのは同じリポジトリ内の `index.html` と `thumbs/` の画像だけ）。
- CSP は `default-src 'none'` を基本に、`<style>` のハッシュと同じサイト内の画像（`img-src 'self'`）だけを許可しています。画像を `data:` URL や外部URLで埋め込むとブロックされるので、画像は `thumbs/` に置いてください。
- 外部サイトへのリンクを新しいタブで開く場合（`target="_blank"`）は、`rel="noopener noreferrer"` を付けてください。
- GitHub Pages では `X-Frame-Options` などのレスポンスヘッダーを設定できず、`<meta>` の CSP では `frame-ancestors` が効きません。このページにはフォームやログインがないため、他サイトへの埋め込み（クリックジャッキング）の実害は小さいと判断しています。
