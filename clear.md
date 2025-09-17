
`clear`関数は、キャンバス上に描画されたすべての図形を削除します。


## 使い方

```python
clear() -> None
```

**機能**:

- この関数を呼び出すと、**`citam_pydraw`で描画されたすべての図形**がキャンバスから消去されます。
- 内部的には、各図形に自動で付与されるタグ`onCanvas`を使って、一括削除を行っています。

**引数**: なし

**戻り値**: なし

## 使用例

以下のコードは、円と線を描画した後に`clear`関数を呼び出し、すべての図形を削除する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(200, 200)

# 円と線を描画
ellipse = cd.Ellipse(100, 100, 50, 50)
line = cd.Line(0, 0, 200, 200)

# ウィンドウを表示（この時点で円と線が見えます）
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-10 18 53 04" src="https://github.com/user-attachments/assets/d9b811ad-6d8e-4167-92e5-f6194e24fe60" />


```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(200, 200)

# 円と線を描画
ellipse = cd.Ellipse(100, 100, 50, 50)
line = cd.Line(0, 0, 200, 200)

# show() を呼び出す前に clear() を使うこともできます
cd.clear()

# ウィンドウを表示（キャンバスは空の状態です）
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-10 18 53 12" src="https://github.com/user-attachments/assets/9c2d2d74-3aa9-4db1-ba0c-400a19ad2f15" />
