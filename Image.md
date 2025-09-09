**Image**は、任意の画像を読み込み、表示するクラスです。

読み込み可能な画像ファイルの形式はjpegとpngのみです。

## 初期設定（コンストラクタ）
指定された画像ファイルを読み込み、新しいImageインスタンスを作成します。

画像ファイルは、実行するPythonファイルと同じ階層に`data`というフォルダを作成して格納してください。

**Syntax**:
```python
Image = loadImage(filename) #  -> Imageインスタンス
```
**戻り値**：新しく作成されたImageインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| filename | str | 必須 | dataフォルダからのパス |  |

**Note**：

`filename`に指定されたファイルに対して、自動的にdataフォルダまでのパスを補う構造になっています。そのため、実行するPythonファイルと同じ階層に作成したdataフォルダの中に読み込む画像ファイルを入れる必要があります。


dataフォルダ内にフォルダを作成し階層構造にした場合はdataフォルダからのパスを`filename`に指定してください。

dataフォルダがない場合、`filename`に指定されたファイルがない場合は`LoadingException`が、指定された画像ファイルが対応している形式出ない場合は`FileTypeError`が送出されます。

**Sample**：
```python
# ウィンドウ中央に画像を表示する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")

image.show(100, 100)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 47 53" src="https://github.com/user-attachments/assets/6e02ed8f-270b-4659-9433-0b0551ed60c2" />

## 関数（メソッド）
***
### changeAnchor
すでに宣言されたImageインスタンスを表示する座標の、画像上の基点位置を変更します。

`changeAnchor`メソッドを使用しない場合、初期値は`center(画像中央)`です。
この基点位置は`center(画像中央)`と`nw(画像左上)`の2つを切り替え可能です。

`show`メソッドで指定する座標位置は、この基点位置が指定した座標になるように描画されます。

Syntax:
```python
image.changeAnchor() # -> 変更されたImageインスタンス
```
戻り値：変更されたImageインスタンス

引数：なし

Sample:
```python
# 基点位置がcenterの場合
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")
image.show(0, 0)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 48 17" src="https://github.com/user-attachments/assets/696b1d18-42ab-43a2-a97b-4b5cde5bc6cf" />

```python
# 基点位置がnwの場合
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")
image.changeAnchor()
image.show(0, 0)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 48 42" src="https://github.com/user-attachments/assets/3d263645-c537-454b-9be5-f450932dd34a" />

***
### rotate
すでに宣言されたImageインスタンスで描画される画像を、任意の角度回転させます。

この時、図形とは異なり、画像自体を回転させます。

Syntax:
```python
image.rotate(angle) # -> 変更されたImageインスタンス
```
戻り値：変更されたImageインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の角度 |  |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

Sample:
```python
# 画像を30°回転させる
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

image = cd.loadImage("sample.png")
image.rotate(30)
image.show(100, 100)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 49 05" src="https://github.com/user-attachments/assets/76cf5afc-f3a0-479f-a952-f2cd4a15890c" />

***
### delete

すでに宣言されたImageインスタンスを削除します。

Syntax:
```python
image.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Imageインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

Sample:
```python
# インスタンスを削除するため、描画されない
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")
image.rotate(30)
image.show(100, 100)

image.delete()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 49 27" src="https://github.com/user-attachments/assets/5e225d3d-78b9-4ead-ad18-1647bc72419b" />

***
### getInfo

呼び出されたImageインスタンスに設定されている情報を出力します。

Syntax:
```python
image.getInfo() # -> Imageインスタンスに設定されている情報(dict)
```
戻り値：Imageインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")
image.changeAnchor()
image.rotate(30)
image.show(100, 100)

print(image.getInfo())
# -> {'FilePath': 'file/to/path/data/sample.png', 'AnchorPoint': 'nw', 'Angle': 30}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 52 48" src="https://github.com/user-attachments/assets/704ebb19-b54d-4d56-8e47-9add8f7e10c0" />

***
### show
このメソッドが呼び出されるまでに実行された、基点位置や回転による変更を反映させた画像を、指示した任意の座標に表示します。

Syntax:
```python
image.show(x, y) # -> None
```
戻り値：なし

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 表示するx座標 |  |
| y | int, float | 必須 | 表示するy座標 |  |

Sample:
```python
# ウィンドウ中央に画像を表示する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Imageクラス")

image = cd.loadImage("sample.png")

image.show(100, 100)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 16 47 53" src="https://github.com/user-attachments/assets/6e02ed8f-270b-4659-9433-0b0551ed60c2" />

***
***
### scale (廃止)

> このメソッドは`v1.5.1`で廃止されました。画像サイズを拡大・縮小したい場合は元画像サイズを他の方法で変更してください。

すでに宣言されたImageインスタンスが表示する画像を拡大・縮小します。

拡大する場合は2以上の値を`int`で、縮小する場合は0未満の値を`float`で指定してください。

倍率によって画像サイズを変更するため、画像サイズの微調整を目的としたscale関数の使用は推奨されません。

Syntax:
```python
image.scale(ratio) # -> None
```
戻り値：なし

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| ratio | int, float | 必須 | 拡大・縮小率 |  |
