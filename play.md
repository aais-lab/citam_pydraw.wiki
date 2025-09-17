
`play()` メソッドは、`Music`クラスに読み込まれた音楽ファイルの再生を開始します。

## 使い方

```python
music.play() # -> None
```

**機能**: 読み込んだ音楽の再生を開始します。もし音楽がすでに再生中の場合は、一度停止してから最初から再生し直します

**引数**: なし

**戻り値**: なし

## 重要な注意点

- `play()` メソッドを呼び出すと、音楽が再生されます
  - このとき、プログラムは音楽の再生を待たずに次のコードに進むため、音楽が完全に終わる前にプログラムが終了してしまうことがあります。
- 音楽を最後まで再生させたい場合や、特定の時間だけ再生させたい場合は、`time.sleep()` などを利用して、再生に必要な時間を確保してください。
- ウィンドウが閉じられたときに音楽の再生が停止するように、内部で`_kill()`メソッドが呼び出されます。

## Sample

```python
import citam_pydraw as cd
import time

# 最小限のウィンドウを作成
window = cd.Window()

# 音楽ファイルを読み込む（ファイル名は例）
try:
    my_song = cd.loadMusic("sample.mp3")
except cd.LoadingException as e:
    print(f"エラー: {e}")
    exit()

# 音楽を再生
my_song.play()

# 5秒間再生してから停止
time.sleep(5)
my_song.stop()

# ウィンドウを表示
window.show()
```