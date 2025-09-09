**Text**は、任意の座標に文字を描画するクラスです。

## 初期設定（コンストラクタ）
新しく**Text**クラスのインスタンスを生成し、任意の座標に文字を描画します。

**Syntax**:
```python
text = Text(text, x, y) #  -> Textインスタンス
```
**戻り値**：新しく作成されたTextインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| text | str | 必須 | 表示したいテキスト |  |
| x | int, float | 必須 | テキストを表示するx座標 |  |
| y | int, float | 必須 | テキストを表示するy座標 |  |


**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 0 51 19" src="https://github.com/user-attachments/assets/3dd53817-f215-40a7-8777-8a1635f2dfbd" />

## 関数（メソッド）
***
### font
すでに宣言されたTextインスタンスのフォントおよび文字サイズを変更します。

`font`メソッドを使用しない場合、フォントはデバイスのデフォルトとしてtkinterが保持しているフォントで、文字サイズは20です。

Syntax:
```python
text.font(fontName, fontSize) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| fontName | str | 必須 | 使用するフォントのフォント名 | |
| fontSize | int | 必須 | 文字サイズ | |

Note:

文字サイズだけを変更したい場合、`fontName`を空白文字`""`で指定することで、フォントを変更せず文字サイズのみを変更することが可能です。

フォントのみを変更したい場合は、現在のフォントサイズを`fontSize`に指定してください。

また、使用可能なフォントは各環境によって異なります。使用可能なフォントは[[availableFonts]]関数で確認できます。

Sample:
```python
# フォントをImpactに、文字サイズを10に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.font("Impact", 10)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 1 36 58" src="https://github.com/user-attachments/assets/4d281531-44ba-41ba-9663-5bfa69bfd5f2" />

***
### fill
すでに宣言されたTextインスタンスの文字色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
text.fill(color) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 文字色 | |

Note:

文字色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# 塗りつぶしの色を赤に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 0 56 50" src="https://github.com/user-attachments/assets/b714596d-6f46-4e5f-a26d-937eaf3d8706" />

***
### changeBasePoint
すでに宣言されたTextインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
text.changeBasePoint(base_x, base_y) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)

print("RotationCenter:", text.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

text.changeBasePoint(200, 200)
print("RotationCenter:", text.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}

window.show()
```

***
### rotate

すでに宣言されたTextインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
text.rotate(angle) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の内角 | |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

`Text`クラスで描画した場合の回転は、円周上を描画された図形が周回するものとなります。図形の傾きは変化しません。

Sample:
```python
# 基準点を変更せずに30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
print("RotationCenter:", text.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 0, 'y': 0}

text.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 13 59 49" src="https://github.com/user-attachments/assets/620dd1be-24a9-4532-906e-a1e7cc9fe9d9" />
```python
# 基準点を右下端に変更して30°回転
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text(90, 90, 100, 120, 0, 90)
text.changeBasePoint(200, 200)
print("RotationCenter:", text.getInfo()["RotationCenter"])
# -> RotationCenter: {'x': 200, 'y': 200}
text.rotate(30)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 14 00 34" src="https://github.com/user-attachments/assets/6f6a65fa-0413-404e-94ea-6e9a9af79e27" />

***
### delete

すでに宣言されたTextインスタンスを削除します。

Syntax:
```python
text.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Textインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 14 08 45" src="https://github.com/user-attachments/assets/fc91a6cb-9c0f-4c0d-88b3-7dbaff008c66" />

***
### getInfo

呼び出されたTextインスタンスに設定されている情報を出力します。

Syntax:
```python
text.getInfo() # -> Textインスタンスに設定されている情報(dict)
```
戻り値：Textインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.font("Impact", 10)
text.fill("red")

text.changeBasePoint(200, 200)
text.rotate(30)

print(text.getInfo())
# -> {'FontName': 'Impact', 'FontSize': 10, 'CenterPoint': {'x': 153.39745962155612, 'y': 80.71796769724492}, 'Text': 'テストテキスト', 'BasePoint': {'x': 200, 'y': 200}, 'Color': 'red'}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 14 10 17" src="https://github.com/user-attachments/assets/c2bd6468-9dcf-40a4-b1af-bc26a5553479" />
