
`NotFoundFunction`は、特定のクラスでサポートされていないメソッドが呼び出された場合に発生する例外です。これは、継承されたメソッドがそのクラスの機能に適合しないことを示します。

## `NotFoundFunction`が送出されるケース

このエラーは、`Line`クラスまたは`Point`クラスのインスタンスで、`Figure`基底クラスの輪郭線に関連するメソッドを呼び出した場合に発生します。

**`Line`クラス**:
| 原因 | 例 |
| :----- | :----- |
| 輪郭線に関するメソッドを使用した | `outlineFill()`, `noOutline()`, `outlineWidth()`　|

- 線の描画には塗りつぶし色のみが適用されるため、輪郭線に関するメソッドは使用できません。
- **使用できないメソッド**: `outlineFill()`, `noOutline()`, `outlineWidth()`。
    - 線の色を変更するには`fill()`または`noFill()`を使用してください。
    - 線の太さを変更するには`lineWeight()`を使用してください。

**`Point`クラス**:
| 原因 | 例 |
| :----- | :----- |
| 輪郭線に関するメソッドを使用した | `outlineFill()`, `noOutline()`, `outlineWidth()`　|

- 点は輪郭線を持たないため、輪郭線に関するメソッドは使用できません。
- **使用できないメソッド**: `outlineFill()`, `noOutline()`, `outlineWidth()`。
  - 点の色を変更するには`fill()`または`noFill()`を使用してください。

## `try-except`ブロックでのエラーハンドリング

`NotFoundFunction`が発生する可能性があるメソッドを呼び出す際は、`try-except`ブロックでエラーを捕捉し、適切に処理することをお勧めします。これにより、プログラムの予期せぬ終了を防ぎ、エラーメッセージをユーザーに分かりやすく表示できます。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 線オブジェクトを作成
line = cd.Line(50, 50, 200, 200)

try:
    # 意図的にエラーを発生させるコード
    line.outlineFill("red") 
except cd.NotFoundFunction as e:
    # エラーを捕捉してメッセージを出力
    print(f"NotFoundFunctionが発生しました: {e}")
finally:
    # プログラムを終了
    window.show()
```