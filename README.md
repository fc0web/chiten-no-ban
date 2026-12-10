# 地点の盤（藤本版ランドノーティカ） v0.5

数学・科学・民俗の式で地点を決める「机上の探検」の盤。v0.5 で部屋の版（気配のレーダー）を land、本物の方位センサー + 歩行検出に対応。江戸の妖怪画は確かめたものから順に追加します。避難の盤は国土地理院の色別標高図で表示する。

> **v0.5 中 の 画像 差し替え**: v0.5 で 一度 入れた 画像 (= 鳥山石燕 Met JP1399 *The Magnifying Glass*、 1 枚) は、 画像 を 直接 観察 した 結果 「石燕 の 風俗画 で 妖怪画 では ない」 と 判定 し、 本 arc 中 に 外した。 妖怪画 本来 の 探索 は 別 arc で (= 国立国会図書館 デジタル コレクション 等 の 『画図百鬼夜行』 版本 所蔵 機関 から)。

## 公開 方法

このリポジトリは **GitHub ↔ Cloudflare Pages の auto-deploy 連携 が 未設定** です。 push しても CF Pages の 自動 build は **走りません**。 公開 は **手動 の `wrangler pages deploy`**:

```bash
cd <repo root>
npx wrangler pages deploy . --project-name chiten-no-ban --branch main
```

(= v0.1-v0.5 全 arc で 同 方式)。 設計メモ v0 (2026-12-09) にも 同 内容 を 追記。

- 公開 site: https://chiten-no-ban.pages.dev/
- 設計メモ v0: `藤本版ランドノーティカ（地点の盤）設計メモ v0`（2026-12-09）
- 見本 HTML v0: `C:\Users\user\Downloads\kehai-radar-v0.html`（2026-12-11 藤本さんが chat で作成、本 repo には commit せず「作業ベース」として参照）
- rei-aios 内 arc 記録: STEP 2836（v0.1 initial land、2026-12-10）、STEP 2840（v0.2 corrigendum、2026-12-10）、STEP 2845（v0.3 避難の盤に色別標高図の層、2026-12-10）、STEP 2849（v0.4 遊びの盤を公開停止 + 部屋の版 準備中、2026-12-10）、STEP 2852（v0.5 部屋の版 land = 気配のレーダー、2026-12-11）
- 遊びの盤 (v0.3 時点) の 保存先 (= private、 個人 用): [fc0web/chiten-no-ban-earth](https://github.com/fc0web/chiten-no-ban-earth) (= `asobi.html` + `data/spots.json` + `docs/moon-age-diff-v0.1.md`)

## 盤の構成（v0.5 時点）

- **トップページ** (`index.html`) — 2 つの盤の入口、注意書き、出典。部屋の版の入口を `heya.html` にリンク。
- **部屋の版** (`heya.html`) — **v0.5 で land**。気配のレーダー本体（9 式 × 方位センサー × 歩行検出 × 江戸妖怪画）。現実の場所は指さない。
- **遊びの盤** (`asobi.html`) — **v0.4 で 公開停止、 v0.5 で 無触**。 現状は トップページへ 5 秒で戻る 短い 案内ページ のみ。 中身 (= 3 層 + 名所 + 月齢) は private repo に 移動。
- **避難の盤** (`hinan.html`) — 公的データのみを扱う盤 (v0.3 から 国土地理院の色別標高図の 切り替え 層 + 「避難場所の一覧は準備中です」 message、 v0.4 + v0.5 で 内容 変更 なし)
- **404 ページ** (`404.html`) — **v0.5 で land**。 存在しない URL に対して Cloudflare Pages が 404 ステータスで自動配信。
- **妖怪画** (`data/yokai/*.jpg` + `data/yokai-credits.json`) — **v0.5 時点 で 0 枚**。 当初 1 枚 (= 鳥山石燕 *The Magnifying Glass*、 Met JP1399、 CC0) を land した が、 風俗画 で 妖怪画 では なかった ため 本 arc 中 に 外した。 江戸の妖怪画は 確かめたものから順に追加します。

## 守っていること

- 位置情報は端末の中で計算に使うだけ。送信・保存・アクセス解析での取得をしない。
- ログインなし。有料 API なし。
- 道案内・到着の報酬・制限時間なし。
- 心霊スポットの正確な位置にピンを立てない。
- 名所は神社・寺・遺跡・自然地形などの公的・公共の場所のみ。
- 注意書き（設計メモ 6 章の文）と OpenStreetMap 出典を全ページに表示。
- 遊びの層と避難の層を同じ地図に載せない。
- 新しい定期実行は追加しない。

## 使っているライブラリ・データとその利用条件

| 要素 | 出典 | ライセンス | 読み込み元 |
|------|------|------------|-----------|
| 地図描画 | Leaflet 1.9.4 (避難の盤のみ) | BSD-2-Clause | cdnjs.cloudflare.com |
| タイル画像 | OpenStreetMap (避難の盤のみ) | ODbL（タイル使用方針あり） | tile.openstreetmap.org |
| 色別標高図タイル (避難の盤のみ) | 国土地理院 地理院タイル (色別標高図) | 国土地理院コンテンツ利用規約 (PDL1.0) ／ リアルタイム読み込みは出典明示のみで申請不要 | cyberjapandata.gsi.go.jp |
| 月・太陽方角計算 | SunCalc 1.9.0 (部屋の版のみ) | MIT License | cdn.jsdelivr.net（v0.4 で削除、v0.5 で heya.html に復活） |
| 妖怪画 (部屋の版のみ) | 江戸のパブリックドメイン画像（所蔵機関で確かめたもののみ） | 各作品の所蔵機関表記に従う（CC0 / PD-Art 等）／詳細は `data/yokai-credits.json` | 同一オリジン `data/yokai/*.jpg`（直リンクなし）／**本 v0.5 arc 時点では 0 件** |

v0.4 で 遊びの盤 を 公開停止 し、 SunCalc + 名所座標 (= `data/spots.json`) は 公開 repo から 外した (= private repo [fc0web/chiten-no-ban-earth](https://github.com/fc0web/chiten-no-ban-earth) に 保存)。v0.5 で SunCalc は `heya.html`（部屋の版）に復活（月・太陽の方角計算、緯度・経度は手入力・端末内処理のみ）、名所座標は v0.4 の方針を継承して公開 repo に戻さない。

## 設計メモ v0 からの変更点（見本 v0 との差分）

| 項目 | 見本 v0 | v0.1 | 理由 |
|------|--------|------|------|
| 月齢の計算 | 2000-01-06 新月基準の線形近似 | SunCalc の `getMoonIllumination().phase × 朔望月` | 天文計算ライブラリで朔望月の揺らぎを反映するため（設計メモ 3 章の明示） |
| 名所一覧 | HTML 内に 13 件ハードコード | `data/spots.json`（12 件 + 除外 1 件 + 出典・カテゴリ付き） | 設計メモ 3 章「名所リストは出典付き」に合わせる |
| エリア51 | 名所に含む | 除外（理由を `excluded` に記録） | 米軍の立入禁止軍事施設であり「公的・公共の場所のみ」の方針に合わないため |
| 地図表示 | SVG の配置図のみ | Leaflet + OSM タイル（SVG は撤去） | 設計メモ 2 章「地図は OpenStreetMap＋Leaflet」に合わせる |
| 入口の構造 | 入口カード 2 枚（リンクなし） | クリックで `asobi.html` / `hinan.html` に遷移 | 遊びと避難を別ページに分けるため（設計メモ 1 章） |
| 注意書き | 遊びへの注意のみ | 遊び＋避難＋位置情報の 3 ブロック（設計メモ 6 章全文） | 設計メモ 6 章準拠 |
| 現在地取得 | `enableHighAccuracy` 未指定 | `enableHighAccuracy: false` を明示 | 不要な精度要求を避ける |
| 出典表記 | OpenStreetMap のみフッター言及 | 全ページに表形式で OSM・Leaflet・SunCalc・spots.json を表示 | 設計メモ 6 章「OpenStreetMap の出典表記を全ページに表示」 |

## やらないこと（設計メモ 5 章の確認）

- 道案内・到着の報酬・制限時間（本 v0.1 + v0.2 とも 一切追加していない）
- 心霊スポットの正確な位置へのピン（「恐山」「平将門の首塚」などは公的・公共の場所として扱い、廃墟・トンネル等の位置は載せない）
- 私有地（企業ビル・個人宅）を名所として登録すること
- 遊びの式を避難・安全の判断に使うこと／二つの盤の層を同じ地図に重ねること
- 「区域外だから安全」「ここは安全」という表示
- 霊・異界・異次元の存在を事実として言い切る表現
- 位置情報の送信・保存、ログイン、アクセス解析での位置の取得
- 公営競技・ギャンブル施設を地点として出すこと
- 有料 API の利用

## ライセンス

- コード: MIT License (`LICENSE` 参照)
- 名所データ (= 公開 v0.3 までの `data/spots.json`): v0.4 以降は 公開 repo に 無し、 private repo [fc0web/chiten-no-ban-earth](https://github.com/fc0web/chiten-no-ban-earth) に 保存 (= 出典 は CC BY-SA 4.0 / ODbL / 測量法 の 混合)

## 記録

- v0.1 land: 2026-12-10 07:40 +0900 ± 15 秒
- v0.2 land: 2026-12-10 08:28 +0900
- v0.3 land: 2026-12-10 22:07 +0900
- v0.4 land: 2026-12-10 22:54 +0900（commit `1d032f6`、wrangler deploy `ae56a7fb`）
- v0.5 land: 2026-12-11（本 arc で公開、時刻は commit msg + wrangler deployment list を参照）
- rei-aios STEP 2836 (v0.1 initial、worktree: `step2836-chiten-no-ban-v01`)
- rei-aios STEP 2840 (v0.2 corrigendum、worktree: `step2840-chiten-no-ban-v02`)
- rei-aios STEP 2845 (v0.3 避難の盤に色別標高図の層、worktree: `step2845-chiten-no-ban-v03`)
- rei-aios STEP 2849 (v0.4 遊びの盤 公開停止 + 部屋の版 準備中、worktree: `step2849-chiten-no-ban-v04`)
- rei-aios STEP 2852 (v0.5 部屋の版 land = 気配のレーダー、worktree: `step2852-chiten-no-ban-v05-heya`)

## v0.2 で直したこと（2026-12-10 藤本さん directive）

1. **位置情報の説明を実態に合わせて正確にする**
   - index.html / asobi.html / hinan.html の 5 箇所で、v0.1 の短い表現「どこにも送信・保存しません」「端末の外に送りません」を、OSM に表示域が伝わる事実を明示する統一文に置き換え。
   - 統一文: 「現在地の座標は、この端末の中で計算に使うだけで、送信・保存しません。ただし地図を表示するため、表示している範囲の地図画像を OpenStreetMap から読み込みます。そのため、おおよその表示範囲は OpenStreetMap に伝わります。」
   - 設計メモ 6 章「位置情報」の文も v0.2 のこの統一文で読み替える。
2. **用語訂正**: docs/moon-age-diff-v0.1.md + README + 本セッション内の報告文 + 外部 repo commit `db10c72` body で「見本 FNV 近似」と書いた部分を、「見本の簡易計算（2000-01-06 の新月を基準にした朔望月の線形計算）」に統一。FNV を使っているのは「今日の地点」の式のみ（日付文字列を疑似乱数化、月齢の計算とは無関係）。既 land commit は immutable、本 arc の新 commit で訂正を明示。
3. **3 つの式の計算過程が画面に表示されることを確認** (= asobi.html の `pre#today-steps` / `#kimon-steps` / `#golden-steps`、v0.1 から実装済み、v0.2 で実 render verify)。

## v0.3 で入れたこと（2026-12-10 藤本さん directive）

1. **避難の盤に色別標高図の切り替え層を載せる** (= hinan.html 全面 rewrite)
   - 国土地理院の色別標高図タイル (`https://cyberjapandata.gsi.go.jp/xyz/relief/{z}/{x}/{y}.png`、zoom 5-15) を Leaflet の overlay layer として追加、右上の `L.control.layers` で ON/OFF 切替可。
   - 既定表示は OpenStreetMap のみ（色別標高図は OFF）。閲覧者がチェックで重ねる。
   - 既定 center = 東京駅 `[35.6812, 139.7671]`、既定 zoom = 11。
2. **避難場所の一覧は入れない、準備中 message を明記** (= hinan.html 内 "避難場所の一覧は準備中です。お住まいの市区町村のハザードマップと避難場所の情報をご確認ください。" + 国土地理院 ハザードマップ ポータル リンク)。
3. **位置情報の統一文に国土地理院を書き足す** (= 「OpenStreetMap」 の 2 箇所を 「OpenStreetMap と国土地理院」 に、全 3 ページ 5 箇所で統一)
   - 統一文: 「現在地の座標は、この端末の中で計算に使うだけで、送信・保存しません。ただし地図を表示するため、表示している範囲の地図画像を OpenStreetMap と国土地理院から読み込みます。そのため、おおよその表示範囲は OpenStreetMap と国土地理院に伝わります。」
4. **色別標高図の出典・利用条件・取得日を hinan.html に明記** (= 「出典：国土地理院ウェブサイト（地理院タイル・色別標高図）」、国土地理院コンテンツ利用規約へのリンク、規約ページ確認日 2026-12-10 JST)。
5. **想定区域の外でも災害は起こる旨の文を残す** (= hinan.html 注意書き、v0.1 + v0.2 からの文を保持)。
6. **指定緊急避難場所データは今回入れなかった** (= hinanmap.gsi.go.jp が本 session 時点で両方向から不到達、代替 open data も dataset 特定が未確認、directive の「条件が確認できないもの、手作業のダウンロードが必要なものは、使う前に報告して止まる」に準拠して本 v0.3 では scope から除外、本人 directive (d) scope 縮小 を採用)。

## v0.4 で入れたこと（2026-12-10 藤本さん directive）

1. **遊びの盤を公開停止 (削除はしない)**: 新 private repo [fc0web/chiten-no-ban-earth](https://github.com/fc0web/chiten-no-ban-earth) を 作成、 `asobi.html` + `data/spots.json` + `docs/moon-age-diff-v0.1.md` を そこ に 移動 (= 初回 commit `1397626` @ 2026-12-10 22:49 JST)。 公開 repo 側 の これら 3 file は `git rm` で 外す (= 過去 commit は 書き換えない)。
2. **`asobi.html` の URL を 短い 案内 ページ に 置き換え**: HTTP meta refresh 5 秒 で トップ `/` に 自動 戻り、 「遊びの盤 は 公開停止 しました」 + 部屋の版 の 説明 + トップ戻り link のみ の 最小 ページ。 地図 ・ 現在地 ・ 計算 は 使わない。
3. **トップページ の 入口 2 枚 を 変える**: 遊びの盤 入口 を 「部屋の版 (準備中)」 (= 非 link、 作り直し 説明 + 「式で決まった方角に、部屋の中で幽霊や妖怪の気配を探す盤になる予定です。」 の 本文) に 置き換え。 避難の盤 入口 は 色別標高図 + 避難場所 一覧 準備中 の 現状 に 合わせて 短く 修正。
4. **トップページ の 注意書き から 「遊びの盤」 blockquote を 削除** (= 避難の盤 + 位置情報 の 2 block を 残す)。 「遊びの盤」 自体 が 公開 site に ない ため。
5. **トップページ の 出典 段落 から SunCalc + 名所座標 (= `data/spots.json`) を 削除** (= OSM + 色別標高図 + Leaflet の 3 項目 を 残す)。 遊びの盤 の 保存 が private repo に 移った こと の 一行 を 加筆。
6. **位置情報の統一文は v0.3 のまま**: `index.html` (= 避難の盤 を 経由 すれば OSM + 国土地理院 の 読み込み は 残る) と `hinan.html` (= 内容 変更 なし) の 統一文 は v0.3 の 「OpenStreetMap と国土地理院」 を 保持。 新 `asobi.html` (= redirect ページ) は 地図 を 使わない ため 統一文 を 入れず、 「このページは案内用の短いページです。地図・現在地・計算は使いません。」 の 一行 のみ。
7. **避難の盤 (`hinan.html`) は 変えない** (= v0.3 の まま)。
8. **過去 commit は 書き換えない**: 公開 repo の `db10c72` / `a462bfa` / `000bae1` / `4f3a5f3` 等 の 過去 commit は 変更 なし。 v0.4 の 変更 は 新 commit で 行う。

## v0.5 で 入れた こと（2026-12-11 藤本さん directive）

1. **部屋の版 `heya.html` を land**: 気配のレーダー本体（見本 `kehai-radar-v0.html` ベース）。 9 式 × レーダー × 音 × 存在の組み合わせ × 答え合わせ。 トップページ `index.html` の 入口 を `heya.html` へ の link に 置き換え、 「部屋の版 (準備中)」 → 「部屋の版 (気配のレーダー)」 の 本 link に 更新。
2. **作業 1 本物の方位センサー**:
   - iOS は `DeviceOrientationEvent.requestPermission()` を ボタン click 内で 呼ぶ、 `webkitCompassHeading` を 使う。
   - Android は `deviceorientationabsolute` を 優先 (= 一度 fire したら relative を 無視)、 fallback で `deviceorientation.alpha` (= `360 - alpha`)。
   - センサーが 無いか 許可 されなかった 時は drag / つまみ / 矢印キーで 動く fallback を 継承。
   - 画面に 「方位：センサー / 手動」 を 表示 (= `#faceMode`)。
3. **作業 2 歩行検出**:
   - `devicemotion.accelerationIncludingGravity` の magnitude から 重力 9.8 を 引いた peak detection。
   - しきい値 const + 根拠 コメント:
     - `WALK_PEAK_G = 2.0` m/s² (= 一般歩行 peak 2-4 m/s² の 下限 catch)
     - `WALK_MIN_HZ = 1.0` (= 遅歩 60 歩/分)
     - `WALK_MAX_HZ = 3.0` (= 速歩 180 歩/分、走る も 含む)
     - `WALK_CONFIRM_SEC = 3.0` (= 3 秒 連続 で 確定、 一瞬 の 揺れ を 誤判定 しない)
   - 歩行判定 → レーダー と 音 停止、 「立ち止まってから使ってください」 message 表示 (= `#walkMsg`)、 手動 「立ち止まった」 button で 復帰。
   - 見本の 「歩いている（模擬）」 check box は テスト用に 継承。
4. **作業 3 江戸 のパブリックドメイン妖怪画**:
   - **本 v0.5 arc 時点 で 0 枚 land**。 当初 1 枚 (= 鳥山石燕 *The Magnifying Glass* Met JP1399) を land した が、 本人 directive 項目 2 に 沿って 画像 を 直接 観察 した 結果 「石燕 の 風俗画 で 妖怪画 では ない」 と 判定、 v0.5-corrigendum (c) で 外した (= `data/yokai/sekien-01.jpg` を `git rm`、 heya.html の 画像 UI + 出典 行 を 削除、 credits.json を 空 entries + 注記 に 置換)。
   - Met 公式 作品 説明 の 原文 入手 は 3 route で 失敗 (= Met 公式 HTTP 429 + Met Collection API `/search` HTTP 410 + Wayback Machine Claude Code tool-side 制約)、 Commons の file info + 画像 直接 観察 で 判定。
   - `data/yokai-credits.json` の `entries` は 空、 `skipped_candidates` に 2 件 (= sekien-01 removed in v0.5-corrigendum (c) + sekien-02 Art Institute Chicago truncated source) を 記録。
   - 妖怪画 本来 の 探索 は 別 arc で: 国立国会図書館 デジタル コレクション の 『画図百鬼夜行』 版本 (= 1776 刊 本、 続篇 1779、 今昔画図続百鬼 1780 or 1781、 画図百器徒然袋 1784) 等、 『画図百鬼夜行』 系 を 所蔵 する 機関 から 順 に 確認 する。
5. **404 ページ `404.html` を land**: Cloudflare Pages が root の `404.html` を 存在しない path の fallback に 自動 配信 (= HTTP 404 ステータス)。 位置情報 / 地図 / 計算 は 使わず、 トップへの link のみ。
6. **トップページ `index.html` の 更新**:
   - title / lead / footer を v0.4 → v0.5 bump。
   - 入口 2 枚: 部屋の版 (= `<a href="heya.html">`、 link 化)、 避難の盤 (= `<a href="hinan.html">`、 変更なし)。
   - 注意書き 3 block: 避難の盤 (= v0.4 継承) + 部屋の版 (= 新規、 「気配の方角は作者が決めた式や乱数で出した」 + 「屋内で立ち止まって」) + 位置情報 (= 「部屋の版 では 地図 を 使わず、 位置情報・マイク・カメラ も 使いません」 を 追記)。
   - 出典 段落: SunCalc + 妖怪画 の 2 項目 を 追加 (= v0.4 で 削除 された SunCalc は 部屋の版 で 復活)、 `data/yokai-credits.json` へ の link。
7. **位置情報の統一文**:
   - `index.html` + `hinan.html` の 既存 統一文 (= 「OpenStreetMap と 国土地理院」) は v0.3 の まま **保持**。
   - 新 `heya.html` は 地図 を 使わない ため 独自 の 短い 統一文: 「位置情報は取得しません・送信しません・保存しません。方位と加速度も端末の中で処理するだけで、送信も保存もしません。マイク・カメラは使いません。」 (= directive 2026-12-11 「heya.html の位置情報の文に「マイク・カメラは使いません。」を一文加えて」 準拠)。
8. **避難の盤 (`hinan.html`) は v0.4 の まま 無触** (= directive 「避難の盤は今のまま変えない」 継承)。
9. **worktree 削除 の 決まり の 遵守**: 本 arc で は step2849 worktree + branch + remote branch 3 つ を そのまま 保持 (= STEP 2696 既定 + 本人 2026-12-11 「worktree フォルダ は 無断 で 消さない」 feedback 準拠)。 新 worktree は `step2852-chiten-no-ban-v05-heya`。
