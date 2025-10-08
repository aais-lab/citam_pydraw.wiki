`Window` クラスは、グラフィックを描画するためのアプリケーションウィンドウを作成・管理するためのクラスです。アプリケーションの土台となる画面を定義し、そのサイズ、タイトル、背景色などを設定します。このクラスは、一度しかインスタンス化できない**シングルトン**として設計されています。


## 初期設定（インスタンスの作成）

`Window`クラスのインスタンスは、アプリケーションの起動時に一度だけ作成します。

```python
Window(width: int = 500, height: int = 500, background: str = "white")
```

**機能**：新しいウィンドウを作成します

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| _width_ | int | 任意 | ウィンドウの幅 (ピクセル単位) | 500 |
| _height_| int | 任意 | ウィンドウの高さ (ピクセル単位) | 500 |
| _backgraound_ | str | 任意 | ウィンドウの背景色 | 'white' |

- `width`,`height` : ウィンドウの高さをピクセル単位で指定します。デフォルトは`500`です
- `background`: ウィンドウの背景色を色名またはカラーコードで指定します。デフォルトは`"white"`です

**戻り値**：`Window`オブジェクト

## 利用可能なメソッド
***
### `size(width: int, height: int)`
```python
window.size(width: int, height: int) # -> 'Window'
```

  - **機能**: 既存のウィンドウのサイズを変更します
  - **引数**:
      - `width` (`int`): 新しいウィンドウの幅
      - `height` (`int`): 新しいウィンドウの高さ
  - **戻り値**: `Window`オブジェクト自身
***
### `title(title: str)`
```python
window.title(title: str) # -> 'Window'
```

  - **機能**: ウィンドウのタイトルバーに表示される文字列を設定します
  - **引数**:
      - `title` (`str`): 設定したいタイトル
  - **戻り値**: `Window`オブジェクト自身
***
### `background(background: str)`
```python
window.background(background: str) # -> 'Window'
```

  - **機能**: ウィンドウの背景色を変更します
  - **引数**:
      - `background` (`str`): 新しい背景色を色名またはカラーコードで指定します
  - **戻り値**: `Window`オブジェクト自身
***
### `getInfo()`
```python
window.getInfo() # -> dict
```

  - **機能**: ウィンドウの現在の設定情報（タイトル、サイズ、背景色など）を辞書形式で取得します
  - **引数**: なし
  - **戻り値**: ウィンドウの情報を格納した`dict`
***
### `show()`
```python
window.show() # -> None
```

  - **機能**: ウィンドウを画面に表示し、アプリケーションのメインループを開始します
    - **このメソッドが呼び出されるまで、ウィンドウは表示されません**
  - **引数**: なし
  - **戻り値**: なし

## プロパティ (読み取り専用)

  - `height` (`int`): 現在のウィンドウの高さを取得します
  - `width` (`int`): 現在のウィンドウの幅を取得します

## エラーについて

`Window`クラスのインスタンス作成時やメソッド呼び出し時に、以下のエラーが発生する可能性があります。

**`ValueError`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `指定されたウィンドウサイズ(width:1080, height:800)は上限を超えています。` | 指定した幅または高さが、設定されている最大サイズ（`MAX_WIDTH` と `MAX_HEIGHT`）を超えた場合に発生します。 | ・ウィンドウのサイズを、`width:1000, height:700`以下に設定してください。<br>・より大きなサイズのウィンドウを作成したい場合は、`windowMaxSize()`関数を使用して最大サイズを変更してください。 |

**`BackgroundException`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `背景色に画像を指定することはできません` | `background()`メソッドの引数に画像が指定された場合に発生します。 | 背景色には色名またはカラーコードを指定してください。|

## Sample

```python
import citam_pydraw as cd

# ウィンドウの作成と設定
# 幅600、高さ400、背景色をブルーに設定
window = cd.Window()
window.size(600, 400)
window.background("blue")
window.title("私の最初のウィンドウ")

# ウィンドウのサイズを変更
window.size(500, 200)

# 現在の設定を出力
print(window.getInfo())
# -> {'Object': 'Window', 'Title': 'sample', 'Size': {'Width': 500, 'Height': 200}, 'BackgroundColor': 'blue'}

# 現在のウィンドウの高さと幅を出力
print(f"height: {window.height}")
# -> height: 200
print(f"width: {window.width}")
# -> width: 500

# ウィンドウを表示
window.show()
```
<img width="612" height="340" alt="スクリーンショット 2025-09-17 1 19 14" src="https://github.com/user-attachments/assets/e865734f-e034-468a-92ee-1db2547ed02b" />
