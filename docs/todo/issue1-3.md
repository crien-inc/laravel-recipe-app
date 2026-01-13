# [Issue 1-3] ダミーデータ作成（Seeder）

## 目的

一覧・詳細画面確認用のデータを用意する。

## 作業内容

- [ ] Seeder 作成
  ```bash
  ./vendor/bin/sail artisan make:seeder RecipeSeeder
  ```
- [ ] ダミーデータ作成（5〜10件）
  Seederファイルにダミーデータを作成するコードを実装する。
- [ ] Seeder 実行
  ```bash
  ./vendor/bin/sail artisan db:seed
  ```
  ※ tinker を使って確認してもよい
  ```bash
  ./vendor/bin/sail artisan tinker
  ```

## 受け入れ条件

- [ ] recipes テーブルにデータが投入されている
