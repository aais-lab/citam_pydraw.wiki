**Point**は、任意の座標位置に任意の大きさの点を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Point**クラスのインスタンスを生成し、任意の点を描画します。

**Syntax**:
```python
point = Point(x, y, size) #  -> Pointインスタンス
```
**戻り値**：新しく作成されたPointインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 点を描画したいx座標 |  |
| y | int, float | 必須 | 点を描画したいy座標 |  |
| size | int, float | 必須 | 点の大きさ |  |

**Sample**:
```python
# 座標(100,100)にサイズ5の点を描画する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 30 11" src="https://github.com/user-attachments/assets/39dcb376-bfc0-4c84-9583-2bd86f405451" />


## 関数（メソッド）
***
### fill
すでに宣言されたPointインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
point.fill(color) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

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
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
point.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 30 35" src="https://github.com/user-attachments/assets/64f63364-5d03-4e05-b04d-e3b4d603540b" />


***
### noFill
すでに宣言されたPointインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
point.noFill() # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：なし

Note：

塗りつぶしの色を取り消した場合、デフォルトの`Black(#0000000)`ではなく、**色なし**となり透明化されたのと同じ状態になります。
色の変更には`fill`メソッドを使用してください。

また、`noFill`メソッドはPointインスタンスの削除は行わないため、図形を削除する目的の場合は`delete`メソッドを利用してください。

```python
# 塗りつぶしをなしに変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
point.noFill()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 29 41" src="https://github.com/user-attachments/assets/5f6c9221-61af-42d8-9426-b2b9e6b95c2c" />

***
### changeBasePoint
すでに宣言されたPointインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
point.changeBasePoint(base_x, base_y) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
print("RotationCenter:", point.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

point.changeBasePoint(200, 200)
print("RotationCenter:", point.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたPointインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
point.rotate(angle) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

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
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
print("RotationCenter:", point.getInfo()["RotationCenter"])

point.rotate(30)
window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 50 17" src="https://github.com/user-attachments/assets/89536e44-ba0f-49b9-a4b8-4b0088c3a2ce" />

```python
# 基準点を右下端に設定し30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
point.changeBasePoint(200, 200)
print("RotationCenter:", point.getInfo()["RotationCenter"])

point.rotate(30)
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 50 53" src="https://github.com/user-attachments/assets/2c7876a5-0470-43c3-8103-3944d7e48366" />

***
### delete

すでに宣言されたPointインスタンスを削除します。

Syntax:
```python
point.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Pointインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:

```python
# 描画前にインスタンスを削除しているため、表示されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
point.delete()

window.show()
```

<img width="312" height="340" alt="スクリーンショット 2025-09-03 15 53 00" src="https://github.com/user-attachments/assets/df5d7eec-3a0e-4286-8721-bcf06cc8467e" />

***
### getInfo

呼び出されたPointインスタンスに設定されている情報を出力します。

Syntax:
```python
point.getInfo() # -> Pointインスタンスに設定されている情報(dict)
```
戻り値：Pointインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Pointクラス")

point = cd.Point(100, 100, 5)
print(point.getInfo())
# -> {'Object': 'Point', 'FillColor': 'black', 'OutlineFill': '', 'OutlineWidth': 1, 'RotationCenter': {'x': 0, 'y': 0}, 'CenterPoint': {'x': 100, 'y': 100}, 'Size': 5}

point.fill("red")
point.changeBasePoint(200, 200)
point.rotate(30)
print(point.getInfo())
# -> {'Object': 'Point', 'FillColor': 'red', 'OutlineFill': '', 'OutlineWidth': 1, 'RotationCenter': {'x': 200, 'y': 200}, 'CenterPoint': {'x': 163.39745962155612, 'y': 63.39745962155612}, 'Size': 5}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-03 19 45 11" src="https://github.com/user-attachments/assets/d044b420-f831-4f36-9e13-02232c8f4b4a" />
