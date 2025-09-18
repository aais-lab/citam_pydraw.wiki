
`mouseReleased` デコレータは、マウスボタンが離された瞬間に一度だけ、指定した関数を実行します。

これにより、ユーザーがクリックを完了したときに特定の処理をトリガーできます。

## 使い方

`mouseReleased` デコレータは、引数を取らずに関数に直接付与します。

```python
@mouseReleased
def my_function():
    # ここにマウスボタンが離された瞬間に実行したいコードを記述
```

**機能**:
- マウスボタンが離されるたびに、デコレートされた関数が実行されます。
- マウスボタンが離されるというイベントは、マウスがドラッグされている最中であっても検出されます。

## 重要な注意点
**デコレートした関数は必ず`animation`デコレータを付与した関数内で呼び出してください。**

呼び出されない場合、関数の初回実行時のみイベントに登録され、描画更新時に破棄されます。

## Sample

以下のコードは、`mouseReleased`デコレータを使用して、マウスで線を引いた後にその線の長さを計算して表示する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
mouse = cd.Mouse()

@cd.animation(False)
def main():
    draw_line()
    calculate_distance()
    
@cd.mouseDragged
def draw_line():
    # マウスをドラッグしている間、線を引く
    cd.Line(mouse.pressX, mouse.pressY, mouse.X, mouse.Y).fill("black")

@cd.mouseReleased
def calculate_distance():
    # マウスが離された瞬間に、ドラッグ開始位置と終了位置間の距離を計算
    dx = mouse.releaseX - mouse.pressX
    dy = mouse.releaseY - mouse.pressY
    distance = (dx**2 + dy**2)**0.5
    print(f"{distance=}")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()
```

## `mouseReleased` と他のデコレータとの違い

- `mouseReleased` は、ボタンが**離された瞬間**（イベント）にのみ反応します。
- `mousePressed` は、ボタンが**押された瞬間**にのみ反応します。
- `mouseDragged` は、ボタンが押されている間に**マウスが移動**するたびに繰り返し実行されます。
- `mouseMoved` は、ボタンが押されていない状態でのマウスの移動に反応します。

ボタンが離されたという事実を一度だけ検知したい場合は、`mouseReleased`を使用するのが最適です。