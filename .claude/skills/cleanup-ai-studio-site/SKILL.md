---
name: cleanup-ai-studio-site
description: Google AI Studioで生成されたWebサイトをデプロイ前にクリーンアップする。Tailwind CDN→npm移行、Unsplash画像のローカル化、不要フォント削除、GEMINI API参照の除去、robots.txt追加、Preact移行(オプション)を実行する。
disable-model-invocation: true
---

# Google AI Studio サイト デプロイ前クリーンアップ

Google AI Studioで生成されたWebサイトを本番デプロイに適した状態にクリーンアップするスキル。

## 実行手順

以下のステップを順番に実行する。各ステップの前に現在の状態を確認し、該当しない場合はスキップする。
引数 `$ARGUMENTS` が渡された場合、対象ディレクトリとして使用する。渡されない場合はカレントディレクトリを対象とする。

**重要**: 各ステップの実行前にユーザーに確認を取ること。一括で全て実行しない。

---

### Step 1: 現状把握

まず対象プロジェクトの構成を把握する:

1. `package.json` の有無と内容を確認
2. `index.html` を読み、CDN読み込み（Tailwind、フォント、その他）を特定
3. HTMLとJSファイル内の画像URLを検索（特に `unsplash.com` のURL）
4. `GEMINI_API` や `generativelanguage.googleapis.com` などのAPI参照を検索
5. フォントファイル（`.woff`, `.woff2`, `.ttf`, `.otf`）の存在を確認
6. `robots.txt` の有無を確認

把握した内容をユーザーに報告し、実行するステップの一覧を提示する。

---

### Step 2: Tailwind CSS — CDN から npm パッケージへの移行

**検出条件**: `index.html` に `cdn.tailwindcss.com` または `tailwindcss` CDNスクリプトタグが含まれる場合

**実行内容**:

1. CDNスクリプトタグを `index.html` から削除
2. Viteがまだ導入されていない場合:
   - `npm install -D vite` を実行
   - `vite.config.js` を作成
3. Tailwind CSS v4 をインストール:
   ```bash
   npm install -D tailwindcss @tailwindcss/vite
   ```
4. `vite.config.js` に Tailwind プラグインを追加:
   ```js
   import tailwindcss from '@tailwindcss/vite'
   import { defineConfig } from 'vite'

   export default defineConfig({
     plugins: [
       tailwindcss(),
     ],
   })
   ```
5. メインCSSファイル（`style.css` や `index.css`）の先頭に以下を追加:
   ```css
   @import "tailwindcss";
   ```
6. `index.html` でCSSファイルを読み込む（まだの場合）
7. CDNの `<script>` タグ内にカスタムテーマ設定がある場合:
   - その内容を Tailwind v4 の `@theme` ディレクティブ形式に変換してCSSファイルに移す
8. `package.json` の `scripts` に以下を追加（なければ）:
   ```json
   {
     "dev": "vite",
     "build": "vite build",
     "preview": "vite preview"
   }
   ```
9. `npm run dev` で動作確認

**注意事項**:
- Tailwind CDN の `<script>` タグ内に `tailwind.config` が定義されている場合、カスタムカラー等をCSS `@theme` に移行する
- Tailwind v3 の `@apply` や設定ファイル形式は v4 形式に変換する

---

### Step 3: Unsplash 画像のローカル配信への切り替え

**検出条件**: HTML/JS/CSS内に `images.unsplash.com` のURLが含まれる場合

**実行内容**:

1. すべてのUnsplash画像URLを一覧化する
2. `public/images/` ディレクトリを作成
3. 各画像を `curl` でダウンロード:
   ```bash
   curl -L -o public/images/hero.jpg "https://images.unsplash.com/photo-xxx?w=1200"
   ```
   - ファイル名は用途がわかる名前にする（例: `hero.jpg`, `feature-1.jpg`）
   - 適切なサイズパラメータ（`w=1200` 等）を維持してダウンロード
4. HTML/JS/CSS内のUnsplash URLをローカルパスに置換:
   ```
   https://images.unsplash.com/photo-xxx → /images/hero.jpg
   ```
5. 画像が正しく表示されることを確認

**注意事項**:
- Unsplash URLのクエリパラメータ（`w=`, `h=`, `fit=`等）を確認し、適切なサイズでダウンロード
- 画像が多い場合はユーザーに一覧を見せて確認を取る

---

### Step 4: 不要なフォントファイルの削除

**検出条件**: プロジェクト内にフォントファイル（`.woff`, `.woff2`, `.ttf`, `.otf`）が存在するか、または `index.html` に使用されていないGoogle Fontsの `<link>` タグがある場合

**実行内容**:

1. プロジェクト内のフォントファイルを一覧化
2. CSS/HTMLでの参照状況を確認
3. 参照されていないフォントファイルを特定してユーザーに報告
4. 承認を得てから削除
5. Google Fontsの `<link>` タグで実際に使用されていないものがあれば削除を提案

**注意事項**:
- フォントファイルの削除前に必ずユーザー確認を取る
- `@font-face` での参照も確認する

---

### Step 5: GEMINI API 参照の削除

**検出条件**: コード内に `GEMINI_API`, `gemini`, `generativelanguage.googleapis.com`, `AIzaSy` などの参照がある場合

**実行内容**:

1. 以下のパターンでプロジェクト全体を検索:
   - `GEMINI_API`
   - `generativelanguage.googleapis.com`
   - `AIzaSy` (Google APIキーのプレフィックス)
   - `gemini-pro`, `gemini-1.5`
   - `@google/generative-ai`
2. 検出箇所をユーザーに報告
3. API呼び出しコードを削除または無効化:
   - API関連の関数・変数を削除
   - `package.json` から `@google/generative-ai` 等の依存を削除
   - `.env` ファイルからAPIキーを削除
4. API機能に依存していたUI部分がある場合、静的コンテンツに置換するかユーザーに確認

**注意事項**:
- APIキーが `.env` に含まれる場合、`.gitignore` に `.env` が含まれているか確認
- APIキーがハードコードされていた場合、git履歴にも残っている可能性をユーザーに警告

---

### Step 6: robots.txt の追加

**検出条件**: `public/robots.txt`（または `robots.txt`）が存在しない場合

**実行内容**:

1. プロジェクトの公開ディレクトリ（`public/` または ルート）に `robots.txt` を作成:
   ```
   User-agent: *
   Allow: /

   Sitemap: https://example.com/sitemap.xml
   ```
2. ユーザーにサイトのドメインを確認し、Sitemap URLを更新
3. クロールを除外したいパスがあるか確認

---

### Step 7: Preact への移行（オプション）

**このステップはユーザーに実行するか確認してから行う。**

**検出条件**: `react` / `react-dom` が使われているプロジェクトで、ユーザーがバンドルサイズ削減を希望する場合

**実行内容**:

1. React の使用状況を確認（hooks、コンテキスト、外部ライブラリの互換性）
2. Preact をインストール:
   ```bash
   npm install preact
   npm uninstall react react-dom
   ```
3. `vite.config.js` に Preact プラグインを設定:
   ```bash
   npm install -D @preact/preset-vite
   ```
   ```js
   import preact from '@preact/preset-vite'

   export default defineConfig({
     plugins: [
       preact(),
       tailwindcss(),
     ],
   })
   ```
4. `tsconfig.json` を更新（TypeScript使用時）:
   ```json
   {
     "compilerOptions": {
       "jsx": "react-jsx",
       "jsxImportSource": "preact",
       "paths": {
         "react": ["./node_modules/preact/compat/"],
         "react-dom": ["./node_modules/preact/compat/"]
       }
     }
   }
   ```
5. import文を更新:
   - `import { useState } from 'react'` → `import { useState } from 'preact/hooks'`
   - `import { render } from 'react-dom'` → `import { render } from 'preact'`
   - または `preact/compat` エイリアスを使用してimportはそのまま維持
6. ビルドして動作確認

**注意事項**:
- Preact は React の軽量代替だが、100%互換ではない
- `React.lazy`、`Suspense`、`useId` など一部のAPIは制限がある
- 外部ライブラリが React に強く依存している場合は移行を慎重に判断
- `preact/compat` を使えば多くの場合、import変更なしで動作する

---

## 完了後の確認

すべてのステップ完了後:

1. `npm run build` でビルドが通ることを確認
2. `npm run preview` でプレビューし、見た目・動作に問題がないことを確認
3. 変更の要約をユーザーに報告
