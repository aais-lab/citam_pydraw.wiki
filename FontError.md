
`FontError`は、フォントに関連する無効な引数が関数に渡された場合に発生する例外です。指定されたフォントがシステムに存在しないことを示し、プログラムの予期せぬ終了を防ぐために使用されます。

## `FontError`が送出されるケース

このエラーは、`Text`クラスの`font()`メソッドを使用する際に発生します。

**`font()` メソッド**:
| 原因 | 例 |
| :----- | :----- |
| 引数にシステムにインストールされていないフォント名が指定された | `my_text.font("NonExistentFont", 20)`のように、存在しないフォント名を指定した　|

## `try-except`ブロックでのエラーハンドリング

`FontError`が発生する可能性があるメソッドを呼び出す際は、`try-except`ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

try:
    # テキストを作成
    text = cd.Text("Hello", 250, 250)
    
    # 意図的にエラーを発生させるコード
    text.font("InvalidFontName", 30)  
except cd.FontError as e:
    # エラーを捕捉してメッセージを出力
    print(f"FontErrorが発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```