
`setRotationCenter()` メソッドは、図形やテキストを回転させる際の基準点を設定します。

このメソッドは、回転機能を持つすべての描画クラスに共通して存在します。

> 旧`changeBasePoint`メソッドです。v3.0以降、名称が変更されました。動作は変更ありません。
>
> `changeBasePoint`メソッドを使用しているプログラムでは、メソッド名の置き換えで同じように動作します。

## 使い方

```python
setRotationCenter(base_x: int|float, base_y: int|float) # -> 'インスタンス自身'
```

**機能**: インスタンスが `rotate()` メソッドで回転する際の中心点を、指定した座標に変更します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| base_x | int, float | 必須 | 新しい回転基準点のX座標 |
| base_y | int, float | 必須 | 新しい回転基準点のY座標 |

**戻り値**: 変更が適用されたインスタンス自身。これにより、`setRotationCenter()`を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## 使用例

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 座標(100, 100)から幅200、高さ150の長方形を描画
rectangle = cd.Rectangle(100, 100, 200, 150)

# 塗りつぶし色を青に設定し、回転の中心を長方形の左上隅(100, 100)に設定
rectangle.fill("blue").setRotationCenter(100, 100)

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 18 46 32" src="https://github.com/user-attachments/assets/8236db46-866b-4ee8-a307-c33c427512db" />
