
`COLOR_MORD`変数は、`color`関数で使用されるカラーモードを定義するグローバル変数です。

## 使い方

### 機能

- この変数は、`color`関数に渡す3つの数値（`v1`,`v2`,`v3`）がRGB値（0-255）として解釈されるか、HSV値（0-100）として解釈されるかを決定します
- デフォルト値は`"RGB"`です
- この変数の変更は`colorMode`関数を使用して行なってください

### 型
`str`

## Sample

### `COLOR_MORD`のデフォルト値を確認する

```python
import citam_pydraw as cd
# COLOR_MORDのデフォルト値を確認
print(cd.COLOR_MORD)
# -> RGB
```

### `colorMode`関数を使用して`COLOR_MORD`を変更する

`colorMode`関数を使用することで、安全にカラーモードを切り替えることができます。
直接変更することは非推奨です。誤ったカラーモードを指定した場合、`color`関数で色の変換ができなくなってしまいます。

```python
import citam_pydraw as cd
# カラーモードをHSVに設定
cd.colorMode("HSV")

# 変更後のCOLOR_MORDを確認
print(cd.COLOR_MORD)
# -> HSV
```