**Music**は、任意の音楽ファイルを再生するクラスです。

> このクラスは、環境依存性が高いため今後大きく変更する予定です。

## 初期設定（コンストラクタ）
指定された音楽ファイルを読み込み、新しいMusicインスタンスを作成します。

音楽ファイルは、実行するPythonファイルと同じ階層に`data`というフォルダを作成して格納してください。

**Syntax**:
```python
Music = loadMusic(filename) #  -> Musicインスタンス
```
**戻り値**：新しく作成されたMusicインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| filename | str | 必須 | dataフォルダからのパス |  |

**Note**：

`filename`に指定されたファイルに対して、自動的にdataフォルダまでのパスを補う構造になっています。そのため、実行するPythonファイルと同じ階層に作成したdataフォルダの中に読み込む音楽ファイルを入れる必要があります。


dataフォルダ内にフォルダを作成し階層構造にした場合はdataフォルダからのパスを`filename`に指定してください。

dataフォルダがない場合、`filename`に指定されたファイルがない場合は`LoadingException`が送出されます。

**Sample**：
```python
# ウィンドウ中央に画像を表示する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Musicクラス")

music = cd.loadMusic("sample.mp3")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 18 28 37" src="https://github.com/user-attachments/assets/49c697ba-122a-436d-afd8-b01e3359d393" />

## 関数（メソッド）
***
### play
すでに宣言されたMusicインスタンスの音楽ファイルを再生します。

Syntax:
```python
music.play() # -> None
```
戻り値：なし

引数：なし

Sample:
```python
# ウィンドウ中央に画像を表示する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Musicクラス")

music = cd.loadMusic("sample.mp3")
music.play()

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 18 28 37" src="https://github.com/user-attachments/assets/49c697ba-122a-436d-afd8-b01e3359d393" />

***
### stop
すでに宣言されたMusicインスタンスの音楽ファイルが再生されている時に実行すると、再生を停止します。

再生しているプロセスを破棄するため、一時停止ではありません。再度`play`メソッドを実行すると始めから再生されます。

Syntax:
```python
music.stop() # -> None
```
戻り値：なし

引数：なし

Sample:
```python
# ウィンドウ中央に画像を表示する
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Musicクラス")

music = cd.loadMusic("sample.mp3")
music.play()

music.stop()
window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 18 28 37" src="https://github.com/user-attachments/assets/49c697ba-122a-436d-afd8-b01e3359d393" />

***
### getInfo

呼び出されたMusicインスタンスに設定されている情報を出力します。

Syntax:
```python
music.getInfo() # -> Musicインスタンスに設定されている情報(dict)
```
戻り値：Musicインスタンスに設定されている情報(dict)

引数：なし

Sample:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Musicクラス")

music = cd.loadMusic("sample.mp3")

print(music.getInfo())
# -> {'FilePath': 'file/to/path/data/sample.mp3'}

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 18 28 37" src="https://github.com/user-attachments/assets/49c697ba-122a-436d-afd8-b01e3359d393" />