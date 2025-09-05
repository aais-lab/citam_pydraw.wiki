**Triangle**は、任意の座標点3つからなる三角形を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Line**クラスのインスタンスを生成し、任意の3点から構成される三角形を描画します。

**Syntax**:
```python
line = Line(startX, startY, endX, endY, lineWeight) #  -> Lineインスタンス
```
**戻り値**：新しく作成されたLineインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| startX | int, float | 必須 | 描画開始点のx座標 |  |
| startY | int, float | 必須 | 描画開始点のy座標 |  |
| endX | int, float | 必須 | 描画終了点のx座標 |  |
| endY | int, float | 必須 | 描画終了点のy座標 |  |
| lineWeight | int | 任意 | 線の太さ | 1 |

**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 16 08 50" src="https://github.com/user-attachments/assets/9dde6e9c-9cf5-4c19-8e5f-663c56799311" />


## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
line.fill(color) # -> 変更されたLineインスタンス
```
戻り値：変更されたLineインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 塗りつぶしの色 | |

Note:

塗りつぶしの色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# 直線の色を赤に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
line.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 16 09 38" src="https://github.com/user-attachments/assets/4fd4474f-208f-4693-bfec-0591b63e9df5" />

***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
line.noFill() # -> 変更されたLineインスタンス
```
戻り値：変更されたLineインスタンス

引数：なし

Note：

塗りつぶしの色を取り消した場合、デフォルトの`Black(#0000000)`ではなく、**色なし**となり透明化されたのと同じ状態になります。
色の変更には`fill`メソッドを使用してください。

また、`noFill`メソッドはLineインスタンスの削除は行わないため、図形を削除する目的の場合は`delete`メソッドを利用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
line.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 16 10 26" src="https://github.com/user-attachments/assets/643c5063-97b5-45bd-a13d-3186ef80cb01" />

***
### lineWeight
すでに宣言されたLineインスタンスの線の太さを変更します。

初期宣言時に指定しない場合及び`lineWeight`メソッドを利用しない場合、初期値は1となります。

Syntax:
```python
line.lineWeight(lineWeight) # -> 変更されたLineインスタンス
```
戻り値：変更されたLineインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| lineWeight | int | 必須 | 直線の太さ | |

Sample:
```python
# 線の太さを5に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
line.lineWeight(5)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 16 54 01" src="https://github.com/user-attachments/assets/79a07261-4dc8-442d-b3c4-88900c19cad5" />


***
### changeBasePoint
すでに宣言されたLineインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
line.changeBasePoint(base_x, base_y) # -> 変更されたLineインスタンス
```
戻り値：変更されたLineインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
print("RotationCenter:", line.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

line.changeBasePoint(200, 200)
print("RotationCenter:", line.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```


***
### rotate

すでに宣言されたLineインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
line.rotate(angle) # -> 変更されたLineインスタンス
```
戻り値：変更されたLineインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の内角 | |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

Sample:
```python
# 基準点を変更せずに30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
print("RotationCenter:", line.getInfo()["RotationCenter"])

line.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 17 01 05" src="https://github.com/user-attachments/assets/27ec8d4d-f3ba-40de-8fb1-b7b40ba0c163" />

```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
line.changeBasePoint(200, 200)
print("RotationCenter:", line.getInfo()["RotationCenter"])

line.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 17 04 24" src="https://github.com/user-attachments/assets/8e08eafd-18a8-4264-8ba0-33f6b7f96494" />


***
### delete

すでに宣言されたLineインスタンスを削除します。

Syntax:
```python
line.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Lineインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)
line.delete()

window.show()
```

<img width="312" height="340" alt="スクリーンショット 2025-09-03 17 13 13" src="https://github.com/user-attachments/assets/f1d1f647-5245-4fe8-982d-f516ac4e49b7" />

***
### getInfo

呼び出されたLineインスタンスに設定されている情報を出力します。

Syntax:
```python
line.getInfo() # -> Lineインスタンスに設定されている情報(dict)
```
戻り値：Lineインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Lineクラス")

line = cd.Line(90, 90, 150, 150, 2)

line.fill("red")
line.lineWeight(5)
line.changeBasePoint(200, 200)
line.rotate(30)

print(line.getInfo())
# -> {'Object': 'Line', 'FillColor': 'red', 'OutlineFill': 'black', 'OutlineWidth': 1, 'RotationCenter': {'x': 200, 'y': 200}, 'Start': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'End': {'x': 181.69872981077805, 'y': 131.69872981077805}, 'LineWeight': 5}
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 19 44 13" src="https://github.com/user-attachments/assets/e51fba3e-aac8-4f58-9ded-c5452b91984d" />
