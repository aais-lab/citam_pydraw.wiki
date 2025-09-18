
`Point` クラスは、単一の点を描画するためのクラスです。点はごく小さな円として描画され、その位置とサイズ、色を管理できます。

## 初期設定（インスタンスの作成）

```python
Point(x: int|float, y: int|float, size: int|float)
```
**機能**: 指定した座標に点を描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 点を描画したいx座標 |  |
| y | int, float | 必須 | 点を描画したいy座標 |  |
| size | int, float | 必須 | 点の大きさ |  |

**戻り値**: `Point` オブジェクト

## 利用可能なメソッド
`Point` クラスは、基底クラスである `Figure` クラスのメソッドを継承しています。
***
### `fill(color: str)`
```python
point.fill(color: str) # -> 'Point'
```

  - **機能**: 点の塗りつぶし色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Point` オブジェクト自身
***
### `noFill()`
```python
point.noFill() # -> 'Point'
```

  - **機能**: 点の塗りつぶしを解除します
  - **引数**: なし
  - **戻り値**: `Point` オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
```python
point.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Point'
```

  - **機能**: 回転の基準点を設定します
  - **引数**:
      - `base_x` (`int` または `float`): 新しい回転基準点のX座標
      - `base_y` (`int` または `float`): 新しい回転基準点のY座標
  - **戻り値**: `Point` オブジェクト自身
***
### `rotate(angle: int) `
```python
point.rotate(angle: int) # -> 'Point'
```

  - **機能**: 設定された回転の中心点に対して、点を回転させます
  - **引数**:
      - `angle` (`int`): 回転させる角度（度数法）
  - **戻り値**: `Point` オブジェクト自身
***
### `getInfo()`
```python
point.getInfo() # -> dict
```

  - **機能**: 点の現在の設定情報を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: 点の情報を格納した`dict`
***
### `delete()`
```python
point.delete() # -> None
```

  - **機能**: キャンバスから点を削除します
  - **引数**: なし
  - **戻り値**: なし

## エラーについて

`Point` クラスは、`Figure` クラスのメソッドをオーバーライドし、呼び出すとエラーを発生させます。

**`NotFoundFunction`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `PointでoutlineFill関数は使用できません` | 点は輪郭線を持たないため、`outlineFill()`、`noOutline()`、`outlineWidth()` メソッドは使用できません。これらのメソッドを呼び出すと、このエラーが送出されます。 | これらのメソッドは `Point` クラスでは利用できません。代わりに `fill()` や `noFill()` を使用して、点の色を変更してください。 |

## Sample

```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
print(point.getInfo())
# -> {'Object': 'Point', 'FillColor': 'black', 'OutlineFill': '', 'OutlineWidth': 1, 'RotationCenter': {'x': 0, 'y': 0}, 'CenterPoint': {'x': 100, 'y': 100}, 'Size': 5}

point.fill("red")
point.setRotationCenter(200, 200)
point.rotate(30)
print(point.getInfo())
# -> {'Object': 'Point', 'FillColor': 'red', 'OutlineFill': '', 'OutlineWidth': 1, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 163.39745962155612, 'y': 63.39745962155612}, 'Size': 5}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 19 45 11" src="https://github.com/user-attachments/assets/d044b420-f831-4f36-9e13-02232c8f4b4a" />

## エラーについて
`Point` クラスは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
