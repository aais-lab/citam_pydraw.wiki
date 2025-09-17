`MAX_WIDTH`変数は、`citam_pydraw`で作成できるウィンドウの最大幅を定義するグローバル変数です。

## 使い方

### 機能

- この変数は、`Window`クラスのインスタンスを作成する際や、`Window.size()`メソッドで幅を変更する際に適用される最大幅（ピクセル単位）を決定します。
- デフォルト値は`1000`です。
- この値を超える幅を指定すると、`ValueError`が送出されます。

### 型

`int`

## Sample

### `MAX_WIDTH`の値を確認する

```python
import citam_pydraw as cd

# MAX_WIDTHの値を確認
print(cd.Window.MAX_WIDTH())
# -> 1000
```

### `MAX_WIDTH`の設定値を超えた場合の動作

デフォルト値の`1000`を超える幅を指定するとエラーが発生します。

```python
import citam_pydraw as cd

try:
    # デフォルトの最大幅1000を超えるためエラーが発生
    window = cd.Window(1200, 800)
except ValueError as e:
    print(f"エラー: {e}")
    # -> エラー: 指定されたウィンドウサイズ(width:1200, height:800)は上限値を超えています...
```

### `windowMaxSize()`関数を使用して`MAX_WIDTH`を変更する

`MAX_WIDTH`の値を変更するには、`windowMaxSize`関数を使用します。これにより、デフォルト値よりも大きなサイズのウィンドウを許可できます。

```python
import citam_pydraw as cd

# 最大幅を1200ピクセルに設定
cd.windowMaxSize(1200, 800)

# これで、1200x800のウィンドウを正常に作成できます
window = cd.Window(1200, 800)
```