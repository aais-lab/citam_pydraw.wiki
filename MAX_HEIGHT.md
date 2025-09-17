
`MAX_HEIGHT`変数は、`citam_pydraw`で作成できるウィンドウの最大の高さを定義するグローバル変数です。

**機能**:

- この変数は、`Window`クラスのインスタンスを作成する際や、`Window.size()`メソッドで高さを変更する際に適用される最大高さ（ピクセル単位）を決定します。
- デフォルト値は`700`です。
- この値を超える高さを指定すると、`ValueError`が送出されます。

**型**: `int`

## Sample

### `MAX_HEIGHT`の値を確認する

```python
import citam_pydraw as cd

# MAX_HEIGHTの値を確認
print(cd.Window.MAX_HEIGHT())
# -> 1000
```

### `MAX_HEIGHT`の設定値を超えた場合の動作

デフォルト値の`700`を超える高さを指定するとエラーが発生します。

```python
import citam_pydraw as cd

try:
    # デフォルトの最大高さ700を超えるためエラーが発生
    window = cd.Window(100, 800)
except ValueError as e:
    print(f"エラー: {e}")
    # -> エラー: 指定されたウィンドウサイズ(width:100, height:800)は上限値を超えています...
```

### `windowMaxSize()`関数を使用して`MAX_HEIGHT`を変更する

`MAX_HEIGHT`の値を変更するには、`windowMaxSize`関数を使用します。これにより、デフォルト値よりも大きなサイズのウィンドウを許可できます。

```python
import citam_pydraw as cd

# 最大高さを800ピクセルに設定
cd.windowMaxSize(1000, 800)

# これで、1920x800のウィンドウを正常に作成できます
window = cd.Window(1000, 800)
```