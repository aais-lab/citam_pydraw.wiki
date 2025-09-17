
`changeAnchor()` メソッドは、画像の描画基準点（アンカーポイント）を切り替えるために使用します。このメソッドは `Image` クラス専用です。

## 使い方

```python
image.changeAnchor() # -> 'Image'
```

**機能**: 画像のアンカーポイントを、中心 (`"center"`) と左上隅 (`"nw"`) の間で切り替えます

**引数**: なし

**戻り値**: 変更が適用された `Image` オブジェクト自身。これにより、メソッドチェーンが可能になります

## アンカーポイントについて

- **`"center"`**: デフォルトのアンカーポイントです
  - `show()` メソッドで指定した座標が、画像の中心となります
- **`"nw"`**: アンカーポイントが左上隅になります
  - `show()` メソッドで指定した座標が、画像の左上隅となります

## Sample

以下のコードは、画像を読み込み、アンカーポイントを変更しながら表示する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 画像を読み込む（ファイル名は例）
try:
    my_image = cd.loadImage("sample.png")
except cd.LoadingException as e:
    print(f"エラー: {e}")
    exit()

# 画像をアンカーポイント"center"（デフォルト）で表示
my_image.show(250, 250)

# アンカーポイントを"nw"に切り替え
my_image.changeAnchor()

# 同じ座標(250, 250)に再表示
# この場合、画像の左上隅が(250, 250)になります
my_image.show(250, 250)

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 20 53 38" src="https://github.com/user-attachments/assets/c3f15589-f511-4192-bc6d-bddc25f91b29" />
