# hathaway-web

アニメシーンのソースファイルから **dual light/dark mode HTML レビューページ** を生成する Claude Code スキル。

機動戦士ガンダム 閃光のハサウェイ EP001「apart」で確立したデザインシステムをベースに、
任意のシーンディレクトリに対して同じデザインの `index_new.html` を生成する。

## デザインシステム

| モード | 特徴 |
|--------|------|
| Light | ドットグリッド背景、パステルblob、Google Blue (#1A73E8)、スポットライトhover |
| Dark | near-black (#010103)、Canvas particle mesh、Cyan (#00d4e8)、デュアルカーソル、glassmorphism |

- テーマ切替は `localStorage` に永続化
- モード別画像: `logo-light/dark`、`title-light/dark`
- 固定ナビ: Overview / Analysis / Scenes / Topics / Q&A

## 必要なソースファイル

```
[scene]/
├── mov.json       タイムコード・話者データ
├── plot.md        登場人物・物語展開
├── topics.md      注目トピック5件
├── Q&A.md         Q&Aナレッジベース
└── images/        scene_01〜10.jpg、relationship.png、story.png 等
```

## インストール

```bash
# Claude Code のスキルとして登録（~/.claude/skills/ 以下に配置）
cp -r hathaway-web ~/.claude/skills/
```

## 使い方

Claude Code で以下のように依頼するとスキルが自動起動する：

```
bpart/ の HTML レビューページを作って
index_new.html を再生成して
ep002/apart/ のウェブレビューを作成してください
```

## ライセンス

MIT
