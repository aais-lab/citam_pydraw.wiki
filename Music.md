
`Music` クラスは、音楽ファイルを読み込んで再生・停止などの操作を行うためのクラスです。

## 初期設定（インスタンスの作成）

`Music` クラスのインスタンスは、`loadMusic()` 関数を介して作成します。直接 `Music()` コンストラクタを呼び出すことはありません。

```python
loadMusic(filename: str) # -> 'Music'
```

**機能**: 指定されたファイル名の音楽ファイルを読み込み、`Music` オブジェクトを返します

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| filename | str | 必須 | `data`フォルダからのパス |  |

- `filename` (`str`): `data` フォルダ内にある音楽ファイルのファイル名（例: `"my_song.mp3"`）
  - `data`フォルダ内にフォルダを作成し階層構造にした場合はdataフォルダからのパスを指定してください 

**戻り値**: 新しい `Music` オブジェクト

## 利用可能なメソッド
***
### `play()`
```python
music.play() # -> None
```

- **機能**: 読み込んだ音楽ファイルの再生を開始します
- **引数**: なし
- **戻り値**: なし
***
### `stop()`
```python
music.stop() # -> None
```

- **機能**: 現在再生中の音楽を停止します
- **引数**: なし
- **戻り値**: なし
***
### `getInfo()`
```python
music.getInfo() # -> dict
```

- **機能**: 音楽ファイルの現在の設定情報（ファイルパスなど）を辞書形式で取得します
- **引数**: なし
- **戻り値**: 音楽の情報を格納した `dict`

## プロパティ (読み取り専用)
***
### `isPlaying` (`bool`)

- **機能**: 音楽が現在再生中であるか否かを示します
  - 再生中であれば `True`、停止中であれば `False` を返します

## エラーについて
`Music`クラスのメソッド呼び出し時に、以下のエラーが発生する可能性があります。

**`LoadingException`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `指定されたファイルがないか、ファイルではありません。` | `loadMusic()` 関数で、指定されたファイルが見つからない場合に発生します。 | `loadMusic()` に渡すファイル名が正しいか、スペルミスがないか確認してください。 |
| `ファイルの読み込みが指示されましたが、dataフォルダがありません。` | `loadMusic()` 関数で、`data`フォルダが存在しない場合に発生します。 | 実行ファイルと同じ階層に`data`という名前のフォルダがあり、その中に画像ファイルが保存されているか確認してください。 |

**`FileTypeError`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `指定されたファイルは対応しているファイル形式ではありません。` | `loadMusic()` 関数に、サポートされていないファイル形式（MP3, WAV以外）が指定された場合に発生します。 | MP3またはWAV形式の音楽ファイルを使用してください。 |

## Sample
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Musicクラス")

music = cd.loadMusic("sample.mp3")

music.play()
print(music.getInfo())
# -> {'FilePath': 'file/to/path/data/sample.mp3'}
music.stop()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 18 28 37" src="https://github.com/user-attachments/assets/49c697ba-122a-436d-afd8-b01e3359d393" />