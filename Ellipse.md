**Ellipse**は、任意の座標を中心として、指定した幅と高さの楕円を描画するクラスです。

幅と高さを同じ値にすることで円も描画できます。

## 初期設定（コンストラクタ）
新しく**Ellipse**クラスのインスタンスを生成し、任意の座標を中心として、指定した幅と高さの楕円を描画します。

この時、初期値として枠線の太さは1が設定されています。任意の太さに変更するには`outlineWidth`メソッドを使用してください。

また、後述する`Fill`メソッド、`outlineFill`メソッドを使用するまで、塗りつぶし色及び枠線の塗りつぶし色は`Black(#000000)`が設定されています。

**Syntax**:
```python
ellipse = Ellipse(x, y, width, height) #  -> Ellipseインスタンス
```
**戻り値**：新しく作成されたEllipseインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 頂点1のx座標 |  |
| y | int, float | 必須 | 頂点1のy座標 |  |
| width | int, float | 必須 | 楕円の幅 |  |
| height | int, float | 必須 | 楕円の高さ |  |


**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 16 52" src="https://github.com/user-attachments/assets/aee3cc63-6bf8-4090-be57-2615d0383b12" />


## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
ellipse.fill(color) # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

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
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 17 20" src="https://github.com/user-attachments/assets/7d86f7e2-e7b0-4b23-a456-d89d8aee235f" />


***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
ellipse.noFill() # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

引数：なし

Note：

`noFill`メソッドは塗りつぶしの色のみを消去します。そのため、枠線も消去する場合は`noOutline`メソッドを使用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 17 37" src="https://github.com/user-attachments/assets/dddc7a49-eda1-4eba-891a-9e85ec9b5270" />

***
### outlineFill
すでに宣言されたEllipseインスタンスの枠線の色を変更します。

Syntax:
```python
ellipse.outlineFill(color) # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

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
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 18 06" src="https://github.com/user-attachments/assets/1f6d1789-4d9e-4d11-b45d-75cc4ad1c960" />


***
### noOutline
すでに宣言されたEllipseインスタンスの枠線の色を取り消します。

Syntax:
```python
ellipse.noOutline() # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

引数：なし

Note：

`noOutline`メソッドは枠線の塗りつぶしのみを消去します。そのため、図形内部の色も消去する場合は`noFill`メソッドを使用してください。

Sample:
```python
# 枠線の色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.noOutline()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 18 26" src="https://github.com/user-attachments/assets/9e916a5d-88ad-4f2d-8b0c-a41983317252" />


***
### outlineWidth
すでに宣言されたEllipseインスタンスの枠線の太さを変更します。

Syntax:
```python
ellipse.outlineWidth(width) # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | 枠線の太さ | |

Sample:
```python
# 枠線の太さを3に変更（わかりやすいように枠線の色を赤に設定）
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.outlineWidth(3)
ellipse.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 18 51" src="https://github.com/user-attachments/assets/6c8f5bdf-7ac0-4aad-b137-f5602a1ff7de" />


***
### changeBasePoint
すでに宣言されたEllipseインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
ellipse.changeBasePoint(base_x, base_y) # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)

print("RotationCenter:", ellipse.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

ellipse.changeBasePoint(200, 200)
print("RotationCenter:", ellipse.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたEllipseインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
ellipse.rotate(angle) # -> 変更されたEllipseインスタンス
```
戻り値：変更されたEllipseインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の内角 | |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

`Ellipse`クラスで描画した場合の回転は、円周上を描画された図形が周回するものとなります。図形の傾きは変化しません。

Sample:
```python
# 基準点を変更せずに30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
print("RotationCenter:", ellipse.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

ellipse.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 19 27" src="https://github.com/user-attachments/assets/9c28aff7-84a4-4035-baf7-097183d9ae47" />


```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.changeBasePoint(200, 200)
print("RotationCenter:", ellipse.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}
ellipse.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 19 48" src="https://github.com/user-attachments/assets/8beade37-2b9c-4f3c-ba16-c969f84dca86" />


***
### delete

すでに宣言されたEllipseインスタンスを削除します。

Syntax:
```python
ellipse.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Ellipseインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 21 26" src="https://github.com/user-attachments/assets/079d05a9-e6c6-4666-99b8-9f85119f3288" />


***
### getInfo

呼び出されたEllipseインスタンスに設定されている情報を出力します。

Syntax:
```python
ellipse.getInfo() # -> Ellipseインスタンスに設定されている情報(dict)
```
戻り値：Ellipseインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Ellipseクラス")

ellipse = cd.Ellipse(90, 90, 100, 120)
ellipse.fill("red")
ellipse.outlineFill("blue")
ellipse.outlineWidth(3)

ellipse.changeBasePoint(200, 200)
ellipse.rotate(30)

print(ellipse.getInfo())
# -> {'Object': 'Ellipse', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Size': {'width': 100, 'height': 120}}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-06 0 22 05" src="https://github.com/user-attachments/assets/8b9c64fd-6822-4356-b67b-096ad912b7d1" />

