
`KeyBoard` クラスは、ユーザーのキーボード入力に関する情報（どのキーが押されたか、キーの状態など）をリアルタイムで取得するためのクラスです。

## インスタンスの作成と取得方法

`KeyBoard` クラスは、`Window` クラスが生成される際にプライベートな変数として内部で自動的に生成されます。そのため、ユーザーが直接インスタンスを再生成する必要はありません。

ただし、**キーボードの情報にアクセスするためには、`keyboard = KeyBoard()` という記述が必要です。** この記述によって、`KeyBoard`クラスのシングルトンインスタンスにアクセスできるようになります。

また`keyboard = KeyBoard()`は、**`window = Window()`もしくは`Window()`の後に記述される必要があります。** それ以前では内部的にまだインスタンスが生成されておらず、適切にイベント処理がバインドできません。

```python
import citam_pydraw as cd

# 必ずウィンドウ生成を先に行う
window = cd.Window()

# `keyboard = cd.KeyBoard()` という記述でインスタンスを取得
keyboard = cd.KeyBoard()

# これで、`keyboard.key` などのプロパティにアクセスできるようになる
current_key = keyboard.key
print(current_key)

window.show()
```

## 利用可能なプロパティ

`KeyBoard` クラスは、以下のプロパティを通じてキーボードの状態を提供します。これらはすべて読み取り専用です。

### キーの状態に関するプロパティ

これらのプロパティは、キーが現在押されているかどうかを判断するために使用されます。

| name | type | 概要 |
|:------|:---|:-----|
| `isPressed` | bool | キーが押されているか |

- **`isPressed`** : キーが現在押されている場合、`True`を返します。それ以外の場合は`False`です。

### 押されたキーの情報

これらのプロパティは、最後に押されたキーに関する情報を提供します。
| name | type | 概要 |
|:------|:---|:-----|
| `key` | str | 最後に押されたキーの名前 |
| `code` | int, str | 最後に押されたキーのキーコード |
| `char` | str | 最後に押されたキーで入力される文字 |

- **`key`** : 最後に押されたキーの名前は、例えば `"a"`, `"space"`, `"Return"`, `"Shift_L"`のような形で示されます
- **`code`** : アルファベットや数字の場合は文字コードが、特殊キーの場合は数値または文字列が返されます。
- **`char`**　: 表示可能な文字の場合にのみ値が返され、特殊キーの場合は空文字列となります。

## Sample

以下のコードは、`KeyBoard`クラスのプロパティを活用して、押されたキーの情報をリアルタイムに表示する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)

# KeyBoardインスタンスを取得
keyboard = cd.KeyBoard()

@cd.animation(isAnimated=True)
def check_key_state():
    global keyboard
    
    # 何かキーが押されたら情報を出力
    if keyboard.isPressed:
        print("--- キーボードの状態 ---")
        print(f"押されているキー: {keyboard.key}")
        print(f"キーコード: {keyboard.code}")
        print(f"文字: {keyboard.char}")
        print("-" * 20)

# デコレートされた関数を実行
check_key_state()

# ウィンドウを表示
window.show()
```