
`title()` メソッドは、アプリケーションウィンドウのタイトルバーに表示されるテキストを設定します。

## 使い方

```python
window.title(title: str) # -> 'Window'
```

**機能**: ウィンドウのタイトルを、指定した文字列に変更します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| title | str | 必須 | ウィンドウのタイトルとして表示したい文字列 |

**戻り値**: タイトル変更が適用された `Window` オブジェクト自身。これにより、メソッドチェーンが可能になります。

## Sample

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(700, 400)

# ウィンドウのタイトルを設定
window.title("私のアプリケーション")

# メソッドチェーンの例
# タイトルを設定し、続けてウィンドウの背景色を変更
window.title("新しいウィンドウタイトル").background("gray")

# ウィンドウを表示
window.show()
```
<img width="812" height="540" alt="スクリーンショット 2025-09-17 16 54 40" src="https://github.com/user-attachments/assets/a745e239-15b0-4304-91c2-5a356c424606" />
