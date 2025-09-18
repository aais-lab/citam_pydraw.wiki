`Rectangle` クラスは、長方形を描画・操作するためのクラスです。

`Figure` クラスを継承しており、基本的な図形操作（塗りつぶし、輪郭線の設定、回転など）が可能です。

## 初期設定（インスタンスの作成）

```python
Rectangle(x: int|float, y: int|float, width: int|float, height: int|float)
```

**機能**: 指定された左上の角の座標、幅、高さを基に長方形を描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 四角形の左上隅のX座標 |  |
| y | int, float | 必須 | 四角形の左上隅のY座標 |  |
| width | int, float | 必須 | 四角形の幅 |  |
| height | int, float | 必須 | 四角形の高さ |  |

**戻り値**: 新しい`Rectangle`オブジェクト

## 利用可能なメソッド

`Rectangle` クラスは、`Figure` クラスのメソッドを継承し、さらに独自のメソッドも持ちます。

***
### `fill(color: str)`
```python
rectangle.fill(color: str) # -> 'Rectangle'
```

  - **機能**: 長方形の塗りつぶし色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `noFill()`
```python
rectangle.noFill() # -> 'Rectangle'
```

  - **機能**: 長方形の塗りつぶしを解除します
  - **引数**: なし
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `outlineFill(color: str)`
```python
rectangle.outlineFill(color: str) # -> 'Rectangle'
```

  - **機能**: 長方形の輪郭線の色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `noOutline()`
```python
rectangle.noOutline() # -> 'Rectangle'
```

  - **機能**: 長方形の輪郭線を非表示にします
  - **引数**: なし
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `outlineWidth(width: int)`
```python
rectangle.outlineWidth(width: int) # -> 'Rectangle'
```

  - **機能**: 長方形の輪郭線の太さを変更します
  - **引数**:
      - `width` (`int`): 設定したい太さ（ピクセル単位）
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
rectangle.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Rectangle'
```

  - **機能**: 回転の基準点を設定します
  - **引数**:
      - `base_x` (`int` または `float`): 新しい回転基準点のX座標
      - `base_y` (`int` または `float`): 新しい回転基準点のY座標
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `rotate(angle: int)`
```python
rectangle.rotate(angle: int) # -> 'Rectangle'
```

  - **機能**: 設定された回転の中心点に対して、長方形を回転させます
  - **引数**:
      - `angle` (`int`): 回転させる角度（度数法）
  - **戻り値**: `Rectangle`オブジェクト自身
***
### `getInfo()`
```python
rectangle.getInfo() # -> dict
```

  - **機能**: 長方形の現在の設定情報（各頂点の座標、色、サイズなど）を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: 長方形の情報を格納した`dict`
***
### `delete()`
```python
rectangle.delete() # -> None
```

  - **機能**: キャンバスから長方形を削除します
  - **引数**: なし
  - **戻り値**: なし

## エラーについて
`Rectangle` クラスは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドや`outlineFill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドや`outlineFill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.fill("red")
rectangle.outlineFill("blue")
rectangle.outlineWidth(3)

rectangle.setRotationCenter(200, 200)
rectangle.rotate(30)

print(rectangle.getInfo())
# -> {'Object': 'Rectangle', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'Size': {'width': 40, 'height': 20}, 'Point1': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Point2': {'x': 194.37822173508928, 'y': 69.73720558371176}, 'Point3': {'x': 184.37822173508928, 'y': 87.05771365940052}, 'Point4': {'x': 149.73720558371173, 'y': 67.05771365940052}}

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 14 58" src="https://github.com/user-attachments/assets/39532c06-ad75-4b67-8690-eb5761d76eab" />