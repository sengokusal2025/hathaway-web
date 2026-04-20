---
name: hathaway-web
description: >
  アニメシーンのソースファイル（mov.json / plot.md / topics.md / Q&A.md / images/）から
  dual light/dark mode の HTML レビューページ（index_new.html）を生成・再生成するスキル。
  「web reviewを作って」「index_new.htmlを生成/更新して」「HTMLレビューページを作って」
  「bpartのHTMLを作って」「レビューサイトを作って」など、HTMLレビューの生成・再生成・
  更新・改修を求める依頼では必ずこのスキルを使うこと。シーンディレクトリのパスを指定
  するだけで動作する。apart/ ディレクトリ以外の新規シーンにも同じデザインで展開できる。
---

# hathaway-web スキル

シーンディレクトリのソースファイルを読み込み、デュアルライト/ダークモードの
HTML レビューページ（`index_new.html`）を生成する。

正規テンプレートは `apart/index_new.html`。そこからデザイン（CSS/JS）を継承し、
コンテンツのみを差し替えて出力する。

---

## デザインシステム早見表

| 項目 | Light Mode | Dark Mode |
|------|-----------|-----------|
| `--bg-base` | `#FFFFFF` | `#010103` |
| `--accent-primary` | `#1A73E8` | `#00d4e8` |
| `--accent-secondary` | `#E91E63` | `#e8006a` |
| `--accent-tertiary` | `#6200EE` | `#7c3aed` |
| 背景 | ドットグリッド + パステルblob | Canvas particle mesh（90点、マウス反発） |
| カーソル | `#cursor-glow`（円形グロー） | `#cursor-orb`（遅延追従）+ `#cursor-dot`（精密点） |
| カード | スポットライトhovereEffect（`--mx/--my/--mo`） | glassmorphism + 内側ボーダー |

### Blob（Dark Mode）
```css
[data-theme="dark"] .blob { opacity:0.65; }
[data-theme="dark"] .blob-1 { background:#0d0320; }
[data-theme="dark"] .blob-2 { background:#001a20; }
[data-theme="dark"] .blob-3 { background:#1a0010; }
```

### モード別画像クラス
```css
.logo-dark  { display:none; }
.title-dark { display:none; }
[data-theme="dark"] .logo-light  { display:none; }
[data-theme="dark"] .logo-dark   { display:block; }
[data-theme="dark"] .title-light { display:none; }
[data-theme="dark"] .title-dark  { display:block; }
```

---

## ページセクション構成

| セクション | `id` | 主要 HTML 構造 |
|-----------|------|----------------|
| Hero | — | `.hero-bg-img` / `.hero-overlay` / `.hero-title-img`（2枚） |
| Overview | `#overview` | `.glass-panel` › meta-row + p + `.char-grid`（3枚）+ blockquote |
| Diagrams | `#diagrams` | `.diagram-grid`（2列）› `.diagram-card`×2（lightbox対応） |
| Scene Sequence | `#scenes` | `.scene-sequence` › `.scene-block`×10（奇数=画像左、偶数=画像右） |
| Topics | `#topics` | `.topics-grid`（2列）› `.topic-card`×4 + `.topic-card.wide`×1 |
| Q&A | `#qa` | `.qa-list` › `.qa-item`（アコーディオン） |

固定ナビのリンク: `#overview` / `#diagrams` / `#scenes` / `#topics` / `#qa`

---

## 生成手順

### Step 1: ソースファイルを読み込む

対象シーンディレクトリ（例: `bpart/`）の以下を **Read ツール** で読み込む。

| ファイル | 読み取る情報 |
|---------|-------------|
| `mov.json` | 最初と最後の `start_time` でTCレンジを確認、話者名一覧 |
| `plot.md` | タイトル・舞台設定・主要3人物（名前/属性/説明）・物語6幕 |
| `topics.md` | 5トピック（番号/サブタイトル/タイトル/本文） |
| `Q&A.md` | 全Q&Aペア（質問/回答） |
| `images/` | `ls` で存在する画像ファイルを確認 |

### Step 2: テンプレートを継承する

`apart/index_new.html` を Read し、**CSS変数・アニメーション定義・JavaScriptブロックを丸ごとコピー**する。以降のステップではコンテンツ部分のみ差し替える。

### Step 3: Hero を差し替える

```html
<!-- Light mode背景 -->
background:url('images/topL.jpg')   ← 存在しなければ images/scene_01.jpg

<!-- Dark mode背景 -->
background:url('images/top.jpg')    ← 存在しなければ images/scene_06.jpg

<!-- タイトル画像（2枚構成） -->
<img class="title-light" src="images/title.png"  alt="...">
<img class="title-dark"  src="images/titleD.png" alt="...">
← titleD.png が存在しなければ両方 images/title.png

<!-- リードテキスト -->
<p class="lead">舞台設定を1〜2文で表現</p>
```

### Step 4: Overview を差し替える

```html
<!-- meta-row バッジ -->
<span class="meta-badge"><i class="fa-solid fa-calendar-days"></i> UC XXXX.M.D</span>
<span class="meta-badge"><i class="fa-solid fa-clock"></i> TC XX:XX – XX:XX</span>
<span class="meta-badge"><i class="fa-solid fa-rocket"></i> 舞台（場所・状況）</span>
<span class="meta-badge m"><i class="fa-solid fa-music"></i> テーマ曲名</span>

<!-- char-grid: 主要3人物 -->
<div class="char-card">
  <div class="char-role [hl/hl-m/hl-v]">役割 · 属性</div>
  <div class="char-name [hl/hl-m/hl-v]">人物名</div>
  <div class="char-desc">説明（2〜3文）</div>
</div>
```

色クラスの使い分け: 主人公=`hl`（青）、女性キャスト/触媒=`hl-m`（マゼンタ）、軍/追跡者=`hl-v`（紫）

### Step 5: Scene Sequence を差し替える

10シーン分を生成。奇数シーンは `reveal-l` / `reveal-r`、偶数シーンは `reveal-r` / `reveal-l` の順。

```html
<article class="scene-block">
  <div class="scene-img reveal-[l/r]">
    <div class="scene-num">NN</div>
    <img src="images/scene_NN.jpg" alt="Scene NN" loading="lazy">
  </div>
  <div class="scene-info reveal-[r/l]">
    <h3 [class="hl-m" 必要なら]>シーンタイトル</h3>
    <p>説明文（3〜5文）</p>
    <blockquote>「台詞」<span class="speaker">話者名</span></blockquote>
  </div>
</article>
```

`scene_01.jpg`〜`scene_10.jpg` が存在しない場合はフォールバック不要（`loading="lazy"` のため）。

### Step 6: Topics を差し替える

```html
<div class="topic-card [wide 5枚目のみ]">
  <div class="topic-num">0N</div>
  <div class="topic-subtitle">サブタイトル（短い分類語）</div>
  <div class="topic-title">トピックタイトル</div>
  <p class="topic-body">本文（3〜5文）</p>
</div>
```

### Step 7: Q&A を差し替える

```html
<div class="qa-item">
  <div class="qa-question">
    <span>QN. 質問文</span>
    <div class="qa-icon"><i class="fa-solid fa-plus"></i></div>
  </div>
  <div class="qa-answer">回答文</div>
</div>
```

### Step 8: ナビ・フッターを差し替える

```html
<!-- ナビロゴ（2枚構成） -->
<img class="logo-light" src="images/logoL.png" alt="...">
<img class="logo-dark"  src="images/logo.png"  alt="...">
← logoL.png が存在しなければ両方 images/logo.png

<!-- フッター -->
<p class="footer-sub">EP00X [シーン名] — Review / UC XXXX.M.D</p>
```

### Step 9: 出力

生成した HTML を `[対象ディレクトリ]/index_new.html` に **Write ツール** で書き込む。

---

## JavaScript 変更禁止リスト

以下のブロックは `apart/index_new.html` からそのままコピーし、**一切変更しない**。

- Canvas particle mesh（`tickCanvas` 関数、90点・CONNECT=140・REPEL=120）
- Theme toggle（`localStorage` キー: `hathaway-theme`）
- Cursor logic（`cursor-glow` / `cursor-orb` / `cursor-dot`）
- Spotlight effect（`--mx` / `--my` / `--mo` CSS変数）
- Scroll reveal（`IntersectionObserver`、`.reveal/.reveal-l/.reveal-r/.stagger`）
- Lightbox（`.diagram-card[data-lb-src]`）
- Q&A accordion（`.qa-question` click）
- Chatbot（`CONTEXT` 文字列のみ変更可）

Chatbot の `CONTEXT` 文字列は対象シーンの内容に書き換えてよい。

---

## 注意事項

- `<html data-theme="light">` はデフォルト属性として必ず維持する
- `localStorage` キー `hathaway-theme` は全シーン共通（意図的な設計）
- `.topic-card.wide` は必ず5枚目（最後）のカードにのみ付与する
- 画像が `ls` で確認できない場合もパスは記述する（存在確認は行わない）
- Diagrams セクションの画像は常に `images/relationship.png` と `images/story.png`
