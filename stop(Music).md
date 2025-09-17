
`stop()` メソッドは、`Music`クラスで再生中の音楽を停止します。

## 使い方

```python
music.stop() # -> None
```

**機能**: 
- 現在再生中の音楽を即座に停止します
- このメソッドは、音楽を一時停止する機能ではなく、完全に再生を終了させます
- 音楽を再開するには、`play()` メソッドを再度呼び出す必要があります。

**引数**: なし

**戻り値**: なし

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

# ウィンドウを表示(何も描画していないため白紙)
window.show()
```