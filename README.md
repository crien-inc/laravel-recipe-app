# laravel-recipe-app

レシピ投稿アプリ（Sail / CRUD）

## 概要

このリポジトリは、Laravel を使った CRUD アプリケーション開発の基礎を身につけるための課題プロジェクト です。
PHPの基礎学習を終えた学習者が、

- Laravel（MVC）の基本構造
- データベースを使った CRUD 処理
- GitHub Issue / Pull Request を使った開発フロー

を実践的に学ぶことを目的としています。

## 技術スタック

- Laravel
- Laravel Sail（Docker）
- MySQL（Sail）
- Blade テンプレート
- Git / GitHub

※ JavaScript / CSS は使用しません。

## 前提条件

以下がインストールされていることを前提とします。

- Docker
- Docker Compose
- Git

## 開発環境のセットアップ

### 1. リポジトリを clone

```bash
git clone <このリポジトリのURL>
cd <リポジトリ名>
```

### 2. `.env` ファイルの作成

```bash
cp .env.example .env
```

※ 基本的に編集は不要です（Sail のデフォルト設定を使用します）。

### 3. 依存関係のインストール（Sail）

```bash
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$(pwd):/var/www/html" \
  -w /var/www/html \
  laravelsail/php82-composer:latest \
  composer install
```

### 4. Sail 起動

```bash
./vendor/bin/sail up -d
```

### 5. アプリケーションキー生成

```bash
./vendor/bin/sail artisan key:generate
```

### 6. マイグレーション実行

```bash
./vendor/bin/sail artisan migrate
```

### 7. Sail コマンドのエイリアス設定（推奨）

毎回 `./vendor/bin/sail` と入力するのは大変なので、
以下のエイリアス設定を行ってください。

```bash
alias sail='./vendor/bin/sail'
```

設定後、シェルを再読み込みします。

```bash
source ~/.zshrc
# または
source ~/.bashrc
```

以降、この README では `sail` コマンドを使用します。

### 8. ブラウザで確認

http://localhost

Laravel の画面が表示されれば、環境構築は完了です。

## 課題の進め方

### 基本ルール

- Issue 単位で作業を進めます
- Issue 1つにつき ブランチ1つ
- 作業完了後は Pull Request を作成 してください

### 開発フロー

1. Issue を確認する
2. Issue 用のブランチを作成する
3. 実装を行う
4. Pull Request を作成する
5. レビュー内容を確認し、必要に応じて修正する
6. Issue をクローズする

## 参考資料

プロジェクトに関する参考資料やドキュメントは `docs/` ディレクトリに配置されています。

- Pull Request の書き方など、開発に役立つ資料を確認できます
- 必要に応じて参照してください

## よく使う Sail コマンド

```bash
# Sail 起動
sail up -d

# Sail 停止
sail down

# マイグレーション
sail artisan migrate

# マイグレーション再実行
sail artisan migrate:fresh

# モデル作成
sail artisan make:model Recipe

# コントローラ作成
sail artisan make:controller RecipeController --resource

# ルート確認
sail artisan route:list

# tinker 起動
sail artisan tinker
```

## アプリ仕様（要点）

レシピの CRUD 機能を実装します

- 一覧表示
- 詳細表示
- 新規登録
- 編集
- 削除

- 認証機能は **実装しません**
- Blade テンプレートを使用します

## 修了条件

以下をすべて満たしていれば、本課題は **修了** です。

- すべての Issue がクローズされている
- CRUD が一通り動作する
- バリデーションが実装されている
- 指摘されたレビュー内容に対応できている

## 注意事項

- 完成度やデザイン性は重視しません
- エラーが出た場合は、エラーメッセージをよく読みましょう
- 分からない点は Issue / Pull Request のコメントや指示に従ってください
