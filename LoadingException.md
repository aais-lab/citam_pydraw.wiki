
`LoadingException` は、ファイルがロード（読み込み）できない場合に発生する例外です。これは、指定されたファイルが存在しない、またはアクセスできないことを示します。

## `LoadingException` が送出されるケース

このエラーは、以下の関数を使用する際に発生します。

**`loadImage()` 関数**:
| 原因 | 例 |
| :----- | :----- |
| 指定された画像ファイルが、`data` フォルダ内に見つからない | 　|
| 実行ファイルと同じ階層に `data` フォルダが存在しない | 　|
| 指定されたパスがファイルではなくディレクトリである | `loadImage("forder/to/path")`　|


**`loadMusic()` 関数**:
| 原因 | 例 |
| :----- | :----- |
| 指定された音楽ファイルが、`data` フォルダ内に見つからない | 　|
| 実行ファイルと同じ階層に `data` フォルダが存在しない | 　|
| 指定されたパスがファイルではなくディレクトリである | `loadImage("forder/to/path")`　|

## `try-except` ブロックでのエラーハンドリング

`LoadingException` が発生する可能性がある関数を呼び出す際は、`try-except` ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

try:
    # 意図的にエラーを発生させるコード
    my_image = cd.loadImage("non_existent_image.png")
except cd.LoadingException as e:
    # エラーを捕捉してメッセージを出力
    print(f"LoadingException が発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```