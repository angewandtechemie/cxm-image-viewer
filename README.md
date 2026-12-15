# CxM Image Viewer (顕微鏡イメージビューア)

[日本語](README.md) | [English](README.en.md)

顕微鏡USBカメラ (H1612 等の UVC デバイス) の表示・撮影・解析アプリ。単一HTMLファイルで動作し、インストール不要。

**ライブアプリ:** https://angewandtechemie.github.io/cxm-image-viewer/

## 構成

| パス | 内容 |
|---|---|
| `index.html` | リンクページ (EN/JP 入口) |
| `app/index.html` | アプリ 日本語版 (Version 1.11) |
| `app/index-en.html` | アプリ 英語版 (Version 1.11) |
| `app/cxm-mobile.html` | スマホ版 日本語 (分割/角度/差分/タイムラプスのみ) |
| `app/cxm-mobile-en.html` | スマホ版 英語 (`tools/build_en_mobile.py` で生成) |
| `tools/build_en_mobile.py` | スマホ版の文字列翻訳ビルド |
| `manual/index.html` | ユーザーマニュアル 日本語 |
| `manual/index-en.html` | ユーザーマニュアル 英語 |
| `downloads/` | オフライン用ZIP (`start_viewer.bat` + `serve.ps1`、Python不要) |

## 機能

- ライブカメラ表示 (UVC: H1612 デジタルマイクロスコープ、Webカメラ) 4Kまで、カメラごとの対応解像度自動判定付き
- 画像演算: R/G/B、Human Eye (R+G)、Red/Green Enhance、ExG、Red/Green/Blue Index、疑似グレースケール
- 補正: ガンマ、コントラスト、シャープ、中央値/ガウシアンノイズ除去、時間方向フレーム平均、グレイワールド自動WB、ワンクリック自動補正
- 撮影: PNG静止画、動画 (WebM、解析オーバーレイ焼き込み可)、タイムラプス、間隔撮影 (進捗マーカー付き)
- 解析 (mm校正を全機能で共有): 2点距離、角度、形状 (円/長方形/正方形/4点)、点群、エッジ検出付きラインプロファイル、面積 (対象色)、粒子解析 (しきい値/色相セグメンテーション、ウォータシェッド、円形度フィルタ、サイズヒストグラム、CSV)
- 画像比較 (参照 vs ライブ、ブロック差分ヒートマップ)
- 出力: アノテーション付きPNG + TXT (Shift+S)、HTMLレポート、条件JSON、CSV
- キーボードショートカット (S/V/L/K/P/N/G/C/M/R、Shift+S)

## オフライン利用

`downloads/CxM_ImageViewer_v111_full_20261125.zip` を解凍して `start_viewer.bat` をダブルクリック。
Windows標準のPowerShellで `http://127.0.0.1:8642/` で配信されます (Python不要)。
`index.html` を直接開く (file://) 方法は保存画像の解析のみ可能です — ブラウザの仕様でfile://ではカメラAPIが無効になります。

## 注意事項

- 英語版アプリは日本語ソースから文字列翻訳ビルドで生成しています。更新時は両ファイルを同期してください。
- カメラ機能はセキュアコンテキストが必要です: `https://` (GitHub Pages) または `http://127.0.0.1`。

## 開発 (このリポジトリが本体)

- 配信・テスト: このフォルダで `py -m http.server 8642 --bind 0.0.0.0`、その後 `py scripts/cdp_base_test.py` (デスクトップ、17項目)、`py scripts/cdp_mobile_test.py` (スマホ、24項目、390x844エミュレーション)、その他の `scripts/cdp_*.py` 回帰スイート。`--remote-debugging-port=9222` を指定したChromium系ブラウザが必要。
- ローカル起動: `start_viewer.bat` (デスクトップ、localhost) / `start_mobile.bat` (LAN配信、スマホ用URLを表示)
- 英語版ビルド: デスクトップ `app/index-en.html` (文字列翻訳ビルド)、スマホ `tools/build_en_mobile.py`
- 開発専用だった旧リポジトリは 2026-11-25 にアーカイブ済み。本リポジトリが単一のソースです。

Version 1.11 (2026-11-24) — バージョン履歴はマニュアル参照。
