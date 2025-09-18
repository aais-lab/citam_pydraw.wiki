
`Arc` クラスは、楕円の弧（円弧、扇形、弦）を描画・操作するためのクラスです。`Figure` クラスを継承しており、基本的な図形操作に加えて、円弧に特化した機能を提供します。

## 初期設定（インスタンスの作成）

```python
Arc(x: int|float, y: int|float, width: int|float, height: int|float, startAngle: int, interiorAngle: int) # -> 'Arc'
```

**機能**: 指定された中心点、幅、高さ、開始角度、内角を基に円弧を描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 楕円の中心点のx座標 |  |
| y | int, float | 必須 | 楕円の中心点のy座標 |  |
| width | int, float | 必須 | 楕円の幅 |  |
| height | int, float | 必須 | 楕円の高さ |  |
| startAngle | int | 必須 | 円弧の描画開始角度（度数法） |  |
| interiorAngle | int | 必須 | 円弧の内角（度数法） |  |

* `startAngle`,`interiorAngle`: 度数法で指定する必要があります

**戻り値**: 新しい`Arc`オブジェクト

## 利用可能なメソッド

`Arc` クラスは、`Figure` クラスのメソッドを継承し、さらに独自のメソッドも持ちます。
***
### `fill(color: str)`
```python
arc.fill(color: str) # -> 'Arc'
```

- **機能**: 円弧の塗りつぶし色を変更します
- **引数**:
    - `color` (`str`): 設定したい色
- **戻り値**: `Arc`オブジェクト自身
***
### `noFill()`
```python
arc.noFill() # -> 'Arc'
```

- **機能**: 円弧の塗りつぶしを解除します
- **引数**: なし
- **戻り値**: `Arc`オブジェクト自身
***
### `outlineFill(color: str)`
```python
arc.outlineFill(color: str) # -> 'Arc'
```

- **機能**: 円弧の輪郭線の色を変更します
- **引数**:
    - `color` (`str`): 設定したい色
- **戻り値**: `Arc`オブジェクト自身
***
### `noOutline()`
```python
arc.noOutline() # -> 'Arc'
```

- **機能**: 円弧の輪郭線を非表示にします
- **引数**: なし
- **戻り値**: `Arc`オブジェクト自身
***
### `outlineWidth(width: int)`
```python
arc.outlineWidth(width: int) # -> 'Arc'
```

- **機能**: 円弧の輪郭線の太さを変更します
- **引数**:
    - `width` (`int`): 設定したい太さ（ピクセル単位）
- **戻り値**: `Arc`オブジェクト自身
***
### `outlineStyle(style: str)`
```python
arc.outlineStyle(style: str) # -> 'Arc'
```

- **機能**: 円弧のスタイル（`"pieslice"`、`"arc"`、`"chord"`）を変更します
- **引数**:
    - `style` (`str`): `"pieslice"`（扇形）、`"arc"`（円弧）、または `"chord"`（円弧と弦）を指定します
- **戻り値**: `Arc`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
arc.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Arc'
```

- **機能**: 回転の基準点を設定します
- **引数**:
    - `base_x` (`int` または `float`): 新しい回転基準点のX座標
    - `base_y` (`int` または `float`): 新しい回転基準点のY座標
- **戻り値**: `Arc`オブジェクト自身
***
### `rotate(angle: int)`
```python
arc.rotate(angle: int) # -> 'Arc'
```

- **機能**: 設定された回転の中心点に対して、円弧を回転させます
- **引数**:
    - `angle` (`int`): 回転させる角度（度数法）
- **戻り値**: `Arc`オブジェクト自身
***
### `getInfo()`
```python
arc.getInfo() # -> dict
```

- **機能**: 円弧の現在の設定情報（中心点の座標、サイズ、色など）を辞書形式で取得します
- **引数**: なし
- **戻り値**: 円弧の情報を格納した`dict`
***
### `delete()`
```python
arc.delete() # -> None
```

- **機能**: キャンバスから円弧を削除します
- **引数**: なし
- **戻り値**: なし

## エラーについて
`Arc`クラスのメソッド呼び出し時に、以下のエラーが発生する可能性があります。

**`ShapeError`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `c は使用可能な外枠線のスタイルではありません。` | `outlineStyle()` メソッドの引数に、許可されていないスタイルが指定された場合に発生します。 | スタイルには `"pieslice"`、`"arc"`、または `"chord"` のいずれかを指定してください。 |

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドや`outlineFill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドや`outlineFill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |

## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.fill("red")
arc.outlineFill("blue")
arc.outlineWidth(3)
arc.outlineStyle("chord")

arc.setRotationCenter(200, 200)
arc.rotate(30)

print(arc.getInfo())
# -> {'Object': 'Arc', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Size': {'width': 100, 'height': 120}, 'StartAngle': 0, 'IntoriorAngle': 90, 'OutlineStyle': 'chord'}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 59 28" src="https://github.com/user-attachments/assets/f0f0c5ea-5547-47b9-b46a-e43dc0ab9b7e" />
