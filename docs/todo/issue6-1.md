# [Issue 6-1] 削除処理

## 目的

レシピを削除できるようにする。

## 作業内容

- [ ] 削除ボタン作成（method spoofing）
  Bladeテンプレートに削除ボタンを作成し、`DELETE`メソッドを使用する。
- [ ] destroy メソッド実装
  `RecipeController`の`destroy`メソッドを実装する。

## 受け入れ条件

- [ ] レシピが DB から削除される
- [ ] 削除後に一覧へ戻る
