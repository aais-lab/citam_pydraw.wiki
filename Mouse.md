
`Mouse` クラスは、ユーザーのマウス操作に関する情報（位置、ボタンの状態など）をリアルタイムで取得するためのクラスです。

## インスタンスの作成と取得方法

`Mouse` クラスは、`Window` クラスが生成される際に内部で自動的に生成されます。そのため、ユーザーが直接インスタンスを再生成する必要はありません。

ただし、**マウスの情報にアクセスするためには、`mouse = Mouse()` という記述が必要です。** この記述によって、`Mouse`クラスのシングルトンインスタンスにアクセスできるようになります。

また`mouse = Mouse()`は、**`window = Window()`もしくは`Window()`の後に記述される必要があります。** それ以前では内部的にまだインスタンスが生成されておらず、適切にイベント処理がバインドできません。

```python
import citam_pydraw as cd

# 必ずウィンドウ生成を先に行う
window = cd.Window()

# `mouse = cd.Mouse()` という記述でインスタンスを取得
mouse = cd.Mouse()

# これで、`mouse.X` などのプロパティにアクセスできるようになる
current_x = mouse.X
print(current_x)

window.show()
```

## 利用可能なプロパティ

`Mouse` クラスは、以下のプロパティを通じてマウスの状態を提供します。これらはすべて読み取り専用です。

すべてのプロパティは以下の形式でアクセス可能です。
```python
# インスタンス取得後、mouse.[プロパティ名]でアクセス可能
mouse.X 
```

### マウスの位置に関するプロパティ

これらのプロパティは、マウスカーソルの現在および過去の座標情報を提供します。

生成したウィンドウの左上端座標を`(x, y) = (0, 0)`とする座標系に従って示されます。また、初期値はすべて`0`が指定されます。

| name | type | 概要 |
|:------|:---|:-----|
| `X` | int | マウスカーソルの現在のX座標 |
| `Y` | int | マウスカーソルの現在のY座標 |
| `beforeX` | int | マウスカーソルの1フレーム前のX座標 |
| `beforeY` | int | マウスカーソルの1フレーム前のY座標 |

**活用例**: `X`と`Y`プロパティを`beforeX`と`beforeY`と組み合わせることで、マウスの移動方向や速度を計算できます。

### マウスボタンの状態に関するプロパティ

これらのプロパティは、マウスのボタンが現在押されているかどうかを判断するために使用されます。

| name | type | 概要 |
|:------|:---|:-----|
| `isPressed` | bool | マウスボタンが押されているか |
| `pressButton` | str | 押されたマウスボタンの名前 |
| `beforeX` | int | マウスカーソルの1フレーム前のX座標 |
| `beforeY` | int | マウスカーソルの1フレーム前のY座標 |

- **`isPressed`** : マウスのいずれかのボタンが現在押されている場合、`True`を返します。それ以外の場合は`False`です
- **`pressButton`** : マウスボタンの名前は`"left"`, `"right"`, `"center"`の形で示されます
  - Macのトラックパッドでは1本指クリックが`"left"`、2本指クリックが`"right"`で、`"center"`は使用されません

**活用例**: `pressButton`プロパティは、複数のボタンに対応するアプリケーションを構築する際に役立ちます。`isPressed`が`True`のときに、`pressButton`の値を確認することで、どのボタンが押されたかによって処理を分岐できます。

### マウスボタンが押された/離された瞬間の座標

これらのプロパティは、マウスボタンが押されたり離されたりした瞬間の座標を提供します。

| name | type | 概要 |
|:------|:---|:-----|
| `pressX` | int | マウスボタンが最後に押された瞬間のX座標 |
| `pressY` | int | マウスボタンが最後に押された瞬間のY座標 |
| `releaseX` | int | マウスボタンが最後に離された瞬間のX座標 |
| `releaseY` | int | マウスボタンが最後に離された瞬間のY座標 |

**活用例**: これらのプロパティは、ユーザーがドラッグして図形を移動させたり、選択範囲を指定したりする機能の実装に役立ちます。`pressX`/`pressY`と`releaseX`/`releaseY`の差分を計算することで、ドラッグの開始点と終了点を正確に取得できます。

## Sample

以下のコードは、`Mouse`クラスのプロパティを活用してマウスカーソルの動きを追跡する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)

# Mouseインスタンスを取得
mouse = cd.Mouse()

@cd.animation(isAnimated=True)
def draw_mouse_trail():
    global mouse
    # 1フレーム前の座標と現在の座標を結ぶ線を描画
    # これにより、マウスの軌跡がアニメーションとして表示される
    cd.Line(mouse.beforeX, mouse.beforeY, mouse.X, mouse.Y).fill("black").lineWeight(3)
    
    check_mouse_state()

@cd.keyPressed
def check_mouse_state():
    global mouse
    # キーが押されたらマウスの状態を出力
    print("--- マウスの状態 ---")
    print(f"現在の位置: ({mouse.X}, {mouse.Y})")
    print(f"ボタンが押されているか: {mouse.isPressed}")
    print(f"最後に押されたボタン: {mouse.pressButton}")
    print(f"最後にクリックされた位置: ({mouse.pressX}, {mouse.pressY})")

# デコレートされた関数を実行
draw_mouse_trail()

# ウィンドウを表示
window.show()
```