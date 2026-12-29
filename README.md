# KIZUNA Works データ配信

Kintone プラグイン「マップビュー for Kintone」が、住所からおおよその位置を決めるために読む静的データです。
`https://data.kizuna-works.jp/map-view/v1/` で配信します。

住所の照合は利用者のブラウザの中で行います。このデータの取得時に、レコードの住所は送りません。

## 出典とライセンス（取得日 2026-12-27）

| データ | 出典 | ライセンス |
|---|---|---|
| `map-view/v1/jp/` | [Geolonia 住所データ](https://github.com/geolonia/japanese-addresses)（原典：国土交通省 位置参照情報、日本郵便 郵便番号データ） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| `map-view/v1/place/`・`map-view/v1/postal/` | [GeoNames](https://www.geonames.org/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |

- Contains Royal Mail data © Royal Mail copyright and database right 2026
- 元データを加工しています（町丁目の代表点の計算、項目の抜き出し、座標の丸め、都市名と国の対応表・町名のローマ字の対応表の作成）。
- 位置は代表点です。正確な位置を保証するものではありません。

## お問い合わせ

KIZUNA Works（https://kizuna-works.jp/contact/ ）

Kintone はサイボウズ株式会社の登録商標です。
