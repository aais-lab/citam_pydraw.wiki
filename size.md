
`size()` メソッドは、既存のウィンドウのサイズをプログラム的に変更します。

## 使い方

```python
window.size(width: int, height: int) # -> 'Window'
```

**機能**: ウィンドウの幅と高さを、新しい値に設定します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| width | int | 必須 | 新しいウィンドウの幅（ピクセル単位） |
| height| int | 必須 | 新しいウィンドウの高さ（ピクセル単位） |

**戻り値**: サイズ変更が適用された `Window` オブジェクト自身

## エラーについて

`size()` メソッドは、以下の条件で `ValueError` を送出する可能性があります。

**`ValueError`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `指定されたウィンドウサイズ(width:1080, height:800)は上限を超えています。` | 指定した幅または高さが、設定されている最大サイズ（`MAX_WIDTH` と `MAX_HEIGHT`）を超えた場合に発生します。 | ・ウィンドウのサイズを、最大サイズ以下に設定してください。<br>・より大きなサイズのウィンドウを作成したい場合は、`windowMaxSize()`関数を使用して最大サイズを変更してください。 |

## Sample

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# ウィンドウのサイズを800x600に変更
window.size(800, 600)

# メソッドチェーンの例
# ウィンドウのサイズを変更し、続けてタイトルを設定
window.size(700, 400).title("新しいサイズ")

# ウィンドウを表示
window.show()
```
<img width="812" height="540" alt="スクリーンショット 2025-09-17 16 42 46" src="https://github.com/user-attachments/assets/d8c783a7-ddb3-430b-8a7b-4e507a030da9" />
