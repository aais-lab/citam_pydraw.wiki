
`mouseMoved` デコレータは、マウスカーソルがウィンドウ内で移動するたびに、指定した関数を繰り返し実行します。

これにより、マウスの動きにリアルタイムで反応するインタラクティブな描画を簡単に実現できます。

## 使い方

`mouseMoved` デコレータは、引数を取らずに関数に直接付与します。

```python
@mouseMoved
def my_function():
    # ここにマウスの移動に応じて実行したいコードを記述
```

- **機能**:
    - デコレートされた関数は、マウスカーソルがウィンドウ内を動くたびに実行されます。
    - この関数内では、`Mouse`クラスのプロパティ（`mouse.X`, `mouse.Y` など）を使ってマウスの現在の位置を取得できます。
    - このデコレータは、マウスボタンが押されていない状態での移動にのみ反応します。ドラッグ操作に対応するには、`mouseDragged`デコレータを使用してください。

## 重要な注意点
**デコレートした関数は必ず`animation`デコレータを付与した関数内で呼び出してください。**

呼び出されない場合、関数の初回実行時のみイベントに登録され、描画更新時に破棄されます。

## Sample
***
### マウスカーソルを追いかける円

以下のコードは、`mouseMoved`デコレータを使用して、マウスカーソルの位置に追従する円を描画する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
mouse = cd.Mouse()

@cd.animation(True)
def main():
    draw_circle()

@cd.mouseMoved
def draw_circle():
    global mouse
    cd.Ellipse(mouse.X, mouse.Y, 50, 50).fill("red")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()
```
***
### マウスの位置情報を表示する

以下のコードは、マウスが動くたびにその座標をコンソールに表示する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
mouse = cd.Mouse()

@cd.animation(True)
def main():
    show_position()

@cd.mouseMoved
def show_position():
    global mouse
    print(f"マウスが移動しました: X={mouse.X}, Y={mouse.Y}")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()

```

## `mouseMoved` と `animation` の違い

  * `animation` デコレータは、**時間** に基づいて一定の速さで関数を繰り返し実行します。
  * `mouseMoved` デコレータは、**ユーザーの操作（マウスの移動）** に基づいて関数を実行します。

マウスの動きに連動して描画を更新したい場合は、`mouseMoved`を使用するのが最も効率的です。