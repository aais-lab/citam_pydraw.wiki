
`BackgroundException`は、ウィンドウの背景色に無効な値が指定された場合に発生する例外です。これは、背景として画像ファイルが指定されたことを示します。

## `BackgroundException`が送出されるケース

このエラーは、`Window`クラスのコンストラクタまたは`background()`メソッドを使用する際に発生します。

**`Window()` コンストラクタ / `background()` メソッド**:
| 原因 | 例 |
| :----- | :----- |
| `background`引数に`Image`クラスのインスタンスなど、画像ファイルが直接指定された | `window.background(loadImage("sample.png"))`　|

## `try-except`ブロックでのエラーハンドリング

`BackgroundException`が発生する可能性があるメソッドを呼び出す際は、`try-except`ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

try:
    # 意図的にエラーを発生させるコード
    my_image = cd.loadImage("unsupported_file.png")
    window.background(my_image) # BackgroundException が発生
except cd.BackgroundException as e:
    # エラーを捕捉してメッセージを出力
    print(f"BackgroundExceptionが発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```