
`keyReleased` デコレータは、キーボードのキーが離された瞬間に一度だけ、指定した関数を実行します。

これにより、ユーザーがキーの押し下げを終えたときに特定の処理をトリガーできます。

## 使い方

`keyReleased` デコレータは、引数を取らずに関数に直接付与します。

```python
@keyReleased
def my_function():
    # ここにキーが離された瞬間に実行したいコードを記述
```

**機能**:
- キーが離されるたびに、デコレートされた関数が実行されます。
- この関数内では、`KeyBoard`クラスのプロパティ（`keyboard.key`, `keyboard.code`など）を使って、どのキーが離されたかの情報にアクセスできます。

## 重要な注意点
**デコレートした関数は必ず`animation`デコレータを付与した関数内で呼び出してください。**

呼び出されない場合、関数の初回実行時のみイベントに登録され、描画更新時に破棄されます。

## Sample

以下のコードは、`keyReleased`デコレータを使用して、特定のキーが離されたらコンソールにメッセージを表示する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(600, 600)
keyboard = cd.KeyBoard()

@cd.animation(False)
def main():
    check_key()

@cd.keyReleased
def check_key():
    # 'a'キーが押されたらメッセージを出力
    if keyboard.key == 'a':
        print("Aキーが押されました！")
    
    # スペースキーが押されたら別のメッセージを出力
    if keyboard.key == 'space':
        print("スペースキーが押されました！")

# デコレートされた関数を実行
main()

# ウィンドウを表示
window.show()
```

## `keyReleased` と `keyPressed` の違い

- `keyReleased` は、キーが **離された瞬間**（イベント）にのみ反応します。
- `keyPressed` は、キーが **押された瞬間** にのみ反応します。

キー入力の完了を検知したい場合は、`keyReleased`を使用するのが最適です。
