# 数独補助ツール — 引き継ぎドキュメント

**プロジェクト**: 数独補助ツール（ブラウザ完結型）  
**ファイル**: `A:\_archive\260505_sudoku\index.html`（単一ファイル、フレームワークなし）  
**公開URL**: https://pgatg82.github.io/sudoku-solver/  
**リポジトリ**: https://github.com/pgatg82/sudoku-solver  
**最終更新**: 2026-05-05

---

## 1. 実装済み機能一覧

### 基本操作

| ボタン名 | ボタン色 | 動作 |
|---|---|---|
| 候補を表示 | 緑 `#16a34a` | 全空きマスの候補数字（1〜9）をオーバーレイ表示 |
| 確定マス自動入力 | 紫 `#7c3aed` | 候補が1つだけのマスを自動で確定（ルールベース） |
| 残り1候補を確定 | 琥珀 `#d97706` | ×除外後の有効候補が残り1つのマスを一括確定 |
| 候補をクリア | グレー | 候補オーバーレイを消去（×情報は保持） |
| リセット | 赤 `#dc2626` | 盤面全消去・全ハイライト・×情報も全クリア |
| 文字列から読込 | — | 81文字の数字列（`.`か`0`で空白）を盤面に展開 |
| 現在の盤面を文字列化 | — | 盤面を81文字列に変換してテキストエリアに出力 |
| サンプル問題を読み込む | — | 内蔵サンプルパズルを読み込む |
| 盤面を読み取る | 青 `#2563eb` | 現在の盤面をコンソールに出力（デバッグ用） |

### 候補の×除外

- **動作**: 候補数字をクリックでON/OFFトグル
- **表示**: 取り消し線 + グレーアウト（`.excluded` クラス）
- **永続性**: リセットまで保持。候補クリア・再表示しても消えない
- **検索影響**: `getEffectiveCandidates()` が×除外を反映。全ての検出機能はこれを使う

### OCR（画像から読み取り）

- **ライブラリ**: Tesseract.js v5（CDN）
- **操作**: 画像ファイルをドロップ or ファイル選択 → 自動で外枠検出 → 81マスに切り出し → OCR
- **切り出し調整**: 5本のスライダー（offsetX/Y, trimRight/Bottom, cellGap）でリアルタイム調整
- **再認識**: 「認識やり直し」ボタンで同じ画像を再OCR
- **空白判定スライダー**: 暗ピクセル比率の閾値でOCR結果の空/数字を調整（再OCRなし）

---

## 2. 検索テクニック（ボタン一覧）

| ボタン名 | ボタン色 | 動作 |
|---|---|---|
| ペアを探す | オレンジ `#ea580c` | Naked Pair 検出 |
| ペアをクリア | グレー | Naked Pair ハイライト消去 |
| 予約を探す | ティール `#0f766e` | Locked Candidates 検出 |
| 予約をクリア | グレー | Locked Candidates ハイライト消去 |
| Hidden Singleを探す | 深緑 `#2e7d32` | Hidden Single 検出 |
| Hidden Singleを全て確定 | 緑 `#388e3c` | 検出結果を一括確定入力 |
| Hidden Singleをクリア | グレー | Hidden Single ハイライト消去 |
| 3国同盟を探す | 紫 `#7b1fa2` | Naked Triple 検出 |
| 3国同盟をクリア | グレー | Naked Triple ハイライト消去 |
| Hidden Pairを探す | 青 `#1565c0` | Hidden Pair 検出 |
| Hidden Pairをクリア | グレー | Hidden Pair ハイライト消去 |
| X-Wingを探す | オレンジ `#f57f17` | X-Wing 検出（行版・列版） |
| X-Wingをクリア | グレー | X-Wing ハイライト消去 |

---

## 3. ハイライト色分け一覧

### セル背景色

| テクニック | 対象 | 背景色 | 枠色 | CSSクラス |
|---|---|---|---|---|
| 残り1候補 | 有効候補1つのマス | `#fef9c3`（薄黄） | なし | `.single-remaining` |
| Naked Pair | ペアの2マス | `#FFF3E0`〜`#FCE4EC`（5色） | 対応色 | `.np-1`〜`.np-5` |
| Locked Candidates | 予約成立マス | `#E0F2F1`（薄ティール） | `#00897B` | `.lc-locked` |
| Hidden Single | 確定候補マス | `#E8F5E9`（薄緑） | `#43A047` | `.hs-cell` |
| Naked Triple | 3国同盟マス | `#F3E5F5`（薄紫） | `#AB47BC` | `.nt-cell` |
| Hidden Pair | ペアの2マス | `#E3F2FD`（薄青） | `#1E88E5` | `.hp-cell` |
| X-Wing | 4隅のマス | `#FFF8E1`（薄黄） | `#FFB300` | `.xw-cell` |
| 除外可能マス（共通） | 除外可能なマス | `#FFEBEE`（薄赤） | `#EF9A9A` | `.lc-elim-cell` / `.nt-elim-cell` / `.xw-elim-cell` |

> Naked Pair は最大5組まで色を変えて表示（6組以上は色が循環）。

### 候補数字の色

| 状態 | 色 | CSSクラス |
|---|---|---|
| 通常表示 | グレー `#999` | （デフォルト） |
| ×除外済み | 薄グレー + 取り消し線 | `.excluded` |
| Hidden Single の確定数字 | 緑太字 `#2E7D32` | `.hs-num` |
| 除外可能候補（各テクニック共通） | 赤太字 `#C62828` | `.lc-elim` / `.nt-elim` / `.hp-elim` / `.xw-elim` |

### 確定数字の色

| 状態 | 色 |
|---|---|
| 手入力 | 黒 `#222` |
| 自動入力（autoFill / fillCell） | 青 `#2196f3`（`.auto-filled`） |

---

## 4. 主要な関数一覧

### コアロジック

| 関数名 | 役割 |
|---|---|
| `createBoard()` | 9×9の DOM を生成して `#board` に追加 |
| `createCell(row, col)` | 1マス分の DOM（wrapper > input + candidates > span×9）を生成 |
| `readBoard(silent)` | 9×9の2次元配列として現在の盤面を取得 |
| `getCandidates(grid, r, c)` | ルール上の候補を Set で返す（行・列・ブロックから使用済みを除外） |
| `getEffectiveCandidates(grid, r, c)` | ルール候補から×除外済みをさらに引いた「実効候補」を返す ← **全検索がこれを使う** |
| `renderCandidateSpans(el, r, c, cands)` | 1マスの候補 span を描画（除外状態も反映） |
| `showCandidates()` | 全マスの候補を再計算して表示 |
| `clearCandidates()` | 全マスの候補オーバーレイを消去 |
| `toggleExcluded(r, c, num)` | 候補の×をトグルして即時再描画 |
| `updateSingleHighlights()` | 残り1候補マスの黄色ハイライトを更新 |
| `fillCell(row, col, num)` | 指定マスに数字を書き込み（青字・auto-filled） |
| `fillSingleRemaining()` | 残り1候補マスを一括確定 |
| `autoFill()` | ルール上候補が1つのマスを繰り返し確定 |
| `resetBoard()` | 盤面・×・全ハイライトをリセット |
| `showStatus(msg, type)` | ステータスメッセージ表示（success/error/info） |

### 検索テクニック

| 関数名 | 役割 |
|---|---|
| `findNakedPairs()` | Naked Pair（2国同盟）検出・ハイライト |
| `clearPairHighlights()` | Naked Pair ハイライト消去 |
| `findLockedCandidates()` | Locked Candidates（予約）検出（Type1: Block→行/列、Type2: 行/列→Block） |
| `clearLCHighlights()` | Locked Candidates ハイライト消去 |
| `findHiddenSingles()` | Hidden Single 検出（行・列・ブロック全グループ） |
| `fillAllHiddenSingles()` | 検出済み Hidden Single を一括確定 |
| `clearHSHighlights()` | Hidden Single ハイライト消去 |
| `findNakedTriples()` | Naked Triple（3国同盟）検出（C(n,3) 全組み合わせ） |
| `clearNTHighlights()` | Naked Triple ハイライト消去 |
| `findHiddenPairs()` | Hidden Pair 検出（数字A・Bが同じ2マスにのみ存在） |
| `clearHPHighlights()` | Hidden Pair ハイライト消去 |
| `findXWing()` | X-Wing 検出（行版・列版） |
| `clearXWHighlights()` | X-Wing ハイライト消去 |

### OCR関連

| 関数名 | 役割 |
|---|---|
| `handleImageFile(file)` | 画像ファイルを受け取り OCR フローを開始 |
| `runOCR(imageUrl)` | Tesseract.js で81マスを順次OCR |
| `getCropParams(imgW, imgH)` | スライダー値から切り出しパラメータを計算 |
| `sliceCellCanvas(src, r, c, px)` | srcCanvas から1マスを切り出して canvas を返す |
| `autoDetectBorders()` | 画像の外枠を自動検出してスライダーを初期設定 |
| `drawGridOverlay()` | プレビュー画像に赤いグリッド線を描画 |
| `redrawThumbnails()` | スライダー変更時にサムネイルをリアルタイム更新 |
| `applyThreshold(threshold)` | OCR結果キャッシュから閾値を変えて盤面再判定（再OCRなし） |
| `preprocessCell(rawCanvas)` | セル画像の前処理（グレースケール・コントラスト強調） |
| `binarizeCell(rawCanvas)` | 二値化処理 |
| `calcDarkPixelRatio(imageData)` | 暗ピクセルの比率を返す（空白判定に使用） |

---

## 5. コードの全体構成

```
index.html（単一ファイル、約2700行）
│
├── <head>
│   └── <script src="tesseract.js"> ← CDN、defer 読み込み
│
├── <style>（インライン CSS）
│   ├── レイアウト（body, #board, .cell-wrapper, .cell）
│   ├── 候補オーバーレイ（.candidates, span）
│   ├── ボタンスタイル（各ボタンID別）
│   ├── ハイライトクラス（.np-*, .lc-*, .hs-*, .nt-*, .hp-*, .xw-*）
│   ├── サマリーエリア（#pair-summary, #lc-summary, #hs-summary など）
│   └── OCRデバッグセクション
│
├── <body>
│   ├── <h1>数独補助ツール</h1>
│   ├── .import-area（文字列入力エリア）
│   ├── #board（9×9グリッド、JSで生成）
│   ├── .controls（全ボタン群）
│   ├── #status（ステータスメッセージ）
│   ├── #pair-summary / #lc-summary / #hs-summary / #nt-summary / #hp-summary / #xw-summary
│   ├── #hint（ヒントテキスト）
│   └── #debug-section（OCRプレビュー・サムネイル一覧）
│       ├── #grid-preview（canvas: グリッド線プレビュー）
│       └── #debug-cells（切り出しサムネイル81枚）
│
└── <script>（インライン JS）
    ├── グローバル状態変数
    │   ├── excludedCandidates[9][9]（Set: ×除外管理）
    │   ├── activePairs / activeHS / activeNT / activeHP / activeXW / activeLC
    │   ├── NP_COLORS（Naked Pair の5色定義）
    │   └── BLOCK_LABEL[3][3]（ブロック名称: 左上〜右下）
    ├── 盤面生成（createBoard, createCell, applyBorderStyle）
    ├── 入力処理（handleCellInput, readBoard）
    ├── 候補計算（getCandidates, getEffectiveCandidates, renderCandidateSpans）
    ├── 候補表示（showCandidates, clearCandidates, toggleExcluded, updateSingleHighlights）
    ├── 確定ロジック（fillSingleRemaining, fillCell, autoFill）
    ├── 検索テクニック（Naked Pair → LC → Hidden Single → Naked Triple → Hidden Pair → X-Wing）
    ├── リセット・ステータス（resetBoard, showStatus）
    ├── 文字列入出力（parseAndLoadString, stringifyBoard, loadSample）
    ├── OCR（handleImageFile, runOCR, applyThreshold, autoDetectBorders, ...）
    └── イベントリスナー登録・初期化（最下部）
```

---

## 6. 重要な設計方針

- **単一ファイル**: HTML/CSS/JS すべてインライン。サーバー不要、ブラウザで直接開ける
- **フレームワークなし**: バニラJS のみ
- **`getEffectiveCandidates` が中心**: 全検索テクニックはこれを通す（×除外を自動反映）
- **`box-shadow: inset 0 0 0 2px` で枠**: `border` だとレイアウトがずれるため
- **`!important` でハイライト**: 複数クラスの競合を防ぐ
- **重複排除**: 各検索関数内で `Set<string>` のキーで同一結果の重複表示を防ぐ
- **クリア関数の統一**: 各テクニックに `clearXxxHighlights()` を用意し、`resetBoard()` と `applyThreshold()` の両方から呼ぶ

---

## 7. 今後追加できそうな機能のアイデア

### 検索テクニック（難易度順）

| テクニック | 難易度 | 概要 |
|---|---|---|
| Naked Quad（4国同盟） | ★★ | Naked Triple の4マス版。C(n,4) の組み合わせ探索 |
| Hidden Triple | ★★ | 3つの数字が同じ3マスにのみ存在 → 他候補除外 |
| Hidden Quad | ★★★ | Hidden Triple の4数字版 |
| Swordfish | ★★★ | X-Wing の3行版（3行×3列） |
| Jellyfish | ★★★ | X-Wing の4行版 |
| XY-Wing | ★★★★ | 3マスのピボット構造で候補を除外 |
| Skyscraper | ★★★ | 同一数字の片翼X-Wing変形 |
| BUG+1（Bivalue Universal Grave） | ★★★★ | 残り候補がほぼ2択の状態から一手確定 |

### UI・利便性改善

| アイデア | 概要 |
|---|---|
| 「全テクニックを順番に実行」ボタン | 簡単→難しい順に自動で試す |
| ステップ実行モード | 1つ確定するたびに候補を自動更新 |
| 矛盾検知 | 同じ行/列/ブロックに同じ数字が入ったら赤くエラー表示 |
| Undo / Redo | 確定操作の取り消し・やり直し |
| ハイライト同時表示 | 複数テクニックを同時に色分け表示 |
| 盤面の印刷 | CSSの `@media print` でボタンを非表示にして印刷 |
| 盤面の画像書き出し | canvas に描画してダウンロード |
| 難易度判定 | 必要なテクニックのレベルから問題難易度を表示 |
| ヒントモード | 「次に使えるテクニック」を1つだけ教える |

### OCR改善

| アイデア | 概要 |
|---|---|
| 手書き数字の対応 | Tesseract のモデル調整 or 別モデル |
| 複数画像の合成 | 傾き補正 + 複数枚から精度向上 |
| カメラ直接入力 | `getUserMedia` でリアルタイム撮影 |

---

## 8. GitHub Pages

- **公開ブランチ**: `main`（ルートの `index.html` を直接公開）
- **デプロイ方法**: `git push origin main` するだけで自動反映
- **URL**: https://pgatg82.github.io/sudoku-solver/

---

## 9. ローカル開発

```bash
# Python でローカルサーバー起動（OCR はローカルファイルアクセスが必要なため）
python -m http.server 8000 --bind 0.0.0.0

# ブラウザで開く
http://localhost:8000
```
