# [Issue 2-1] CRUD 用ルーティング設定

## 目的

CRUD に必要なルートを定義する。

## 作業内容

- [ ] resource ルートを設定
  `routes/web.php`に以下を追加：
  ```php
  Route::resource('recipes', RecipeController::class);
  ```
- [ ] ルート確認
  ```bash
  ./vendor/bin/sail artisan route:list
  ```

## 受け入れ条件

- [ ] CRUD 用ルートが一覧表示される
