# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

テトリスのWebゲームアプリ。ブラウザ上で動作するクラシックなテトリスゲーム。

## Tech Stack

- HTML5, CSS3, JavaScript (ES6+)
- Canvas API for rendering
- No build tools (vanilla JS)

## Development

ビルドツールなし。ブラウザで`index.html`を直接開いて動作確認。

```bash
# ローカルサーバーで確認する場合
python3 -m http.server 8000
# または
npx serve .
```

## Architecture

予定されるファイル構成:
- `index.html` - エントリーポイント
- `style.css` - スタイル定義
- `game.js` - ゲームロジック全体

## Game Specifications

- フィールド: 10x20マス
- テトリミノ: I, O, T, S, Z, J, L（7種類）
- 操作: 左右移動、回転、ソフトドロップ、ハードドロップ、一時停止

詳細な仕様は `docs/sow.md` を参照。
