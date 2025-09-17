
`outlineFill()` メソッドは、図形の輪郭線の色を変更するために使用します。

このメソッドは、輪郭線を持つすべての図形クラス（`Line`および`Point`クラスを除く）に共通して存在します。

## 使い方

```python
outlineFill(color: str) # -> 'インスタンス自身'
```

**機能**: インスタンスの輪郭線の色を指定された色に変更します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| color | str | 必須 | 色名もしくは16進数カラーコード |

* 色名（例：`"red"`、`"blue"`）または16進数カラーコード（例：`"#FF0000"`、`"#0000FF"`）の文字列を指定します
* `color`関数を使用することで`RGB`もしくは`HSV`で指定することもできます

**戻り値**: 変更が適用されたインスタンス自身。これにより、`outlineFill()`を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## エラーについて

`outlineFill()` メソッドは、以下の条件でエラーを発生させます。

**`NotFoundFunction`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `PointでoutlineFill関数は使用できません` | 点は輪郭線を持たないため、`outlineFill()`メソッドは使用できません。 | 代わりに `fill()` や `noFill()` を使用して、点の色を変更してください。 |
| `LineでoutlineFill関数は使用できません` | 線は輪郭線を持たないため、`outlineFill()`メソッドは使用できません。 | 代わりに `fill()` や `noFill()` を使用して、線の色を変更してください。 |

## Sample

以下のコードは、長方形を作成し、その輪郭線の色を赤色に変更する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 長方形を描画
rectangle = cd.Rectangle(100, 100, 200, 150)

# 輪郭線の色を赤に変更し、太さを3に変更するメソッドチェーンの例
rectangle.outlineFill("red").outlineWidth(3)

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 17 37 54" src="https://github.com/user-attachments/assets/c1e32cd2-fc4e-4b3e-b0c4-9ed49eee6b89" />
