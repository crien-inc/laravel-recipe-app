# [Issue 3-1] レシピ一覧画面

## 目的

レシピを一覧表示する。

## 作業内容

- [ ] Controller 実装
  ```bash
  ./vendor/bin/sail artisan make:controller RecipeController --resource
  ```
- [ ] index メソッド実装
  `RecipeController`の`index`メソッドを実装する。
- [ ] recipes/index.blade.php 作成
  レシピ一覧を表示するBladeテンプレートを作成する。

## 受け入れ条件

- [ ] レシピ一覧が表示される
- [ ] 詳細画面へ遷移できる
