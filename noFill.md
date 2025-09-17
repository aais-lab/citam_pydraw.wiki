
`noFill()` メソッドは、図形やテキストの塗りつぶしを透明にするために使用します。

これにより、輪郭線や背景色のみを表示できます。このメソッドは、`Line`クラスを除くすべての図形クラスと `Text` クラスに共通して存在します。

## 使い方

```python
noFill() # -> 'インスタンス自身'
```

**機能**: インスタンスの塗りつぶし色を透明に設定します

**引数**: なし

**戻り値**: 変更が適用されたインスタンス自身。これにより、`noFill()` を呼び出した後に、別のメソッドを続けて呼び出す「メソッドチェーン」が可能になります。

## Sample

以下のコードは、長方形を作成し、その塗りつぶしを透明にして輪郭線だけを表示する例です。

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# 長方形を描画
rectangle = cd.Rectangle(100, 100, 200, 150)

# 塗りつぶしを透明にし、輪郭線の色を赤色に変更するメソッドチェーンの例
rectangle.noFill().outlineFill("red")

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 17 23 26" src="https://github.com/user-attachments/assets/fece5d8b-96a4-41ae-ac86-8a0d4637f6f8" />
