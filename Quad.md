
`Quad` クラスは、4つの頂点を持つ四角形（四辺形）を描画・操作するためのクラスです。`Figure` クラスを継承しており、基本的な図形操作（塗りつぶし、輪郭線の設定、回転など）が可能です。

## 初期設定（インスタンスの作成）

```python
Quad(x1: int|float, y1: int|float, x2: int|float, y2: int|float, x3: int|float, y3: int|float, x4: int|float, y4: int|float) # -> 'Quad'
```

**機能**: 4つの頂点の座標を指定して四角形を描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x1 | int, float | 必須 | 頂点1のx座標 |  |
| y1 | int, float | 必須 | 頂点1のy座標 |  |
| x2 | int, float | 必須 | 頂点2のx座標 |  |
| y2 | int, float | 必須 | 頂点2のy座標 |  |
| x3 | int, float | 必須 | 頂点3のx座標 |  |
| y3 | int, float | 必須 | 頂点3のy座標 |  |
| x4 | int, float | 必須 | 頂点4のx座標 |  |
| y4 | int, float | 必須 | 頂点4のy座標 |  |

- `x1`, `y1` (`int` または `float`): 1つ目の頂点の座標
- `x2`, `y2` (`int` または `float`): 2つ目の頂点の座標
- `x3`, `y3` (`int` または `float`): 3つ目の頂点の座標
- `x4`, `y4` (`int` または `float`): 4つ目の頂点の座標

**戻り値**: 新しい`Quad`オブジェクト

## 利用可能なメソッド

`Quad` クラスは、`Figure` クラスのメソッドを継承し、さらに独自のメソッドも持ちます。
***
### `fill(color: str)`
```python
quad.fill(color: str) # -> 'Quad'
```

  - **機能**: 四角形の塗りつぶし色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Quad`オブジェクト自身
***
### `noFill()`
```python
quad.noFill() # -> 'Quad'
```

  - **機能**: 四角形の塗りつぶしを解除します
  - **引数**: なし
  - **戻り値**: `Quad`オブジェクト自身
***
### `outlineFill(color: str)`
```python
quad.outlineFill(color: str) # -> 'Quad'
```

  - **機能**: 四角形の輪郭線の色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Quad`オブジェクト自身
***
### `noOutline()`
```python
quad.noOutline() # -> 'Quad'
```

  - **機能**: 四角形の輪郭線を非表示にします
  - **引数**: なし
  - **戻り値**: `Quad`オブジェクト自身
***
### `outlineWidth(width: int)`
```python
quad.outlineWidth(width: int) # -> 'Quad'
```

  - **機能**: 四角形の輪郭線の太さを変更します
  - **引数**:
      - `width` (`int`): 設定したい太さ（ピクセル単位）
  - **戻り値**: `Quad`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
quad.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Quad'
```

  - **機能**: 回転の基準点を設定します
  - **引数**:
      - `base_x` (`int` または `float`): 新しい回転基準点のX座標
      - `base_y` (`int` または `float`): 新しい回転基準点のY座標
  - **戻り値**: `Quad`オブジェクト自身
***
### `rotate(angle: int)`
```python
quad.rotate(angle: int) # -> 'Quad'
```

  - **機能**: 設定された回転の中心点に対して、四角形を回転させます
  - **引数**:
      - `angle` (`int`): 回転させる角度（度数法）
  - **戻り値**: `Quad`オブジェクト自身
***
### `getInfo()`
```python
quad.getInfo() # -> dict
```

  - **機能**: 四角形の現在の設定情報（各頂点の座標、色など）を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: 四角形の情報を格納した`dict`
***
### `delete()`
```python
quad.delete() # -> None
```

  - **機能**: キャンバスから四角形を削除します
  - **引数**: なし
  - **戻り値**: なし

## エラーについて
`Quad` クラスは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドや`outlineFill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドや`outlineFill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
## Sample
Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.fill("red")
quad.outlineFill("blue")
quad.outlineWidth(3)

quad.setRotationCenter(200, 200)
quad.rotate(30)

print(quad.getInfo())
# -> {'Object': 'Quad', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'Point1': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Point2': {'x': 138.39745962155612, 'y': 106.69872981077808}, 'Point3': {'x': 166.69872981077805, 'y': 157.67949192431124}, 'Point4': {'x': 193.34936490538902, 'y': 161.51923788646684}}

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 29 21" src="https://github.com/user-attachments/assets/4813c123-2720-43f5-95e9-999c84016855" />
