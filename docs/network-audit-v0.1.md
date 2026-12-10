# 通信記録 — 地点の盤 v0.1 → v0.2 → v0.3 → v0.4 → v0.5 (2026-12-10 / 2026-12-11)

> **v0.5-corrigendum (c) 追記** (2026-12-11T06-05 以降): heya.html に 当初 land した 妖怪画 1 枚 (= 鳥山石燕 Met JP1399 *The Magnifying Glass*) は 画像 直接 観察 で 「石燕 の 風俗画、 妖怪画 では ない」 と 判定 し、 **本 arc 中 に 外した**。 `data/yokai/sekien-01.jpg` を `git rm`、 heya.html の 画像 UI (= `<img id="yokaiImg">` + credit DOM + YOKAI_IMAGES const + pickYokai) を 全 削除、 credits.json の entries を 空 + 注記 「江戸の妖怪画は所蔵機関で確かめたものから順に追加します」 に 置換、 index.html + README + 本 doc の 「妖怪画 を 添えます」 文言 を 「江戸の妖怪画は確かめたものから順に追加します」 に 統一。 妖怪画 本来 の 探索 は 別 arc で。
>
> **v0.5 追記** (2026-12-11T05-00 以降): 部屋の版 (`heya.html`) を land。 気配のレーダー本体 (= 見本 `kehai-radar-v0.html` ベース、 9 式 × レーダー × 音 × 存在の組み合わせ)。 公開 site で の 外部 fetch は v0.4 の 3 系統 に **(d) SunCalc (= cdn.jsdelivr.net、 heya.html のみ、 月・太陽 方角 計算 用、 v0.3 まで に あった suncalc.min.js を v0.5 で heya.html に 復活、 v0.4 で 公開 停止 だった)** が 加わる。 新 heya.html は 方位 センサー (`deviceorientationabsolute` 優先 + `deviceorientation` fallback) と 歩行 検出 (`devicemotion.accelerationIncludingGravity`) を 使う が、 **両方 とも 端末 内 で 処理 する だけ で、 送信 も 保存 も し ない** (= WebSocket / fetch / sendBeacon 等 で 外部 に 送る 処理 なし、 grep 実測 で 確認)。 緯度 経度 は 手入力、 現在地 (= GPS geolocation) は 使わ ない (= `navigator.geolocation` を heya.html で 呼ばない、 grep 0 hit)。 マイク / カメラ も 使わ ない (= `getUserMedia` / `MediaDevices` / `MediaRecorder` / `ImageCapture` 等 の API は 呼ばない、 grep 0 hit)。 `heya.html` の 統一 文: 「位置情報は取得しません・送信しません・保存しません。方位と加速度も端末の中で処理するだけで、送信も保存もしません。マイク・カメラは使いません。」。 `index.html` + `hinan.html` の 統一 文 は v0.3 の 「OpenStreetMap と 国土地理院」 を そのまま 保持 (= 避難の盤 経由 で OSM + 国土地理院 の 読み込み は 残る)、 `asobi.html` の 短い 案内 ページ も v0.4 の まま 無触。 `404.html` を root に 追加 (= Cloudflare Pages が 存在 しない path に 対して 自動 で 404 ステータス で 返す)。 **公開 方法**: GitHub ↔ CF Pages auto-deploy 連携 は 未設定、 手動 `npx wrangler pages deploy . --project-name chiten-no-ban --branch main` (= v0.1-v0.5 全 arc で 同 方式、 README 参照)。
>
> **v0.4 追記** (2026-12-10T22-45 以降): 遊びの盤 (`asobi.html`) を 公開停止、 `asobi.html` は HTTP meta refresh 5 秒 の 案内 ページ に 置き換え (= 地図 ・ 現在地 ・ 計算 を 使わない、 tile / script の 外部 fetch は なし)。 `data/spots.json` と `docs/moon-age-diff-v0.1.md` も 公開 repo から 外し、 private repo [fc0web/chiten-no-ban-earth](https://github.com/fc0web/chiten-no-ban-earth) に 保存。 公開 site で の 外部 fetch は 下記 の うち **(a) Leaflet CSS/JS + (b) OSM tile + (c) 色別標高図 tile (= hinan.html の overlay ON 時 のみ)** の 3 系統 の み に 減った (= v0.3 まで に あった SunCalc + spots.json の 2 fetch は 公開 面 から 消失、 **v0.5 で SunCalc は 復活**)。 `index.html` + `hinan.html` の 位置情報 統一文 は v0.3 の 「OpenStreetMap と国土地理院」 を そのまま (= 避難の盤 経由 で OSM + 国土地理院 の 読み込み は 残る)、 新 `asobi.html` 案内 ページ は 「このページは案内用の短いページです。地図・現在地・計算は使いません。」 のみ で 統一文 不要。
>
> **v0.3 追記** (2026-12-10T21-59 以降): 避難の盤 (hinan.html) に国土地理院の色別標高図タイル (`https://cyberjapandata.gsi.go.jp/xyz/relief/{z}/{x}/{y}.png`、zoom 5-15) を overlay layer として追加 (= 既定 OFF、閲覧者が ON にした時のみ送信域が増える)。地図画像の読み込み先が 1 つ増えるため、画面に出す統一文を次のとおり書き換えた。
>
> > 「現在地の座標は、この端末の中で計算に使うだけで、送信・保存しません。ただし地図を表示するため、表示している範囲の地図画像を OpenStreetMap と国土地理院から読み込みます。そのため、おおよその表示範囲は OpenStreetMap と国土地理院に伝わります。」
>
> 色別標高図 overlay が ON の時のみ、表示域の tile x/y/z が `cyberjapandata.gsi.go.jp` にも送られる (= 既定 OFF なので何もしなければ送られない)。avoidence は OFF のまま使うか、別タブで地理院地図を開かずに閉じれば済む。利用条件は国土地理院コンテンツ利用規約 + PDL1.0 (= 「リアルタイム読み込みは出典明示のみで申請不要」、2026-12-10 JST 確認)。指定緊急避難場所データは本 v0.3 では入れていない (= `hinanmap.gsi.go.jp` が本 session 時点で両方向不到達、代替 open data も特定未確認、directive の stop-gate に準拠)。
>
> **v0.2 追記** (2026-12-10T08-20 頃 以降): 画面に出す「位置情報」の説明文を次の統一文に揃えた (= 藤本さん directive)。本 doc の分析結果 (GPS 外部送信なし + OSM に表示域の tile 座標が伝わる) に沿う言い方になった。
>
> > 「現在地の座標は、この端末の中で計算に使うだけで、送信・保存しません。ただし地図を表示するため、表示している範囲の地図画像を OpenStreetMap から読み込みます。そのため、おおよその表示範囲は OpenStreetMap に伝わります。」
>
> v0.1 で使っていた短い表現 (= 「どこにも送信・保存しません」「端末の外に送りません」) は、GPS 送信の有無だけに焦点を当てていて、OSM に表示域が伝わる事実を伏せていた。設計メモ 6 章「位置情報」の文も v0.2 のこの統一文で読み替える。

## 位置情報 (GPS) の扱い

- `navigator.geolocation.getCurrentPosition` で取得した緯度経度は、
  コールバック内で `compute(lat, lng)` に渡され、JS 変数 → DOM 更新 → 地図マーカー更新 のみで完結。
- **GPS 座標は fetch / XHR / sendBeacon / WebSocket / img src などで外部に送られていない** (grep 実測)。
- geolocation 利用は任意。既定の地点 (東京駅ほか) や緯度経度の手入力でも使える。

## 外部 fetch の全件 (grep + コードレビュー)

| 向き先 | 方式 | 内容 | 位置情報漏洩 |
|-------|------|------|-------------|
| `cdnjs.cloudflare.com/.../leaflet.min.css` | `<link rel="stylesheet">` | 地図ライブラリの CSS | なし (IP アドレスのみ) |
| `cdnjs.cloudflare.com/.../leaflet.min.js` | `<script src>` SRI 付 | 地図ライブラリの JS | なし (IP アドレスのみ) |
| `cdn.jsdelivr.net/npm/suncalc@1.9.0/suncalc.js` | `<script src>` (v0.5 heya.html のみ、SRI 無し) | 月・太陽方角計算ライブラリ | なし (IP アドレスのみ)。 **v0.4 で 削除、 v0.5 で heya.html に 復活** (= 遊びの盤 ではなく 部屋の版 の 月・太陽 方角 計算 用、 緯度 経度 は 手入力・端末内 処理) |
| `tile.openstreetmap.org/{z}/{x}/{y}.png` | `<img>` (Leaflet 内部、 v0.4 以降 は hinan.html のみ) | 地図タイル画像 | **表示域の tile x/y/z を送る (GPS ではなく地図の表示中心)** |
| `data/spots.json` | `fetch` (v0.1 〜 v0.3) | 名所座標の JSON (同一オリジン) | なし (サーバーへ出ない)。 **v0.4 で 公開 repo から 削除 (= 遊びの盤 を private 化)、 v0.5 で も 戻さない** |
| `cyberjapandata.gsi.go.jp/xyz/relief/{z}/{x}/{y}.png` | `<img>` (Leaflet 内部、hinan.html のみ、既定 OFF) | 色別標高図タイル | **ON 時のみ表示域の tile x/y/z を送る (GPS ではなく地図の表示中心、v0.3 で追加、v0.4 + v0.5 で 変更 なし)** |
| `data/yokai/*.jpg` | `<img>` (v0.5 heya.html で 使う 予定 だった、 v0.5-corrigendum (c) で 削除) | 江戸パブリックドメイン妖怪画 (= **本 v0.5 arc 時点 で 0 枚**) | なし (サーバーへ出ない)。 **v0.5 で 一度 1 枚 land した が 風俗画 と 判明 し 本 arc 中 に 外した** (= v0.5-corrigendum (c))。 詳細 と 外した 経緯 は `data/yokai-credits.json` の `skipped_candidates` |
| センサー API (= `deviceorientationabsolute` / `deviceorientation` / `devicemotion`) | window event listener (v0.5 heya.html のみ) | 方位 と 加速度 の 端末内 読み取り | **なし**。 外部 fetch ではなく 端末内 processing のみ、 WebSocket / fetch / sendBeacon 等 で 送る 処理 を 持たない (= grep 実測 で 0 hit)。 iOS で は permission prompt を 要求、 拒否 で fallback |

## 「位置情報が外へ送られていない」の線引き

- **送られていないもの**: 利用者の GPS から取得した正確な緯度経度、入力欄に打ち込んだ緯度経度の値そのもの、現在地の時刻。
- **送られるもの**: 地図を表示するために必要なタイルの x/y/z 座標 (= 画面に映す範囲)。利用者の GPS ではなく、Leaflet が描画する地図中心のタイル識別子。利用者が自宅を起点に選ぶと、その近辺のタイルが自動で読まれるので、「おおよその表示域が OSM に伝わる」ことは不可避。これは地図を使うすべての Leaflet + OSM 設置で同じ。
- アクセス解析 (Google Analytics、Cloudflare Web Analytics) は追加していない。

## 外部リンク (アンカーのみ、自動 fetch なし)

- `openstreetmap.org/copyright` — 著作権ページ (ライセンス表示用)
- `openstreetmap.org/?mlat=...` — 計算した地点を外部地図で開くリンク (クリック時のみ、新規タブ)
- `leafletjs.com` / `github.com/mourner/suncalc` — ライブラリ紹介リンク
- `operations.osmfoundation.org/policies/tiles/` — タイル利用方針
- `github.com/fc0web/chiten-no-ban` — 本盤のリポジトリ
- `www.gsi.go.jp/...`, `disaportal.gsi.go.jp/` — 避難の盤準備中ページの出典予告リンク

## grep 検査コマンド (再現可能)

```bash
# 外部送信 pattern
grep -nE "fetch\(|XMLHttpRequest|sendBeacon|axios|navigator\.connection|\.post\(|WebSocket|EventSource" *.html
# 外部 URL 一覧
grep -nhoE "https?://[a-zA-Z0-9./?=&+#_-]+" *.html data/*.json | sort -u
# geolocation 利用個所
grep -nE "geolocation|navigator\.geolocation|getCurrentPosition" *.html
```

## 結論

- 利用者の GPS は端末の外に出ていない (grep + コードレビュー実測)。
- 地図タイルの fetch で表示域は OSM に伝わる。この性質を本注意書きに書き、OSM の利用方針を全ページにリンクした。
- アクセス解析なし・ログインなし・有料 API なし の方針は守れている。
