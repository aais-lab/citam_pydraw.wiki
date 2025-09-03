**Window**は、GUI アプリケーションの基盤となるメインウィンドウを管理するクラスです。
ウィンドウのサイズ、タイトル、背景色などを設定し、アプリケーションの表示を制御します。


## 初期設定（コンストラクタ）
新しいウィンドウを作成し、初期設定を行います。

**Syntax**:
```python
window = Window(width, height, background) #  -> Windowインスタンス
```
**戻り値**：新しく作成されたWindowインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| _width_ | int | 任意 | ウィンドウの幅 (ピクセル単位) | 500 |
| _height_| int | 任意 | ウィンドウの高さ (ピクセル単位) | 500 |
| _backgraound_ | str | 任意 | ウィンドウの背景色 | 'white' |

**Note**：

大きさを指定しない場合、500x500サイズのウィンドウになります。

また、指定されたウィンドウサイズが上限値 ([[MAX_WIDTH]], [[MAX_HEIGHT]]) を超える場合、ValueError が発生します。

[[MAX_WIDTH]], [[MAX_HEIGHT]]の初期値は次のとおりです。
| val | default |
|:--- |:--------|
| [[MAX_WIDTH]] | 1000 |
| [[MAX_HEIGHT]] | 700 |

上限値を変更するには[[windowMaxSize]]関数を使用してください。

**Sample**：
```python
# 200x200の白紙ウィンドウを表示するサンプル
import citam_pydraw as cd

window = cd.Window(200, 200)

# デフォルトの値で宣言する場合（500x500）
# window = cd.Window()

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-08-26 19 28 32" src="https://github.com/user-attachments/assets/84f36f55-4223-474e-9659-0d09000aea8b" />

## 関数（メソッド）
***
### size
すでに宣言されたWindowインスタンスの`width`および`height`を変更します。

Syntax:
```python
window.size(width, height) # -> 変更されたWindowインスタンス
```
戻り値：変更されたWindowインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| width | int | 必須 | ウィンドウの幅 (ピクセル単位) | |
| height | int | 必須 | ウィンドウの高さ (ピクセル単位) | |

Note:

コンストラクタと同様指定されたウィンドウサイズが上限値 ([[MAX_WIDTH]], [[MAX_HEIGHT]]) を超える場合、ValueError が発生します。

[[MAX_WIDTH]], [[MAX_HEIGHT]]の初期値は次のとおりです。
| val | default |
|:--- |:--------|
| [[MAX_WIDTH]] | 1000 |
| [[MAX_HEIGHT]] | 700 |

上限値を変更するには[[windowMaxSize]]関数を使用してください。

Sample:
```python
# ウィンドウサイズを500x200に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.size(500, 200)

window.show()

```
<img width="612" height="340" alt="スクリーンショット 2025-08-26 19 30 57" src="https://github.com/user-attachments/assets/71f6d592-265e-465b-82dd-6198beb565f5" />

***
### title
すでに宣言されたWindowインスタンスに、Windowのタイトルを設定します。

`title`メソッドを使用しない場合、Windowのタイトルは「tk」です。

Syntax:
```python
window.title(title) # -> 変更されたWindowインスタンス
```
戻り値：変更されたWindowインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| title | str | 必須 | Windowのタイトル | |

Sample:
```python
# ウィンドウ名をSampleに変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("sample")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-08-26 19 37 48" src="https://github.com/user-attachments/assets/ea0260b4-a600-4df1-a54f-e84387b7a523" />

***
### background
すでに宣言されたWindowインスタンスの背景色を変更します。

`background`メソッドを使用しない場合、Windowの背景色は`White(#FFFFFF)`です。

Syntax:
```python
window.background(background) # -> 変更されたWindowインスタンス
```
戻り値：変更されたWindowインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| background | str | 必須 | 背景色 | |

Note:

背景色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# ウィンドウの背景色を青に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.background("blue")

window.show()

```
<img width="312" height="340" alt="スクリーンショット 2025-08-26 19 39 03" src="https://github.com/user-attachments/assets/9695ce20-c24b-45db-a627-a5e0f3ca061a" />

***
### getInfo

呼び出されたWindowインスタンスに設定されている情報を出力します。

Syntax:
```python
window.getInfo() # -> Windowインスタンスに設定されている情報(dict)
```
戻り値：Windowインスタンスに設定されている情報(dict)

引数：なし

Note:
それぞれのクラスにおいて固有の情報が返却されます。

Windowクラスでは`Object(クラス名)``Title(ウィンドウタイトル)``Size(ウィンドウの大きさ)``BackgroundColor(背景色)`です。

Sample:
```python
# これまでのサンプルの変更全てを適応
import citam_pydraw as cd

window = cd.Window(200, 200)
window.size(500, 200)
window.title("sample")
window.background("blue")

print(window.getInfo())
# -> {'Object': 'Window', 'Title': 'sample', 'Size': {'Width': 500, 'Height': 200}, 'BackgroundColor': 'blue'}

window.show()
```
<img width="612" height="340" alt="スクリーンショット 2025-09-02 0 32 30" src="https://github.com/user-attachments/assets/9b14a341-99b9-4223-81c6-6c47c668014d" />

***
### show

このメソッドが呼び出されるまでに実行された、画像や文字の描画、イベント処理等による変更を反映したウィンドウを画面に表示します。

Syntax:
```python
window.show() # -> None
```
戻り値：None

引数：なし

Note:

`show`メソッドを実行するまで、ディスプレイにはGUIアプリケーションは表示されません。