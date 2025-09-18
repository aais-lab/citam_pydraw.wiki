
`mouseDragged` デコレータは、マウスボタンが押された状態でカーソルが移動するたびに、指定した関数を繰り返し実行します。

これにより、マウスのドラッグ操作にリアルタイムで反応する描画を簡単に実現できます。

## 使い方

`mouseDragged` デコレータは、引数を取らずに関数に直接付与します。

```python
@mouseDragged
def my_function():
    # ここにマウスのドラッグ操作に応じて実行したいコードを記述
```

**機能**:
- デコレートされた関数は、マウスボタンが押されている状態でカーソルが動くたびに実行されます。
- この関数内では、`Mouse`クラスのプロパティ（`mouse.X`, `mouse.Y`, `mouse.pressX`, `mouse.pressY`など）を使ってマウスの現在の位置やドラッグ開始位置を取得できます。

## 重要な注意点
**デコレートした関数は必ず`animation`デコレータを付与した関数内で呼び出してください。**

呼び出されない場合、関数の初回実行時のみイベントに登録され、描画更新時に破棄されます。

## Sample

以下のコードは、`mouseDragged`デコレータを使用して、マウスで線を引くシンプルな描画アプリケーションの例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
mouse = cd.Mouse()

@cd.animation(False)
def main():
    draw_line()

@cd.mouseDragged
def draw_line():
    global mouse
    cd.Line(mouse.pressX, mouse.pressY, mouse.X, mouse.Y).fill("black")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()
```

## `mouseDragged` と `mouseMoved` の違い

  - `mouseMoved` は、マウスボタンが押されていない状態でのカーソルの動きに反応します。
  - `mouseDragged` は、マウスボタンが **押されている** 状態でのカーソルの動きにのみ反応します。

マウスのドラッグ操作に連動した描画をしたい場合は、`mouseDragged`を使用するのが最適です。