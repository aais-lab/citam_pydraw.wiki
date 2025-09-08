**Arc**は、任意の角度の円弧を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Arc**クラスのインスタンスを生成し、任意の角度の円弧を描画します。

この時、初期値として枠線の太さは1が設定されています。任意の太さに変更するには`outlineWidth`メソッドを使用してください。

また、後述する`Fill`メソッド、`outlineFill`メソッドを使用するまで、塗りつぶし色及び枠線の塗りつぶし色は`Black(#000000)`が設定されています。

**Syntax**:
```python
arc = Arc(x, y, width, height, startAngle, interiorAngle) #  -> Arcインスタンス
```
**戻り値**：新しく作成されたArcインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 頂点1のx座標 |  |
| y | int, float | 必須 | 頂点1のy座標 |  |
| width | int, float | 必須 | 楕円の幅 |  |
| height | int, float | 必須 | 楕円の高さ |  |
| startAngle | int | 必須 | 円弧の描画開始角度 |  |
| interiorAngle | int | 必須 | 円弧の内角 |  |

**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 28 20" src="https://github.com/user-attachments/assets/c0e6b906-b050-4edd-8f12-dea33a2a29bc" />

## 関数（メソッド）
***
### fill
すでに宣言されたLineインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
arc.fill(color) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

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
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 28 40" src="https://github.com/user-attachments/assets/77dafcad-94e8-42f3-8b7c-1ac102ce3a6f" />


***
### noFill
すでに宣言されたLineインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
arc.noFill() # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：なし

Note：

`noFill`メソッドは塗りつぶしの色のみを消去します。そのため、枠線も消去する場合は`noOutline`メソッドを使用してください。

Sample:
```python
# 塗りつぶしの色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 28 59" src="https://github.com/user-attachments/assets/ba49c653-76e2-40af-b298-ef4d9fe2a9a4" />


***
### outlineFill
すでに宣言されたArcインスタンスの枠線の色を変更します。

Syntax:
```python
arc.outlineFill(color) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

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
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 29 20" src="https://github.com/user-attachments/assets/d9afc873-7093-4ad3-9583-61e4e4ebb3e7" />


***
### noOutline
すでに宣言されたArcインスタンスの枠線の色を取り消します。

Syntax:
```python
arc.noOutline() # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：なし

Note：

`noOutline`メソッドは枠線の塗りつぶしのみを消去します。そのため、図形内部の色も消去する場合は`noFill`メソッドを使用してください。

Sample:
```python
# 枠線の色を削除する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.noOutline()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 29 38" src="https://github.com/user-attachments/assets/2648d36f-a62f-4699-8027-c940f2e83487" />


***
### outlineWidth
すでに宣言されたArcインスタンスの枠線の太さを変更します。

Syntax:
```python
arc.outlineWidth(width) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | 枠線の太さ | |

Sample:
```python
# 枠線の太さを3に変更（わかりやすいように枠線の色を赤に設定）
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 29 55" src="https://github.com/user-attachments/assets/7ca2227d-f344-4d20-a5dc-7fab2cf96409" />

***
### outlineStyle
すでに宣言されたArcインスタンスの枠線のスタイル、ひいては描画される範囲を変更します。

有効な値は`pieslice(扇形)`、`arc(円弧のみ)`、`chord(円弧と弦)`です。

Syntax:
```python
arc.outlineStyle(style) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| style | str | 必須 | 円弧の枠線スタイル（`pieslice`,`arc`,`chord`） | |

Note:

有効な値`pieslice(扇形)`、`arc(円弧のみ)`、`chord(円弧と弦)`以外を指定した場合、ShapeErrorが送出されます。

Sample:
```python
# outlineStyle : pieslice
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("pieslice")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 48 57" src="https://github.com/user-attachments/assets/afdbd189-f5f2-4cae-9b71-af645fe1a7f3" />

```python
# outlineStyle : arc
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("arc")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 49 31" src="https://github.com/user-attachments/assets/4983cefd-eb5a-4db1-a6f3-def6bf5fadb9" />
```python
# outlineStyle : chord
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("chord")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 50 06" src="https://github.com/user-attachments/assets/9eb6f3e6-4ab7-4808-842f-8d09fcaeb03d" />

***
### changeBasePoint
すでに宣言されたArcインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
arc.changeBasePoint(base_x, base_y) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)

print("RotationCenter:", arc.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

arc.changeBasePoint(200, 200)
print("RotationCenter:", arc.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたArcインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
arc.rotate(angle) # -> 変更されたArcインスタンス
```
戻り値：変更されたArcインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の内角 | |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

`Arc`クラスで描画した場合の回転は、円周上を描画された図形が周回するものとなります。図形の傾きは変化しません。

Sample:
```python
# 基準点を変更せずに30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
print("RotationCenter:", arc.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

arc.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 56 46" src="https://github.com/user-attachments/assets/6766fa10-8a00-4fb5-82c1-fa536c4bb137" />


```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.changeBasePoint(200, 200)
print("RotationCenter:", arc.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}
arc.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 57 06" src="https://github.com/user-attachments/assets/d25f3f1d-2102-49c6-98a5-26591d21eef9" />


***
### delete

すでに宣言されたArcインスタンスを削除します。

Syntax:
```python
arc.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Arcインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 58 25" src="https://github.com/user-attachments/assets/cb567c30-171e-49fb-8c73-95f2f990a61d" />


***
### getInfo

呼び出されたArcインスタンスに設定されている情報を出力します。

Syntax:
```python
arc.getInfo() # -> Arcインスタンスに設定されている情報(dict)
```
戻り値：Arcインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.fill("red")
arc.outlineFill("blue")
arc.outlineWidth(3)
arc.outlineStyle("chord")

arc.changeBasePoint(200, 200)
arc.rotate(30)

print(arc.getInfo())
# -> {'Object': 'Arc', 'FillColor': 'red', 'OutlineFill': 'blue', 'OutlineWidth': 3, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 159.73720558371173, 'y': 49.737205583711756}, 'Size': {'width': 100, 'height': 120}, 'StartAngle': 0, 'IntoriorAngle': 90, 'OutlineStyle': 'chord'}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 59 28" src="https://github.com/user-attachments/assets/f0f0c5ea-5547-47b9-b46a-e43dc0ab9b7e" />
