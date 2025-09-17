
`show()` メソッドは、画像をキャンバス上の指定した場所に表示します。このメソッドは `Image` クラス専用です。

## 使い方

```python
image.show(x: int|float, y: int|float) # -> None
```

**機能**: 画像をキャンバスに描画します。このメソッドは、`rotate()` や `changeAnchor()` で設定された画像の状態を反映して表示します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| x | int, float | 必須 | 画像の表示位置のx座標 |
| y | int, float | 必須 | 画像の表示位置のy座標 |

**戻り値**: なし

## 重要な注意点

* `show()` を呼び出すたびに、同じ`Image`オブジェクトの古いインスタンスはキャンバスから削除され、新しいインスタンスが描画されます
* `rotate()` や `changeAnchor()` などのメソッドは、`show()` を呼び出して初めて描画に反映されます

## Sample

以下のコードは、画像を読み込み、アンカーポイントと回転角度を変更しながら表示する例です。

```python
import [ライブラリ名] as mdl

# 最小限のウィンドウを作成
window = mdl.Window()

# 画像を読み込む（ファイル名は例）
try:
    my_image = mdl.loadImage("sample_image.png")
except mdl.LoadingException as e:
    print(f"エラー: {e}")
    exit()

# 画像を中心座標(250, 250)に表示
my_image.show(250, 250)

# アンカーポイントを左上隅に切り替え、45度回転させて再表示
my_image.changeAnchor().rotate(45)
my_image.show(250, 250)

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 20 57 14" src="https://github.com/user-attachments/assets/fa0dc9f6-865f-4674-b4e1-7ef320104bf6" />
