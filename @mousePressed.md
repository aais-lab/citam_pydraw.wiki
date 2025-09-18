
`mousePressed` デコレータは、マウスボタンが押された瞬間に一度だけ、指定した関数を実行します。これにより、ユーザーのクリックやタップといった操作に反応して、特定の処理をトリガーできます。

## 使い方

`mousePressed` デコレータは、引数を取らずに関数に直接付与します。

```python
@mousePressed
def my_function():
    # ここにマウスボタンが押された瞬間に実行したいコードを記述
```

**機能**:
- マウスボタンが押されるたびに、デコレートされた関数が実行されます。
- マウスボタンが押しっぱなしになっている間は、関数は繰り返し実行されません。
- この関数内では、`Mouse`クラスのプロパティ（`mouse.pressX`, `mouse.pressY`, `mouse.pressButton`など）を使って、クリックされた瞬間の情報にアクセスできます。

## 重要な注意点
**デコレートした関数は必ず`animation`デコレータを付与した関数内で呼び出してください。**

呼び出されない場合、関数の初回実行時のみイベントに登録され、描画更新時に破棄されます。

## Sample

以下のコードは、`mousePressed`デコレータを使用して、マウスがクリックされた場所に円を描画する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
mouse = cd.Mouse()

@cd.animation(False)
def main():
    draw_circle()

@cd.mousePressed
def draw_circle():
    global mouse
    cd.Ellipse(mouse.pressX, mouse.pressY, 50, 50).fill("red")
    
    # コンソールにクリックされたボタンと座標を出力
    print(f"{mouse.pressButton} ボタンが押されました at ({mouse.pressX}, {mouse.pressY})")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()
```

## `mousePressed` と他のデコレータとの違い

  - `mousePressed` は、ボタンが**押された瞬間**（イベント）にのみ反応します。
  - `mouseReleased` は、ボタンが**離された瞬間**にのみ反応します。
  - `mouseDragged` は、ボタンが押されている間に**マウスが移動**するたびに繰り返し実行されます。
  - `mouseMoved` は、ボタンが押されていない状態でのマウスの移動に反応します。

ボタンが押されたという事実を一度だけ検知したい場合は、`mousePressed`を使用するのが最適です。