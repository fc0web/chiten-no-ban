# 色別標高図タイル — 出典・利用条件・取得日 (v0.3)

> v0.3 (2026-12-10) で避難の盤 (`hinan.html`) に overlay layer として追加。本 doc は出典表記の根拠と規約確認の記録。

## 使っているタイル

| 項目 | 値 |
|------|---|
| 名前 | 色別標高図 (relief) |
| URL pattern | `https://cyberjapandata.gsi.go.jp/xyz/relief/{z}/{x}/{y}.png` |
| ズーム範囲 | 5 ～ 15 |
| 提供元 | 国土地理院（地理院タイル） |
| 既定表示 | OFF (閲覧者がレイヤー切替で ON にする) |
| opacity | 0.7 (OSM が下で透けて見える) |

## 到達性 実測 (2026-12-10 JST)

| 対象 URL | 実測 結果 |
|----------|----------|
| `https://cyberjapandata.gsi.go.jp/` | HTTP 200, 7474 bytes, 0.064 sec |
| `https://cyberjapandata.gsi.go.jp/xyz/relief/14/14549/6451.png` (東京駅付近) | HTTP 200, 86473 bytes, 0.140 sec |
| `https://www.gsi.go.jp/` | HTTP 200 (別ホスト、対照) |

同時刻の `hinanmap.gsi.go.jp` (指定緊急避難場所データ配信、本 v0.3 では未使用) は両方向から不到達 (local timeout 15s + web-fetch ECONNREFUSED)、cyberjapandata.gsi.go.jp は正常 (= 別ホストの個別障害)。

## 利用 規約 (確認日: 2026-12-10 JST)

- **規約**: 国土地理院コンテンツ利用規約 (令和7年11月20日改正)
- **URL**: https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html
- **ライセンス**: 公共データ利用規約（第1.0版）PDL1.0（特段の記載がない限り）
- **real-time 読み込み (Leaflet 等) の扱い**: 地理院タイル一覧ページ (https://maps.gsi.go.jp/development/ichiran.html) に「出典の明示のみで申請不要」と記載。本 v0.3 の使い方 (= Leaflet 内から直接 fetch、ダウンロード保存なし) はこれに該当。
- **出典表記の原文**: 「出典：国土地理院ウェブサイト」または「地理院タイル」等と記載。

## 本サイトでの出典表記

- **Leaflet attribution bar (地図右下)**: 「出典：国土地理院（地理院タイル・色別標高図）」+ [ichiran ページへのリンク](https://maps.gsi.go.jp/development/ichiran.html)
- **hinan.html の出典表** (本文内): 「出典：国土地理院ウェブサイト（地理院タイル・色別標高図）」+ 規約ページへのリンク
- **index.html の出典段落**: 「標高層：出典：国土地理院ウェブサイト（地理院タイル・色別標高図、避難の盤でのみ使用）」

## 付随する注意

- タイル自体は閲覧者の端末から `cyberjapandata.gsi.go.jp` に直接 fetch される (= chiten-no-ban.pages.dev の server はキャッシュ・プロキシしない)。
- 取得日は「読み込み時」。タイルは国土地理院側で随時更新されるため、閲覧者が見る画像は閲覧時点のもの。
- OpenStreetMap との併用の規約上の明示記載は見つからず、両方の attribution を同時表示することで両規約の「出典の明示」を満たす形にした。
- 海抜ゼロメートル付近が低い色 (濃い青系) で塗られる配色は「relief」layer の国土地理院側の既定。本盤で色の変更・加工はしていない (= 「公的データは手を加えずにそのまま表示」per directive)。

## 範囲 外 (本 v0.3 では やらない)

- 指定緊急避難場所データ (`hinanmap.gsi.go.jp` 不到達・条件未確認で defer)
- 浸水想定区域・土砂災害警戒区域の層 (利用条件を別 arc で確認してから)
- 標高の数値取得 (色だけで、具体的な標高値は本 v0.3 では取得・表示しない)
