**Triangle**は、任意の座標点3つからなる三角形を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Triangle**クラスのインスタンスを生成し、任意の3点から構成される三角形を描画します。

この時、初期値として枠線の太さは1が設定されています。任意の太さに変更するには`outlineWidth`メソッドを使用してください。

また、後述する`Fill`メソッド、`outlineFill`メソッドを使用するまで、塗りつぶし色及び枠線の塗りつぶし色は`Black(#000000)`が設定されています。

**Syntax**:
```python
triangle = Triangle(x1, y1, x2, y2, x3, y3) #  -> Triangleインスタンス
```
**戻り値**：新しく作成されたTriangleインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x1 | int, float | 必須 | 頂点1のx座標 |  |
| y1 | int, float | 必須 | 頂点1のy座標 |  |
| x2 | int, float | 必須 | 頂点2のx座標 |  |
| y2 | int, float | 必須 | 頂点2のy座標 |  |
| x3 | int, float | 必須 | 頂点3のx座標 |  |
| y3 | int, float | 必須 | 頂点3のy座標 |  |


**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 47 41" src="https://github.com/user-attachments/assets/5d0fe33c-f13c-437d-b423-05b026010625" />

## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
triangle.fill(color) # -> 変更されたTriangleインスタンス
```
戻り値：変更されたTriangleインスタンス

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
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)
triangle.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 29 47" src="https://github.com/user-attachments/assets/e70b6aa1-e136-4e4a-8976-3f4b5efe2d01" />

***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
triangle.noFill() # -> 変更されたTriangleインスタンス
```
戻り値：変更されたTriangleインスタンス

引数：なし

Note：

`noFill`メソッドは塗りつぶしの色のみを消去します。そのため、枠線も消去する場合は`noOutline`メソッドを使用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)
triangle.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 32 02" src="https://github.com/user-attachments/assets/0612eac1-e89b-4993-bc6c-d61f8ee46bdd" />

***
### outlineFill
すでに宣言されたTriangleインスタンスの枠線の色を変更します。

Syntax:
```python
triangle.outlineFill(color) # -> 変更されたTriangleインスタンス
```
戻り値：変更されたTriangleインスタンス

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
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)
triangle.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 38 36" src="https://github.com/user-attachments/assets/70a7bcad-b468-4901-80f7-fdce2358299b" />

***
### noOutline
すでに宣言されたTriangleインスタンスの枠線の色を取り消します。

Syntax:
```python
triangle.noOutline() # -> 変更されたTriangleインスタンス
```
戻り値：変更されたTriangleインスタンス

引数：なし

Note：

`noOutline`メソッドは枠線の塗りつぶしのみを消去します。そのため、図形内部の色も消去する場合は`noFill`メソッドを使用してください。

Sample:
```python
# 枠線の色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)
triangle.noOutline()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 42 58" src="https://github.com/user-attachments/assets/e42fa206-42dd-4b1c-bb23-50f14e57a0e1" />

***
### outlineWidth
すでに宣言されたTriangleインスタンスの枠線の太さを変更します。

Syntax:
```python
triangle.outlineWidth(width) # -> 変更されたTriangleインスタンス
```
戻り値：変更されたTriangleインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | 枠線の太さ | |

Sample:
```python
# 枠線の太さを3に変更（わかりやすいように枠線の色を赤に設定）
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Triangleクラス")

triangle = cd.Triangle(90, 90, 150, 150, 90, 150)
triangle.outlineWidth(3)
triangle.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 17 46 21" src="https://github.com/user-attachments/assets/4bfeba47-ad0c-4d9c-8a49-dbb78ed92259" />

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
