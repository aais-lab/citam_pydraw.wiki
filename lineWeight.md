
`lineWeight()` メソッドは、`Line` クラスの線の太さを変更するために使用します。

このメソッドは、線に特化しており、他の図形クラスには存在しません。

## 使い方

```python
lineWeight(lineWeight: int) # -> 'Line'
```

**機能**: 線の太さを指定した値に変更します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| lineWeight | int | 必須 | 線の太さ(ピクセル単位) |

**戻り値**: 変更が適用された `Line` オブジェクト自身。これにより、メソッドチェーンが可能になります。

## 使用例

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 座標(0, 0)から(500, 500)へ、太さ1の線を描画
line = cd.Line(0, 0, 500, 500)

# 線の太さを5に変更
line.lineWeight(5)

# メソッドチェーンの例
# 太さを3に変更し、続けて線の色を赤色に設定
line.lineWeight(3).fill("red")

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 18 21 58" src="https://github.com/user-attachments/assets/a5f3720f-660f-4c18-bc57-e66b39736a72" />
