# KIZUNA Works データ配信

Kintone プラグイン「マップビュー for Kintone」が、住所からおおよその位置を決めるために読む静的データです。
`https://data.kizuna-works.jp/map-view/v1/` で配信します。

住所の照合は利用者のブラウザの中で行います。このデータの取得時に、レコードの住所は送りません。

## 出典とライセンス（取得日 2026-12-27）

| データ | 出典 | ライセンス |
|---|---|---|
| `map-view/v1/jp/` | [Geolonia 住所データ](https://github.com/geolonia/japanese-addresses)（原典：国土交通省 位置参照情報、日本郵便 郵便番号データ） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| `map-view/v1/place/`・`map-view/v1/postal/` | [GeoNames](https://www.geonames.org/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| `map-view/v1/jp/city-area/`（市区町村の範囲の線） | 「国土数値情報（行政区域データ）」（国土交通省）（https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N03-2025.html ）を加工して作成。浜松市の旧 7 区は下の国勢調査の境界データを加工して作成 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| `map-view/v1/jp/area/`（町丁目の範囲の線） | 「令和2年国勢調査 町丁・字等境界データ」（総務省統計局、政府統計の総合窓口 e-Stat https://www.e-stat.go.jp/ ）を加工して作成 | [e-Stat 利用規約](https://www.e-stat.go.jp/terms-of-use)（CC BY と互換） |

- Contains Royal Mail data © Royal Mail copyright and database right 2026
- 元データを加工しています（町丁目の代表点の計算、項目の抜き出し、座標の丸め、都市名と国の対応表・町名のローマ字の対応表の作成）。
- 範囲の線は 2027-01-02 に追加しました。線を間引き、座標を丸め、町名で引けるように並べ替えています。国勢調査の集計用の境をもとにしているため、実際の町の境と違う場合があります。
- 加工は KIZUNA Works が行いました。国や府省が作成したものではありません。
- 位置は代表点です。正確な位置を保証するものではありません。

## お問い合わせ

KIZUNA Works（https://kizuna-works.jp/contact/ ）

Kintone はサイボウズ株式会社の登録商標です。
