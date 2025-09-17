
`font()` メソッドは、テキストのフォントとサイズを変更します。これにより、キャンバス上のテキストの外観をカスタマイズできます。

## 使い方

```python
text.font(fontName: str, fontSize: int) # -> 'Text'
```

**機能**: テキストのフォントファミリー（書体）とフォントサイズ（ポイント単位）を設定します。

**引数**:
| name | type | | 概要 |
|:------|:---|:----|:-----|
| fontName | str | 必須 | 使用するフォントのフォント名 |
| fontSize | int | 必須 | 文字サイズ |

- `fontName`: `""`を指定すると、フォントの変更はないと判断され、現在使用中のフォントが適用されます。

**戻り値**: 変更が適用された `Text` オブジェクト自身。これにより、メソッドチェーンが可能になります。

## エラーについて

`font()` メソッドは、以下の条件で `FontError` を送出する可能性があります。

**`FontError`**:
| エラー | 原因 | 対処法 |
| :-- | :-- | :-- |
| `U-Gothic は使用可能なフォントではありません` | 存在しない、または使用できないフォント名が指定された場合に発生します。 | 使用可能なフォント名を確認するには、[[availableFonts]] 関数を利用してください。 |

## Sample

```python
import citam_pydraw as cd

# 最小限のウィンドウを作成
window = cd.Window()

# テキストを描画
text = cd.Text("Hello, World!", 250, 250)

# フォントを"Arial"、サイズを30に変更し、色を青に設定するメソッドチェーンの例
text.font("Arial", 30).fill("blue")

# ウィンドウを表示
window.show()
```
<img width="612" height="640" alt="スクリーンショット 2025-09-17 20 45 31" src="https://github.com/user-attachments/assets/cc87d4fd-4053-42fa-a88a-6ffd91d519f0" />
