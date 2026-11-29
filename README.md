# Wrenpace 公式サイト

GitHub Pages で公開する静的サイトです。トップページ（`/`）はサポート窓口も兼ねています。

## 公開ドメインを変更するとき

次の箇所を更新します。

- GitHub Pages の設定にあるカスタムドメイン（このリポジトリに CNAME ファイルは無い）
- `index.html` の canonical、`og:url`、`og:image`
- `terms/index.html` と `privacy/index.html` の canonical
- `sitemap.xml` の3ページの URL
- `robots.txt` の `Sitemap` URL

ページ間のリンクと表示用アセットのパスは相対指定です。App Store のリンクと MCP 接続先はそれぞれのサービスの URL です。FAQ を編集するときは、`index.html` の `FAQPage` にも同じ質問と回答を反映します。
