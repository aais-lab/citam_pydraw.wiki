
`rotate()` メソッドは、図形やテキストを指定した角度で回転させるために使用します。このメソッドは、`setRotationCenter()` メソッドで設定された基準点を中心に回転を行います。

## 使い方

```python
rotate(angle: int) # -> 'インスタンス自身'
```

**機能**: インスタンスを、`setRotationCenter()` で設定された回転の中心点を基準に回転させます。

**引数**:

| name | type | | 概要 |
|:------|:---|:----|:-----|
| angle | int | 必須 | 回転させる角度(度数法) |

* 度数法で指定してください。弧度法には対応していません。

**戻り値**: 回転が適用されたインスタンス自身。これにより、`rotate()` を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## 重要な注意点

- **回転の中心点**: `rotate()` メソッドは、必ず `setRotationCenter()` で設定された点を基準に動作します。`setRotationCenter()` が呼び出されていない場合、デフォルトの回転中心は `(0, 0)` となります。
- **画像の回転**: `Image` クラスでは、`rotate()` は内部的に回転角度を設定するだけで、実際の回転後の画像表示は **`show()` メソッド**が呼び出されたときに初めて行われます。

## `rotate()` メソッドを持つクラス

- **`Line` クラス**: 線の始点と終点を回転させます。
- **`Triangle` クラス**: 3つの頂点を回転させます。
- **`Rectangle` クラス**: 4つの頂点を回転させます。
- **`Quad` クラス**: 4つの頂点を回転させます。
- **`Ellipse` クラス**: 中心点を回転させ、それに合わせて楕円の位置を更新します。
  - 図形の角度に変化はなく、円上を周回するように回転します。
- **`Point` クラス**: 中心点を回転させ、それに合わせて点の位置を更新します。
- **`Text` クラス**: テキストの中心点を回転させ、位置を更新します。
  - 文字の角度に変化はなく、円上を周回するように回転します。
- **`Image` クラス**: 画像の回転角度を設定します。
  - 画像そのものの角度が変化し、表示位置は変化しません。

## Sample

以下のコードは、それぞれのクラスで30度回転させる例です。

```python
import citam_pydraw as mdl

# ウィンドウを作成
window = mdl.Window(600, 600)

# 描画と回転
# 線の回転
line = mdl.Line(50, 50, 150, 150)
line.setRotationCenter(100, 100).rotate(30)

# 三角形の回転
triangle = mdl.Triangle(300, 50, 350, 150, 250, 150)
triangle.setRotationCenter(300, 100).rotate(30)

# 長方形の回転
rectangle = mdl.Rectangle(50, 200, 100, 75)
rectangle.setRotationCenter(100, 237.5).rotate(30)

# 四角形の回転
quad = mdl.Quad(300, 200, 400, 225, 350, 300, 250, 275)
quad.setRotationCenter(325, 250).rotate(30)

# 楕円の回転
ellipse = mdl.Ellipse(100, 400, 150, 75)
ellipse.setRotationCenter(100, 400).rotate(30)

# 点の回転
point = mdl.Point(300, 400, 10)
point.setRotationCenter(300, 400).rotate(30)

# # テキストの回転
text = mdl.Text("Rotate me!", 500, 500)
text.setRotationCenter(500, 500).rotate(30)

# 画像の回転
try:
    image_obj = mdl.loadImage("sample.png")
    image_obj.rotate(30).show(500, 100)
except mdl.LoadingException as e:
    print(f"エラー: {e}")

# ウィンドウを表示
window.show()
```
<img width="712" height="740" alt="スクリーンショット 2025-09-17 19 30 01" src="https://github.com/user-attachments/assets/48a901a6-08cb-4dfb-84e6-5a7ba6de5022" />
