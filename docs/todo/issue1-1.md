# [Issue 1-1] recipes テーブル作成（migration）

## 目的

レシピ情報を保存するテーブルを作成する。

## 作業内容

- [ ] migration 作成
  ```bash
  ./vendor/bin/sail artisan make:migration create_recipes_table
  ```
- [ ] カラム定義
  - `title`（string）
  - `description`（text, nullable）
  - `ingredients`（text）
  - `steps`（text）
  - `timestamps`
- [ ] migration 実行
  ```bash
  ./vendor/bin/sail artisan migrate
  ```

## 受け入れ条件

- [ ] recipes テーブルが作成されている
