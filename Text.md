
`Text` クラスは、キャンバス上に文字列を描画・操作するためのクラスです。表示するテキストの内容、位置、フォント、色などを管理できます。

## 初期設定（インスタンスの作成）

```python
Text(text: str, x: int|float, y: int|float) # -> 'Text'
```

**機能**: 指定された座標にテキストを描画します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| text | str | 必須 | 表示したいテキスト |  |
| x | int, float | 必須 | テキストの中心点のx座標 |  |
| y | int, float | 必須 | テキストの中心点のy座標 |  |

**戻り値**: 新しい`Text`オブジェクト

## 利用可能なメソッド
***
### `font(fontName: str, fontSize: int)`
```python
text.font(fontName: str, fontSize: int) # -> 'Text'
```

- **機能**: テキストのフォントとサイズを変更します
- **引数**:
    - `fontName` (`str`): 設定したいフォントの名前
      - `""`を指定するとフォントの変更無しと判断されます
    - `fontSize` (`int`): 設定したいフォントのサイズ（ポイント単位）
- **戻り値**: `Text`オブジェクト自身
***
### `fill(color: str)`
```python
text.fill(color: str) # -> 'Text'
```

- **機能**: テキストの色を変更します
- **引数**:
    - `color` (`str`): 設定したい色
- **戻り値**: `Text`オブジェクト自身
***
### `setRotationCenter(base_x: int|float, base_y: int|float)`
> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
```python
text.setRotationCenter(base_x: int|float, base_y: int|float) # -> 'Text'
```

- **機能**: 回転の基準点を設定します
- **引数**:
    - `base_x` (`int` または `float`): 新しい回転基準点のX座標
    - `base_y` (`int` または `float`): 新しい回転基準点のY座標
- **戻り値**: `Text`オブジェクト自身
***
### `rotate(angle: int)`
```python
text.rotate(angle: int) # -> 'Text'
```

- **機能**: 設定された回転の中心点に対して、テキストを回転させます
- **引数**:
    - `angle` (`int`): 回転させる角度（度数法）
- **戻り値**: `Text`オブジェクト自身
***
### `getInfo()`
```python
text.getInfo() # -> dict
```

- **機能**: テキストの現在の設定情報（中心点の座標、フォント、色など）を辞書形式で取得します
- **引数**: なし
- **戻り値**: テキストの情報を格納した`dict`
***
### `delete()`
```python
text.delete # -> None
```

- **機能**: キャンバスからテキストを削除します
- **引数**: なし
- **戻り値**: なし

## エラーについて
`Text`クラスのメソッド呼び出し時に、以下のエラーが発生する可能性があります。

**`FontError`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `U-Gothic は使用可能なフォントではありません` | `font()` メソッドに、使用できないフォント名が指定された場合に発生します。 | 使用可能なフォント名を確認するには、`availableFonts()` 関数を利用してください。 |

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `m は指定可能な色名ではありません` | `fill()`メソッドで`citam_pydraw`で使用できない色名を指定した | `availableColors`関数で色名が使用できるか確認してください |
| `#GG00FF はカラーコードとして不正です` | `fill()`メソッドで指定したカラーコードの形式や値の範囲が正しくない | カラーコードに誤りがないか確認してください |

## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.font("Impact", 10)
text.fill("red")

text.setRotationCenter(200, 200)
text.rotate(30)

print(text.getInfo())
# -> {'FontName': 'Impact', 'FontSize': 10, 'CenterPoint': {'x': 153.39745962155612, 'y': 80.71796769724492}, 'Text': 'テストテキスト', 'BasePoint': {'x': 200, 'y': 200}, 'Color': 'red'}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 14 10 17" src="https://github.com/user-attachments/assets/c2bd6468-9dcf-40a4-b1af-bc26a5553479" />