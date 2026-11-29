# Wrenpace 公式サイト

GitHub Pages で公開する静的サイトです。トップページ（`/`）はサポート窓口も兼ねています。

## 公開ドメインを変更するとき

次の箇所を更新します。

- `CNAME` のホスト名と、GitHub Pages の設定にあるカスタムドメイン
- `index.html` の canonical、`og:url`、`og:image`
- `terms/index.html` と `privacy/index.html` の canonical
- `sitemap.xml` の3ページの URL
- `robots.txt` の `Sitemap` URL

ページ間のリンクと表示用アセットのパスは相対指定です。App Store のリンクと MCP 接続先はそれぞれのサービスの URL です。FAQ を編集するときは、`index.html` の `FAQPage` にも同じ質問と回答を反映します。

## style.css を変えたとき

ブラウザは style.css を最大10分使い回すので、3ページ（`index.html`、`terms/index.html`、`privacy/index.html`）の `style.css?v=` の値を変更日に書き換えます。
