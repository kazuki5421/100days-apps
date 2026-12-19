# 100days-apps 専用ルール

## プロジェクト概要
- 100日アプリチャレンジ。毎日1つ、単一HTMLファイルのWebアプリを作って公開する。
- リポジトリ: kazuki5421/100days-apps（mainブランチ）。
- 公開: Cloudflare Pages（https://100days-apps.pages.dev/dayNNN/）。pushで自動反映される想定。新しい日を公開したら、公開URLで表示を確認する。
- 現在 Day008 まで公開済み。

## フォルダ構成
- dayNNN/index.html: 各日のアプリ（NNNは3桁ゼロ埋め）。
- index.html（ルート）: アプリ一覧ページ。
- log.md: 日々の記録。README.md、CLAUDE.md。

## アプリの作り方（単一ファイル）
- 1アプリ = dayNNN/index.html の1ファイル。HTML・CSS・JSをすべてその中に書く。
- 他のファイルや画像に依存しない。外部ライブラリ（CDN）は使ってよい。使うときはバージョンを固定し、log.md に何を使ったかを書く。
- 日本語UI。lang="ja"、charset UTF-8、meta viewport を入れる。
- スマホ幅（375px前後）で崩れないこと。可変の数値には clamp() を使ってよい。
- 既存の日のコードの書き方・クラス名（is-drop-target のような状態クラスなど）に合わせる。
- 保存が要るものは localStorage。キー名は、他の日と衝突しないよう dayNNN- を頭に付ける。
- 日本語入力では type="number" が不安定。数値入力は type="text" + inputmode="numeric" にして、全角とカンマをJS側で正規化する（Day003の学び）。
- グローバルのjQuery・BEM・FLOCSSのルールは、WordPressなどのWeb制作用。このリポジトリでは、既存の日のコードに合わせる。

## GB風アプリの共通ルール（Day007・Day008の実装から）
- 内部解像度は160x144に固定したCanvas（ゲームボーイ実機と同じ）。
- Canvas には image-rendering: pixelated（と crisp-edges）を指定し、拡大してもドットがにじまないようにする。
- 本体の色は CSS変数 --gb-* で定義する。--gb-body #d6d6ce、--gb-body-shade #b9b9b0、--gb-bezel #595d64、--gb-bezel-dark #43464c、--gb-text #45484f、--gb-btn #6f737a、--gb-btn-dark #4c4f55、--gb-led-on #e53935、--gb-led-off #5a2b2b。
- フォントは "Courier New", Consolas, "MS Gothic", monospace。
- 本体の枠・液晶枠・LED・下に影のある立体的なボタンを、CSSで作る。
- Day007とDay008は同じ作り。新しいGB風アプリは直近の日に合わせる。--gb-bezel-dark は Day007 が #43464c、Day008 が #41444a で少し違う。

## 新しい日を追加する手順
1. dayNNN フォルダを作り、index.html を作る。
2. Playwright でブラウザ表示し、スクリーンショットで目視確認する。確認ポイントを私に提示する。
3. log.md の末尾に追記する。形式は既存と同じ（## DayNNN 日付 タイトル／プロンプト／詰まった点／学び／公開URL）。
4. ルートの index.html の一覧に追加する。
5. コミットする。メッセージは日本語で簡潔に。例: 「Day008：GB風コンビニ夜勤を追加」「一覧にDay008を追加」。
6. コミット・push・公開は、確認なしで行ってよい（2026-12-20の指示）。終わったら、コミット内容と公開URLの確認結果を報告する。

## デプロイ前チェックリスト
- [ ] 単一ファイルで開ける（CDN以外のファイルを参照していない）
- [ ] スマホ幅で崩れない
- [ ] ボタン・入力が動く（全角入力・空入力・連打も確認）
- [ ] コンソールエラーがない
- [ ] localStorage のキーが他の日と衝突しない
- [ ] APIキーなどの秘密情報が入っていない
- [ ] log.md と一覧ページに追記済み

## やらないこと
- 頼まれていない既存の dayNNN フォルダの書き換え。
- 私の確認なしの強制push・履歴の書き換え・ファイル削除。

## 未確認（確認できたら書き換える）
- 液晶部分（Canvas内）の色のパレット。
