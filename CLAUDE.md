# Demo Track Maker

ブラウザでデモ音源を作るアプリ（HTML 1 ファイル）。コード譜から自動で伴奏を作り、歌や楽器を重ねて録音する。プロジェクトをローカルに書き出して続きから再開できる。公開 URL（予定）: https://ktkwmr.com/demotrackmaker/

位置づけ: 「デモ音源・練習用の伴奏・アレンジの下書き」の道具として紹介する。一般的な MTR・DAW の代わりとはうたわない（細かい編集・ミックスは WAV・MIDI に書き出して DAW で）。
2026-11 に MiniMTR から改名（スラッグも minimtr → demotrackmaker）。旧名の自動保存・zip の引き継ぎはしない（公開前のため）。GitHub のリポジトリも `ktkwmr/MiniMTR` から `ktkwmr/DemoTrackMaker` に改名済み（旧 URL は GitHub が転送する）。

## 状態
- ベースラインの共通部分（日本語ページ・SEO・CSP・プライバシー・記事・CI）まで実装済み。各項目は docs/baseline-status.md。
- 試作の Artifact: https://claude.ai/artifact/4nMf28C3KohMKsawGB1vNZ（`node scripts/build-preview.mjs` → `.preview/index.html` を公開）

## 共通ベースライン
- 独自機能以外の共通項目は ktkwmr/webapp-baseline（非公開）の WEBAPP_BASELINE.md に従う。
  セッションに無ければ add_repo（read。更新するときは push）で追加して読む。
- 各項目の状態は docs/baseline-status.md に記録する（共通部分を作るときに作成）。
- どのアプリにも当てはまる新しい作業・設定・落とし穴が出てきたら、作業の最後に
  ベースラインへの追記案を出す（ユーザーが了承したらベースラインのリポジトリに PR）。

## このアプリの値
- アプリ名: Demo Track Maker / スラッグ: demotrackmaker / ドメイン: ktkwmr.com / 言語: en（既定）+ ja（/ja/）
- 運営者: ktkwmr / 問い合わせ: GitHub Issues
- Cloudflare Web Analytics token: `5c53079cb9a64d819d1ca53e8533ca63`（ほかのアプリと同じサイト）
- ホスティング: Cloudflare Workers 静的アセット。Worker `demotrackmaker` に Route `ktkwmr.com/demotrackmaker*` だけ（ベースライン §0 の A）。
  ドメイン直下（トップページ・robots.txt・ルートの sitemap.xml・ルートの 404）は `ktkwmr/ktkwmr.com`。このアプリの sitemap は `/demotrackmaker/sitemap.xml`。

## データの持ち方（このアプリ独自）
- 自動保存: IndexedDB `demotrackmaker`（store `kv` の `project` = 設定、store `audio` = トラック id → `{ sr, chans: Float32Array[] }`）。
- 書き出し: zip（無圧縮）に `project.json`（`format: "demotrackmaker-project"`, `version: 1`）と `tracks/NN-<名前>.wav`（32bit float、劣化なし）。
  フォーマットを変えるときは `version` を上げ、古い版も読めるようにする（改名時に version 1 からやり直した。`song`・`fx` が無いファイルも既定値で読めるようにしてある）。
- 伴奏（`state.song`、project.json の `song`）: シャッフル `swing` は 0（オフ）か 1（オン = 3 連）のトグル（`swingStep`、古い 0.25 以上の値はオンに読む）。キー `key` は -6〜+6 の半音（`MAX_KEY`）。コード・パターン・「この小節だけ」の音は入力したキーのまま持ち、鳴らすとき（`buildEvents`・MIDI・`audition`）に `key` を足す。コード名の表示（タイムラインのコード行・MIDI のマーカー・コード譜のマスの下）は `transposeChordName` で実際に鳴るコードに。音符の編集画面は入力したキーで表示。録音した音声の音程は変えない。`chords[小節][拍]`（空文字 = 前のコードが続く）、`parts.bass/piano/drums`
  （`preset`・`tone`（ドラムは音色セット）・`custom` = パターン全体の編集・`overrides[小節]` = その小節だけの編集・ドラムは `fills[小節]`・`fillCustom`・`crash`）。
  時間は 1 拍 = 12 tick。パターンの音の高さはコードからの相対（`deg` R/3/5/7/9、`semi`、`vi` = ピアノ右手の和音の何番目か、`rh` = 右手の音域で基本形の和音の音（分散和音用）、`ap` = 次のコードへの半音アプローチ）、
  小節だけの編集は絶対音高（`midi`）。自動のバリエーション（`variation` 0〜1、`seed`、`ending`）は renderBar の最後で重ねる（`varyBar`）。エンディングは最後の小節の最後のコードの頭から（`endingStart`）全員がそのコードを鳴らして小節の終わりまで伸ばし、それより前はふつうに演奏する。
  小節ごとに seed から決まる疑似乱数なので、再生・表示・MIDI・書き出しで同じ結果になる。パターン全体の編集画面はバリエーションを含まない元のパターン、「この小節だけ」は聞こえている音（バリエーション込み）をコピーする。音源はすべて Web Audio の合成（外部の音源ファイルなし）。拍子は 4/4 と 3/4 のみ。
- 音声トラックの位置: トラックの `offset`（秒、マイナス可。音声の頭がタイムラインのどこから始まるか）。音声ファイル自体は変えず、再生・ミックスダウン・表示でずらす。⋯ →「位置を調整…」（±1 ms・10 ms・1 拍・1 小節、数値、1 小節の繰り返し再生 `transport.loop`）、または波形の長押し→ドラッグ（PC は Alt＋ドラッグでもすぐ。Shift で 16 分に吸着。`attachSeek` の clipTrack）。普通のドラッグはタイムラインの横移動のまま。
  トラックの WAV 書き出しは曲の頭に合わせて無音を足す／切る（`alignedBuffer`）。zip の WAV は元のままで、ずれは project.json の `offset`。ずらしたトラックの手前に録音すると、音声の頭に無音を足して `offset` を前に動かす。
- エフェクト: トラックの `fx` と `song.parts.*.fx`（`low`/`mid`/`high` dB・`mf` Hz・`comp`/`drive`/`rev`/`dly` 0〜1）、共通の `fx`（`revLen` 秒・`dlyNote`・`dlyFb`）。
  チャンネルは input → EQ → 歪み → コンプ → 音量 → 定位、音量のあとから共通のリバーブ（合成したインパルス応答）とテンポ同期のディレイへ送る（`makeStrip`・`makeFxBus`）。ミックスダウンと書き出しも同じ構成（`renderMix`）。
- 再生の終わり: 曲の終わり（伴奏と最後の音声トラックの長いほう、`contentEnd`）まで再生したら停止して先頭に戻す（`frame` で `stopAll`）。録音中と、終わりより後から再生を始めたときは止めない。
- 「フォルダに保存」は zip の書き出しと用途が重なるので削除した（どの端末でも使える zip に一本化）。
- 書き出すファイルの名前: `exportFile`。PC の Chrome・Edge は showSaveFilePicker（名前と保存先）、それ以外はページ内の名前の入力欄のあと通常のダウンロード。初期値は zip がプロジェクト名、ミックスダウンは「-mix」、MIDI は「-backing」、トラックは「-トラック名」を付ける。
- マスター: 全体のコンプのあとにリミッター（`limiterChain`: -1 dB・20:1 の速いコンプ＋0.99 を超えないソフトクリップ）。ミックスダウンはさらに書き出した音に先読みのピークリミッター（`limitBuffer`、上限 -1 dBFS）をかける。
- 伴奏オフのときは、ベース・ピアノ・ドラムの行と伴奏だけに効く操作（キー・シャッフル・揺らぎ・バリエーション・別の案・エンディング・フィル・小節の編集・MIDI・音声トラックに）を無効にする（`applyBackingState`、行は inert）。コード入力と小節数は触れる。
- ミックスダウン: 押すと形式を選ぶダイアログ。WAV（16bit ステレオ）か MP3（128/192/320 kbps、lamejs 1.2.1）。最後の選択は localStorage `demotrackmaker-mixfmt`。
- 外部ライブラリ: lamejs 1.2.1（LGPL-3.0）を MP3 を選んだときだけ jsDelivr から読み込む（SRI 付き、`LAME_URL`）。sw.js の `CDN` に同じ URL を入れてオフラインでも使えるようにしている。
  `public/_headers` を作るときは CSP の `script-src` と `connect-src` に `https://cdn.jsdelivr.net` を入れる。版を上げるときは `LAME_URL`・`LAME_SRI`・sw.js の `CDN`・`THIRD_PARTY_LICENSES.md` を同じ PR で直す。
- 伴奏の MIDI: SMF type 1、480 PPQ。トラック 0 = テンポ・拍子・コード名（マーカー）、ベース ch1・ピアノ ch2・ドラム ch10（GM ドラムマップ、音色セットは GS/XG のドラムキット番号をプログラムチェンジで）。グリッドどおり（シャッフルは反映、揺らぎは入れない）。
- 伴奏を音声トラックに: パート 1 つなら音量・定位をかけずに書き出し、新しいトラックの音量・定位に移す。全部なら音量・定位・ミュート・ソロを反映して 1 本に。書き出したパートはミュートする。

## ルール
- 画面はライトテーマ固定（ほかのアプリに合わせる。`:root` の `color-scheme: light`、ダーク用の色は持たない）。保存の状態（`#saveStatus`）はヘッダーの下の行（`.savebar`、sticky にしない）。
- 手で編集するのはアプリ本体 `public/demotrackmaker/index.html`・`sw.js`・`manifest.json` と `scripts/`。生成ファイル（`public/demotrackmaker/ja/index.html`、記事・情報ページ `<slug>/` とその `ja/`、`public/demotrackmaker/sitemap.xml`）は編集せず、`node scripts/build-ja.mjs` と `node scripts/build-pages.mjs` で作り直す（`--check` で確認）。
- 画面の文言は `index.html` の `I18N`（en / ja）に書き、要素には `data-i18n` / `data-i18n-html` / `data-i18n-attr` を付ける。`data-i18n-attr` の要素には英語の値の属性も書いておく（`build-ja.mjs` がその値を置き換える）。子要素を持つ要素に `data-i18n` は付けない。
- 記事は `scripts/pages/<slug>.mjs`（`guide`・`make-a-demo`・`chord-symbols`・`backing-patterns`・`recording-tips`・`faq`）。パターン名・音色名・上限・コードの構成音は書き写さず `scripts/pages/app.mjs` がアプリから読む（見つからなければビルドが止まる）。記事を足したら `build-pages.mjs` の `PAGES` と、`index.html` の `intro.body` のガイド一覧（英日）、トップページ（ktkwmr/ktkwmr.com の `home.mjs`）にも足す。見た目を変えたら `node scripts/render-guide-images.mjs` で画面写真を撮り直す。
- 記事を追加・変更したら、PR のプレビューで人間が内容を確認してからマージする（ベースライン §10-7。観点は `docs/article-review.md`）。
- トップページ（https://ktkwmr.com/）のアプリ一覧に載せている（`ktkwmr/ktkwmr.com` の `scripts/pages/home.mjs` の `APPS`・`ICON`・`PREVIEW`、`robots.txt` の `Sitemap:` 行）。アプリ名・説明・アイコン・主な画面・記事を変えたら、そちらにも PR を出す（ベースライン §2-16）。
- 利用状況の計測（Cloudflare Zaraz → GA4、同意バナーで同意した人だけ。ベースライン §17）: `usage-events.js`（ベースラインの雛形のコピー。タップ `dtm_tap`・設定の変更 `dtm_change`・滞在時間 `dtm_engaged`）と、主な機能の `track()`（`index.html` の `play()`・`pause()`・`startRecording()`・`stopRecording()`・`exportFile()`（書き出しはすべてここを通る）・`importProjectFile()`・音声ファイルの読み込み・`bounceBacking()`）。プロジェクト名・トラック名・ファイル名・入力したコード・録音した音は送らない（数・長さ・種類・結果だけ）。イベントを足したら `docs/analytics.md` の表と GA4 のカスタム定義、送る内容を変えたらプライバシーの説明も直す。
- 外部ホストを足したら public/_headers の CSP と、プライバシーの説明（ポリシー・アプリ内・README）を同じ PR で直す。
- 作業はブランチ → PR → Cloudflare のプレビュービルド確認 → squash マージ。
- 運営者情報とプライバシーポリシーは全アプリ共通の 1 ページ（`ktkwmr/ktkwmr.com` の `/about/`・`/privacy/`。2026-12-26 に統合）。このアプリの分は `/privacy/#demotrackmaker` に出る。`/demotrackmaker/about/`・`/demotrackmaker/privacy/` は `public/_redirects` で転送する。
- 記事の内容を変えたら、そのページの `modified`（`scripts/pages/<slug>.mjs`）も直す。見出しの下の更新日、JSON-LD、sitemap の `lastmod` に出る。
