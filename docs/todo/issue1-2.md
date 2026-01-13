# [Issue 1-2] Recipe モデル作成

## 目的

Eloquent を使って recipes テーブルを操作できるようにする。

## 作業内容

- [ ] モデル作成
  ```bash
  ./vendor/bin/sail artisan make:model Recipe
  ```
- [ ] $fillable または $guarded を設定
  モデルに`$fillable`または`$guarded`プロパティを設定する。

## 受け入れ条件

- [ ] Controller から Recipe モデルが使用できる
