
`getInfo()` メソッドは、オブジェクトの現在の状態を**スナップショット**として取得する、すべての描画クラスに共通の機能です。

このメソッドは、デバッグ、アプリケーションの状態確認、またはオブジェクトのプロパティを外部にログとして出力する際に特に役立ちます。

## 使い方

```python
getInfo() -> dict
```

**機能**: クラスインスタンスが持つ主要なプロパティとその値を、分かりやすいキー名を持つ辞書として返します

**引数**: なし

**戻り値**: インスタンス情報を格納した辞書（`dict`）

## 戻り値の構成

`getInfo()`が返す辞書の内容は、呼び出し元のクラスによって異なります。

* **図形クラス (`Figure`, `Line`, `Triangle` など)**:
    * 共通のプロパティ（塗りつぶし色、輪郭線の色、回転の中心点など）に加えて、その図形固有のプロパティ（線の始点と終点、三角形の頂点など）が含まれます
    * キー名は、コード内の変数名ではなく、より人間が読みやすい形式（例: `"FillColor"`, `"Start"`, `"End"`）に変換されます
* **`Window` クラス**:
    * ウィンドウのタイトル、サイズ（幅と高さ）、背景色などの情報が含まれます
* **`Text` クラス**:
    * テキストの内容、フォント、サイズ、色などの情報が含まれます
* **`Image` クラス**:
    * 読み込まれた画像のファイルパス、アンカーポイント、回転角度などの情報が含まれます
* **`Music` クラス**:
    * 読み込まれた音楽ファイルのパスのみが含まれます

## 使用例

以下に、様々なクラスで `getInfo()` メソッドを呼び出した際の戻り値の例を示します。
***
### `Window` クラス

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(800, 600)
window.title("サンプル")

# 情報を取得
info = window.getInfo()
print(info)
# 出力例:
# {'Object': 'Window', 'Title': 'サンプル', 'Size': {'Width': 800, 'Height': 600}, 'BackgroundColor': 'white'}
```
***
### `Line` クラス

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(800, 600)
window.title("サンプル")

# 線オブジェクトを作成
line = cd.Line(50, 50, 200, 200)
line.fill("blue").lineWeight(3)

# 情報を取得
info = line.getInfo()
print(info)
# 出力例:
# {'Object': 'Line', 'FillColor': 'blue', 'OutlineFill': 'black', 'OutlineWidth': 1, 'RotationCenter': {'x': 0, 'y': 0}, 'Start': {'x': 50, 'y': 50}, 'End': {'x': 200, 'y': 200}, 'LineWeight': 3}
```
***
### `Text` クラス

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(800, 600)
window.title("サンプル")

# テキストオブジェクトを作成
text_obj = cd.Text("Hello", 250, 250)
text_obj.font("Arial", 30).fill("green")

# 情報を取得
info = text_obj.getInfo()
print(info)
# 出力例:
# {'CenterPoint': {'x': 250, 'y': 250}, 'Text': 'Hello', 'FontName': 'Arial', 'FontSize': 30, 'RotationCenter': {'x': 0, 'y': 0}, 'Color': 'green'}
```
***
### `Image` クラス

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(800, 600)
window.title("サンプル")

# 画像オブジェクトを作成（loadImage関数経由）
image_obj = cd.loadImage("my_image.png")

# 情報を取得
info = image_obj.getInfo()
print(info)
# 出力例:
# {'FilePath': 'folder/to/path/data/my_image.png', 'AnchorPoint': 'center', 'Angle': 0, 'DrawPoint': {'x': None, 'y': None}}
```
***
### `Music` クラス

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(800, 600)
window.title("サンプル")

# 音楽オブジェクトを作成（loadMusic関数経由）
music_obj = cd.loadMusic("my_song.mp3")

# 情報を取得
info = music_obj.getInfo()
print(info)
# 出力例:
# {'FilePath': 'folder/to/path/data/my_song.mp3'}
```