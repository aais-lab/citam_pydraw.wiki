
`stop()` 関数は、`animation` デコレータによって実行されているアニメーションを停止します。

この関数を呼び出すことで、画面の再描画ループを終了させることができます。

## 使い方

```python
stop() # -> None
```

**機能**: `animation` デコレータで開始されたアニメーションを停止し、再描画処理を終了します

**引数**: なし

**戻り値**: なし

## 重要な注意点

- **永続的な停止**: `stop()` を呼び出した後、`animation` デコレータはそれ以上描画関数を再実行しません
  - アニメーションを再開するには、プログラムを再起動する必要があります。
- **描画内容**: `stop()` はアニメーションの再描画を停止するだけであり、**キャンバス上の既存の描画内容を削除するわけではありません**
  - 描画内容を消去するには、`clear()` 関数を別途呼び出す必要があります

> アニメーションの再開は今後追加を検討しています。

## 使用例

以下のコードは、キーボードの何らかのキーが押されたときにアニメーションを停止する例です。

```python
import citam_pydraw as cd

window = cd.Window(width=500, height=500)
window.title("アニメーションの停止")

direction_x = 1
direction_y = 1
keyboard = cd.KeyBoard()

@cd.animation(isAnimated=True)
def move_circle():
    global direction_x, direction_y, keyboard
    # 円を現在の方向に移動
    cd.Ellipse(250 + 5 - direction_x, 250 + 5 - direction_y, 100, 100)
    
    direction_x += 1
    direction_y += 1
    
    # 画面の端に達したら方向を反転
    if (250 + 5 - direction_x) > 500 or (250 + 5 - direction_x) < 0:
        direction_x *= -1
    if (250 + 5 - direction_y) > 500 or (250 + 5 - direction_y) < 0:
        direction_y *= -1
        
    stop_animation()

@cd.keyPressed
def stop_animation():
    cd.stop()
    print("アニメーションを停止しました。")


move_circle()
window.show()
```