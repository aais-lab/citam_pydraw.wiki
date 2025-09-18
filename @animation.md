
`animation`デコレータは、関数を繰り返し実行し、その関数の描画内容をアニメーションとして表示するための仕組みです。

このデコレータを適用することで、ユーザーは簡単に動的なアプリケーションを作成できます。

## 使い方

`animation`デコレータは、アニメーションの有効/無効を決定する1つの引数`isAnimated`を取ります。

```python
@animation(isAnimated)
def my_function():
    # ここに描画や処理のコードを記述
```

**機能**:
- `isAnimated`が`True`の場合、デコレートされた関数をアニメーション速度に従って繰り返し実行します。
  - 描画のたびに、前回の描画内容を自動的にクリアします。
- `isAnimated`が`False`の場合、描画をクリアせず繰り返し実行します。
- 内部的には、`tkinter.after()`を利用して描画のタイミングを制御しています。

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| isAnimated | bool | 必須 | アニメーションの有無 |  |
- アニメーションを有効にするか（`True`）、無効にするか（`False`）を指定します。

## Sample

### `animetion`デコレータを付与しない

以下のコードは、`animation`デコレータを付与しない場合の例です。
関数は一度だけ実行されます。
```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, direction_x, direction_y
    window = cd.Window(200, 200)
    window.title("円を動かすアニメーション")
    cd.animationSpeed(10)
    direction_x = 1
    direction_y = 1

def move_ellipse():
    global direction_x, direction_y
    # 円を現在の方向に移動
    cd.Ellipse(100+5*direction_x, 100+5*direction_x, 50, 50)

    # ウィンドウの端に達したら方向を反転
    if 0 < (100+5*direction_x) > 200:
        direction_x *= -1
    if 0 < (100+5*direction_y) > 200:
        direction_y *= -1

    direction_x += 1
    direction_y += 1

setup()
move_ellipse()
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-10 19 59 45" src="https://github.com/user-attachments/assets/aa0edc14-9661-48e6-b7a1-789bd00bbf1c" />

### アニメーションを有効にする

以下のコードは、`isAnimated`を`True`に設定して、円を動かすアニメーションを表示する例です。

```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, direction_x, direction_y
    window = cd.Window(200, 200)
    window.title("円を動かすアニメーション")
    direction_x = 1
    direction_y = 1

@animation(True)
def move_ellipse():
    global direction_x, direction_y
    # 円を現在の方向に移動
    cd.Ellipse(100+5*direction_x, 100+5*direction_x, 50, 50)

    # ウィンドウの端に達したら方向を反転
    if 0 < (100+5*direction_x) > 200:
        direction_x *= -1
    if 0 < (100+5*direction_y) > 200:
        direction_y *= -1

    direction_x += 1
    direction_y += 1

setup()
move_ellipse()
window.show()
```
<img width="312" height="340" alt="True" src="https://github.com/user-attachments/assets/b3aa26f4-547f-4590-8e1c-642f5383f05c" />

### アニメーションを無効にする

`isAnimated`を`False`に設定すると、再描画時に前の図形を消去しません。

```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, direction_x, direction_y
    window = cd.Window(200, 200)
    window.title("円を動かすアニメーション")
    cd.animationSpeed(10)
    direction_x = 1
    direction_y = 1

@animation(False)
def move_ellipse():
    global direction_x, direction_y
    # 円を現在の方向に移動
    cd.Ellipse(100+5*direction_x, 100+5*direction_x, 50, 50)

    # ウィンドウの端に達したら方向を反転
    if 0 < (100+5*direction_x) > 200:
        direction_x *= -1
    if 0 < (100+5*direction_y) > 200:
        direction_y *= -1

    direction_x += 1
    direction_y += 1

setup()
move_ellipse()
window.show()
```
<img width="312" height="340" alt="False" src="https://github.com/user-attachments/assets/2b90410d-6fee-4528-beeb-4580a494a68b" />

## 送出され得るエラー

`animation`デコレータは、以下の条件で`ProcessingIsLaggy`を送出する可能性があります。

**`ProcessingIsLaggy`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `描画する関数の処理時間が1秒を超えています。` | デコレートされた関数の処理時間が1秒を超えた場合に発生します。これは、関数内の計算や描画が重すぎる場合に起こります | ・関数内の処理をより効率的に書き直してください<br>・アニメーションの描画負荷を減らすために、複雑な計算を別の関数に切り出すことを検討してください<br>・`animationSpeed`関数を使用して、アニメーションの速度を下げ、フレーム間の間隔を長くすることも有効です |
