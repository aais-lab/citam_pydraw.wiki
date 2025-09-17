
`background()` メソッドは、アプリケーションウィンドウの背景色を変更します。

### 使い方

```python
window.background(background: str) # -> 'Window'
```

**機能**: ウィンドウの背景色を、指定した色に変更します

**引数**:

| name | type | | 概要 |
|:------|:---|:----|:-----|
| background | str | 必須 | ウィンドウの背景色として表示したい色 |

* ウィンドウの背景色として表示したい色名（例: `"blue"`）または16進数カラーコード（例: `"#0000FF"`）の文字列を指定してください
* `color`関数を使用することで`RGB`もしくは`HSV`で指定することもできます

**戻り値**: 背景色変更が適用された `Window` オブジェクト自身。これにより、メソッドチェーンが可能になります

### エラーについて

`background()` メソッドは、以下の条件で `BackgroundException` を送出する可能性があります。

**BackgroundException**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `背景色に画像を指定することはできません` | `background()`メソッドの引数に画像が指定された場合に発生します。 | 背景色には色名またはカラーコードを指定してください。|

### Sample

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(700, 400)

# ウィンドウの背景色をグレーに変更
window.background("gray")

# メソッドチェーンの例
# 背景色を青に変更し、続けてウィンドウのタイトルを設定
window.background("blue").title("青い背景")

# ウィンドウを表示
window.show()
```
<img width="812" height="540" alt="スクリーンショット 2025-09-17 17 07 49" src="https://github.com/user-attachments/assets/845933a7-74ee-4b16-90a3-4d38c35bdea1" />
