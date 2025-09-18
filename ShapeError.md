
`ShapeError`は、図形描画に関連する関数やメソッドに、無効な引数が渡された場合に発生する例外です。図形の描画スタイルや形式が正しくないことを示し、プログラムの予期せぬ終了を防ぐために使用されます。

## `ShapeError`が送出されるケース

このエラーは、`Arc`クラスの`outlineStyle()`メソッドを使用する際に発生します。

**`outlineStyle()` メソッド**:
| 原因 | 例 |
| :----- | :----- |
| 引数に`"pieslice"`、`"arc"`、`"chord"`以外の文字列が指定された | `my_arc.outlineStyle("polygon")`のように、未対応のスタイルを指定した　|

## `try-except`ブロックでのエラーハンドリング

`ShapeError`が発生する可能性があるメソッドを呼び出す際は、`try-except`ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

try:
    # 扇形を描画
    arc = cd.Arc(250, 250, 200, 100, 45, 90)
    
    # 意図的にエラーを発生させるコード
    arc.outlineStyle("invalid_style") 
except cd.ShapeError as e:
    # エラーを捕捉してメッセージを出力
    print(f"ShapeErrorが発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```