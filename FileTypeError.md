
`FileTypeError`は、ファイルに関連する関数に、サポートされていないファイル形式が渡された場合に発生する例外です。これは、指定されたファイルがライブラリで扱うことのできる形式ではないことを示します。

## `FileTypeError`が送出されるケース

このエラーは、以下の関数を使用する際に発生します。

**`loadImage()` 関数**:
| 原因 | 対処法 |
| :----- | :----- |
| PNGまたはJPEG形式以外の画像ファイルが指定された | `loadImage("sample.webp")`　|


**`loadMusic()` 関数**:
| 原因 | 例 |
| :----- | :----- |
| MP3またはWAV形式以外の音楽ファイルが指定された | `loadMusic("sample.m4a")`　|

## `try-except`ブロックでのエラーハンドリング

`FileTypeError`が発生する可能性がある関数を呼び出す際は、`try-except`ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

try:
    # 意図的にエラーを発生させるコード
    my_image = cd.loadImage("unsupported_file.gif")  # .gifファイルは未対応
except cd.FileTypeError as e:
    # エラーを捕捉してメッセージを出力
    print(f"FileTypeErrorが発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```