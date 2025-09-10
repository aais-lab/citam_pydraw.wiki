
`animationSpeed`関数は、描画の更新速度、つまりアニメーションの速度を制御します。この関数を使うことで、より滑らかな動きや、素早い動きを簡単に設定できます。

## 使い方

```python
animationSpeed(rate) -> None
```

### 機能

- アニメーションの描画更新速度を設定します。
- `rate`の値が小さいほどアニメーションは遅くなり、値が大きいほど速くなります。
- 内部的には、`tkinter.after()`関数が次の描画を呼び出すまでの間隔をミリ秒単位で調整しています。

### 引数
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| rate | int | 必須 | アニメーションの速度(1 ~ 100) | 30 |

### 戻り値
なし

## Sample

### デフォルトのアニメーション速度
以下のコードは、デフォルトのアニメーション速度で描画する例です。
```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, cnt
    cnt = 0
    window = cd.Window()
    window.title("animation")
    # アニメーション速度は30
    
@animation(True)
def draw():
    global cnt
    cd.Line(0, 0, cnt, cnt)
    cnt += 1
    if cnt > 500 :
        cnt = 0

setup()
draw()
window.show()
```
<img width="312" height="340" alt="30" src="https://github.com/user-attachments/assets/ff5f0891-a5bb-4e18-970a-d7f2c2426175" />

### アニメーションを速くする

以下のコードは、`animationSpeed`関数を使ってアニメーションを速く設定する例です。

```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, cnt
    cnt = 0
    window = cd.Window(200, 200)
    window.title("animation")
    
    # アニメーション速度を最も速く設定 (rate=100)
    cd.animationSpeed(100)
    
@animation(True)
def draw():
    global cnt
    cd.Line(0, 0, cnt, cnt)
    cnt += 1
    if cnt > 200 :
        cnt = 0

setup()
draw()
window.show()
```
<img width="312" height="340" alt="100" src="https://github.com/user-attachments/assets/3ccce8ec-11fb-4ad3-bf9e-5c10f3384966" />

### アニメーションを遅くする

以下のコードは、`animationSpeed`関数を使ってアニメーションを遅く設定する例です。

```python
import citam_pydraw as cd
from citam_pydraw import animation

def setup():
    global window, cnt
    cnt = 0
    window = cd.Window(200, 200)
    window.title("animation")
    
    # アニメーション速度を最も遅く設定 (rate=1)
    cd.animationSpeed(1)
    
@animation(True)
def draw():
    global cnt
    cd.Line(0, 0, cnt, cnt)
    cnt += 1
    if cnt > 200 :
        cnt = 0

setup()
draw()
window.show()

```
<img width="312" height="340" alt="1" src="https://github.com/user-attachments/assets/bbe04b15-17da-447f-bfc2-aef9d51de798" />

## 送出され得るエラー

`animationSpeed`関数は、以下の条件で`ValueError`を送出する可能性があります。
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `0.5 は整数値ではありません` | `rate`に整数以外の値（例: 小数、文字列）を指定した | 引数を整数値で指定してください |
| `0 はanimationSpeedで指定可能な範囲ではありません` | 1から100の範囲外の値を指定した | 引数を1から100の範囲で指定してください |
