`Line` クラスは、直線を描画・操作するためのクラスです。

`Figure` クラスを継承しており、基本的な図形操作（塗りつぶし、回転など）に加えて、線に特化した機能を提供します。

## 初期設定（インスタンスの作成）

```python
Line(startX: int|float, startY: int|float, endX: int|float, endY: int|float, lineWeight: int = 1) # -> 'Line'
```

**機能**: 指定された2つの点（始点と終点）を結ぶ直線を作成します

**引数**:

| name | type | | 概要 | default |
|:-|:---|:----|:---|:----|
| startX | int, float | 必須 | 描画開始点のx座標 |  |
| startY | int, float | 必須 | 描画開始点のy座標 |  |
| endX | int, float | 必須 | 描画終了点のx座標 |  |
| endY | int, float | 必須 | 描画終了点のy座標 |  |
| lineWeight | int | 任意 | 線の太さ | 1 |

**戻り値**: 新しい`Line`オブジェクト

## 利用可能なメソッド

`Line` クラスは、`Figure` クラスのメソッドを継承し、さらに独自のメソッドも持ちます。

***
### `fill(color: str)`
```python
line.fill(color: str) # -> 'Line'
```

  - **機能**: 線の色を変更します
  - **引数**:
      - `color` (`str`): 設定したい色
  - **戻り値**: `Line`オブジェクト自身
***
### `noFill()`
```python
line.noFill() # -> 'Line'
```

  - **機能**: 線の色を透明にします
  - **引数**: なし
  - **戻り値**: `Line`オブジェクト自身
***
### `lineWeight(lineWeight: int)`

```python
line.lineWeight(lineWeight: int) # -> 'Line'
```

  - **機能**: 線の太さを変更します
  - **引数**:
      - `lineWeight` (`int`): 設定したい太さ（ピクセル単位）
  - **戻り値**: `Line`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
line.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Line'
```

  - **機能**: 回転の基準点を設定します
  - **引数**:
      - `base_x` (`int` または `float`): 新しい回転基準点のX座標
      - `base_y` (`int` または `float`): 新しい回転基準点のY座標
  - **戻り値**: `Line`オブジェクト自身

***
### `rotate(angle: int)`

```python
line.rotate(angle: int) # -> 'Line'
```

  - **機能**: 設定された回転の中心点に対して、線を回転させます
  - **引数**:
      - `angle` (`int`): 回転させる角度（度数法）
  - **戻り値**: `Line`オブジェクト自身
***
### `getInfo()`
```python
line.getInfo() # -> dict
```

  - **機能**: 線の現在の設定情報（始点、終点、太さなど）を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: 線の情報を格納した`dict`
***
### `delete()`
```python
line.delete() # -> None
```

  - **機能**: キャンバスから線を削除します
  - **引数**: なし
  - **戻り値**: なし

## エラーについて

`Line` クラスは、以下のエラーを送出する可能性があります。
**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |

`Line` クラスは、`Figure` クラスの以下のメソッドをオーバーライドし、呼び出すとエラーを発生させます。これは、線が輪郭線を持たず、線の太さは`lineWeight`で設定されるためです。

**`NotFoundFunction`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `LineでoutlineFill関数は使用できません` | `outlineFill()`、`noOutline()`、`outlineWidth()` メソッドは`Line`クラスでは使用できません。 | 線に色を付ける場合は`fill()`または`noFill()`を、太さを変更する場合は`lineWeight()`を使用してください。 |

## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)

line.fill("red")
line.lineWeight(5)
line.setRotationCenter(200, 200)
line.rotate(30)

print(line.getInfo())
# -> {'Object': 'Line', 'FillColor': 'red', 'OutlineFill': 'black', 'OutlineWidth': 1, 'RotationCenter': {'x': 200, 'y': 200}, 'Start': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'End': {'x': 181.69872981077805, 'y': 131.69872981077805}, 'LineWeight': 5}
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 19 44 13" src="https://github.com/user-attachments/assets/e51fba3e-aac8-4f58-9ded-c5452b91984d" />

## エラーについて
`Line` クラスは、以下の条件で `ColorError` を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |
