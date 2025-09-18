
`Ellipse` クラスは、楕円を描画・操作するためのクラスです。`Figure` クラスを継承しており、基本的な図形操作（塗りつぶし、輪郭線の設定、回転など）が可能です。

円は、幅と高さが等しい楕円として描画できます。

## 初期設定（インスタンスの作成）

```python
Ellipse(x: int|float, y: int|float, width: int|float, height: int|float) #  -> 'Ellipse'
```

**機能**: 指定された中心点、幅、高さを基に楕円を描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 楕円の中心点のx座標 |  |
| y | int, float | 必須 | 楕円の中心点のy座標 |  |
| width | int, float | 必須 | 楕円の幅 |  |
| height | int, float | 必須 | 楕円の高さ |  |

**戻り値**: 新しい`Ellipse`オブジェクト

## 利用可能なメソッド

`Ellipse` クラスは、`Figure` クラスのメソッドを継承し、さらに独自のメソッドも持ちます。
***
### `fill(color: str)`
```python
ellipse.fill(color: str) # -> 'Ellipse'
```

  - **機能**: 楕円の塗りつぶし色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `noFill()`
```python
ellipse.noFill() # -> 'Ellipse'
```

  - **機能**: 楕円の塗りつぶしを解除します
  - **引数**: なし
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `outlineFill(color: str)`
```python
ellipse.outlineFill(color: str) # -> 'Ellipse'
```

  - **機能**: 楕円の輪郭線の色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `noOutline()`
```python
ellipse.noOutline() # -> 'Ellipse'
```

  - **機能**: 楕円の輪郭線を非表示にします
  - **引数**: なし
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `outlineWidth(width: int)`
```python
ellipse.outlineWidth(width: int) # -> 'Ellipse'
```

  - **機能**: 楕円の輪郭線の太さを変更します
  - **引数**:
      - `width` (`int`): 設定したい太さ（ピクセル単位）
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
ellipse.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Ellipse'
```

  - **機能**: 回転の基準点を設定します
  - **引数**:
      - `base_x` (`int` または `float`): 新しい回転基準点のX座標
      - `base_y` (`int` または `float`): 新しい回転基準点のY座標
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `rotate(angle: int)`
```python
ellipse.rotate(angle: int) # -> 'Ellipse'
```

  - **機能**: 設定された回転の中心点に対して、楕円を回転させます
  - **引数**:
      - `angle` (`int`): 回転させる角度（度数法）
  - **戻り値**: `Ellipse`オブジェクト自身
***
### `getInfo()`
```python
ellipse.getInfo() #  -> dict
```

  - **機能**: 楕円の現在の設定情報（中心点の座標、サイズ、色など）を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: 楕円の情報を格納した`dict`
***
### `delete()`
```python
ellipse.delete() # -> None
```

  - **機能**: キャンバスから楕円を削除します
  - **引数**: なし
  - **戻り値**: なし

## エラーについて
`Ellipse` クラスは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドや`outlineFill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドや`outlineFill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.fill("red")
ellipse.outlineFill("blue")
ellipse.outlineWidth(3)

ellipse.setRotationCenter(200, 200)
ellipse.rotate(30)

print(ellipse.getInfo())
# -> {'Object': 'Ellipse', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Size': {'width': 100, 'height': 120}}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 22 05" src="https://github.com/user-attachments/assets/8b9c64fd-6822-4356-b67b-096ad912b7d1" />
