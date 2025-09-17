
`Image` クラスは、画像ファイルを読み込んでキャンバスに表示し、操作するためのクラスです。画像の表示位置、回転、アンカーポイントなどを管理できます。

## 初期設定（インスタンスの作成）

`Image`クラスのインスタンスは、`loadImage()` 関数を介して作成します。直接`Image()`コンストラクタを呼び出すことはありません。

```python
loadImage(filename: str) # -> 'Image'
```
**機能**: 指定されたファイル名の画像を読み込み、`Image`オブジェクトを返します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| filename | str | 必須 | `data`フォルダからのパス |  |

- `filename`: `data`フォルダ内にある画像ファイルのファイル名（例: `"my_image.png"`）
  - `data`フォルダ内にフォルダを作成し階層構造にした場合はdataフォルダからのパスを指定してください

**戻り値**: 新しい`Image`オブジェクト

## 利用可能なメソッド
***
### `changeAnchor()`
```python
image.changeAnchor() # -> 'Image'
```

- **機能**: 画像のアンカーポイント（描画の基準点）を切り替えます
- **引数**: なし
- **戻り値**: `Image`オブジェクト自身
- **補足**: アンカーポイントは、デフォルトの`"center"`（中心）から`"nw"`（左上）へ、またはその逆に切り替わります
***
### `rotate(angle: int)`
```python
image.rotate(angle: int) # -> 'Image'
```

- **機能**: 画像の回転角度を設定します
- **引数**:
    - `angle` (`int`): 設定したい回転角度（度数法）
- **戻り値**: `Image`オブジェクト自身
***
### `show(x: int|float, y: int|float)`
```python
image.show(x: int|float, y: int|float) # -> None
```

- **機能**: 画像をキャンバス上の指定された座標に表示します
- **引数**:
    - `x` (`int` または `float`): 画像のX座標
    - `y` (`int` または `float`): 画像のY座標
- **戻り値**: なし
***
### `getInfo()`
```python
image.getInfo() # -> dict
```

- **機能**: 画像の現在の設定情報（ファイルパス、アンカーポイント、角度など）を辞書形式で取得します
- **引数**: なし
- **戻り値**: 画像の情報を格納した`dict`
***
### `delete()`
```python
image.delete() # -> None
```

- **機能**: キャンバスから画像を削除します
- **引数**: なし
- **戻り値**: なし

***
### _`scale(ratio: int|float)`(**廃止**)_
> このメソッドは`v1.5.1`で廃止されました。画像サイズを拡大・縮小したい場合は元画像サイズを他の方法で変更してください。

```python
image.scale(ratio: int|float) # -> None
```

- **機能**: 画像を拡大・縮小します
- **引数**: 
  - `ratio` (`int` または `float`): 拡大・縮小率
    - 2以上の`int`の場合、拡大率と解釈されます
    - 1未満の`float`の場合、縮小率と解釈されます
    - 1の場合は変化しません
  - **戻り値**: なし

## エラーについて

`Image`クラスのメソッド呼び出し時に、以下のエラーが発生する可能性があります。

**`LoadingException`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `指定されたファイルがないか、ファイルではありません。` | `loadImage()` 関数で、指定されたファイルが見つからない場合に発生します。 | `loadImage()` に渡すファイル名が正しいか、スペルミスがないか確認してください。 |
| `ファイルの読み込みが指示されましたが、dataフォルダがありません。` | `loadImage()` 関数で、`data`フォルダが存在しない場合に発生します。 | 実行ファイルと同じ階層に`data`という名前のフォルダがあり、その中に画像ファイルが保存されているか確認してください。 |

**`FileTypeError`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `指定されたファイルは対応しているファイル形式ではありません。` | `loadImage()` 関数に、サポートされていないファイル形式（.png, .jpg以外）が指定された場合に発生します。 | PNGまたはJPEG形式の画像ファイルを使用してください。 |

## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")
image.changeAnchor()
image.rotate(30)
image.show(100, 100)

print(image.getInfo())
# -> {'FilePath': 'file/to/path/data/sample.png', 'AnchorPoint': 'nw', 'Angle': 30}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 52 48" src="https://github.com/user-attachments/assets/704ebb19-b54d-4d56-8e47-9add8f7e10c0" />