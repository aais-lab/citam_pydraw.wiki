**Quad**は、任意の座標点4つからなる四角形を描画するクラスです。

Rectangleとは異なり、台形や平行四辺形など任意の形状の四角形を描画できます。

## 初期設定（コンストラクタ）
新しく**Quad**クラスのインスタンスを生成し、任意の4点から構成される四角形を描画します。

この時、初期値として枠線の太さは1が設定されています。任意の太さに変更するには`outlineWidth`メソッドを使用してください。

また、後述する`Fill`メソッド、`outlineFill`メソッドを使用するまで、塗りつぶし色及び枠線の塗りつぶし色は`Black(#000000)`が設定されています。

**Syntax**:
```python
quad = Quad(x1, y1, x2, y2, x3, y3, x4, y4) #  -> Quadインスタンス
```
**戻り値**：新しく作成されたQuadインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x1 | int, float | 必須 | 頂点1のx座標 |  |
| y1 | int, float | 必須 | 頂点1のy座標 |  |
| x2 | int, float | 必須 | 頂点2のx座標 |  |
| y2 | int, float | 必須 | 頂点2のy座標 |  |
| x3 | int, float | 必須 | 頂点3のx座標 |  |
| y3 | int, float | 必須 | 頂点3のy座標 |  |
| x4 | int, float | 必須 | 頂点4のx座標 |  |
| y4 | int, float | 必須 | 頂点4のy座標 |  |


**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 25 28" src="https://github.com/user-attachments/assets/a71215e0-9bd7-4a28-aaa4-6480edb35864" />


## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
quad.fill(color) # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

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
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 25 44" src="https://github.com/user-attachments/assets/875a616d-1b9d-4b73-aad7-2e79b8306154" />


***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
quad.noFill() # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

引数：なし

Note：

`noFill`メソッドは塗りつぶしの色のみを消去します。そのため、枠線も消去する場合は`noOutline`メソッドを使用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 26 00" src="https://github.com/user-attachments/assets/58187fa3-42e3-40e5-9df9-e1283a3e11b7" />


***
### outlineFill
すでに宣言されたQuadインスタンスの枠線の色を変更します。

Syntax:
```python
quad.outlineFill(color) # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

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
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 27 15" src="https://github.com/user-attachments/assets/061b6ea8-b1fb-4c53-9b92-b3d296365242" />


***
### noOutline
すでに宣言されたQuadインスタンスの枠線の色を取り消します。

Syntax:
```python
quad.noOutline() # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

引数：なし

Note：

`noOutline`メソッドは枠線の塗りつぶしのみを消去します。そのため、図形内部の色も消去する場合は`noFill`メソッドを使用してください。

Sample:
```python
# 枠線の色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.noOutline()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 27 34" src="https://github.com/user-attachments/assets/093fcf0a-64c0-44e9-b0ec-c722fb91ace2" />

***
### outlineWidth
すでに宣言されたQuadインスタンスの枠線の太さを変更します。

Syntax:
```python
quad.outlineWidth(width) # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | 枠線の太さ | |

Sample:
```python
# 枠線の太さを3に変更（わかりやすいように枠線の色を赤に設定）
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.outlineWidth(3)
quad.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 27 51" src="https://github.com/user-attachments/assets/c63f1aaf-2f3f-4a54-96ea-ea732e2d454f" />


***
### changeBasePoint
すでに宣言されたQuadインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
quad.changeBasePoint(base_x, base_y) # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)

print("RotationCenter:", quad.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

quad.changeBasePoint(200, 200)
print("RotationCenter:", quad.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたQuadインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
quad.rotate(angle) # -> 変更されたQuadインスタンス
```
戻り値：変更されたQuadインスタンス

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
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
print("RotationCenter:", quad.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

quad.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 28 13" src="https://github.com/user-attachments/assets/409c10ad-1bbc-4d78-ac46-1f6cb0dcb2ba" />


```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.changeBasePoint(200, 200)
print("RotationCenter:", quad.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}
quad.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 28 31" src="https://github.com/user-attachments/assets/289df24c-f95d-4d0c-85b3-f903f8e60d76" />


***
### delete

すでに宣言されたQuadインスタンスを削除します。

Syntax:
```python
quad.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Quadインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 28 50" src="https://github.com/user-attachments/assets/8d3d4ca8-2982-453e-a7ca-13557230d9e5" />


***
### getInfo

呼び出されたQuadインスタンスに設定されている情報を出力します。

Syntax:
```python
quad.getInfo() # -> Quadインスタンスに設定されている情報(dict)
```
戻り値：Quadインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Quadクラス")

quad = cd.Quad(90, 90, 100, 150, 150, 180, 175, 170)
quad.fill("red")
quad.outlineFill("blue")
quad.outlineWidth(3)

quad.changeBasePoint(200, 200)
quad.rotate(30)

print(quad.getInfo())
# -> {'Object': 'Quad', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'Point1': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Point2': {'x': 138.39745962155612, 'y': 106.69872981077808}, 'Point3': {'x': 166.69872981077805, 'y': 157.67949192431124}, 'Point4': {'x': 193.34936490538902, 'y': 161.51923788646684}}

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-09-05 18 29 21" src="https://github.com/user-attachments/assets/4813c123-2720-43f5-95e9-999c84016855" />

