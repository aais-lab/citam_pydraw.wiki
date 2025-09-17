
`outlineWidth()` メソッドは、図形の輪郭線の太さを変更するために使われます。

このメソッドは、`Line`および`Point`クラスを除く、輪郭線を持つすべての図形クラスに共通して存在します。

## 使い方

```python
outlineWidth(width: int) # -> 'インスタンス自身'
```

**機能**: インスタンスの輪郭線の太さを指定した値に変更します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| width | int | 必須 | 輪郭線の太さ(ピクセル単位) |

**戻り値**: 変更が適用されたインスタンス自身。これにより、`outlineWidth()`を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## エラーについて

`outlineWidth()` メソッドは、以下の条件でエラーを発生させます。

**`NotFoundFunction`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `PointでoutlineWidth関数は使用できません` | 点は輪郭線を持たないため、`noOutline()`メソッドは使用できません。 | `Point`クラスは太さの変更には対応していません。 |
| `LineでoutlineWidth関数は使用できません` | 線は輪郭線を持たないため、`noOutline()`メソッドは使用できません。 | `Line`クラスでは`lineWeight()`メソッドを使用して線の太さを変更してください。 |

## Sample

以下のコードは、長方形を作成し、その輪郭線の太さを3ピクセルに変更する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 長方形を描画
rectangle = cd.Rectangle(100, 100, 200, 150)

# 塗りつぶし色を青にし、輪郭線の太さを3に変更するメソッドチェーンの例
rectangle.fill("blue").outlineWidth(3)

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 18 00 31" src="https://github.com/user-attachments/assets/bace6333-b876-4e55-8587-14df46382daa" />
