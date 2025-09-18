
`fill()` メソッドは、図形やテキストの塗りつぶし色を変更するために使用します。

このメソッドは、すべての図形クラスと `Text` クラスに共通して存在します。

## 使い方

```python
fill(color: str) # -> 'インスタンス自身'
```

**機能**: インスタンスの塗りつぶし色を指定された色に変更します。

**引数**:

| name | type | | 概要 |
|:------|:---|:----|:-----|
| color | str | 必須 | 色名もしくは16進数カラーコード |

* 色名（例：`"red"`、`"blue"`）または16進数カラーコード（例：`"#FF0000"`、`"#0000FF"`）の文字列を指定します
* `color`関数を使用することで`RGB`もしくは`HSV`で指定することもできます

**戻り値**: 色の変更が適用されたインスタンス自身。これにより、`fill()`を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## Sample
***
### 図形の塗りつぶし色を変更する

以下のコードは、長方形を作成し、その塗りつぶし色を緑色に変更する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 長方形を描画
rectangle = cd.Rectangle(100, 100, 200, 150)

# 塗りつぶし色を緑に変更し、輪郭線を青に変更するメソッドチェーンの例
rectangle.fill("green").outlineFill("blue")

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 17 17 48" src="https://github.com/user-attachments/assets/079f2b26-5d99-45f9-a762-d9be83c4b27f" />

***
### テキストの色を変更する

以下のコードは、テキストを作成し、その色を青に変更する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# テキストを描画
text = cd.Text("Hello, World!", 250, 250)

# 色を青に変更
text.fill("blue")

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 17 18 09" src="https://github.com/user-attachments/assets/8a80e448-ae9f-4eed-a294-913082e2a5e0" />

## エラーについて
`fill()` メソッドは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | カラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
