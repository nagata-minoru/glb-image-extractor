# GLB Image Extractor

GLB Image Extractor は、GLB（GL Transmission Format Binary）ファイルからテクスチャ画像を抽出し、修正して再度GLBファイルを生成するWeb アプリケーションです。このアプリケーションは React、TypeScript、Vite、Bootstrap 5 を使用して構築されています。

## 特徴

- GLBファイルのアップロードと処理
- 抽出されたテクスチャ画像の表示
- テクスチャ画像のサイズ調整機能
- 修正したテクスチャで新しいGLBファイルを生成
- 軽量で使いやすいインターフェース
- 淡い黄色を基調とした柔らかいデザイン

## 使用技術

- React
- TypeScript
- Vite
- Bootstrap 5
- [GLTF/GLB Utility](https://github.com/code4fukui/GLTF) by code4fukui

## セットアップ

1. リポジトリをクローンします：

```bash
git clone https://github.com/nagata-minoru/glb-image-extractor.git
cd glb-image-extractor
```

2. 依存関係をインストールします：

```bash
npm install
```

3. 開発サーバーを起動します：

```bash
npm run dev
```

4. ブラウザで `http://localhost:5173` を開きます。

## テスト

テストには [Vitest](https://vitest.dev/) を使っています。次の 2 種類があります。

- **単体テスト**（プロジェクト名 `unit`）
  - 対象: `src/**/*.test.{ts,tsx}`（`*.browser.test.*` を除く）
  - 環境: jsdom
  - 内容: GLB の処理をモックして、コンポーネントごとの動きを確かめる
- **ブラウザテスト**（プロジェクト名 `browser`）
  - 対象: `src/**/*.browser.test.{ts,tsx}`
  - 環境: Playwright で動かす Chromium
  - 内容: 外部の GLTF ライブラリと canvas を本物のブラウザで動かして確かめる

### 実行方法

```bash
# すべてのテストを実行する
npm test

# 単体テストだけを実行する
npm run test:unit

# ブラウザテストだけを実行する
npm run test:browser
```

### ブラウザテストの準備

初回と Playwright の更新後は、テスト用の Chromium を入れてください。

```bash
npx playwright install chromium
```

ブラウザテストは GLTF ライブラリをネットから読み込むので、インターネットにつながった環境で実行してください。
読み込み元は `https://code4fukui.github.io/GLTF/` です。

### lint

```bash
npm run lint
```

GitHub Actions でも、プッシュとプルリクエストのたびに lint・ビルド・テストを実行しています。

## 使用方法

1. アプリケーションのメイン画面で「ファイルを選択」ボタンをクリックします。
2. GLBファイルを選択してアップロードします。
3. アプリケーションがファイルを処理し、抽出されたテクスチャ画像を表示します。
4. スライダーを使用してテクスチャ画像のサイズを調整します。
5. 「GLBファイルを再生成」ボタンをクリックして、修正したテクスチャを含む新しいGLBファイルを生成し、ダウンロードします。

## 注意事項

- このアプリケーションは、GLBファイル内の最初のテクスチャ画像のみを抽出します。
- 大きなファイルの処理には時間がかかる場合があります。
- すべてのGLBファイルにテクスチャ画像が含まれているわけではありません。

## 今後の改善点

- 複数のテクスチャ画像の抽出と表示
- 抽出した画像のダウンロード機能
- ドラッグアンドドロップでのファイルアップロード
- エラーハンドリングの改善

## ライセンス

このプロジェクトは [MIT ライセンス](LICENSE) の下で公開されています。

## 謝辞

このプロジェクトは [code4fukui](https://github.com/code4fukui) の GLTF/GLB ユーティリティを使用しています。
