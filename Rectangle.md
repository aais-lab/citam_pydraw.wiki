**Rectangle**は、図形を描画する任意の座標点と、幅と高さを指定して四角形を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Rectangle**クラスのインスタンスを生成し、図形を描画する任意の座標点と、幅と高さを指定して四角形を描画します。

この時、初期値として枠線の太さは1が設定されています。任意の太さに変更するには`outlineWidth`メソッドを使用してください。

また、後述する`Fill`メソッド、`outlineFill`メソッドを使用するまで、塗りつぶし色及び枠線の塗りつぶし色は`Black(#000000)`が設定されています。

**Syntax**:
```python
rectangle = Rectangle(x, y, width, height) #  -> Rectangleインスタンス
```
**戻り値**：新しく作成されたRectangleインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 四角形の中心点のx座標 |  |
| y | int, float | 必須 | 四角形の中心点のx座標 |  |
| width | int, float | 必須 | 四角形の幅 |  |
| height | int, float | 必須 | 四角形の高さ |  |

**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 07 29" src="https://github.com/user-attachments/assets/b8ab0952-949b-489e-bfbf-afbb92c6d9ff" />

## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
rectangle.fill(color) # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 塗りつぶしの色 | |

Note:

塗りつぶしの色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# 塗りつぶしの色を赤に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 09 39" src="https://github.com/user-attachments/assets/d4bf9f80-375c-4fdf-9076-a8b3d49e90f8" />

***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
rectangle.noFill() # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：なし

Note：

`noFill`メソッドは塗りつぶしの色のみを消去します。そのため、枠線も消去する場合は`noOutline`メソッドを使用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 10 25" src="https://github.com/user-attachments/assets/aa3435f4-e4e0-4827-a7e9-9e7e9dac42e0" />

***
### outlineFill
すでに宣言されたRectangleインスタンスの枠線の色を変更します。

Syntax:
```python
rectangle.outlineFill(color) # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 塗りつぶしの色 | |

Note:

塗りつぶしの色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# 枠線の色を赤に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 11 34" src="https://github.com/user-attachments/assets/87863aa8-f64e-47d1-b4f1-d10f3d54845c" />


***
### noOutline
すでに宣言されたRectangleインスタンスの枠線の色を取り消します。

Syntax:
```python
rectangle.noOutline() # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：なし

Note：

`noOutline`メソッドは枠線の塗りつぶしのみを消去します。そのため、図形内部の色も消去する場合は`noFill`メソッドを使用してください。

Sample:
```python
# 枠線の色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.noOutline()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 11 58" src="https://github.com/user-attachments/assets/95ffcaed-6197-4ed2-905f-5846a5e03b46" />

***
### outlineWidth
すでに宣言されたRectangleインスタンスの枠線の太さを変更します。

Syntax:
```python
rectangle.outlineWidth(width) # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | 枠線の太さ | |

Sample:
```python
# 枠線の太さを3に変更（わかりやすいように枠線の色を赤に設定）
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.outlineWidth(3)
rectangle.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 12 37" src="https://github.com/user-attachments/assets/7ef36415-00c7-4ee0-9b92-917ebbd8f156" />

***
### changeBasePoint
すでに宣言されたRectangleインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
rectangle.changeBasePoint(base_x, base_y) # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)

print("RotationCenter:", rectangle.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

rectangle.changeBasePoint(200, 200)
print("RotationCenter:", rectangle.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたRectangleインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
rectangle.rotate(angle) # -> 変更されたRectangleインスタンス
```
戻り値：変更されたRectangleインスタンス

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
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
print("RotationCenter:", rectangle.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

rectangle.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 13 17" src="https://github.com/user-attachments/assets/ccbd003a-9ea7-49b9-8817-0ca0c3e1195f" />

```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.changeBasePoint(200, 200)
print("RotationCenter:", rectangle.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}
rectangle.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 13 41" src="https://github.com/user-attachments/assets/599bf815-5f83-4ea2-9c1a-07d523911fae" />

***
### delete

すでに宣言されたRectangleインスタンスを削除します。

Syntax:
```python
rectangle.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Rectangleインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 14 00" src="https://github.com/user-attachments/assets/935e8c98-caee-45c3-8030-a6f062790a27" />

***
### getInfo

呼び出されたRectangleインスタンスに設定されている情報を出力します。

Syntax:
```python
rectangle.getInfo() # -> Rectangleインスタンスに設定されている情報(dict)
```
戻り値：Rectangleインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Rectangleクラス")

rectangle = cd.Rectangle(90, 90, 40, 20)
rectangle.fill("red")
rectangle.outlineFill("blue")
rectangle.outlineWidth(3)

rectangle.changeBasePoint(200, 200)
rectangle.rotate(30)

print(rectangle.getInfo())
# -> {'Object': 'Rectangle', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'Size': {'width': 40, 'height': 20}, 'Point1': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Point2': {'x': 194.37822173508928, 'y': 69.73720558371176}, 'Point3': {'x': 184.37822173508928, 'y': 87.05771365940052}, 'Point4': {'x': 149.73720558371173, 'y': 67.05771365940052}}

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 14 58" src="https://github.com/user-attachments/assets/39532c06-ad75-4b67-8690-eb5761d76eab" />
